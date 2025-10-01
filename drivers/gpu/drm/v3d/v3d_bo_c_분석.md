# v3d_bo.c - V3D 버퍼 객체 관리

## 파일 개요

`v3d_bo.c`는 V3D GPU가 사용하는 메모리 버퍼 객체(Buffer Object, BO)의 생성, 관리, 매핑을 담당합니다. V3D 3.3부터 도입된 MMU 덕분에 연속 물리 메모리(CMA) 대신 시스템 페이지를 사용할 수 있어, 메모리 효율성이 크게 향상되었습니다.

## V3D 메모리 아키텍처

### 1. MMU 기반 가상 메모리 시스템

**V3D 2.x (VC4) vs V3D 3.3+ 비교**:
```
V3D 2.x (VC4):     [GPU] ──직접──> [물리메모리(CMA)]
                   연속 물리 메모리 필수, 메모리 단편화 문제

V3D 3.3+:          [GPU] ──MMU──> [가상주소] ──페이지테이블──> [시스템페이지]
                   비연속 메모리 사용 가능, 시스템 메모리 효율적 활용
```

**하드웨어 이점**:
- 4GB 가상 주소 공간을 통한 대용량 메모리 지원
- 시스템 페이지 재사용으로 메모리 단편화 해결
- CMA 의존성 제거로 시스템 안정성 향상

### 2. 페이지 크기 최적화

```c
if (!v3d->gemfs)
    align = SZ_4K;        // 기본 4KB 페이지
else if (obj->size >= SZ_1M)
    align = SZ_1M;        // 1MB 슈퍼페이지
else if (obj->size >= SZ_64K)
    align = SZ_64K;       // 64KB 빅페이지
else
    align = SZ_4K;        // 4KB 표준페이지
```

**하드웨어 연관성**:
- **V3D MMU 하드웨어**는 4KB/64KB/1MB 페이지 크기 지원
- **1MB 슈퍼페이지**: 대용량 텍스처에서 TLB 미스 감소
- **64KB 빅페이지**: 중간 크기 버퍼의 메모리 접근 효율성 향상
- **페이지 크기별 TLB 엔트리 수**: 더 큰 페이지 = 더 적은 TLB 미스

## 핵심 데이터 구조

### 1. v3d_bo 구조체

```c
struct v3d_bo {
    struct drm_gem_shmem_object base;  // DRM GEM shmem 베이스
    struct drm_mm_node node;           // MMU 가상주소공간에서의 위치
    struct list_head unref_head;       // 참조해제 리스트 연결
    void *vaddr;                       // 커널 가상주소 (필요시에만)
};
```

**하드웨어 매핑**:
- `node.start`: V3D MMU의 4GB 가상주소공간에서의 시작 주소
- `node.size`: 페이지 단위로 계산된 크기 (4KB 단위)
- `base.sgt`: 물리 페이지들의 scatter-gather 리스트
- GPU는 `node.start` 주소로 메모리에 접근

### 2. 메모리 상태 추적

```c
static enum drm_gem_object_status v3d_gem_status(struct drm_gem_object *obj)
{
    struct v3d_bo *bo = to_v3d_bo(obj);
    enum drm_gem_object_status res = 0;

    if (bo->base.pages)
        res |= DRM_GEM_OBJECT_RESIDENT;  // 물리 메모리에 상주

    return res;
}
```

**하드웨어 연관성**:
- **RESIDENT**: 물리 페이지가 할당되어 GPU가 즉시 접근 가능
- GPU 메모리 접근 시 페이지 폴트 발생하지 않음
- 성능 프로파일링에서 메모리 상태 확인용

## 메모리 할당 과정

### 1. 버퍼 객체 생성

```c
struct v3d_bo *v3d_bo_create(struct drm_device *dev, struct drm_file *file_priv,
                             size_t unaligned_size)
{
    struct drm_gem_shmem_object *shmem_obj;
    struct v3d_dev *v3d = to_v3d_dev(dev);
    struct v3d_bo *bo;

    // 1. DRM GEM shmem 객체 생성
    shmem_obj = drm_gem_shmem_create_with_mnt(dev, unaligned_size, v3d->gemfs);

    // 2. V3D BO로 래핑
    bo = to_v3d_bo(&shmem_obj->base);
    bo->vaddr = NULL;

    // 3. MMU 가상주소 할당 및 페이지테이블 설정
    ret = v3d_bo_create_finish(&shmem_obj->base);

    return bo;
}
```

**단계별 하드웨어 연관성**:

1. **물리 메모리 할당**: 시스템 페이지를 비연속적으로 할당
2. **가상주소 예약**: V3D MMU의 4GB 공간에서 연속 가상주소 확보
3. **페이지테이블 설정**: 가상주소 → 물리주소 매핑 생성
4. **MMU 플러시**: TLB 캐시 무효화로 새 매핑 활성화

### 2. MMU 가상주소 할당

```c
spin_lock(&v3d->mm_lock);
ret = drm_mm_insert_node_generic(&v3d->mm, &bo->node,
                                obj->size >> V3D_MMU_PAGE_SHIFT,  // 페이지 수
                                align >> V3D_MMU_PAGE_SHIFT,     // 정렬 요구사항
                                0, 0);
spin_unlock(&v3d->mm_lock);
```

**하드웨어 연관성**:
- **v3d->mm**: 4GB 가상주소공간을 관리하는 드라이버 구조체
- **4KB 페이지 단위**: V3D MMU가 4KB 페이지 기반으로 동작
- **정렬 요구사항**: 64KB/1MB 페이지는 해당 경계에 정렬 필요
- **원자적 할당**: 다중 스레드에서 동시 할당 시 충돌 방지

### 3. 페이지테이블 엔트리 생성

```c
v3d_mmu_insert_ptes(bo);  // v3d_mmu.c에서 구현
```

이 함수는 물리 페이지들을 V3D 하드웨어 페이지테이블에 매핑합니다.

## 메모리 매핑 및 접근

### 1. 커널 공간 매핑

```c
void v3d_get_bo_vaddr(struct v3d_bo *bo)
{
    struct drm_gem_shmem_object *obj = &bo->base;

    bo->vaddr = vmap(obj->pages, obj->base.size >> PAGE_SHIFT, VM_MAP,
                    pgprot_writecombine(PAGE_KERNEL));
}
```

**하드웨어 연관성**:
- **Write-Combine 매핑**: CPU 쓰기를 버퍼링하여 메모리 대역폭 향상
- GPU와 CPU 간 캐시 일관성 문제 방지
- 대용량 데이터 전송 시 성능 최적화

### 2. 사용자공간 매핑

```c
int v3d_mmap_bo_ioctl(struct drm_device *dev, void *data,
                     struct drm_file *file_priv)
{
    struct drm_v3d_mmap_bo *args = data;
    struct drm_gem_object *gem_obj;

    gem_obj = drm_gem_object_lookup(file_priv, args->handle);
    args->offset = drm_vma_node_offset_addr(&gem_obj->vma_node);

    return 0;
}
```

**메모리 매핑 흐름**:
1. 사용자공간에서 MMAP_BO ioctl 호출
2. 드라이버가 VMA 오프셋 반환
3. 사용자공간에서 mmap() 시스템콜로 실제 매핑
4. CPU가 GPU 메모리에 직접 접근 가능

## 성능 최적화

### 1. 투명 대용량 페이지 지원

```c
// v3d_gemfs.c에서 설정된 특별한 tmpfs 마운트 사용
shmem_obj = drm_gem_shmem_create_with_mnt(dev, unaligned_size, v3d->gemfs);
```

**하드웨어 이점**:
- **THP (Transparent Huge Pages)**: 시스템이 자동으로 2MB 페이지 할당
- **TLB 효율성**: 더 적은 TLB 엔트리로 더 많은 메모리 커버
- **메모리 대역폭**: 페이지 테이블 워크 감소로 실질적 대역폭 향상

### 2. 페이지 크기별 최적화

```c
// v3d_mmu.c에서 페이지테이블 생성 시
if (len >= SZ_1M && v3d_mmu_is_aligned(page, page_address, SZ_1M)) {
    page_size = SZ_1M;
    page_address |= V3D_PTE_SUPERPAGE;  // 하드웨어 슈퍼페이지 플래그
} else if (len >= SZ_64K && v3d_mmu_is_aligned(page, page_address, SZ_64K)) {
    page_size = SZ_64K;
    page_address |= V3D_PTE_BIGPAGE;    // 하드웨어 빅페이지 플래그
}
```

**하드웨어 최적화**:
- **1MB 슈퍼페이지**: 256개 4KB 페이지를 1개 TLB 엔트리로 처리
- **64KB 빅페이지**: 16개 4KB 페이지를 1개 TLB 엔트리로 처리
- **TLB 적중률 향상**: 대용량 텍스처/버퍼에서 성능 크게 향상

## 메모리 통계 및 디버깅

### 1. 할당 통계 추적

```c
// 할당 시
mutex_lock(&v3d->bo_lock);
v3d->bo_stats.num_allocated++;
v3d->bo_stats.pages_allocated += obj->size >> V3D_MMU_PAGE_SHIFT;
mutex_unlock(&v3d->bo_lock);

// 해제 시
mutex_lock(&v3d->bo_lock);
v3d->bo_stats.num_allocated--;
v3d->bo_stats.pages_allocated -= obj->size >> V3D_MMU_PAGE_SHIFT;
mutex_unlock(&v3d->bo_lock);
```

**디버깅 정보**:
- 현재 할당된 BO 개수
- 사용 중인 총 페이지 수 (4KB 단위)
- 메모리 누수 탐지
- 시스템 메모리 압박 상황 분석

### 2. GPU 더티 페이지 관리

```c
void v3d_free_object(struct drm_gem_object *obj)
{
    // GPU 실행이 페이지를 더럽힐 수 있음
    bo->base.pages_mark_dirty_on_put = true;

    drm_gem_shmem_free(&bo->base);
}
```

**하드웨어 연관성**:
- **GPU 쓰기 동작**: 렌더링 결과가 메모리에 기록됨
- **페이지 더티 마킹**: 시스템이 스왑아웃 시 디스크에 저장
- **캐시 일관성**: CPU/GPU 간 데이터 동기화 보장

## Prime 버퍼 공유

### 1. 디바이스 간 버퍼 공유

```c
struct drm_gem_object *
v3d_prime_import_sg_table(struct drm_device *dev,
                         struct dma_buf_attachment *attach,
                         struct sg_table *sgt)
{
    struct drm_gem_object *obj;

    // 1. DRM GEM shmem 객체로 가져오기
    obj = drm_gem_shmem_prime_import_sg_table(dev, attach, sgt);

    // 2. V3D MMU에 매핑
    ret = v3d_bo_create_finish(obj);

    return obj;
}
```

**하드웨어 연관성**:
- **V4L2 비디오 디코더**: 디코딩된 프레임을 V3D 텍스처로 직접 사용
- **카메라 센서**: 캡처된 이미지를 V3D에서 후처리
- **디스플레이 컨트롤러**: V3D 렌더링 결과를 직접 화면 출력
- **DMA 일관성**: 디바이스 간 메모리 접근 시 캐시 동기화

## 요약

`v3d_bo.c`는 V3D GPU의 MMU 기반 메모리 관리 시스템을 완전히 추상화하여, 효율적이고 안전한 GPU 메모리 관리를 제공합니다. CMA의 한계를 극복하고 시스템 메모리를 효율적으로 활용하면서도, 하드웨어의 페이지 크기 최적화 기능을 완전히 활용하여 성능을 극대화합니다. 또한 다른 하드웨어 블록과의 버퍼 공유를 통해 전체 SoC의 메모리 효율성을 향상시킵니다.