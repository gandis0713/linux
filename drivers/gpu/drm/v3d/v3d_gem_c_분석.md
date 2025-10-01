# v3d_gem.c - V3D GEM 서브시스템 통합 및 고수준 GPU 제어

## 파일 개요

`v3d_gem.c`는 V3D 드라이버의 최상위 제어 레이어로, DRM GEM 서브시스템과의 통합, 하드웨어 초기화, 캐시 관리, GPU 리셋, 그리고 전체 시스템 수명주기를 관리합니다. 이 파일은 V3D 하드웨어의 복잡한 기능들을 하나로 통합하여 안정적인 GPU 서비스를 제공합니다.

## V3D 하드웨어 캐시 아키텍처

### 1. 다층 캐시 계층구조

```
      CPU                    V3D GPU                   시스템 메모리
┌──────────────┐    ┌─────────────────────────────┐    ┌──────────────┐
│              │    │        L3 Cache             │    │              │
│   L1/L2      │    │    (전체 시스템 캐시)           │    │   DDR DRAM   │
│   Cache      │◄──►│                             │◄──►│              │
│              │    │ ┌─────────────────────────┐ │    │              │
└──────────────┘    │ │     L2 Texture Cache    │ │    └──────────────┘
                    │ │      (L2T - 텍스처)       │ │
                    │ └─────────────────────────┘ │
                    │ ┌─────────────────────────┐ │
                    │ │   Slice Caches (읽기)    │ │
                    │ │ - Instruction Cache     │ │
                    │ │ - Uniform Cache         │ │
                    │ │ - Texture Cache         │ │
                    │ │ - Varying Cache         │ │
                    │ └─────────────────────────┘ │
                    └─────────────────────────────┘
```

**캐시별 역할**:
- **L3 Cache**: 시스템 전체 공유 캐시 (GCA 제어, V3D < 4.1)
- **L2T**: 텍스처 데이터 전용 L2 캐시
- **Slice Caches**: 각 QPU 슬라이스별 읽기 전용 캐시들

### 2. 캐시 제어 하드웨어

```c
// V3D 세대별 캐시 제어 방식
if (v3d->ver < V3D_GEN_41) {
    // V3D 3.3: GCA(Graphics Cache Arbiter) 기반 제어
    u32 gca_ctrl = V3D_GCA_READ(V3D_GCA_CACHE_CTRL);
    V3D_GCA_WRITE(V3D_GCA_CACHE_CTRL, gca_ctrl | V3D_GCA_CACHE_CTRL_FLUSH);
} else {
    // V3D 4.1+: 직접 L2T 제어
    V3D_CORE_WRITE(core, V3D_CTL_L2TCACTL, V3D_L2TCACTL_TMUWCF);
}
```

## 핵심 기능 분석

### 1. 하드웨어 초기화

```c
static void v3d_init_core(struct v3d_dev *v3d, int core)
{
    // 텍스처 샘플러 출력 타입 제어 활성화
    if (v3d->ver < V3D_GEN_41)
        V3D_CORE_WRITE(core, V3D_CTL_MISCCFG, V3D_MISCCFG_OVRTMUOUT);

    // L2T 캐시 플러시 범위 설정 (전체 캐시)
    V3D_CORE_WRITE(core, V3D_CTL_L2TFLSTA, 0);        // 시작 주소: 0
    V3D_CORE_WRITE(core, V3D_CTL_L2TFLEND, ~0);       // 끝 주소: 최대값
}
```

**하드웨어 설정 상세**:
- **OVRTMUOUT**: TMU(Texture Memory Unit) 출력 타입을 소프트웨어에서 제어
- **L2TFLSTA/L2TFLEND**: L2 텍스처 캐시 플러시 범위 (항상 전체 캐시)
- **일관성 보장**: 하드웨어 기본값 대신 소프트웨어 제어로 예측 가능한 동작

### 2. L3 캐시 플러시 (V3D < 4.1)

```c
static void v3d_flush_l3(struct v3d_dev *v3d)
{
    if (v3d->ver < V3D_GEN_41) {
        u32 gca_ctrl = V3D_GCA_READ(V3D_GCA_CACHE_CTRL);

        // GCA를 통한 L3 캐시 플러시 시작
        V3D_GCA_WRITE(V3D_GCA_CACHE_CTRL,
                      gca_ctrl | V3D_GCA_CACHE_CTRL_FLUSH);

        if (v3d->ver < V3D_GEN_33) {
            // V3D 3.2 이하: 수동으로 플러시 비트 클리어
            V3D_GCA_WRITE(V3D_GCA_CACHE_CTRL,
                          gca_ctrl & ~V3D_GCA_CACHE_CTRL_FLUSH);
        }
        // V3D 3.3+: 하드웨어가 자동으로 플러시 비트 클리어
    }
}
```

**세대별 차이점**:
- **V3D 3.2 이하**: 소프트웨어가 플러시 완료 후 수동으로 비트 클리어
- **V3D 3.3+**: 하드웨어가 플러시 완료 시 자동으로 비트 클리어
- **V3D 4.1+**: GCA 없음, L3 캐시 직접 제어

### 3. L2 텍스처 캐시 관리

```c
static void v3d_flush_l2t(struct v3d_dev *v3d, int core)
{
    // 캐시 클린 큐와의 동기화를 위한 뮤텍스
    mutex_lock(&v3d->cache_clean_lock);

    V3D_CORE_WRITE(core, V3D_CTL_L2TCACTL,
                   V3D_L2TCACTL_L2TFLS |                    // 플러시 시작
                   V3D_SET_FIELD(V3D_L2TCACTL_FLM_FLUSH,   // 플러시 모드
                                 V3D_L2TCACTL_FLM));

    mutex_unlock(&v3d->cache_clean_lock);
}
```

**L2T 캐시 모드**:
- **FLUSH**: 캐시라인 무효화 (더티 데이터 손실)
- **CLEAR**: 캐시라인 제거 (더티 데이터 쓰기 없이)
- **CLEAN**: 더티 데이터를 메모리에 쓰기 (무효화하지 않음)

**동시성 제어**:
- `cache_clean_lock`: L2_CLEAN 큐와 동시 접근 방지
- 캐시 일관성 보장을 위한 원자적 연산

### 4. 캐시 클리닝 (동기식)

```c
void v3d_clean_caches(struct v3d_dev *v3d)
{
    struct drm_device *dev = &v3d->drm;
    int core = 0;

    trace_v3d_cache_clean_begin(dev);

    // 1. TMU Write Combiner 플러시
    V3D_CORE_WRITE(core, V3D_CTL_L2TCACTL, V3D_L2TCACTL_TMUWCF);
    if (wait_for(!(V3D_CORE_READ(core, V3D_CTL_L2TCACTL) &
                   V3D_L2TCACTL_TMUWCF), 100)) {
        DRM_ERROR("Timeout waiting for TMU write combiner flush\n");
    }

    // 2. L2T 캐시 클린 (더티 데이터 쓰기)
    mutex_lock(&v3d->cache_clean_lock);
    V3D_CORE_WRITE(core, V3D_CTL_L2TCACTL,
                   V3D_L2TCACTL_L2TFLS |
                   V3D_SET_FIELD(V3D_L2TCACTL_FLM_CLEAN, V3D_L2TCACTL_FLM));

    if (wait_for(!(V3D_CORE_READ(core, V3D_CTL_L2TCACTL) &
                   V3D_L2TCACTL_L2TFLS), 100)) {
        DRM_ERROR("Timeout waiting for L2T clean\n");
    }
    mutex_unlock(&v3d->cache_clean_lock);

    trace_v3d_cache_clean_end(dev);
}
```

**클리닝 단계**:
1. **TMU Write Combiner**: 펜딩된 쓰기들을 강제로 플러시
2. **L2T Clean**: 더티 캐시라인들을 메모리에 쓰기
3. **동기화**: 각 단계가 완료될 때까지 대기
4. **트레이싱**: 성능 분석을 위한 이벤트 로깅

**사용 시나리오**:
- 컴퓨트 셰이더 완료 후 메모리 일관성 보장
- CPU/GPU 간 데이터 공유 전 동기화
- 프레임 경계에서 캐시 정리

### 5. 슬라이스 캐시 무효화

```c
static void v3d_invalidate_slices(struct v3d_dev *v3d, int core)
{
    V3D_CORE_WRITE(core, V3D_CTL_SLCACTL,
                   V3D_SET_FIELD(0xf, V3D_SLCACTL_TVCCS) |  // 텍스처 varying 캐시
                   V3D_SET_FIELD(0xf, V3D_SLCACTL_TDCCS) |  // 텍스처 데이터 캐시
                   V3D_SET_FIELD(0xf, V3D_SLCACTL_UCC) |    // 유니폼 캐시
                   V3D_SET_FIELD(0xf, V3D_SLCACTL_ICC));    // 명령어 캐시
}
```

**슬라이스 캐시 종류**:
- **TVCCS**: Texture Varying Cache Control Slice
- **TDCCS**: Texture Data Cache Control Slice
- **UCC**: Uniform Cache Control
- **ICC**: Instruction Cache Control

**무효화 이유**:
- 새로운 셰이더 프로그램 로드 시
- 텍스처 데이터 변경 시
- GPU 컨텍스트 전환 시

## GPU 리셋 시스템

### 1. 안전한 아이들링

```c
static void v3d_idle_axi(struct v3d_dev *v3d, int core)
{
    // GMP(Graphics Memory Protection) 정지 요청
    V3D_CORE_WRITE(core, V3D_GMP_CFG(v3d->ver), V3D_GMP_CFG_STOP_REQ);

    // AXI 버스 트래픽이 완전히 정지될 때까지 대기
    if (wait_for((V3D_CORE_READ(core, V3D_GMP_STATUS(v3d->ver)) &
                  (V3D_GMP_STATUS_RD_COUNT_MASK |
                   V3D_GMP_STATUS_WR_COUNT_MASK |
                   V3D_GMP_STATUS_CFG_BUSY)) == 0, 100)) {
        DRM_ERROR("Failed to wait for safe GMP shutdown\n");
    }
}
```

**GMP 상태 확인**:
- **RD_COUNT**: 진행 중인 읽기 트랜잭션 수
- **WR_COUNT**: 진행 중인 쓰기 트랜잭션 수
- **CFG_BUSY**: 설정 변경 진행 중 플래그

### 2. GCA 안전 종료 (V3D < 4.1)

```c
static void v3d_idle_gca(struct v3d_dev *v3d)
{
    if (v3d->ver >= V3D_GEN_41)
        return;

    // GCA 안전 종료 요청
    V3D_GCA_WRITE(V3D_GCA_SAFE_SHUTDOWN, V3D_GCA_SAFE_SHUTDOWN_EN);

    // GCA 종료 완료 확인
    if (wait_for((V3D_GCA_READ(V3D_GCA_SAFE_SHUTDOWN_ACK) &
                  V3D_GCA_SAFE_SHUTDOWN_ACK_ACKED) ==
                 V3D_GCA_SAFE_SHUTDOWN_ACK_ACKED, 100)) {
        DRM_ERROR("Failed to wait for safe GCA shutdown\n");
    }
}
```

### 3. SMS 리셋 (V3D 7.1+)

```c
void v3d_reset_sms(struct v3d_dev *v3d)
{
    if (v3d->ver < V3D_GEN_71)
        return;

    // SMS를 리셋 상태로 전환
    V3D_SMS_WRITE(V3D_SMS_REE_CS, V3D_SET_FIELD(0x4, V3D_SMS_STATE));

    // 리셋 완료까지 대기
    if (wait_for(!(V3D_GET_FIELD(V3D_SMS_READ(V3D_SMS_REE_CS),
                                 V3D_SMS_STATE) == V3D_SMS_ISOLATING_FOR_RESET) &&
                 !(V3D_GET_FIELD(V3D_SMS_READ(V3D_SMS_REE_CS),
                                 V3D_SMS_STATE) == V3D_SMS_RESETTING), 100)) {
        DRM_ERROR("Failed to wait for SMS reset\n");
    }
}
```

**SMS 상태 전환**:
- **IDLE** → **ISOLATING_FOR_RESET** → **RESETTING** → **IDLE**
- 보안 모드에서 안전한 리셋을 위한 상태 기계

### 4. 완전한 GPU 리셋

```c
void v3d_reset(struct v3d_dev *v3d)
{
    struct drm_device *dev = &v3d->drm;

    DRM_DEV_ERROR(dev->dev, "Resetting GPU for hang.\n");
    DRM_DEV_ERROR(dev->dev, "V3D_ERR_STAT: 0x%08x\n",
                  V3D_CORE_READ(0, V3D_ERR_STAT));
    trace_v3d_reset_begin(dev);

    // 1. 인터럽트 비활성화
    v3d_irq_disable(v3d);

    // 2. 순차적 종료
    v3d_idle_gca(v3d);     // GCA 안전 종료
    v3d_reset_sms(v3d);    // SMS 리셋
    v3d_reset_v3d(v3d);    // V3D 코어 리셋

    // 3. 재초기화
    v3d_mmu_set_page_table(v3d);  // MMU 페이지 테이블 복원
    v3d_irq_reset(v3d);           // 인터럽트 재활성화

    // 4. 성능 모니터 정리
    v3d_perfmon_stop(v3d, v3d->active_perfmon, false);

    trace_v3d_reset_end(dev);
}
```

**리셋 순서의 중요성**:
1. **인터럽트 차단**: 리셋 중 예상치 못한 인터럽트 방지
2. **하드웨어 종료**: 외부에서 내부 순으로 안전하게 종료
3. **코어 리셋**: 모든 내부 상태 초기화
4. **재구성**: MMU와 인터럽트 시스템 복원
5. **정리**: 진행 중이던 모니터링 작업 정리

## 전체 캐시 무효화 전략

### 1. 계층별 무효화

```c
void v3d_invalidate_caches(struct v3d_dev *v3d)
{
    // 외부에서 내부로 순차적 무효화
    v3d_flush_l3(v3d);          // L3 캐시 (시스템 레벨)
    v3d_invalidate_l2c(v3d, 0); // L2 캐시 (유니폼/명령어)
    v3d_flush_l2t(v3d, 0);      // L2T 캐시 (텍스처)
    v3d_invalidate_slices(v3d, 0); // 슬라이스 캐시들
}
```

**순서의 중요성**:
- **외부 → 내부**: 상위 캐시의 더티 데이터가 하위 캐시로 재로드되는 것 방지
- **일관성 보장**: 모든 레벨에서 동일한 메모리 상태 보장
- **성능 최적화**: 불필요한 캐시 리로드 최소화

## 시스템 수명주기 관리

### 1. 초기화

```c
int v3d_gem_init(struct drm_device *dev)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);
    u32 pt_size = 4096 * 1024;  // 4MB 페이지 테이블
    int ret, i;

    // 1. 큐별 펜스 컨텍스트 초기화
    for (i = 0; i < V3D_MAX_QUEUES; i++) {
        struct v3d_queue_state *queue = &v3d->queue[i];
        queue->fence_context = dma_fence_context_alloc(1);
        memset(&queue->stats, 0, sizeof(queue->stats));
        seqcount_init(&queue->stats.lock);
    }

    // 2. 메모리 관리 구조체 초기화
    spin_lock_init(&v3d->mm_lock);
    spin_lock_init(&v3d->job_lock);
    // ... 뮤텍스들 초기화

    // 3. 가상 주소 공간 설정 (0번 주소 제외)
    drm_mm_init(&v3d->mm, 1, pt_size / sizeof(u32) - 1);

    // 4. 페이지 테이블 할당
    v3d->pt = dma_alloc_wc(v3d->drm.dev, pt_size,
                           &v3d->pt_paddr,
                           GFP_KERNEL | __GFP_NOWARN | __GFP_ZERO);

    // 5. 하드웨어 초기화 및 설정
    v3d_init_hw_state(v3d);
    v3d_mmu_set_page_table(v3d);
    v3d_gemfs_init(v3d);

    // 6. 스케줄러 시작
    ret = v3d_sched_init(v3d);

    return 0;
}
```

### 2. 종료

```c
void v3d_gem_destroy(struct drm_device *dev)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);

    // 1. 스케줄러 정지
    v3d_sched_fini(v3d);
    v3d_gemfs_fini(v3d);

    // 2. 진행 중인 작업 확인 (경고)
    WARN_ON(v3d->bin_job);
    WARN_ON(v3d->render_job);
    WARN_ON(v3d->tfu_job);
    WARN_ON(v3d->csd_job);

    // 3. 메모리 해제
    drm_mm_takedown(&v3d->mm);
    dma_free_coherent(v3d->drm.dev, 4096 * 1024, (void *)v3d->pt,
                      v3d->pt_paddr);
}
```

## 요약

`v3d_gem.c`는 V3D GPU 시스템의 최상위 제어 계층으로, 복잡한 하드웨어 캐시 계층구조를 효율적으로 관리하고, 안전한 GPU 리셋 메커니즘을 제공하며, 전체 시스템의 수명주기를 관리합니다. 특히 세대별 하드웨어 차이를 추상화하여 일관된 인터페이스를 제공하고, 캐시 일관성을 보장하여 CPU/GPU 간 데이터 공유의 신뢰성을 확보합니다. 강력한 리셋 시스템은 GPU 행이나 오류 상황에서도 시스템 안정성을 유지하는 핵심 안전장치 역할을 합니다.