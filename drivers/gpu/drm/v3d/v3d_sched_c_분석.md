# v3d_sched.c - V3D GPU 스케줄러 시스템

## 파일 개요

`v3d_sched.c`는 V3D GPU의 작업 스케줄링을 담당하는 핵심 컴포넌트입니다. DRM GPU 스케줄러 프레임워크를 활용하여 다양한 GPU 엔진(비닝, 렌더링, TFU, CSD 등)에 작업을 효율적으로 배분하고 실행합니다. 각 클라이언트 프로세스마다 별도의 스케줄러 엔티티를 제공하여 공정한 GPU 자원 분배를 보장합니다.

## V3D 스케줄링 아키텍처

### 1. 다중 엔진 스케줄링 시스템

```
사용자 애플리케이션
        │
        │ ioctl 호출
        ▼
┌─────────────────────────────────────────────────────────────┐
│                    DRM GPU 스케줄러                           │
├─────────────┬─────────────┬─────────────┬─────────────┬─────┤
│   비닝 큐     │   렌더링 큐   │   TFU 큐    │   CSD 큐     │ CPU │
│             │             │             │             │ 큐  │
│   v3d_bin   │ v3d_render  │  v3d_tfu    │  v3d_csd    │     │
└─────────────┴─────────────┴─────────────┴─────────────┴─────┘
        │             │             │             │       │
        ▼             ▼             ▼             ▼       ▼
┌─────────────────────────────────────────────────────────────┐
│                  V3D 하드웨어 엔진들                            │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐    │
│  │ 비닝 엔진   │ │ 렌더링 엔진  │ │ TFU 엔진   │ │ CSD 엔진   │    │
│  │ (CT0Q)    │ │ (CT1Q)    │ │           │ │           │    │
│  └───────────┘ └───────────┘ └───────────┘ └───────────┘    │
└─────────────────────────────────────────────────────────────┘
```

**하드웨어 연관성**:
- **CT0Q (Control List 0 Queue)**: 비닝 명령어 리스트 실행
- **CT1Q (Control List 1 Queue)**: 렌더링 명령어 리스트 실행
- **TFU (Texture Formatting Unit)**: 텍스처 변환 및 밉맵 생성
- **CSD (Compute Shader Dispatch)**: 컴퓨트 셰이더 작업 실행

### 2. 스케줄링 정책

```c
// 코멘트에서 명시된 설계 원칙
/*
 * For simplicity, and in order to keep latency low for interactive
 * jobs when bulk background jobs are queued up, we submit a new job
 * to the HW only when it has completed the last one
 */
```

**핵심 설계 원칙**:
- **순차 실행**: 이전 작업 완료 후 다음 작업 실행
- **낮은 지연시간**: 대량 배경 작업 중에도 인터랙티브 작업 우선 처리
- **의존성 관리**: 하드웨어 세마포어 대신 소프트웨어 의존성 관리
- **FIFO 스케줄링**: 공정한 클라이언트 간 작업 분배

## 핵심 데이터 구조

### 1. 작업 타입별 캐스팅 함수

```c
static struct v3d_bin_job *to_bin_job(struct drm_sched_job *sched_job)
{
    return container_of(sched_job, struct v3d_bin_job, base.base);
}

static struct v3d_render_job *to_render_job(struct drm_sched_job *sched_job)
{
    return container_of(sched_job, struct v3d_render_job, base.base);
}

static struct v3d_csd_job *to_csd_job(struct drm_sched_job *sched_job)
{
    return container_of(sched_job, struct v3d_csd_job, base.base);
}
```

**하드웨어 연관성**:
- 각 작업 타입은 특정 하드웨어 엔진에 대응
- 컨테이너 매크로를 통한 안전한 타입 변환
- DRM 스케줄러와 V3D 구조체 간 연결

### 2. 스케줄러 백엔드 연산

```c
static const struct drm_sched_backend_ops v3d_bin_sched_ops = {
    .run_job = v3d_bin_job_run,
    .timedout_job = v3d_bin_job_timedout,
    .free_job = v3d_sched_job_free,
};

static const struct drm_sched_backend_ops v3d_render_sched_ops = {
    .run_job = v3d_render_job_run,
    .timedout_job = v3d_render_job_timedout,
    .free_job = v3d_sched_job_free,
};
```

**엔진별 특화**:
- **run_job**: 하드웨어 레지스터 설정 및 작업 시작
- **timedout_job**: 엔진별 특화된 타임아웃 처리
- **free_job**: 작업 완료 후 리소스 정리

## 작업 실행 함수

### 1. 비닝 작업 실행

```c
static struct dma_fence *v3d_bin_job_run(struct drm_sched_job *sched_job)
{
    struct v3d_bin_job *job = to_bin_job(sched_job);
    struct v3d_dev *v3d = job->base.v3d;
    struct dma_fence *fence;

    // 1. 이전 작업의 오버플로우 정리
    V3D_CORE_WRITE(0, V3D_PTB_BPOS, 0);

    // 2. 캐시 무효화
    v3d_invalidate_caches(v3d);

    // 3. 펜스 생성 (완료 시그널링용)
    fence = v3d_fence_create(v3d, V3D_BIN);

    // 4. 성능 모니터링 시작
    v3d_switch_perfmon(v3d, &job->base);

    // 5. 하드웨어 레지스터 설정
    if (job->qma) {
        V3D_CORE_WRITE(0, V3D_CLE_CT0QMA, job->qma);  // 쿼드 메모리 주소
        V3D_CORE_WRITE(0, V3D_CLE_CT0QMS, job->qms);  // 쿼드 메모리 크기
    }
    if (job->qts) {
        V3D_CORE_WRITE(0, V3D_CLE_CT0QTS,            // 타일 상태 버퍼
                       V3D_CLE_CT0QTS_ENABLE | job->qts);
    }

    // 6. 명령어 리스트 주소 설정 (작업 시작)
    V3D_CORE_WRITE(0, V3D_CLE_CT0QBA, job->start);   // 시작 주소
    V3D_CORE_WRITE(0, V3D_CLE_CT0QEA, job->end);     // 끝 주소 (작업 시작 트리거)

    return fence;
}
```

**하드웨어 동작 단계**:

1. **오버플로우 정리**: 이전 비닝 작업의 잔여 데이터 제거
2. **캐시 무효화**: L2T 캐시 등 무효화로 메모리 일관성 보장
3. **레지스터 설정**:
   - **CT0QMA/QMS**: 프리미티브 쿼드 메모리 할당
   - **CT0QTS**: 타일별 상태 정보 저장소 설정
   - **CT0QBA/QEA**: 비닝 명령어 리스트 주소 설정

4. **작업 시작**: CT0QEA 레지스터 쓰기로 하드웨어 비닝 시작

### 2. 렌더링 작업 실행

```c
static struct dma_fence *v3d_render_job_run(struct drm_sched_job *sched_job)
{
    struct v3d_render_job *job = to_render_job(sched_job);
    struct v3d_dev *v3d = job->base.v3d;
    struct dma_fence *fence;

    v3d->render_job = job;

    // 캐시 무효화 (렌더링 간 의존성 처리)
    v3d_invalidate_caches(v3d);

    fence = v3d_fence_create(v3d, V3D_RENDER);

    v3d_job_start_stats(&job->base, V3D_RENDER);
    v3d_switch_perfmon(v3d, &job->base);

    // 렌더링 명령어 리스트 설정
    V3D_CORE_WRITE(0, V3D_CLE_CT1QBA, job->start);   // 시작 주소
    V3D_CORE_WRITE(0, V3D_CLE_CT1QEA, job->end);     // 끝 주소 (작업 시작)

    return fence;
}
```

**하드웨어 의존성**:
- **CT1Q (Control List 1 Queue)**: 렌더링 전용 명령어 큐
- **캐시 플러시**: 이전 작업 결과와의 메모리 일관성 보장
- **비닝-렌더링 의존성**: 비닝 결과를 사용한 타일 기반 렌더링

### 3. TFU 작업 실행

```c
static struct dma_fence *v3d_tfu_job_run(struct drm_sched_job *sched_job)
{
    struct v3d_tfu_job *job = to_tfu_job(sched_job);
    struct v3d_dev *v3d = job->base.v3d;

    v3d->tfu_job = job;
    fence = v3d_fence_create(v3d, V3D_TFU);

    v3d_job_start_stats(&job->base, V3D_TFU);

    // TFU 레지스터 설정
    V3D_WRITE(V3D_TFU_IIA(v3d->ver), job->args.iia);  // 입력 이미지 주소
    V3D_WRITE(V3D_TFU_IIS(v3d->ver), job->args.iis);  // 입력 이미지 스트라이드
    V3D_WRITE(V3D_TFU_ICA(v3d->ver), job->args.ica);  // 입력 청크 주소
    V3D_WRITE(V3D_TFU_IUA(v3d->ver), job->args.iua);  // 유니폼 주소
    V3D_WRITE(V3D_TFU_IOA(v3d->ver), job->args.ioa);  // 출력 이미지 주소

    // V3D 7.1+ 추가 레지스터
    if (v3d->ver >= V3D_GEN_71)
        V3D_WRITE(V3D_V7_TFU_IOC, job->args.v71.ioc);

    V3D_WRITE(V3D_TFU_IOS(v3d->ver), job->args.ios);  // 출력 이미지 스트라이드

    // 변환 계수 설정
    V3D_WRITE(V3D_TFU_COEF0(v3d->ver), job->args.coef[0]);
    if (v3d->ver >= V3D_GEN_71 || (job->args.coef[0] & V3D_TFU_COEF0_USECOEF)) {
        V3D_WRITE(V3D_TFU_COEF1(v3d->ver), job->args.coef[1]);
        V3D_WRITE(V3D_TFU_COEF2(v3d->ver), job->args.coef[2]);
        V3D_WRITE(V3D_TFU_COEF3(v3d->ver), job->args.coef[3]);
    }

    // ICFG 설정으로 작업 시작
    V3D_WRITE(V3D_TFU_ICFG(v3d->ver), job->args.icfg | V3D_TFU_ICFG_IOC);

    return fence;
}
```

**TFU 하드웨어 기능**:
- **텍스처 변환**: 다양한 포맷 간 텍스처 변환
- **밉맵 생성**: 자동 밉맵 레벨 생성
- **ASTC 압축**: 적응형 스케일러블 텍스처 압축
- **LT 텍스처**: 선형 타일 형식 지원

### 4. CSD 작업 실행

```c
static struct dma_fence *v3d_csd_job_run(struct drm_sched_job *sched_job)
{
    struct v3d_csd_job *job = to_csd_job(sched_job);
    struct v3d_dev *v3d = job->base.v3d;
    int i, csd_cfg0_reg;

    v3d->csd_job = job;
    v3d_invalidate_caches(v3d);

    fence = v3d_fence_create(v3d, V3D_CSD);
    v3d_job_start_stats(&job->base, V3D_CSD);
    v3d_switch_perfmon(v3d, &job->base);

    // CSD 설정 레지스터 쓰기
    csd_cfg0_reg = V3D_CSD_QUEUED_CFG0(v3d->ver);
    for (i = 1; i <= 6; i++)
        V3D_CORE_WRITE(0, csd_cfg0_reg + 4 * i, job->args.cfg[i]);

    // V3D 7.1+ 추가 설정
    if (v3d->ver >= V3D_GEN_71)
        V3D_CORE_WRITE(0, V3D_V7_CSD_QUEUED_CFG7, 0);

    // CFG0 설정으로 컴퓨트 셰이더 시작
    V3D_CORE_WRITE(0, csd_cfg0_reg, job->args.cfg[0]);

    return fence;
}
```

**CSD 하드웨어 기능**:
- **컴퓨트 셰이더**: 범용 GPU 컴퓨팅
- **워크그룹 설정**: 병렬 처리 단위 설정
- **배치 처리**: 다중 워크그룹 배치 실행
- **간접 디스패치**: 런타임 워크그룹 크기 결정

## 성능 모니터링 시스템

### 1. 작업별 통계 수집

```c
static void v3d_job_start_stats(struct v3d_job *job, enum v3d_queue queue)
{
    struct v3d_dev *v3d = job->v3d;
    struct v3d_file_priv *file = job->file->driver_priv;
    struct v3d_stats *global_stats = &v3d->queue[queue].stats;
    struct v3d_stats *local_stats = &file->stats[queue];
    u64 now = local_clock();

    // 시작 시간 기록 (원자적 업데이트)
    write_seqcount_begin(&local_stats->lock);
    local_stats->start_ns = now;
    write_seqcount_end(&local_stats->lock);

    write_seqcount_begin(&global_stats->lock);
    global_stats->start_ns = now;
    write_seqcount_end(&global_stats->lock);
}

void v3d_job_update_stats(struct v3d_job *job, enum v3d_queue queue)
{
    struct v3d_dev *v3d = job->v3d;
    struct v3d_file_priv *file = job->file->driver_priv;
    u64 now = local_clock();

    // 완료 시간 기록 및 통계 업데이트
    if (file)
        v3d_stats_update(&file->stats[queue], now);

    v3d_stats_update(&v3d->queue[queue].stats, now);
}
```

**통계 수집 항목**:
- **enabled_ns**: 큐별 활성 시간
- **jobs_completed**: 완료된 작업 수
- **프로세스별 통계**: 각 클라이언트의 GPU 사용률
- **글로벌 통계**: 전체 시스템 GPU 활용률

### 2. 성능 모니터 전환

```c
static void v3d_switch_perfmon(struct v3d_dev *v3d, struct v3d_job *job)
{
    struct v3d_perfmon *perfmon = v3d->global_perfmon;

    if (!perfmon)
        perfmon = job->perfmon;

    if (perfmon == v3d->active_perfmon)
        return;

    // 이전 성능 모니터 중지
    if (perfmon != v3d->active_perfmon)
        v3d_perfmon_stop(v3d, v3d->active_perfmon, true);

    // 새 성능 모니터 시작
    if (perfmon && v3d->active_perfmon != perfmon)
        v3d_perfmon_start(v3d, perfmon);
}
```

**하드웨어 연관성**:
- **글로벌 모니터**: 시스템 전체 성능 측정
- **작업별 모니터**: 특정 작업의 성능 프로파일링
- **하드웨어 카운터**: V3D 내장 성능 카운터 활용

## CPU 작업 처리

### 1. CPU 작업 타입

```c
static const v3d_cpu_job_fn cpu_job_function[] = {
    [V3D_CPU_JOB_TYPE_INDIRECT_CSD] = v3d_rewrite_csd_job_wg_counts_from_indirect,
    [V3D_CPU_JOB_TYPE_TIMESTAMP_QUERY] = v3d_timestamp_query,
    [V3D_CPU_JOB_TYPE_RESET_TIMESTAMP_QUERY] = v3d_reset_timestamp_queries,
    [V3D_CPU_JOB_TYPE_COPY_TIMESTAMP_QUERY] = v3d_copy_query_results,
    [V3D_CPU_JOB_TYPE_RESET_PERFORMANCE_QUERY] = v3d_reset_performance_queries,
    [V3D_CPU_JOB_TYPE_COPY_PERFORMANCE_QUERY] = v3d_copy_performance_query,
};
```

**CPU 작업 특징**:
- **간접 CSD**: 런타임에 워크그룹 크기 계산
- **타임스탬프 쿼리**: GPU 실행 시간 측정
- **성능 쿼리**: 하드웨어 카운터 값 수집
- **GPU-CPU 동기화**: 비동기 실행 결과 처리

### 2. 간접 CSD 워크그룹 재작성

```c
static void v3d_rewrite_csd_job_wg_counts_from_indirect(struct v3d_cpu_job *job)
{
    struct v3d_indirect_csd_info *indirect_csd = &job->indirect_csd;
    struct v3d_bo *bo = to_v3d_bo(job->base.bo[0]);
    struct v3d_bo *indirect = to_v3d_bo(indirect_csd->indirect);
    struct drm_v3d_submit_csd *args = &indirect_csd->job->args;
    u32 num_batches, *wg_counts;

    // 간접 버퍼에서 워크그룹 크기 읽기
    wg_counts = (uint32_t *)(bo->vaddr + indirect_csd->offset);

    if (wg_counts[0] == 0 || wg_counts[1] == 0 || wg_counts[2] == 0)
        return;

    // CSD 설정에 워크그룹 크기 적용
    args->cfg[0] = wg_counts[0] << V3D_CSD_CFG012_WG_COUNT_SHIFT;
    args->cfg[1] = wg_counts[1] << V3D_CSD_CFG012_WG_COUNT_SHIFT;
    args->cfg[2] = wg_counts[2] << V3D_CSD_CFG012_WG_COUNT_SHIFT;

    // 배치 수 계산
    num_batches = DIV_ROUND_UP(indirect_csd->wg_size, 16) *
                  (wg_counts[0] * wg_counts[1] * wg_counts[2]);

    // 하드웨어 버전별 배치 수 설정
    if (v3d->ver < 71 || (v3d->ver == 71 && v3d->rev < 6))
        args->cfg[4] = num_batches - 1;
    else
        args->cfg[4] = num_batches;

    // 유니폼 버퍼에 워크그룹 크기 업데이트
    for (int i = 0; i < 3; i++) {
        if (indirect_csd->wg_uniform_offsets[i] != 0xffffffff) {
            u32 uniform_idx = indirect_csd->wg_uniform_offsets[i];
            ((uint32_t *)indirect->vaddr)[uniform_idx] = wg_counts[i];
        }
    }
}
```

**OpenGL/Vulkan 연관성**:
- **glDispatchComputeIndirect**: OpenGL 간접 컴퓨트 디스패치
- **vkCmdDispatchIndirect**: Vulkan 간접 디스패치
- **런타임 결정**: GPU 계산 결과에 따른 다음 컴퓨트 작업 크기 결정

## 타임아웃 및 복구 시스템

### 1. 작업별 타임아웃 감지

```c
static enum drm_gpu_sched_stat
v3d_cl_job_timedout(struct drm_sched_job *sched_job, enum v3d_queue q,
                    u32 *timedout_ctca, u32 *timedout_ctra)
{
    struct v3d_job *job = to_v3d_job(sched_job);
    struct v3d_dev *v3d = job->v3d;
    u32 ctca = V3D_CORE_READ(0, V3D_CLE_CTNCA(q));  // 현재 주소
    u32 ctra = V3D_CORE_READ(0, V3D_CLE_CTNRA(q));  // 리턴 주소

    // 하드웨어 진행 상황 확인
    if (*timedout_ctca != ctca || *timedout_ctra != ctra) {
        *timedout_ctca = ctca;
        *timedout_ctra = ctra;
        return DRM_GPU_SCHED_STAT_NO_HANG;  // 진행 중, 리셋 불필요
    }

    return v3d_gpu_reset_for_timeout(v3d, sched_job);  // GPU 리셋 실행
}
```

**하드웨어 진행 감지**:
- **CTNCA**: 현재 실행 중인 명령어 주소
- **CTNRA**: 서브루틴 리턴 주소
- **진행 여부**: 주소 변화로 GPU 활동 상태 확인
- **무한 루프 탐지**: 주소 변화 없을 시 행 판정

### 2. GPU 리셋 프로세스

```c
static enum drm_gpu_sched_stat
v3d_gpu_reset_for_timeout(struct v3d_dev *v3d, struct drm_sched_job *sched_job)
{
    enum v3d_queue q;

    mutex_lock(&v3d->reset_lock);

    // 1. 모든 스케줄러 중지
    for (q = 0; q < V3D_MAX_QUEUES; q++)
        drm_sched_stop(&v3d->queue[q].sched, sched_job);

    // 2. 문제 작업의 카르마 증가 (우선순위 하락)
    if (sched_job)
        drm_sched_increase_karma(sched_job);

    // 3. 하드웨어 초기화
    v3d_reset(v3d);

    // 4. 대기 중인 작업들 재제출
    for (q = 0; q < V3D_MAX_QUEUES; q++)
        drm_sched_resubmit_jobs(&v3d->queue[q].sched);

    // 5. 스케줄러 재시작
    for (q = 0; q < V3D_MAX_QUEUES; q++)
        drm_sched_start(&v3d->queue[q].sched, 0);

    mutex_unlock(&v3d->reset_lock);

    return DRM_GPU_SCHED_STAT_RESET;
}
```

**복구 단계**:
1. **즉시 중지**: 모든 큐의 새 작업 제출 중단
2. **카르마 페널티**: 문제 작업의 우선순위 하락
3. **하드웨어 리셋**: 모든 V3D 블록 초기화
4. **작업 재제출**: 실행 중이던 작업들 다시 큐에 추가
5. **정상 운영 복구**: 스케줄러 재활성화

## 스케줄러 초기화

### 1. 큐별 스케줄러 설정

```c
static int v3d_queue_sched_init(struct v3d_dev *v3d,
                               const struct drm_sched_backend_ops *ops,
                               enum v3d_queue queue, const char *name)
{
    struct drm_sched_init_args args = {
        .num_rqs = DRM_SCHED_PRIORITY_COUNT,  // 우선순위 레벨 수
        .credit_limit = 1,                    // 동시 실행 작업 수 제한
        .timeout = msecs_to_jiffies(500),     // 500ms 타임아웃
        .dev = v3d->drm.dev,
    };

    args.ops = ops;
    args.name = name;

    return drm_sched_init(&v3d->queue[queue].sched, &args);
}
```

**설정 매개변수**:
- **credit_limit = 1**: 각 큐당 동시 실행 작업 1개로 제한
- **timeout = 500ms**: 작업 완료 대기 시간
- **우선순위 지원**: DRM_SCHED_PRIORITY_COUNT 레벨 우선순위

### 2. 전체 스케줄러 시스템 초기화

```c
int v3d_sched_init(struct v3d_dev *v3d)
{
    int ret;

    // 필수 큐들 초기화
    ret = v3d_queue_sched_init(v3d, &v3d_bin_sched_ops, V3D_BIN, "v3d_bin");
    if (ret) return ret;

    ret = v3d_queue_sched_init(v3d, &v3d_render_sched_ops, V3D_RENDER, "v3d_render");
    if (ret) goto fail;

    ret = v3d_queue_sched_init(v3d, &v3d_tfu_sched_ops, V3D_TFU, "v3d_tfu");
    if (ret) goto fail;

    // CSD 지원 시에만 추가 큐 초기화
    if (v3d_has_csd(v3d)) {
        ret = v3d_queue_sched_init(v3d, &v3d_csd_sched_ops, V3D_CSD, "v3d_csd");
        if (ret) goto fail;

        ret = v3d_queue_sched_init(v3d, &v3d_cache_clean_sched_ops,
                                   V3D_CACHE_CLEAN, "v3d_cache_clean");
        if (ret) goto fail;
    }

    ret = v3d_queue_sched_init(v3d, &v3d_cpu_sched_ops, V3D_CPU, "v3d_cpu");
    if (ret) goto fail;

    return 0;

fail:
    v3d_sched_fini(v3d);
    return ret;
}
```

**초기화 순서**:
1. **기본 큐**: BIN, RENDER, TFU (모든 V3D 버전)
2. **CSD 큐**: V3D 4.1+ 컴퓨트 셰이더 지원 시
3. **캐시 정리 큐**: CSD 작업 간 캐시 일관성 유지
4. **CPU 큐**: 호스트 측 작업 처리

## 요약

`v3d_sched.c`는 V3D GPU의 복잡한 다중 엔진 아키텍처를 효율적으로 관리하는 핵심 스케줄링 시스템입니다. DRM GPU 스케줄러 프레임워크를 활용하여 공정한 자원 분배와 낮은 지연시간을 보장하면서도, 하드웨어별 특성을 고려한 최적화된 작업 실행을 제공합니다. 특히 타임아웃 감지와 GPU 복구 메커니즘을 통해 시스템 안정성을 보장하고, 세밀한 성능 모니터링을 통해 GPU 활용률을 극대화합니다.