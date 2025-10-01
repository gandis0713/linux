# v3d_fence.c - V3D GPU 펜스 관리 시스템

## 파일 개요

`v3d_fence.c`는 V3D GPU의 작업 완료 추적과 동기화를 위한 펜스(fence) 관리 시스템을 구현합니다. DMA 펜스 프레임워크를 활용하여 GPU 작업의 완료를 효율적으로 추적하고, 큐별 타임라인을 관리하여 정확한 동기화를 보장합니다.

## 펜스 시스템 아키텍처

### 1. 펜스 생성 및 초기화

```c
struct dma_fence *v3d_fence_create(struct v3d_dev *v3d, enum v3d_queue queue)
{
    struct v3d_fence *fence;

    fence = kzalloc(sizeof(*fence), GFP_KERNEL);
    if (!fence)
        return ERR_PTR(-ENOMEM);

    fence->dev = &v3d->drm;
    fence->queue = queue;
    fence->seqno = ++v3d->queue[queue].emit_seqno;  // 순차 번호 할당

    dma_fence_init(&fence->base, &v3d_fence_ops, &v3d->job_lock,
                   v3d->queue[queue].fence_context, fence->seqno);

    return &fence->base;
}
```

**하드웨어 연관성**:
- **큐별 컨텍스트**: 각 하드웨어 큐(BIN, RENDER, TFU, CSD)마다 독립적인 펜스 컨텍스트
- **순차 번호**: 하드웨어 완료 순서를 추적하기 위한 단조 증가 번호
- **원자적 할당**: 멀티스레드 환경에서 안전한 순차 번호 생성

### 2. 큐별 타임라인 관리

```c
static const char *v3d_fence_get_timeline_name(struct dma_fence *fence)
{
    struct v3d_fence *f = to_v3d_fence(fence);

    switch (f->queue) {
    case V3D_BIN:
        return "v3d-bin";      // 비닝 엔진 타임라인
    case V3D_RENDER:
        return "v3d-render";   // 렌더링 엔진 타임라인
    case V3D_TFU:
        return "v3d-tfu";      // TFU 엔진 타임라인
    case V3D_CSD:
        return "v3d-csd";      // CSD 엔진 타임라인
    default:
        return NULL;
    }
}
```

**타임라인 의미**:
- **독립적 타임라인**: 각 하드웨어 엔진이 별개의 완료 순서를 가짐
- **크로스 의존성**: 엔진 간 작업 의존성 관리 (예: 비닝 → 렌더링)
- **디버깅 지원**: 엔진별 성능 추적 및 병목 지점 식별

### 3. 펜스 연산 구조체

```c
const struct dma_fence_ops v3d_fence_ops = {
    .get_driver_name = v3d_fence_get_driver_name,
    .get_timeline_name = v3d_fence_get_timeline_name,
};

static const char *v3d_fence_get_driver_name(struct dma_fence *fence)
{
    return "v3d";
}
```

**DMA 펜스 통합**:
- **표준 인터페이스**: 리눅스 DMA 펜스 프레임워크와 완전 호환
- **드라이버 식별**: 시스템 전체 펜스 추적에서 V3D 펜스 구분
- **타임라인 구분**: 각 큐의 독립적인 완료 타임라인 제공

## 동기화 메커니즘

### 1. 하드웨어 완료 추적

```
작업 제출 시퀀스:
1. v3d_fence_create() → 펜스 생성 및 순차번호 할당
2. 하드웨어 작업 시작 (CT0Q/CT1Q/TFU/CSD)
3. 하드웨어 인터럽트 발생 (작업 완료)
4. v3d_irq.c에서 dma_fence_signal() 호출
5. 대기 중인 프로세스/작업 깨우기
```

**하드웨어 인터럽트 연동**:
- **실시간 완료**: 하드웨어 작업 완료 즉시 펜스 시그널
- **순서 보장**: 순차번호를 통한 완료 순서 검증
- **오류 처리**: 하드웨어 오류 시 펜스 오류 상태 설정

### 2. 크로스 엔진 의존성

```c
// v3d_submit.c에서의 사용 예시
if (bin) {
    v3d_push_job(&bin->base);

    // 렌더링이 비닝 완료를 기다리도록 설정
    ret = drm_sched_job_add_dependency(&render->base.base,
                                      dma_fence_get(bin->base.done_fence));
}
```

**엔진 간 동기화**:
- **의존성 체인**: 비닝 → 렌더링 → 캐시정리 순서 보장
- **비동기 실행**: 독립적인 엔진은 병렬 실행 가능
- **메모리 일관성**: 엔진 간 데이터 전달 시 메모리 동기화

### 3. 사용자공간 동기화

```c
// 사용자공간에서 펜스 대기
struct drm_syncobj *sync_out = drm_syncobj_find(file_priv, out_sync);
if (sync_out) {
    drm_syncobj_replace_fence(sync_out, done_fence);
    drm_syncobj_put(sync_out);
}
```

**사용자공간 인터페이스**:
- **Sync Object**: 사용자공간과 커널 간 동기화 인터페이스
- **다중 펜스**: 여러 작업의 완료를 동시에 대기
- **타임아웃**: 사용자 지정 대기 시간 제한

## 성능 최적화

### 1. 펜스 컨텍스트 분리

```c
// 각 큐마다 독립적인 펜스 컨텍스트
fence_context = v3d->queue[queue].fence_context;
```

**성능 이점**:
- **병렬 처리**: 각 엔진의 독립적인 완료 추적
- **락 경합 감소**: 큐별로 분리된 락 사용
- **캐시 효율성**: 큐별로 분리된 메모리 접근 패턴

### 2. 메모리 효율성

```c
struct v3d_fence {
    struct dma_fence base;
    struct drm_device *dev;
    enum v3d_queue queue;
    u64 seqno;
};
```

**메모리 최적화**:
- **최소 크기**: 필수 정보만 포함하는 경량 구조체
- **임베딩**: dma_fence를 베이스로 하는 상속 구조
- **원자적 참조**: kref를 통한 자동 메모리 관리

### 3. 디버깅 지원

```bash
# 펜스 상태 확인
cat /sys/kernel/debug/dri/0/sync

# 타임라인별 펜스 추적
echo 1 > /sys/kernel/tracing/events/fence/enable
cat /sys/kernel/tracing/trace
```

**디버깅 정보**:
- **타임라인 추적**: 각 큐의 펜스 진행 상황
- **의존성 그래프**: 작업 간 의존성 관계 시각화
- **완료 지연**: 펜스 시그널 지연 원인 분석

## 오류 처리

### 1. 하드웨어 오류 시 펜스 처리

```c
// v3d_irq.c에서 하드웨어 오류 시
if (intsts & V3D_INT_FLDONE) {
    dma_fence_set_error(fence, -EIO);  // 오류 상태 설정
    dma_fence_signal(fence);           // 펜스 시그널 (오류와 함께)
}
```

**오류 전파**:
- **즉시 시그널**: 하드웨어 오류 시에도 펜스 완료 시그널
- **오류 코드**: 구체적인 오류 원인을 펜스에 저장
- **연쇄 처리**: 의존성 체인의 후속 작업들도 오류 상태로 전환

### 2. 타임아웃 처리

```c
// 펜스 대기 시 타임아웃
ret = dma_fence_wait_timeout(fence, true, timeout_jiffies);
if (ret == 0) {
    // 타임아웃 발생 - GPU 리셋 고려
    return -ETIMEDOUT;
}
```

**복구 메커니즘**:
- **GPU 리셋**: 장시간 완료되지 않는 작업에 대한 강제 리셋
- **부분 복구**: 문제 있는 작업만 제거하고 시스템 계속 운영
- **상태 복원**: 리셋 후 정상 상태로 복원

## 요약

`v3d_fence.c`는 V3D GPU의 복잡한 다중 엔진 아키텍처에서 정확하고 효율적인 동기화를 제공하는 핵심 컴포넌트입니다. DMA 펜스 프레임워크와의 완벽한 통합을 통해 표준화된 동기화 인터페이스를 제공하면서도, V3D 하드웨어의 특성에 맞는 최적화된 펜스 관리를 구현합니다. 큐별 독립적인 타임라인 관리와 크로스 엔진 의존성 처리를 통해 복잡한 GPU 워크로드에서도 안정적이고 성능 최적화된 동기화를 보장합니다.