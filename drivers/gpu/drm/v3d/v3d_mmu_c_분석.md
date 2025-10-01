# v3d_mmu.c - V3D 메모리 관리 유닛 (MMU) 제어

## 파일 개요

`v3d_mmu.c`는 V3D GPU의 하드웨어 MMU(Memory Management Unit)를 직접 제어하는 핵심 파일입니다. V3D 3.x부터 도입된 MMU는 GPU가 4GB 가상 주소 공간을 사용할 수 있게 하여, 기존 V3D 2.x의 물리 메모리 제약을 완전히 해결했습니다.

## V3D MMU 하드웨어 아키텍처

### 1. MMU 하드웨어 구성

```
    GPU 코어들                   V3D MMU                     시스템 메모리
┌─────────────────┐        ┌─────────────────┐         ┌─────────────────┐
│  비닝 엔진        │        │                 │         │                 │
│  렌더링 엔진       │───────→│   페이지 테이블    │────────→│   물리 페이지들    │
│  TFU            │        │   TLB 캐시       │         │   (비연속)       │
│  CSD            │        │   주소 변환       │         │                 │
└─────────────────┘        └─────────────────┘         └─────────────────┘
      4GB 가상주소              하드웨어 MMU                  물리 메모리
```

**주요 특징**:
- **단일 레벨 페이지 테이블**: 4GB ÷ 4KB = 1,048,576개 엔트리
- **최대 4MB 페이지 테이블**: 연속 물리 메모리에 저장 필요
- **하드웨어 TLB**: 최근 사용된 변환 결과 캐시
- **3가지 페이지 크기**: 4KB(표준), 64KB(빅페이지), 1MB(슈퍼페이지)

### 2. 페이지 테이블 엔트리 (PTE) 구조

```c
#define V3D_PTE_SUPERPAGE BIT(31)  // 1MB 슈퍼페이지 플래그
#define V3D_PTE_BIGPAGE BIT(30)    // 64KB 빅페이지 플래그
#define V3D_PTE_WRITEABLE BIT(29)  // 쓰기 가능 플래그
#define V3D_PTE_VALID BIT(28)      // 유효한 엔트리 플래그
// 비트 27-0: 물리 페이지 번호 (4KB 단위)
```

**하드웨어 해석**:
- **비트 31-30**: 페이지 크기 결정 (하드웨어가 직접 해석)
- **비트 29**: 쓰기 권한 (GPU가 메모리에 쓸 수 있는지 결정)
- **비트 28**: 엔트리 유효성 (무효한 접근 시 MMU 인터럽트 발생)
- **비트 27-0**: 실제 물리 주소 (4KB 경계 정렬)

## 핵심 함수 분석

### 1. MMU 전체 플러시

```c
int v3d_mmu_flush_all(struct v3d_dev *v3d)
{
    int ret;

    // 1. MMU 캐시 (MMUC) 플러시
    V3D_WRITE(V3D_MMUC_CONTROL, V3D_MMUC_CONTROL_FLUSH |
              V3D_MMUC_CONTROL_ENABLE);

    ret = wait_for(!(V3D_READ(V3D_MMUC_CONTROL) &
                     V3D_MMUC_CONTROL_FLUSHING), 100);

    // 2. TLB 캐시 플러시
    V3D_WRITE(V3D_MMU_CTL, V3D_READ(V3D_MMU_CTL) |
              V3D_MMU_CTL_TLB_CLEAR);

    ret = wait_for(!(V3D_READ(V3D_MMU_CTL) &
                     V3D_MMU_CTL_TLB_CLEARING), 100);

    return ret;
}
```

**하드웨어 동작 단계**:

1. **MMUC 플러시**:
   - MMU 컨트롤러의 내부 캐시 무효화
   - 페이지 테이블 변경사항을 하드웨어에 반영

2. **TLB 플러시**:
   - Translation Lookaside Buffer 완전 무효화
   - 모든 가상→물리 주소 변환 캐시 제거
   - GPU의 다음 메모리 접근 시 페이지 테이블 재참조

**타이밍 중요성**:
- 페이지 테이블 수정 후 반드시 플러시 필요
- 플러시 완료 전까지 GPU 메모리 접근 정지
- 100ms 타임아웃으로 하드웨어 행 방지

### 2. 페이지 테이블 설정

```c
int v3d_mmu_set_page_table(struct v3d_dev *v3d)
{
    // 1. 페이지 테이블 물리 주소 설정
    V3D_WRITE(V3D_MMU_PT_PA_BASE, v3d->pt_paddr >> V3D_MMU_PAGE_SHIFT);

    // 2. MMU 제어 및 오류 처리 설정
    V3D_WRITE(V3D_MMU_CTL,
              V3D_MMU_CTL_ENABLE |                    // MMU 활성화
              V3D_MMU_CTL_PT_INVALID_ENABLE |         // 무효 페이지 인터럽트
              V3D_MMU_CTL_PT_INVALID_ABORT |          // 무효 페이지 중단
              V3D_MMU_CTL_PT_INVALID_INT |            // 무효 페이지 인터럽트
              V3D_MMU_CTL_WRITE_VIOLATION_ABORT |     // 쓰기 위반 중단
              V3D_MMU_CTL_WRITE_VIOLATION_INT |       // 쓰기 위반 인터럽트
              V3D_MMU_CTL_CAP_EXCEEDED_ABORT |        // 용량 초과 중단
              V3D_MMU_CTL_CAP_EXCEEDED_INT);          // 용량 초과 인터럽트

    // 3. 불법 접근 시 리디렉션 주소 설정
    V3D_WRITE(V3D_MMU_ILLEGAL_ADDR,
              (v3d->mmu_scratch_paddr >> V3D_MMU_PAGE_SHIFT) |
              V3D_MMU_ILLEGAL_ADDR_ENABLE);

    // 4. MMU 컨트롤러 활성화
    V3D_WRITE(V3D_MMUC_CONTROL, V3D_MMUC_CONTROL_ENABLE);

    return v3d_mmu_flush_all(v3d);
}
```

**하드웨어 설정 상세**:

1. **페이지 테이블 베이스**:
   - 4MB 페이지 테이블의 물리 주소
   - 하드웨어가 가상 주소 변환 시 참조할 시작점

2. **오류 처리 정책**:
   - **PT_INVALID**: 페이지 테이블에 없는 주소 접근
   - **WRITE_VIOLATION**: 읽기 전용 페이지에 쓰기 시도
   - **CAP_EXCEEDED**: 주소 범위 초과
   - 각 오류마다 인터럽트 + 프로세스 중단 설정

3. **스크래치 페이지**:
   - 잘못된 메모리 접근을 안전한 페이지로 리디렉션
   - GPU 크래시 대신 무해한 데이터 반환

### 3. 페이지 테이블 엔트리 삽입

```c
void v3d_mmu_insert_ptes(struct v3d_bo *bo)
{
    struct drm_gem_shmem_object *shmem_obj = &bo->base;
    struct v3d_dev *v3d = to_v3d_dev(shmem_obj->base.dev);
    u32 page = bo->node.start;  // MMU 가상주소공간에서의 시작 페이지
    struct scatterlist *sgl;
    unsigned int count;

    // scatter-gather 리스트의 각 물리 페이지 처리
    for_each_sgtable_dma_sg(shmem_obj->sgt, sgl, count) {
        dma_addr_t dma_addr = sg_dma_address(sgl);
        u32 pfn = dma_addr >> V3D_MMU_PAGE_SHIFT;  // 물리 페이지 번호
        unsigned int len = sg_dma_len(sgl);         // 세그먼트 길이

        while (len > 0) {
            u32 page_prot = V3D_PTE_WRITEABLE | V3D_PTE_VALID;
            u32 page_address = page_prot | pfn;
            unsigned int i, page_size;

            // 페이지 크기 최적화 결정
            if (len >= SZ_1M &&
                v3d_mmu_is_aligned(page, page_address, SZ_1M)) {
                page_size = SZ_1M;
                page_address |= V3D_PTE_SUPERPAGE;  // 1MB 슈퍼페이지
            } else if (len >= SZ_64K &&
                       v3d_mmu_is_aligned(page, page_address, SZ_64K)) {
                page_size = SZ_64K;
                page_address |= V3D_PTE_BIGPAGE;    // 64KB 빅페이지
            } else {
                page_size = SZ_4K;                  // 4KB 표준페이지
            }

            // 연속된 페이지들에 동일한 PTE 설정
            for (i = 0; i < page_size >> V3D_MMU_PAGE_SHIFT; i++) {
                v3d->pt[page++] = page_address + i;  // 페이지테이블에 직접 쓰기
                pfn++;
            }

            len -= page_size;
        }
    }

    // MMU 캐시 플러시로 변경사항 활성화
    if (v3d_mmu_flush_all(v3d))
        dev_err(v3d->drm.dev, "MMU flush timeout\n");
}
```

**최적화 알고리즘**:

1. **페이지 크기 결정**:
   - 1MB 슈퍼페이지: 256배 TLB 효율성 향상
   - 64KB 빅페이지: 16배 TLB 효율성 향상
   - 정렬 조건: 가상/물리 주소 모두 해당 크기로 정렬 필요

2. **연속 매핑**:
   - 물리적으로 연속된 페이지들을 연속된 가상 주소에 매핑
   - 하드웨어 프리페치 효율성 향상
   - 메모리 대역폭 최적화

3. **원자적 업데이트**:
   - 모든 PTE 업데이트 완료 후 한 번에 MMU 플러시
   - 중간 상태에서 GPU 접근 시 일관성 보장

### 4. 페이지 테이블 엔트리 제거

```c
void v3d_mmu_remove_ptes(struct v3d_bo *bo)
{
    struct v3d_dev *v3d = to_v3d_dev(bo->base.base.dev);
    u32 npages = bo->base.base.size >> V3D_MMU_PAGE_SHIFT;
    u32 page;

    // 해당 범위의 모든 PTE를 무효화
    for (page = bo->node.start; page < bo->node.start + npages; page++)
        v3d->pt[page] = 0;  // PTE 무효화 (V3D_PTE_VALID 비트 제거)

    if (v3d_mmu_flush_all(v3d))
        dev_err(v3d->drm.dev, "MMU flush timeout\n");
}
```

**메모리 해제 과정**:
1. **PTE 무효화**: 해당 가상 주소 범위의 모든 페이지 테이블 엔트리를 0으로 설정
2. **TLB 플러시**: 무효화된 매핑이 TLB에 남아있지 않도록 보장
3. **접근 시 오류**: 이후 해당 주소 접근 시 MMU 인터럽트 발생

## 정렬 검증 함수

### 1. 페이지 정렬 확인

```c
static bool v3d_mmu_is_aligned(u32 page, u32 page_address, size_t alignment)
{
    return IS_ALIGNED(page, alignment >> V3D_MMU_PAGE_SHIFT) &&
           IS_ALIGNED(page_address, alignment >> V3D_MMU_PAGE_SHIFT);
}
```

**정렬 요구사항**:
- **64KB 빅페이지**: 가상/물리 주소 모두 64KB 경계 정렬
- **1MB 슈퍼페이지**: 가상/물리 주소 모두 1MB 경계 정렬
- **하드웨어 제약**: MMU가 잘못된 정렬 시 오동작 가능성

## MMU 성능 최적화

### 1. TLB 효율성

```
페이지 크기별 TLB 효율성:
- 4KB 페이지:  1 TLB 엔트리 = 4KB 커버
- 64KB 페이지: 1 TLB 엔트리 = 64KB 커버 (16배 효율)
- 1MB 페이지:  1 TLB 엔트리 = 1MB 커버 (256배 효율)
```

**실제 성능 영향**:
- **대용량 텍스처**: 1MB 페이지로 TLB 미스 거의 제거
- **프레임버퍼**: 연속된 큰 메모리 영역에서 큰 효과
- **작은 버퍼**: 4KB 페이지로 메모리 낭비 최소화

### 2. 메모리 대역폭 최적화

- **페이지 테이블 워크 감소**: 큰 페이지 사용 시 주소 변환 오버헤드 감소
- **프리페치 효율성**: 연속된 물리 메모리에서 하드웨어 프리페치 최적화
- **버스 활용률**: 더 적은 주소 변환으로 더 많은 데이터 전송

## MMU 오류 처리

### 1. 하드웨어 오류 감지

MMU 오류 발생 시 `v3d_irq.c`에서 처리:
- **페이지 테이블 무효**: 매핑되지 않은 주소 접근
- **쓰기 권한 위반**: 읽기 전용 메모리에 쓰기 시도
- **주소 범위 초과**: 4GB 가상 주소 공간 밖 접근

### 2. 디버깅 정보

오류 발생 시 제공되는 정보:
- **위반 주소**: V3D_MMU_VIO_ADDR 레지스터
- **AXI ID**: 어떤 GPU 블록이 접근했는지 식별
- **접근 타입**: 읽기/쓰기, 명령/데이터

## 요약

`v3d_mmu.c`는 V3D GPU의 가상 메모리 시스템을 완전히 제어하는 핵심 컴포넌트입니다. 하드웨어 MMU의 모든 기능을 소프트웨어에서 정교하게 관리하여, 4GB 가상 주소 공간, 다중 페이지 크기 지원, TLB 최적화 등의 이점을 제공합니다. 특히 페이지 크기 최적화 알고리즘을 통해 GPU의 메모리 접근 성능을 극대화하고, 강력한 오류 검출 메커니즘으로 시스템 안정성을 보장합니다.