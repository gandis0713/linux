# v3d_submit.c - V3D GPU 작업 제출 및 관리

## 파일 개요

`v3d_submit.c`는 V3D GPU에 다양한 작업을 제출하는 핵심 인터페이스입니다. 사용자공간에서 GPU 작업(비닝, 렌더링, TFU, CSD, CPU 작업)을 제출할 때 사용하는 ioctl 함수들과 작업 생명주기 관리, 동기화, 메모리 관리를 담당합니다. DRM 프레임워크의 일부로서 안전하고 효율적인 GPU 자원 공유를 보장합니다.

## 작업 제출 아키텍처

### 1. 사용자공간 → 커널 인터페이스

```
사용자공간 애플리케이션
        │
        │ ioctl() 시스템콜
        ▼
┌──────────────────────────────────────────────────────────────┐
│                   DRM V3D 드라이버                             │
│  ┌───────────────┬───────────────┬───────────────┬───────────┤
│  │v3d_submit_cl  │v3d_submit_tfu │v3d_submit_csd │v3d_submit │
│  │_ioctl()       │_ioctl()       │_ioctl()       │_cpu_ioctl │
│  │               │               │               │()         │
│  │  비닝+렌더링     │  텍스처 변환     │  컴퓨트 셰이더   │ CPU 작업   │
│  └───────────────┴───────────────┴───────────────┴───────────┤
└──────────────────────────────────────────────────────────────┘
        │
        │ v3d_push_job()
        ▼
┌─────────────────────────────────────────────────────────────┐
│                   DRM GPU 스케줄러                            │
│            (v3d_sched.c에서 처리)                             │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│                    V3D 하드웨어                               │
└─────────────────────────────────────────────────────────────┘
```

### 2. 작업 타입별 처리 흐름

**3D 렌더링 (CL: Command List)**:
```c
v3d_submit_cl_ioctl() → 비닝 작업 → 렌더링 작업 → (선택적) 캐시 정리
```

**텍스처 변환 (TFU: Texture Formatting Unit)**:
```c
v3d_submit_tfu_ioctl() → TFU 작업
```

**컴퓨트 셰이더 (CSD: Compute Shader Dispatch)**:
```c
v3d_submit_csd_ioctl() → CSD 작업 → 캐시 정리
```

**CPU 작업**:
```c
v3d_submit_cpu_ioctl() → CPU 작업 (쿼리, 간접 디스패치 등)
```

## 핵심 데이터 구조 및 메모리 관리

### 1. 작업 객체 생명주기

```c
static void v3d_job_free(struct kref *ref)
{
    struct v3d_job *job = container_of(ref, struct v3d_job, refcount);
    int i;

    // 1. 참조된 모든 버퍼 객체 해제
    if (job->bo) {
        for (i = 0; i < job->bo_count; i++)
            drm_gem_object_put(job->bo[i]);
        kvfree(job->bo);
    }

    // 2. 펜스 객체 해제
    dma_fence_put(job->irq_fence);    // 하드웨어 인터럽트 펜스
    dma_fence_put(job->done_fence);   // 작업 완료 펜스

    // 3. 성능 모니터 해제
    if (job->perfmon)
        v3d_perfmon_put(job->perfmon);

    kfree(job);
}
```

**메모리 안전성**:
- **참조 카운팅**: `kref`를 사용한 자동 메모리 관리
- **버퍼 객체 추적**: GPU가 접근하는 모든 메모리 버퍼 추적
- **펜스 기반 동기화**: 하드웨어 완료와 소프트웨어 정리 분리

### 2. 버퍼 객체 검색 및 검증

```c
static int v3d_lookup_bos(struct drm_device *dev,
                         struct drm_file *file_priv,
                         struct v3d_job *job,
                         u64 bo_handles,
                         u32 bo_count)
{
    job->bo_count = bo_count;

    if (!job->bo_count) {
        /* 렌더링은 반드시 버퍼 객체가 필요함 */
        DRM_DEBUG("Rendering requires BOs\n");
        return -EINVAL;
    }

    // 사용자공간 핸들을 커널 객체로 변환
    return drm_gem_objects_lookup(file_priv,
                                 (void __user *)(uintptr_t)bo_handles,
                                 job->bo_count, &job->bo);
}
```

**보안 및 검증**:
- **핸들 검증**: 사용자가 제공한 핸들의 유효성 확인
- **권한 검사**: 프로세스가 해당 버퍼에 접근 권한이 있는지 확인
- **메모리 보호**: MMU를 통한 프로세스 간 메모리 격리

## 동기화 및 의존성 관리

### 1. 버퍼 예약 시스템

```c
static int v3d_lock_bo_reservations(struct v3d_job *job,
                                   struct ww_acquire_ctx *acquire_ctx)
{
    int i, ret;

    // 1. 모든 버퍼 객체에 대해 예약 락 획득
    ret = drm_gem_lock_reservations(job->bo, job->bo_count, acquire_ctx);
    if (ret)
        return ret;

    for (i = 0; i < job->bo_count; i++) {
        // 2. 펜스 슬롯 예약
        ret = dma_resv_reserve_fences(job->bo[i]->resv, 1);
        if (ret)
            goto fail;

        // 3. 암시적 의존성 추가 (읽기/쓰기 동기화)
        ret = drm_sched_job_add_implicit_dependencies(&job->base,
                                                     job->bo[i], true);
        if (ret)
            goto fail;
    }

    return 0;

fail:
    drm_gem_unlock_reservations(job->bo, job->bo_count, acquire_ctx);
    return ret;
}
```

**동기화 메커니즘**:
- **Wait-Wound 락**: 데드락 방지를 위한 특수한 락 메커니즘
- **암시적 의존성**: 버퍼 사용 순서에 따른 자동 동기화
- **예약 시스템**: 멀티프로세스 환경에서 안전한 버퍼 공유

### 2. 펜스 연결 및 동기화

```c
static void v3d_attach_fences_and_unlock_reservation(struct drm_file *file_priv,
                                                    struct v3d_job *job,
                                                    struct ww_acquire_ctx *acquire_ctx,
                                                    u32 out_sync,
                                                    struct v3d_submit_ext *se,
                                                    struct dma_fence *done_fence)
{
    struct drm_syncobj *sync_out;
    bool has_multisync = se && (se->flags & DRM_V3D_EXT_ID_MULTI_SYNC);
    int i;

    // 1. 모든 버퍼에 완료 펜스 연결
    for (i = 0; i < job->bo_count; i++) {
        /* TODO: 읽기 전용 객체에는 공유 펜스 사용 */
        dma_resv_add_fence(job->bo[i]->resv, job->done_fence,
                          DMA_RESV_USAGE_WRITE);
    }

    // 2. 버퍼 예약 해제
    drm_gem_unlock_reservations(job->bo, job->bo_count, acquire_ctx);

    // 3. 출력 동기화 객체 업데이트
    if (!has_multisync) {
        sync_out = drm_syncobj_find(file_priv, out_sync);
        if (sync_out) {
            drm_syncobj_replace_fence(sync_out, done_fence);
            drm_syncobj_put(sync_out);
        }
    } else {
        // 다중 동기화 지원
        if (se->out_sync_count) {
            for (i = 0; i < se->out_sync_count; i++) {
                drm_syncobj_replace_fence(se->out_syncs[i].syncobj,
                                         done_fence);
                drm_syncobj_put(se->out_syncs[i].syncobj);
            }
            kvfree(se->out_syncs);
        }
    }
}
```

**펜스 시스템**:
- **완료 펜스**: 작업 완료 시 시그널되는 펜스
- **버퍼 펜스**: 각 버퍼별 마지막 사용자 추적
- **동기화 객체**: 사용자공간과 커널 간 동기화 인터페이스

## 3D 렌더링 작업 제출

### 1. CL (Command List) 작업 흐름

```c
int v3d_submit_cl_ioctl(struct drm_device *dev, void *data,
                       struct drm_file *file_priv)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);
    struct drm_v3d_submit_cl *args = data;
    struct v3d_bin_job *bin = NULL;
    struct v3d_render_job *render = NULL;
    struct v3d_job *clean_job = NULL;
    struct v3d_job *last_job;
    struct ww_acquire_ctx acquire_ctx;
    int ret = 0;

    trace_v3d_submit_cl_ioctl(&v3d->drm, args->rcl_start, args->rcl_end);

    // 1. 렌더링 작업 할당 및 초기화
    ret = v3d_job_allocate((void *)&render, sizeof(*render));
    if (ret) return ret;

    ret = v3d_job_init(v3d, file_priv, &render->base,
                      v3d_render_job_free, args->in_sync_rcl, &se, V3D_RENDER);
    if (ret) {
        v3d_job_deallocate((void *)&render);
        goto fail;
    }

    render->start = args->rcl_start;  // 렌더링 명령어 리스트 시작
    render->end = args->rcl_end;      // 렌더링 명령어 리스트 끝
    INIT_LIST_HEAD(&render->unref_list);

    // 2. 비닝 작업 설정 (필요한 경우)
    if (args->bcl_start != args->bcl_end) {
        ret = v3d_job_allocate((void *)&bin, sizeof(*bin));
        if (ret) goto fail;

        ret = v3d_job_init(v3d, file_priv, &bin->base,
                          v3d_job_free, args->in_sync_bcl, &se, V3D_BIN);
        if (ret) {
            v3d_job_deallocate((void *)&bin);
            goto fail;
        }

        bin->start = args->bcl_start;     // 비닝 명령어 리스트 시작
        bin->end = args->bcl_end;         // 비닝 명령어 리스트 끝
        bin->qma = args->qma;             // 쿼드 메모리 할당 주소
        bin->qms = args->qms;             // 쿼드 메모리 크기
        bin->qts = args->qts;             // 타일 상태 주소
        bin->render = render;             // 연결된 렌더링 작업
    }

    // 3. 캐시 정리 작업 (선택적)
    if (args->flags & DRM_V3D_SUBMIT_CL_FLUSH_CACHE) {
        ret = v3d_job_allocate((void *)&clean_job, sizeof(*clean_job));
        if (ret) goto fail;

        ret = v3d_job_init(v3d, file_priv, clean_job,
                          v3d_job_free, 0, NULL, V3D_CACHE_CLEAN);
        if (ret) {
            v3d_job_deallocate((void *)&clean_job);
            goto fail;
        }
        last_job = clean_job;
    } else {
        last_job = &render->base;
    }

    // 4. 버퍼 객체 설정 및 락 획득
    ret = v3d_lookup_bos(dev, file_priv, last_job,
                        args->bo_handles, args->bo_handle_count);
    if (ret) goto fail;

    ret = v3d_lock_bo_reservations(last_job, &acquire_ctx);
    if (ret) goto fail;

    // 5. 성능 모니터 설정
    if (args->perfmon_id) {
        if (v3d->global_perfmon) {
            ret = -EAGAIN;  // 글로벌 모니터 사용 중
            goto fail_perfmon;
        }

        render->base.perfmon = v3d_perfmon_find(v3d_priv, args->perfmon_id);
        if (!render->base.perfmon) {
            ret = -ENOENT;
            goto fail_perfmon;
        }
    }

    // 6. 작업 제출 및 의존성 설정
    mutex_lock(&v3d->sched_lock);
    if (bin) {
        bin->base.perfmon = render->base.perfmon;
        v3d_perfmon_get(bin->base.perfmon);
        v3d_push_job(&bin->base);

        // 렌더링이 비닝 완료를 기다리도록 설정
        ret = drm_sched_job_add_dependency(&render->base.base,
                                          dma_fence_get(bin->base.done_fence));
        if (ret) goto fail_unreserve;
    }

    v3d_push_job(&render->base);

    if (clean_job) {
        struct dma_fence *render_fence = dma_fence_get(render->base.done_fence);
        ret = drm_sched_job_add_dependency(&clean_job->base, render_fence);
        if (ret) goto fail_unreserve;

        clean_job->perfmon = render->base.perfmon;
        v3d_perfmon_get(clean_job->perfmon);
        v3d_push_job(clean_job);
    }
    mutex_unlock(&v3d->sched_lock);

    // 7. 펜스 연결 및 리소스 정리
    v3d_attach_fences_and_unlock_reservation(file_priv, last_job, &acquire_ctx,
                                             args->out_sync, &se,
                                             last_job->done_fence);

    v3d_job_put(&bin->base);
    v3d_job_put(&render->base);
    v3d_job_put(clean_job);

    return 0;

fail_unreserve:
    mutex_unlock(&v3d->sched_lock);
fail_perfmon:
    drm_gem_unlock_reservations(last_job->bo, last_job->bo_count, &acquire_ctx);
fail:
    v3d_job_cleanup((void *)bin);
    v3d_job_cleanup((void *)render);
    v3d_job_cleanup(clean_job);
    v3d_put_multisync_post_deps(&se);

    return ret;
}
```

**3D 렌더링 파이프라인**:

1. **비닝 단계**: 프리미티브를 타일별로 분류
2. **렌더링 단계**: 각 타일을 개별적으로 렌더링
3. **캐시 정리**: 다음 프레임을 위한 캐시 무효화

**하드웨어 연관성**:
- **BCL (Binner Command List)**: CT0Q 하드웨어 큐로 전송
- **RCL (Render Command List)**: CT1Q 하드웨어 큐로 전송
- **타일 메모리**: 각 타일별 프리미티브 리스트 저장
- **의존성 체인**: 비닝 → 렌더링 → 캐시 정리 순서 보장

## TFU 작업 제출

### 1. 텍스처 변환 작업

```c
int v3d_submit_tfu_ioctl(struct drm_device *dev, void *data,
                        struct drm_file *file_priv)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);
    struct drm_v3d_submit_tfu *args = data;
    struct v3d_tfu_job *job = NULL;
    struct ww_acquire_ctx acquire_ctx;
    int ret = 0;

    trace_v3d_submit_tfu_ioctl(&v3d->drm, args->iia);

    ret = v3d_job_allocate((void *)&job, sizeof(*job));
    if (ret) return ret;

    ret = v3d_job_init(v3d, file_priv, &job->base,
                      v3d_job_free, args->in_sync, &se, V3D_TFU);
    if (ret) {
        v3d_job_deallocate((void *)&job);
        goto fail;
    }

    // TFU 전용 버퍼 객체 설정
    job->base.bo = kcalloc(ARRAY_SIZE(args->bo_handles),
                          sizeof(*job->base.bo), GFP_KERNEL);
    if (!job->base.bo) {
        ret = -ENOMEM;
        goto fail;
    }

    job->args = *args;

    // 버퍼 핸들을 실제 객체로 변환
    for (job->base.bo_count = 0;
         job->base.bo_count < ARRAY_SIZE(args->bo_handles);
         job->base.bo_count++) {
        struct drm_gem_object *bo;

        if (!args->bo_handles[job->base.bo_count])
            break;

        bo = drm_gem_object_lookup(file_priv,
                                  args->bo_handles[job->base.bo_count]);
        if (!bo) {
            DRM_DEBUG("Failed to look up GEM BO %d: %d\n",
                     job->base.bo_count,
                     args->bo_handles[job->base.bo_count]);
            ret = -ENOENT;
            goto fail;
        }
        job->base.bo[job->base.bo_count] = bo;
    }

    ret = v3d_lock_bo_reservations(&job->base, &acquire_ctx);
    if (ret) goto fail;

    mutex_lock(&v3d->sched_lock);
    v3d_push_job(&job->base);
    mutex_unlock(&v3d->sched_lock);

    v3d_attach_fences_and_unlock_reservation(file_priv, &job->base,
                                             &acquire_ctx, args->out_sync,
                                             &se, job->base.done_fence);

    v3d_job_put(&job->base);
    return 0;

fail:
    v3d_job_cleanup((void *)job);
    v3d_put_multisync_post_deps(&se);
    return ret;
}
```

**TFU 기능**:
- **텍스처 압축**: ASTC, DXT 등 다양한 압축 포맷 지원
- **밉맵 생성**: 자동 밉맵 레벨 생성
- **포맷 변환**: 다양한 픽셀 포맷 간 변환
- **선형 타일링**: LT (Linear Tile) 포맷 지원

## CSD 작업 제출

### 1. 컴퓨트 셰이더 작업

```c
int v3d_submit_csd_ioctl(struct drm_device *dev, void *data,
                        struct drm_file *file_priv)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);
    struct drm_v3d_submit_csd *args = data;
    struct v3d_csd_job *job = NULL;
    struct v3d_job *clean_job = NULL;
    struct ww_acquire_ctx acquire_ctx;
    int ret;

    trace_v3d_submit_csd_ioctl(&v3d->drm, args->cfg[5], args->cfg[6]);

    if (!v3d_has_csd(v3d)) {
        DRM_DEBUG("Attempting CSD submit on non-CSD hardware\n");
        return -EINVAL;
    }

    // CSD 작업과 캐시 정리 작업 함께 설정
    ret = v3d_setup_csd_jobs_and_bos(file_priv, v3d, args,
                                    &job, &clean_job, &se, &acquire_ctx);
    if (ret) goto fail;

    // 성능 모니터 설정
    if (args->perfmon_id) {
        if (v3d->global_perfmon) {
            ret = -EAGAIN;
            goto fail_perfmon;
        }

        job->base.perfmon = v3d_perfmon_find(v3d_priv, args->perfmon_id);
        if (!job->base.perfmon) {
            ret = -ENOENT;
            goto fail_perfmon;
        }
    }

    mutex_lock(&v3d->sched_lock);
    v3d_push_job(&job->base);

    // 캐시 정리가 CSD 완료를 기다리도록 설정
    ret = drm_sched_job_add_dependency(&clean_job->base,
                                      dma_fence_get(job->base.done_fence));
    if (ret) goto fail_unreserve;

    v3d_push_job(clean_job);
    mutex_unlock(&v3d->sched_lock);

    v3d_attach_fences_and_unlock_reservation(file_priv, clean_job, &acquire_ctx,
                                             args->out_sync, &se,
                                             clean_job->done_fence);

    v3d_job_put(&job->base);
    v3d_job_put(clean_job);

    return 0;

fail_unreserve:
    mutex_unlock(&v3d->sched_lock);
fail_perfmon:
    drm_gem_unlock_reservations(clean_job->bo, clean_job->bo_count, &acquire_ctx);
fail:
    v3d_job_cleanup((void *)job);
    v3d_job_cleanup(clean_job);
    v3d_put_multisync_post_deps(&se);

    return ret;
}
```

**CSD 특징**:
- **워크그룹**: 병렬 실행 단위 설정
- **캐시 정리 필수**: CSD 후 L2 캐시 무효화 필요
- **간접 디스패치**: 런타임에 워크그룹 크기 결정 가능

## CPU 작업 제출

### 1. CPU 작업 타입

```c
static const unsigned int cpu_job_bo_handle_count[] = {
    [V3D_CPU_JOB_TYPE_INDIRECT_CSD] = 1,
    [V3D_CPU_JOB_TYPE_TIMESTAMP_QUERY] = 1,
    [V3D_CPU_JOB_TYPE_RESET_TIMESTAMP_QUERY] = 1,
    [V3D_CPU_JOB_TYPE_COPY_TIMESTAMP_QUERY] = 2,
    [V3D_CPU_JOB_TYPE_RESET_PERFORMANCE_QUERY] = 0,
    [V3D_CPU_JOB_TYPE_COPY_PERFORMANCE_QUERY] = 1,
};
```

**CPU 작업 종류**:
- **INDIRECT_CSD**: 간접 컴퓨트 셰이더 디스패치
- **TIMESTAMP_QUERY**: GPU 실행 시간 측정
- **RESET_TIMESTAMP_QUERY**: 타임스탬프 쿼리 초기화
- **COPY_TIMESTAMP_QUERY**: 타임스탬프 결과 복사
- **PERFORMANCE_QUERY**: 성능 카운터 관련 작업

### 2. 간접 CSD 작업 처리

```c
static int v3d_get_cpu_indirect_csd_params(struct drm_file *file_priv,
                                          struct drm_v3d_extension __user *ext,
                                          struct v3d_cpu_job *job)
{
    struct v3d_file_priv *v3d_priv = file_priv->driver_priv;
    struct v3d_dev *v3d = v3d_priv->v3d;
    struct drm_v3d_indirect_csd indirect_csd;
    struct v3d_indirect_csd_info *info = &job->indirect_csd;

    if (!v3d_has_csd(v3d)) {
        DRM_DEBUG("Attempting CSD submit on non-CSD hardware.\n");
        return -EINVAL;
    }

    if (copy_from_user(&indirect_csd, ext, sizeof(indirect_csd)))
        return -EFAULT;

    job->job_type = V3D_CPU_JOB_TYPE_INDIRECT_CSD;
    info->offset = indirect_csd.offset;
    info->wg_size = indirect_csd.wg_size;
    memcpy(&info->wg_uniform_offsets, &indirect_csd.wg_uniform_offsets,
           sizeof(indirect_csd.wg_uniform_offsets));

    // 간접 버퍼 객체 참조
    info->indirect = drm_gem_object_lookup(file_priv, indirect_csd.indirect);

    // 실제 CSD 작업과 캐시 정리 작업 설정
    return v3d_setup_csd_jobs_and_bos(file_priv, v3d, &indirect_csd.submit,
                                     &info->job, &info->clean_job,
                                     NULL, &info->acquire_ctx);
}
```

**간접 디스패치 흐름**:
1. **CPU 작업**: 간접 버퍼에서 워크그룹 크기 읽기
2. **CSD 설정 수정**: 읽은 값으로 CSD 설정 업데이트
3. **CSD 실행**: 수정된 설정으로 컴퓨트 셰이더 실행
4. **캐시 정리**: L2 캐시 무효화

## 확장 시스템

### 1. 다중 동기화 지원

```c
static int v3d_get_multisync_submit_deps(struct drm_file *file_priv,
                                        struct drm_v3d_extension __user *ext,
                                        struct v3d_submit_ext *se)
{
    struct drm_v3d_multi_sync multisync;
    int ret;

    if (se->in_sync_count || se->out_sync_count) {
        DRM_DEBUG("Two multisync extensions were added to the same job.");
        return -EINVAL;
    }

    if (copy_from_user(&multisync, ext, sizeof(multisync)))
        return -EFAULT;

    ret = v3d_get_multisync_post_deps(file_priv, se,
                                     multisync.out_sync_count,
                                     multisync.out_syncs);
    if (ret) return ret;

    se->in_sync_count = multisync.in_sync_count;
    se->in_syncs = multisync.in_syncs;
    se->flags |= DRM_V3D_EXT_ID_MULTI_SYNC;
    se->wait_stage = multisync.wait_stage;

    return 0;
}
```

**확장 기능**:
- **다중 입력 동기화**: 여러 작업 완료 대기
- **다중 출력 동기화**: 여러 동기화 객체에 완료 시그널
- **단계별 대기**: 특정 파이프라인 단계에서만 대기
- **성능 쿼리**: 하드웨어 성능 카운터 접근

### 2. 확장 파싱 시스템

```c
static int v3d_get_extensions(struct drm_file *file_priv,
                             u64 ext_handles,
                             struct v3d_submit_ext *se,
                             struct v3d_cpu_job *job)
{
    struct drm_v3d_extension __user *user_ext;
    int ret;

    user_ext = u64_to_user_ptr(ext_handles);
    while (user_ext) {
        struct drm_v3d_extension ext;

        if (copy_from_user(&ext, user_ext, sizeof(ext))) {
            DRM_DEBUG("Failed to copy submit extension\n");
            return -EFAULT;
        }

        switch (ext.id) {
        case DRM_V3D_EXT_ID_MULTI_SYNC:
            ret = v3d_get_multisync_submit_deps(file_priv, user_ext, se);
            break;
        case DRM_V3D_EXT_ID_CPU_INDIRECT_CSD:
            ret = v3d_get_cpu_indirect_csd_params(file_priv, user_ext, job);
            break;
        case DRM_V3D_EXT_ID_CPU_TIMESTAMP_QUERY:
            ret = v3d_get_cpu_timestamp_query_params(file_priv, user_ext, job);
            break;
        case DRM_V3D_EXT_ID_CPU_RESET_TIMESTAMP_QUERY:
            ret = v3d_get_cpu_reset_timestamp_params(file_priv, user_ext, job);
            break;
        case DRM_V3D_EXT_ID_CPU_COPY_TIMESTAMP_QUERY:
            ret = v3d_get_cpu_copy_query_results_params(file_priv, user_ext, job);
            break;
        case DRM_V3D_EXT_ID_CPU_RESET_PERFORMANCE_QUERY:
            ret = v3d_get_cpu_reset_performance_params(file_priv, user_ext, job);
            break;
        case DRM_V3D_EXT_ID_CPU_COPY_PERFORMANCE_QUERY:
            ret = v3d_get_cpu_copy_performance_query_params(file_priv, user_ext, job);
            break;
        default:
            DRM_DEBUG_DRIVER("Unknown extension id: %d\n", ext.id);
            return -EINVAL;
        }

        if (ret) return ret;

        user_ext = u64_to_user_ptr(ext.next);  // 다음 확장으로 이동
    }

    return 0;
}
```

**확장 체인**:
- **연결 리스트**: 여러 확장을 체인으로 연결
- **타입별 처리**: 각 확장 ID에 따른 전용 파서
- **검증 및 오류 처리**: 잘못된 확장에 대한 안전한 처리

## 성능 및 디버깅

### 1. 트레이싱 지원

```c
trace_v3d_submit_cl_ioctl(&v3d->drm, args->rcl_start, args->rcl_end);
trace_v3d_submit_tfu_ioctl(&v3d->drm, args->iia);
trace_v3d_submit_csd_ioctl(&v3d->drm, args->cfg[5], args->cfg[6]);
trace_v3d_submit_cpu_ioctl(&v3d->drm, cpu_job->job_type);
```

**디버깅 정보**:
- **작업 제출 추적**: 각 ioctl 호출 기록
- **명령어 리스트 주소**: BCL/RCL 시작/끝 주소
- **설정 매개변수**: CSD 워크그룹 설정 등
- **성능 분석**: 작업 제출 빈도 및 패턴 분석

### 2. 오류 처리 및 복구

```c
fail:
    v3d_job_cleanup((void *)bin);
    v3d_job_cleanup((void *)render);
    v3d_job_cleanup(clean_job);
    v3d_put_multisync_post_deps(&se);

    return ret;
```

**안전한 정리**:
- **부분 초기화 처리**: 실패 시점에 따른 선택적 정리
- **메모리 누수 방지**: 모든 할당된 리소스 해제
- **펜스 정리**: 생성된 펜스 객체 해제
- **락 해제**: 획득한 락과 예약 해제

## 요약

`v3d_submit.c`는 V3D GPU의 모든 작업 유형에 대한 통합된 제출 인터페이스를 제공하는 핵심 컴포넌트입니다. 안전한 메모리 관리, 정교한 동기화 메커니즘, 확장 가능한 아키텍처를 통해 복잡한 GPU 워크로드를 효율적으로 처리합니다. 특히 하드웨어의 타일 기반 렌더링 아키텍처와 다양한 전문 엔진(TFU, CSD)의 특성을 고려한 최적화된 작업 흐름을 제공하여, 현대적인 그래픽스 및 컴퓨트 애플리케이션의 성능 요구사항을 만족시킵니다.