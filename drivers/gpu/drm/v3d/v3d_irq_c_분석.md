# v3d_irq.c - V3D 인터럽트 처리 시스템

## 파일 개요

`v3d_irq.c`는 V3D GPU의 모든 하드웨어 인터럽트를 처리하는 핵심 파일입니다. GPU의 작업 완료, 오류 상황, 메모리 부족 등 다양한 하드웨어 이벤트를 실시간으로 감지하고 처리하여, 효율적인 GPU 작업 스케줄링과 시스템 안정성을 보장합니다.

## V3D 인터럽트 아키텍처

### 1. 이중 인터럽트 시스템

```
   V3D GPU 하드웨어                    인터럽트 처리
┌─────────────────────┐           ┌─────────────────────┐
│   코어 0 (Core 0)    │───IRQ 1──→│  v3d_irq() 함수      │
│  - 비닝 엔진          │           │  - 비닝 완료          │
│  - 렌더링 엔진         │           │  - 렌더링 완료        │
│  - CSD              │           │  - 컴퓨트 완료        │
│  - 메모리 부족         │           │  - 메모리 할당        │
└─────────────────────┘           └─────────────────────┘

┌─────────────────────┐           ┌─────────────────────┐
│   허브 (Hub)         │───IRQ 0──→│  v3d_hub_irq() 함수  │
│  - MMU              │           │  - MMU 위반          │
│  - TFU              │           │  - TFU 완료          │
│  - 전역 오류          │           │  - 오류 처리          │
└─────────────────────┘           └─────────────────────┘
```

**IRQ 라인 구성**:
- **IRQ 0 (허브)**: 공유 하드웨어 블록 (MMU, TFU, 전역 오류)
- **IRQ 1 (코어)**: GPU 코어 전용 (렌더링 파이프라인, 컴퓨트)
- **단일 IRQ 모드**: 일부 칩에서는 하나의 IRQ 라인으로 통합

### 2. 인터럽트 소스 매핑

#### 코어 인터럽트 (V3D_CORE_IRQS)

```c
#define V3D_CORE_IRQS(ver) ((u32)(V3D_INT_OUTOMEM |    \
                            V3D_INT_FLDONE |    \
                            V3D_INT_FRDONE |    \
                            V3D_INT_CSDDONE(ver) | \
                            (ver < 71 ? V3D_INT_GMPV : 0)))
```

**하드웨어 이벤트**:
- **OUTOMEM**: 비닝 엔진의 타일 메모리 부족
- **FLDONE**: 비닝(Fragment List) 작업 완료
- **FRDONE**: 렌더링(Fragment Render) 작업 완료
- **CSDDONE**: 컴퓨트 셰이더 디스패치 완료
- **GMPV**: GMP(Graphics Memory Protection) 위반 (V3D < 7.1)

#### 허브 인터럽트 (V3D_HUB_IRQS)

```c
#define V3D_HUB_IRQS(ver) ((u32)(V3D_HUB_INT_MMU_WRV | \
                           V3D_HUB_INT_MMU_PTI | \
                           V3D_HUB_INT_MMU_CAP | \
                           V3D_HUB_INT_TFUC | \
                           (ver >= 71 ? V3D_V7_HUB_INT_GMPV : 0)))
```

**하드웨어 이벤트**:
- **MMU_WRV**: MMU 쓰기 위반
- **MMU_PTI**: MMU 페이지 테이블 무효
- **MMU_CAP**: MMU 용량 초과
- **TFUC**: TFU(Texture Formatting Unit) 완료
- **GMPV**: GMP 위반 (V3D 7.1+에서 허브로 이동)

## 핵심 인터럽트 처리 함수

### 1. 코어 인터럽트 처리

```c
static irqreturn_t v3d_irq(int irq, void *arg)
{
    struct v3d_dev *v3d = arg;
    u32 intsts;
    irqreturn_t status = IRQ_NONE;

    // 1. 인터럽트 상태 읽기
    intsts = V3D_CORE_READ(0, V3D_CTL_INT_STS);

    // 2. 처리할 인터럽트들 확인응답
    V3D_CORE_WRITE(0, V3D_CTL_INT_CLR, intsts);
```

**하드웨어 상호작용**:
- **V3D_CTL_INT_STS**: 코어 0의 인터럽트 상태 레지스터
- **V3D_CTL_INT_CLR**: 인터럽트 클리어 레지스터 (쓰기로 해제)
- **원자적 처리**: 상태 읽기 + 클리어로 인터럽트 중복 방지

#### 메모리 부족 처리

```c
if (intsts & V3D_INT_OUTOMEM) {
    // 비닝 엔진의 타일 메모리 부족 시 자동 할당
    schedule_work(&v3d->overflow_mem_work);
    status = IRQ_HANDLED;
}
```

**하드웨어 연관성**:
- **비닝 엔진**: 지오메트리를 32x32 픽셀 타일로 분할
- **타일 메모리**: 각 타일별 프리미티브 리스트 저장 공간
- **OOM 상황**: 복잡한 장면에서 미리 할당된 타일 메모리 부족
- **자동 확장**: 인터럽트 기반으로 추가 메모리 동적 할당

#### 작업 완료 처리

```c
if (intsts & V3D_INT_FLDONE) {
    struct v3d_fence *fence = to_v3d_fence(v3d->bin_job->base.irq_fence);

    v3d_job_update_stats(&v3d->bin_job->base, V3D_BIN);  // 통계 업데이트
    trace_v3d_bcl_irq(&v3d->drm, fence->seqno);         // 트레이싱

    v3d->bin_job = NULL;        // 현재 작업 해제
    dma_fence_signal(&fence->base);  // 완료 신호

    status = IRQ_HANDLED;
}
```

**비닝 작업 완료 흐름**:
1. **하드웨어 신호**: 비닝 엔진이 모든 지오메트리 처리 완료
2. **통계 업데이트**: 작업 실행 시간 및 완료 카운트 갱신
3. **트레이싱**: 성능 분석을 위한 이벤트 로깅
4. **펜스 신호**: 대기 중인 다른 작업들에게 완료 알림
5. **다음 작업**: 스케줄러가 다음 비닝 작업 시작

### 2. 오버플로우 메모리 관리

```c
static void v3d_overflow_mem_work(struct work_struct *work)
{
    struct v3d_dev *v3d = container_of(work, struct v3d_dev, overflow_mem_work);
    struct drm_device *dev = &v3d->drm;
    struct v3d_bo *bo = v3d_bo_create(dev, NULL, 256 * 1024);  // 256KB 추가 할당

    // 현재 비닝 작업에 추가 메모리 연결
    spin_lock_irqsave(&v3d->job_lock, irqflags);
    if (!v3d->bin_job) {
        // 작업이 이미 완료된 경우 메모리 해제
        goto out;
    }

    list_add_tail(&bo->unref_head, &v3d->bin_job->render->unref_list);
    spin_unlock_irqrestore(&v3d->job_lock, irqflags);

    v3d_mmu_flush_all(v3d);  // MMU 캐시 갱신

    // 하드웨어에 새로운 메모리 주소 알림
    V3D_CORE_WRITE(0, V3D_PTB_BPOA, bo->node.start << V3D_MMU_PAGE_SHIFT);
    V3D_CORE_WRITE(0, V3D_PTB_BPOS, obj->size);
}
```

**하드웨어 동작 원리**:
- **V3D_PTB_BPOA**: Primitive Tile Binning Overflow Address
- **V3D_PTB_BPOS**: Primitive Tile Binning Overflow Size
- **동적 확장**: 비닝 엔진이 자동으로 새 메모리 영역 사용
- **연결된 해제**: 렌더링 완료 후 오버플로우 메모리도 함께 해제

### 3. 허브 인터럽트 처리

```c
static irqreturn_t v3d_hub_irq(int irq, void *arg)
{
    struct v3d_dev *v3d = arg;
    u32 intsts;
    irqreturn_t status = IRQ_NONE;

    intsts = V3D_READ(V3D_HUB_INT_STS);
    V3D_WRITE(V3D_HUB_INT_CLR, intsts);
```

#### TFU 완료 처리

```c
if (intsts & V3D_HUB_INT_TFUC) {
    struct v3d_fence *fence = to_v3d_fence(v3d->tfu_job->base.irq_fence);

    v3d_job_update_stats(&v3d->tfu_job->base, V3D_TFU);
    trace_v3d_tfu_irq(&v3d->drm, fence->seqno);

    v3d->tfu_job = NULL;
    dma_fence_signal(&fence->base);

    status = IRQ_HANDLED;
}
```

**TFU 하드웨어 특성**:
- **독립 실행**: 메인 렌더링 파이프라인과 병렬로 동작
- **텍스처 변환**: 포맷 변환, 밉맵 생성, 압축 등
- **DMA 기반**: CPU 개입 없이 메모리 간 직접 전송

#### MMU 위반 처리

```c
if (intsts & (V3D_HUB_INT_MMU_WRV | V3D_HUB_INT_MMU_PTI | V3D_HUB_INT_MMU_CAP)) {
    u32 axi_id = V3D_READ(V3D_MMU_VIO_ID);
    u64 vio_addr = ((u64)V3D_READ(V3D_MMU_VIO_ADDR) << (v3d->va_width - 32));

    // AXI ID로 위반한 GPU 블록 식별
    const char *client = "?";
    if (v3d->ver >= V3D_GEN_71) {
        // V3D 7.1 AXI ID 매핑
        static const struct {
            u32 begin, end;
            const char *client;
        } v3d71_axi_ids[] = {
            {0x00, 0x30, "L2T"},      // L2 텍스처 캐시
            {0x30, 0x38, "CLE"},      // 커맨드 리스트 실행기
            {0x38, 0x39, "PTB"},      // 프리미티브 타일 비너
            {0x39, 0x3A, "PSE"},      // 픽셀 셰이드 엔진
            {0x3A, 0x3B, "CSD"},      // 컴퓨트 셰이더 디스패치
            {0x40, 0x60, "TLB"},      // 타일 로드/스토어 버퍼
            {0x60, 0x70, "MMU"},      // 메모리 관리 유닛
            {0x7C, 0x7E, "TFU"},      // 텍스처 포맷팅 유닛
            {0x7F, 0x80, "GMP"},      // 그래픽스 메모리 보호
        };
    }

    dev_err(v3d->drm.dev, "MMU error from client %s (0x%x) at 0x%llx%s%s%s\n",
            client, axi_id, (long long)vio_addr,
            ((intsts & V3D_HUB_INT_MMU_WRV) ? ", write violation" : ""),
            ((intsts & V3D_HUB_INT_MMU_PTI) ? ", pte invalid" : ""),
            ((intsts & V3D_HUB_INT_MMU_CAP) ? ", cap exceeded" : ""));
}
```

**MMU 오류 분석**:
- **AXI ID**: 어떤 하드웨어 블록이 잘못된 접근을 했는지 식별
- **위반 주소**: 문제가 된 가상 메모리 주소
- **오류 타입**: 쓰기 위반, 무효 페이지, 용량 초과 등
- **디버깅 지원**: 드라이버/하드웨어 버그 추적에 핵심 정보

## 인터럽트 설정 및 관리

### 1. 인터럽트 초기화

```c
int v3d_irq_init(struct v3d_dev *v3d)
{
    int irq, ret, core;

    INIT_WORK(&v3d->overflow_mem_work, v3d_overflow_mem_work);

    // 1. 기존 인터럽트 상태 클리어
    for (core = 0; core < v3d->cores; core++)
        V3D_CORE_WRITE(core, V3D_CTL_INT_CLR, V3D_CORE_IRQS(v3d->ver));
    V3D_WRITE(V3D_HUB_INT_CLR, V3D_HUB_IRQS(v3d->ver));

    // 2. IRQ 라인 설정 (이중 또는 단일)
    irq = platform_get_irq_optional(v3d_to_pdev(v3d), 1);
    if (irq > 0) {
        // 이중 IRQ 라인 모드
        ret = devm_request_irq(v3d->drm.dev, irq, v3d_irq, IRQF_SHARED, "v3d_core0", v3d);
        irq = platform_get_irq(v3d_to_pdev(v3d), 0);
        ret = devm_request_irq(v3d->drm.dev, irq, v3d_hub_irq, IRQF_SHARED, "v3d_hub", v3d);
    } else {
        // 단일 IRQ 라인 모드
        v3d->single_irq_line = true;
        irq = platform_get_irq(v3d_to_pdev(v3d), 0);
        ret = devm_request_irq(v3d->drm.dev, irq, v3d_irq, IRQF_SHARED, "v3d", v3d);
    }

    v3d_irq_enable(v3d);
    return 0;
}
```

**하드웨어 적응성**:
- **칩셋별 차이**: SoC에 따라 IRQ 라인 개수 다름
- **공유 IRQ**: IRQF_SHARED로 다른 장치와 IRQ 라인 공유 가능
- **단일 IRQ 폴백**: 허브 IRQ가 없으면 코어 IRQ에서 모든 이벤트 처리

### 2. 인터럽트 활성화/비활성화

```c
void v3d_irq_enable(struct v3d_dev *v3d)
{
    int core;

    // 원하는 인터럽트만 활성화, 나머지는 마스크
    for (core = 0; core < v3d->cores; core++) {
        V3D_CORE_WRITE(core, V3D_CTL_INT_MSK_SET, ~V3D_CORE_IRQS(v3d->ver));
        V3D_CORE_WRITE(core, V3D_CTL_INT_MSK_CLR, V3D_CORE_IRQS(v3d->ver));
    }

    V3D_WRITE(V3D_HUB_INT_MSK_SET, ~V3D_HUB_IRQS(v3d->ver));
    V3D_WRITE(V3D_HUB_INT_MSK_CLR, V3D_HUB_IRQS(v3d->ver));
}

void v3d_irq_disable(struct v3d_dev *v3d)
{
    int core;

    // 모든 인터럽트 마스크
    for (core = 0; core < v3d->cores; core++)
        V3D_CORE_WRITE(core, V3D_CTL_INT_MSK_SET, ~0);
    V3D_WRITE(V3D_HUB_INT_MSK_SET, ~0);

    // 진행 중인 인터럽트 핸들러 완료 대기
    for (int i = 0; i < V3D_MAX_IRQS; i++) {
        if (v3d->irq[i])
            synchronize_irq(v3d->irq[i]);
    }

    // 남은 인터럽트 상태 클리어
    for (core = 0; core < v3d->cores; core++)
        V3D_CORE_WRITE(core, V3D_CTL_INT_CLR, V3D_CORE_IRQS(v3d->ver));
    V3D_WRITE(V3D_HUB_INT_CLR, V3D_HUB_IRQS(v3d->ver));

    cancel_work_sync(&v3d->overflow_mem_work);
}
```

**안전한 종료 절차**:
1. **인터럽트 마스킹**: 새로운 인터럽트 발생 방지
2. **핸들러 동기화**: 실행 중인 인터럽트 핸들러 완료 대기
3. **상태 클리어**: 대기 중인 인터럽트 신호 제거
4. **워크 취소**: 오버플로우 메모리 작업 취소

## 성능 최적화

### 1. 인터럽트 지연 최소화

- **직접 레지스터 접근**: 함수 호출 오버헤드 최소화
- **원자적 처리**: 스핀락으로 보호된 최소한의 임계영역
- **지연 처리**: 무거운 작업은 워크큐로 연기

### 2. 통계 수집

```c
v3d_job_update_stats(&v3d->bin_job->base, V3D_BIN);
```

**실시간 성능 데이터**:
- 작업별 실행 시간 측정
- GPU 활용률 계산
- 큐별 처리량 통계
- 프로세스별 GPU 사용량

### 3. 트레이싱 지원

```c
trace_v3d_bcl_irq(&v3d->drm, fence->seqno);
trace_v3d_rcl_irq(&v3d->drm, fence->seqno);
trace_v3d_tfu_irq(&v3d->drm, fence->seqno);
trace_v3d_csd_irq(&v3d->drm, fence->seqno);
```

**디버깅 및 프로파일링**:
- ftrace를 통한 실시간 모니터링
- 작업 완료 타이밍 분석
- 성능 병목 지점 식별
- GPU 파이프라인 효율성 분석

## 요약

`v3d_irq.c`는 V3D GPU의 모든 하드웨어 이벤트를 실시간으로 처리하는 핵심 컴포넌트입니다. 비닝/렌더링 완료, 메모리 부족, MMU 오류 등 다양한 상황을 효율적으로 처리하여 GPU의 연속적인 작업 수행을 보장합니다. 특히 동적 메모리 할당 기능은 V3D의 타일 기반 렌더링에서 메모리 효율성을 크게 향상시키며, 상세한 오류 보고 시스템은 시스템 안정성과 디버깅 효율성을 높입니다.