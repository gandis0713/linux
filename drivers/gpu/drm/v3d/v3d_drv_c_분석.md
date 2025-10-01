# v3d_drv.c - V3D 드라이버 메인 구현체

## 파일 개요

`v3d_drv.c`는 V3D GPU 드라이버의 메인 진입점으로, 플랫폼 드라이버 등록, 하드웨어 초기화, DRM 통합, 그리고 사용자공간 인터페이스를 구현합니다. 이 파일은 V3D 하드웨어를 Linux 그래픽스 스택에 통합하는 핵심 역할을 담당합니다.

## 하드웨어 초기화 과정

### 1. 플랫폼 드라이버 등록

```c
static const struct of_device_id v3d_of_match[] = {
    { .compatible = "brcm,2711-v3d", .data = (void *)V3D_GEN_42 },  // 라즈베리파이 4
    { .compatible = "brcm,2712-v3d", .data = (void *)V3D_GEN_71 },  // 라즈베리파이 5
    { .compatible = "brcm,7268-v3d", .data = (void *)V3D_GEN_33 },  // BCM7268
    { .compatible = "brcm,7278-v3d", .data = (void *)V3D_GEN_41 },  // BCM7278
    {},
};
```

**하드웨어 연관성**:
- Device Tree를 통해 특정 SoC의 V3D 하드웨어 버전을 식별
- 각 칩셋별로 다른 V3D 세대와 기능을 가지고 있음
- 런타임에 하드웨어 식별을 통해 드라이버 동작을 조정

### 2. 레지스터 메모리 매핑

```c
static int map_regs(struct v3d_dev *v3d, void __iomem **regs, const char *name)
{
    *regs = devm_platform_ioremap_resource_byname(v3d_to_pdev(v3d), name);
    return PTR_ERR_OR_ZERO(*regs);
}
```

**레지스터 영역별 매핑**:
- **hub_regs**: V3D 허브 레지스터 (인터럽트, MMU, 식별자)
- **core_regs[0]**: 코어 0 레지스터 (제어, 성능 카운터, 파이프라인)
- **bridge_regs**: 브리지 컨트롤러 (리셋 제어용)
- **gca_regs**: Graphics Cache Arbiter (V3D < 4.1에서 캐시 제어)
- **sms_regs**: Secure Mode Switch (V3D 7.1+에서 보안 모드)

### 3. 하드웨어 버전 및 기능 탐지

```c
// 하드웨어에서 직접 버전 정보 읽기
ident1 = V3D_READ(V3D_HUB_IDENT1);
v3d->ver = (V3D_GET_FIELD(ident1, V3D_HUB_IDENT1_TVER) * 10 +
           V3D_GET_FIELD(ident1, V3D_HUB_IDENT1_REV));

v3d->cores = V3D_GET_FIELD(ident1, V3D_HUB_IDENT1_NCORES);

ident3 = V3D_READ(V3D_HUB_IDENT3);
v3d->rev = V3D_GET_FIELD(ident3, V3D_HUB_IDENT3_IPREV);
```

**하드웨어 연관성**:
- **V3D_HUB_IDENT1**: 하드웨어가 내장한 식별 레지스터
  - TVER: 기술 버전 (3, 4, 7)
  - REV: 리비전 (1, 2 등)
  - NCORES: 코어 개수 (현재는 항상 1)
- **V3D_HUB_IDENT3**: 추가 식별 정보
  - IPREV: IP 리비전

### 4. SMS (Secure Mode Switch) 관리

```c
static void v3d_idle_sms(struct v3d_dev *v3d)
{
    if (v3d->ver < V3D_GEN_71)
        return;

    V3D_SMS_WRITE(V3D_SMS_TEE_CS, V3D_SMS_CLEAR_POWER_OFF);

    if (wait_for((V3D_GET_FIELD(V3D_SMS_READ(V3D_SMS_TEE_CS),
                               V3D_SMS_STATE) == V3D_SMS_IDLE), 100)) {
        DRM_ERROR("Failed to power up SMS\n");
    }
    v3d_reset_sms(v3d);
}
```

**하드웨어 연관성**:
- **SMS**: V3D 7.1에서 도입된 보안 모드 스위치 하드웨어
- **V3D_SMS_TEE_CS**: Trusted Execution Environment Control Status 레지스터
- 하드웨어 보안 상태를 관리하고 전원 모드를 제어
- GPU가 보안 모드와 일반 모드 간 전환할 수 있게 함

## MMU 및 메모리 관리

### 1. MMU 초기화

```c
// MMU 디버그 정보에서 주소 폭 확인
mmu_debug = V3D_READ(V3D_MMU_DEBUG_INFO);
mask = DMA_BIT_MASK(30 + V3D_GET_FIELD(mmu_debug, V3D_MMU_PA_WIDTH));
ret = dma_set_mask_and_coherent(dev, mask);

v3d->va_width = 30 + V3D_GET_FIELD(mmu_debug, V3D_MMU_VA_WIDTH);
```

**하드웨어 연관성**:
- **V3D_MMU_DEBUG_INFO**: MMU 하드웨어 정보 레지스터
  - PA_WIDTH: 물리 주소 비트 수 (30 + 값)
  - VA_WIDTH: 가상 주소 비트 수 (30 + 값)
- DMA mask를 하드웨어가 지원하는 물리 주소 범위로 설정
- 일반적으로 32-40비트 물리 주소 지원

### 2. 스크래치 페이지 할당

```c
v3d->mmu_scratch = dma_alloc_wc(dev, 4096, &v3d->mmu_scratch_paddr,
                               GFP_KERNEL | __GFP_NOWARN | __GFP_ZERO);
```

**하드웨어 연관성**:
- MMU가 잘못된 가상 주소 접근 시 리디렉션할 안전한 페이지
- 하드웨어 MMU는 페이지 테이블 오류 시 자동으로 이 주소로 접근 리디렉션
- GPU가 세그멘테이션 폴트 대신 안전한 데이터를 읽도록 보장

## 파라미터 보고 시스템

### 1. 하드웨어 기능 탐지

```c
static int v3d_get_param_ioctl(struct drm_device *dev, void *data,
                               struct drm_file *file_priv)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);
    struct drm_v3d_get_param *args = data;

    switch (args->param) {
    case DRM_V3D_PARAM_SUPPORTS_TFU:
        args->value = 1;  // 모든 V3D가 TFU 지원
        return 0;
    case DRM_V3D_PARAM_SUPPORTS_CSD:
        args->value = v3d_has_csd(v3d);  // V3D 4.1+만 CSD 지원
        return 0;
    case DRM_V3D_PARAM_SUPPORTS_PERFMON:
        args->value = (v3d->ver >= V3D_GEN_41);  // V3D 4.1+만 성능 모니터링
        return 0;
    // ...
    }
}
```

**하드웨어 기능 매핑**:
- **TFU**: 모든 V3D에서 텍스처 포맷팅 유닛 지원
- **CSD**: V3D 4.1+에서만 컴퓨트 셰이더 디스패치 지원
- **PERFMON**: V3D 4.1+에서만 하드웨어 성능 카운터 지원
- **CACHE_FLUSH**: 모든 버전에서 캐시 플러시 지원
- **SUPER_PAGES**: 투명 대용량 페이지 지원 여부

### 2. 레지스터 값 직접 노출

```c
static const u32 reg_map[] = {
    [DRM_V3D_PARAM_V3D_UIFCFG] = V3D_HUB_UIFCFG,
    [DRM_V3D_PARAM_V3D_HUB_IDENT1] = V3D_HUB_IDENT1,
    [DRM_V3D_PARAM_V3D_HUB_IDENT2] = V3D_HUB_IDENT2,
    // ...
};

args->value = V3D_READ(offset);  // 하드웨어 레지스터 직접 읽기
```

**하드웨어 정보 노출**:
- 사용자공간이 하드웨어 능력을 직접 확인할 수 있게 함
- Mesa 드라이버가 최적화된 셰이더 컴파일을 위해 사용
- 하드웨어 디버깅 및 프로파일링 도구에서 활용

## 전원 관리

### 1. 클록 관리

```c
v3d->clk = devm_clk_get_optional(dev, NULL);
if (IS_ERR(v3d->clk))
    return dev_err_probe(dev, PTR_ERR(v3d->clk), "Failed to get V3D clock\n");

ret = clk_prepare_enable(v3d->clk);
```

**하드웨어 연관성**:
- V3D GPU의 클록을 SoC 클록 관리자에서 제어
- 전원 효율을 위해 필요 시에만 클록 활성화
- 라즈베리파이에서는 일반적으로 500MHz로 동작

### 2. SMS 전원 제어 (V3D 7.1+)

```c
static void v3d_power_off_sms(struct v3d_dev *v3d)
{
    if (v3d->ver < V3D_GEN_71)
        return;

    V3D_SMS_WRITE(V3D_SMS_TEE_CS, V3D_SMS_POWER_OFF);

    if (wait_for((V3D_GET_FIELD(V3D_SMS_READ(V3D_SMS_TEE_CS),
                               V3D_SMS_STATE) == V3D_SMS_POWER_OFF_STATE), 100)) {
        DRM_ERROR("Failed to power off SMS\n");
    }
}
```

**하드웨어 연관성**:
- SMS 하드웨어를 통한 정교한 전원 상태 제어
- 보안 모드 종료 시 안전한 전원 차단 절차
- 하드웨어 상태 기계를 통한 전원 전환 확인

## IOCTL 인터페이스

### 1. 사용자공간 인터페이스 정의

```c
static const struct drm_ioctl_desc v3d_drm_ioctls[] = {
    DRM_IOCTL_DEF_DRV(V3D_SUBMIT_CL, v3d_submit_cl_ioctl, DRM_RENDER_ALLOW | DRM_AUTH),
    DRM_IOCTL_DEF_DRV(V3D_WAIT_BO, v3d_wait_bo_ioctl, DRM_RENDER_ALLOW),
    DRM_IOCTL_DEF_DRV(V3D_CREATE_BO, v3d_create_bo_ioctl, DRM_RENDER_ALLOW),
    DRM_IOCTL_DEF_DRV(V3D_SUBMIT_TFU, v3d_submit_tfu_ioctl, DRM_RENDER_ALLOW | DRM_AUTH),
    DRM_IOCTL_DEF_DRV(V3D_SUBMIT_CSD, v3d_submit_csd_ioctl, DRM_RENDER_ALLOW | DRM_AUTH),
    // ...
};
```

**하드웨어 기능 매핑**:
- **SUBMIT_CL**: 비닝/렌더링 커맨드 리스트 제출 (핵심 타일 렌더링)
- **SUBMIT_TFU**: TFU 하드웨어 블록 제어
- **SUBMIT_CSD**: 컴퓨트 셰이더 디스패치 (V3D 4.1+)
- **CREATE_BO**: GPU 메모리 객체 생성 (MMU 매핑)
- **PERFMON_***: 하드웨어 성능 카운터 제어

## 성능 통계 수집

### 1. 파일 디스크립터별 통계

```c
static void v3d_show_fdinfo(struct drm_printer *p, struct drm_file *file)
{
    struct v3d_file_priv *file_priv = file->driver_priv;
    u64 timestamp = local_clock();
    enum v3d_queue queue;

    for (queue = 0; queue < V3D_MAX_QUEUES; queue++) {
        struct v3d_stats *stats = &file_priv->stats[queue];
        u64 active_runtime, jobs_completed;

        v3d_get_stats(stats, timestamp, &active_runtime, &jobs_completed);

        drm_printf(p, "drm-engine-%s: \t%llu ns\n",
                  v3d_queue_to_string(queue), active_runtime);
        drm_printf(p, "v3d-jobs-%s: \t%llu jobs\n",
                  v3d_queue_to_string(queue), jobs_completed);
    }
}
```

**하드웨어 연관성**:
- 각 하드웨어 큐별로 실행 시간과 작업 완료 수 추적
- GPU 활용률 분석 및 성능 프로파일링에 활용
- 프로세스별 GPU 리소스 사용량 모니터링

## 리셋 메커니즘

### 1. 브리지 기반 리셋

```c
static void v3d_reset_by_bridge(struct v3d_dev *v3d)
{
    int version = V3D_BRIDGE_READ(V3D_TOP_GR_BRIDGE_REVISION);

    if (V3D_GET_FIELD(version, V3D_TOP_GR_BRIDGE_MAJOR) == 2) {
        V3D_BRIDGE_WRITE(V3D_TOP_GR_BRIDGE_SW_INIT_0,
                         V3D_TOP_GR_BRIDGE_SW_INIT_0_V3D_CLK_108_SW_INIT);
        V3D_BRIDGE_WRITE(V3D_TOP_GR_BRIDGE_SW_INIT_0, 0);
    }
}
```

**하드웨어 연관성**:
- SoC 레벨의 브리지 컨트롤러를 통한 V3D 하드웨어 리셋
- 클록 도메인 리셋으로 모든 내부 상태 초기화
- 하드웨어 행당 또는 버그 상황에서의 복구 메커니즘

## 투명 대용량 페이지 지원

### 1. 성능 최적화

```c
#ifdef CONFIG_TRANSPARENT_HUGEPAGE
bool super_pages = true;
module_param_named(super_pages, super_pages, bool, 0400);
MODULE_PARM_DESC(super_pages, "Enable/Disable Super Pages support.");
#endif
```

**하드웨어 연관성**:
- V3D MMU는 1MB 슈퍼페이지 지원
- 대용량 텍스처나 버퍼에서 TLB 미스 감소
- 메모리 대역폭 효율성 향상

## 요약

`v3d_drv.c`는 V3D GPU 하드웨어를 Linux 시스템에 완전히 통합하는 핵심 파일입니다. 플랫폼별 하드웨어 탐지부터 메모리 관리, 전원 제어, 사용자공간 인터페이스까지 모든 시스템 레벨 기능을 담당합니다. 특히 하드웨어의 버전별 차이를 런타임에 탐지하고 적절히 대응하는 메커니즘이 잘 구현되어 있어, 다양한 V3D 하드웨어 세대를 하나의 드라이버로 지원할 수 있습니다.