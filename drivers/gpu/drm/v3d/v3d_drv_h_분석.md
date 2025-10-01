# v3d_drv.h - V3D 드라이버 핵심 데이터 구조 및 정의

## 파일 개요

`v3d_drv.h`는 V3D GPU 드라이버의 핵심 헤더 파일로, 모든 주요 데이터 구조체, 하드웨어 추상화 정의, 그리고 함수 선언을 포함합니다. 이 파일은 V3D 하드웨어의 복잡한 기능을 소프트웨어로 추상화하는 핵심 역할을 합니다.

## 하드웨어 아키텍처와의 연관성

### V3D GPU 하드웨어 개요
V3D GPU는 Broadcom에서 개발한 타일 기반 렌더링 GPU로, 다음과 같은 주요 하드웨어 블록으로 구성됩니다:

- **비닝 엔진 (Binner)**: 지오메트리를 타일별로 분할
- **렌더링 엔진 (Renderer)**: 타일별 픽셀 렌더링
- **TFU (Texture Formatting Unit)**: 텍스처 변환
- **CSD (Compute Shader Dispatch)**: 컴퓨트 셰이더 실행
- **MMU (Memory Management Unit)**: 가상 메모리 관리
- **QPU (Quad Processing Unit)**: 셰이더 실행 유닛

## 주요 데이터 구조 분석

### 1. v3d_dev - 메인 디바이스 구조체

```c
struct v3d_dev {
    struct drm_device drm;
    enum v3d_gen ver;
    int rev;
    bool single_irq_line;
    int irq[V3D_MAX_IRQS];
    void __iomem *hub_regs;
    void __iomem *core_regs[3];
    void __iomem *bridge_regs;
    void __iomem *gca_regs;
    void __iomem *sms_regs;
    // ... 더 많은 필드들
};
```

**하드웨어 연관성**:
- `hub_regs`: V3D의 중앙 제어 허브 레지스터들 (인터럽트, MMU, 식별 등)
- `core_regs[3]`: 최대 3개 코어의 개별 레지스터 (실제로는 1개 코어만 사용)
- `bridge_regs`: 브리지 컨트롤러 레지스터 (리셋 제어)
- `gca_regs`: Graphics Cache Arbiter 레지스터 (V3D < 4.1에서 캐시 제어)
- `sms_regs`: Secure Mode Switch 레지스터 (V3D 7.1+에서 보안 모드)

### 2. v3d_queue_state - 하드웨어 큐 상태

```c
struct v3d_queue_state {
    struct drm_gpu_scheduler sched;
    u64 fence_context;
    u64 emit_seqno;
    struct v3d_stats stats;
};
```

**하드웨어 연관성**:
V3D 하드웨어는 여러 독립적인 처리 파이프라인을 가지고 있어서, 각각에 대응하는 소프트웨어 큐가 필요합니다:

- **V3D_BIN**: 비닝 엔진용 - 지오메트리를 타일로 분할하는 하드웨어
- **V3D_RENDER**: 렌더링 엔진용 - 각 타일의 픽셀을 렌더링하는 하드웨어
- **V3D_TFU**: TFU용 - 텍스처 포맷 변환 전용 하드웨어
- **V3D_CSD**: CSD용 - 컴퓨트 셰이더 실행 전용 하드웨어 (V3D 4.1+)
- **V3D_CACHE_CLEAN**: 캐시 정리용 - 소프트웨어 큐 (하드웨어 큐 없음)
- **V3D_CPU**: CPU 작업용 - 소프트웨어 큐 (하드웨어 큐 없음)

### 3. v3d_job - 기본 작업 구조체

```c
struct v3d_job {
    struct drm_sched_job base;
    struct kref refcount;
    struct v3d_dev *v3d;
    struct drm_gem_object **bo;
    u32 bo_count;
    struct dma_fence *irq_fence;
    struct dma_fence *done_fence;
    struct v3d_perfmon *perfmon;
    struct drm_file *file;
    void (*free)(struct kref *ref);
};
```

**하드웨어 연관성**:
- `irq_fence`: 하드웨어 인터럽트와 직접 연결된 펜스 - GPU가 작업 완료 시 IRQ 발생
- `bo`: 작업에서 사용하는 버퍼 객체들 - MMU를 통해 GPU 가상 주소 공간에 매핑
- `perfmon`: 하드웨어 성능 카운터와 연결

### 4. 특화된 작업 구조체들

#### v3d_bin_job - 비닝 작업
```c
struct v3d_bin_job {
    struct v3d_job base;
    u32 start, end;  // 커맨드 리스트 GPU 가상 주소
    u32 timedout_ctca, timedout_ctra;  // 타임아웃 카운터
    struct v3d_render_job *render;  // 연결된 렌더 작업
    u32 qma, qms, qts;  // 타일 메모리 설정
};
```

**하드웨어 연관성**:
- `start, end`: V3D의 CT0CA/CT0EA 레지스터에 직접 매핑 (Command List Current Address)
- `qma, qms, qts`: V3D의 QMA/QMS/QTS 레지스터에 매핑 (Queue Memory Address/Size/Tile State)
- 비닝 엔진은 지오메트리를 32x32 픽셀 타일로 분할하여 각 타일별로 프리미티브 목록 생성

#### v3d_render_job - 렌더링 작업
```c
struct v3d_render_job {
    struct v3d_job base;
    u32 start, end;  // 렌더 커맨드 리스트 주소
    u32 timedout_ctca, timedout_ctra;
    struct list_head unref_list;  // 오버플로우 BO 목록
};
```

**하드웨어 연관성**:
- `start, end`: V3D의 CT1CA/CT1EA 레지스터에 매핑
- 렌더링 엔진은 각 타일을 개별적으로 처리하여 픽셀 값을 계산
- `unref_list`: 비너가 메모리 부족 시 자동 할당한 추가 메모리 추적

#### v3d_tfu_job - TFU 작업
```c
struct v3d_tfu_job {
    struct v3d_job base;
    struct drm_v3d_submit_tfu args;  // TFU 하드웨어 레지스터 직접 매핑
};
```

**하드웨어 연관성**:
- TFU는 독립적인 하드웨어 블록으로 텍스처 포맷 변환 전담
- `args` 구조체의 필드들이 TFU 레지스터들과 1:1 대응
- 메인 GPU 파이프라인과 병렬로 동작 가능

### 5. 메모리 관리 구조체

#### v3d_bo - 버퍼 객체
```c
struct v3d_bo {
    struct drm_gem_shmem_object base;
    struct drm_mm_node node;  // MMU 가상 주소 공간에서의 위치
    struct list_head unref_head;
    void *vaddr;  // 커널 가상 주소
};
```

**하드웨어 연관성**:
- `node`: V3D MMU의 4GB 가상 주소 공간에서의 위치
- V3D GPU는 모든 메모리 접근을 MMU를 통해 수행
- 하드웨어 MMU는 4KB, 64KB, 1MB 페이지 크기 지원

### 6. 성능 모니터링

#### v3d_perfmon - 성능 모니터
```c
struct v3d_perfmon {
    refcount_t refcnt;
    struct mutex lock;
    u8 ncounters;
    u8 counters[DRM_V3D_MAX_PERF_COUNTERS];
    u64 values[] __counted_by(ncounters);
};
```

**하드웨어 연관성**:
- V3D 하드웨어는 100개 이상의 성능 카운터 내장
- 카운터들은 QPU, TLB, PTB, TMU, L2T 등 각 하드웨어 블록별로 분류
- 실시간으로 FEP, TLB, QPU 등의 활동을 모니터링

## 하드웨어 세대별 특징

### V3D 3.3 (라즈베리파이 3)
```c
#define V3D_GEN_33 33
```
- 기본 타일 렌더링만 지원
- GCA 기반 캐시 제어
- 컴퓨트 셰이더 미지원

### V3D 4.1 (라즈베리파이 4)
```c
#define V3D_GEN_41 41
```
- CSD (컴퓨트 셰이더) 추가
- 향상된 성능 카운터
- 개선된 캐시 계층구조

### V3D 7.1 (라즈베리파이 5)
```c
#define V3D_GEN_71 71
```
- SMS (Secure Mode Switch) 보안 기능
- 향상된 성능과 보안
- 업데이트된 레지스터 레이아웃

## MMU 하드웨어 통합

### 페이지 테이블 구조
```c
#define V3D_MMU_PAGE_SHIFT 12  // 4KB 페이지
#define V3D_PAGE_FACTOR (PAGE_SIZE >> V3D_MMU_PAGE_SHIFT)
```

**하드웨어 특성**:
- 단일 레벨 페이지 테이블 (4GB / 4KB = 1M 엔트리)
- 최대 4MB의 연속 물리 메모리 필요 (페이지 테이블용)
- 하드웨어는 자동으로 TLB 관리

### 가상 주소 매핑
```c
volatile u32 *pt;          // 페이지 테이블 가상 주소
dma_addr_t pt_paddr;       // 페이지 테이블 물리 주소
void *mmu_scratch;         // 잘못된 접근용 스크래치 페이지
int va_width;              // 가상 주소 비트 수
```

## 인터럽트 시스템

### 인터럽트 소스
- **코어 인터럽트**: FLDONE(비닝완료), FRDONE(렌더완료), CSDDONE(컴퓨트완료), OUTOMEM(메모리부족)
- **허브 인터럽트**: MMU 위반, TFU 완료

### 하드웨어 연동
각 인터럽트는 특정 하드웨어 블록의 완료나 오류 상태와 직접 연결되어 있습니다.

## 요약

`v3d_drv.h`는 V3D GPU의 복잡한 하드웨어 아키텍처를 소프트웨어 구조체로 완벽하게 추상화합니다. 타일 기반 렌더링, MMU 기반 메모리 관리, 다중 처리 파이프라인, 성능 모니터링 등 모든 하드웨어 기능이 체계적으로 모델링되어 있어, 상위 레벨 드라이버 코드가 하드웨어의 세부사항을 직접 다루지 않고도 효율적으로 GPU를 제어할 수 있게 합니다.