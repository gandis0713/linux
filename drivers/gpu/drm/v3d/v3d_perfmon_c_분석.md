# v3d_perfmon.c - V3D GPU 하드웨어 성능 모니터링

## 파일 개요

`v3d_perfmon.c`는 V3D GPU의 하드웨어 성능 카운터를 활용한 정밀한 성능 모니터링 시스템을 구현합니다. V3D 4.2와 7.1 버전의 서로 다른 성능 카운터 세트를 지원하며, 실시간 성능 데이터 수집, 글로벌 모니터링, 프로세스별 성능 추적 등의 기능을 제공합니다.

## V3D 하드웨어 성능 카운터

### 1. V3D 4.2 성능 카운터 (99개)

```c
static const struct v3d_perf_counter_desc v3d_v42_performance_counters[] = {
    // FEP (Front End Pipeline) - 프론트엔드 파이프라인
    {"FEP", "FEP-valid-primitives-no-rendered-pixels",
     "[FEP] Valid primitives that result in no rendered pixels, for all rendered tiles"},
    {"FEP", "FEP-valid-primitives-rendered-pixels",
     "[FEP] Valid primitives for all rendered tiles"},
    {"FEP", "FEP-clipped-quads", "[FEP] Early-Z/Near/Far clipped quads"},
    {"FEP", "FEP-valid-quads", "[FEP] Valid quads"},

    // TLB (Tile Buffer) - 타일 버퍼
    {"TLB", "TLB-quads-not-passing-stencil-test",
     "[TLB] Quads with no pixels passing the stencil test"},
    {"TLB", "TLB-quads-not-passing-z-and-stencil-test",
     "[TLB] Quads with no pixels passing the Z and stencil tests"},
    {"TLB", "TLB-quads-passing-z-and-stencil-test",
     "[TLB] Quads with any pixels passing the Z and stencil tests"},
    {"TLB", "TLB-quads-written-to-color-buffer",
     "[TLB] Quads with valid pixels written to colour buffer"},

    // QPU (Quad Processing Unit) - 쿼드 처리 유닛
    {"QPU", "QPU-total-idle-clk-cycles",
     "[QPU] Total idle clock cycles for all QPUs"},
    {"QPU", "QPU-total-active-clk-cycles-vertex-coord-shading",
     "[QPU] Total active clock cycles for all QPUs doing vertex/coordinate/user shading"},
    {"QPU", "QPU-total-active-clk-cycles-fragment-shading",
     "[QPU] Total active clock cycles for all QPUs doing fragment shading"},
    {"QPU", "QPU-total-clk-cycles-waiting-TMU",
     "[QPU] Total clock cycles for all QPUs stalled waiting for TMUs only"},

    // TMU (Texture Memory Unit) - 텍스처 메모리 유닛
    {"TMU", "TMU-total-text-quads-access", "[TMU] Total texture cache accesses"},
    {"TMU", "TMU-total-text-cache-miss",
     "[TMU] Total texture cache misses (number of fetches from memory/L2cache)"},

    // L2T (Level 2 Tile Cache) - 레벨 2 타일 캐시
    {"L2T", "L2T-total-cache-hit", "[L2T] Total Level 2 cache hits"},
    {"L2T", "L2T-total-cache-miss", "[L2T] Total Level 2 cache misses"},

    // AXI - 외부 메모리 인터페이스
    {"AXI", "AXI-writes-seen-watch-0", "[AXI] Writes seen by watch 0"},
    {"AXI", "AXI-reads-seen-watch-0", "[AXI] Reads seen by watch 0"},
    {"AXI", "AXI-write-bytes-seen-watch-0", "[AXI] Total bytes written seen by watch 0"},
    {"AXI", "AXI-read-bytes-seen-watch-0", "[AXI] Total bytes read seen by watch 0"},

    // 추가로 75개의 카운터...
};
```

**하드웨어 블록별 분류**:
- **FEP**: 프리미티브 처리 및 클리핑 통계
- **TLB**: 픽셀 처리, 깊이/스텐실 테스트 결과
- **QPU**: 셰이더 실행 유닛의 활용률 및 대기 상태
- **TMU**: 텍스처 캐시 성능 및 메모리 접근
- **L2T**: 레벨 2 캐시 적중률 및 메모리 트래픽
- **AXI**: 외부 메모리 대역폭 및 지연시간

### 2. V3D 7.1 성능 카운터 (96개)

```c
static const struct v3d_perf_counter_desc v3d_v71_performance_counters[] = {
    // V3D 7.1에서 추가/변경된 카운터들
    {"CORE", "core-active", "[CORE] Bin/Render/Compute active cycles"},
    {"TMU", "TMU-cache-x4-active-cycles", "[TMU] Cache active cycles for x4 access"},
    {"TMU", "TMU-cache-x4-stalled-cycles", "[TMU] Cache stalled cycles for x4 access"},
    {"TMU", "TMU-total-text-quads-x4-access", "[TMU] Total texture cache x4 access"},

    // L2T 캐시 세부 통계
    {"L2T", "L2T-local", "[L2T] Local mode access"},
    {"L2T", "L2T-writeback", "[L2T] Writeback"},
    {"L2T", "L2T-merge", "[L2T] Merge"},
    {"L2T", "L2T-fill", "[L2T] Fill"},
    {"L2T", "L2T-stalls-no-wid", "[L2T] Stalls because no WID available"},
    {"L2T", "L2T-stalls-queue-full", "[L2T] Stalls because internal queue full"},

    // QPU 세부 분석
    {"QPU", "QPU-wait-bubble", "[QPU] Pipeline bubble in qcycles due all threads waiting"},
    {"QPU", "QPU-ic-miss-bubble", "[QPU] Pipeline bubble in qcycles due instruction-cache miss"},
    {"QPU", "QPU-stalls-TMU", "[QPU] Stalled qcycles waiting for TMU"},
    {"QPU", "QPU-stalls-TLB", "[QPU] Stalled qcycles waiting for TLB"},
    {"QPU", "QPU-stalls-VPM", "[QPU] Stalled qcycles waiting for VPM"},
    {"QPU", "QPU-stalls-uniforms", "[QPU] Stalled qcycles waiting for uniforms"},
    {"QPU", "QPU-stalls-SFU", "[QPU] Stalled qcycles waiting for SFU"},
};
```

**V3D 7.1 향상점**:
- **TMU x4 액세스**: 고대역폭 텍스처 액세스 모드 성능 추적
- **L2T 세부 분석**: 캐시 동작의 더 정밀한 분석
- **QPU 파이프라인**: 파이프라인 버블 및 대기 원인 세분화
- **컴퓨트 활성도**: 컴퓨트 셰이더 전용 성능 측정

## 성능 모니터 관리

### 1. 성능 모니터 생성

```c
int v3d_perfmon_create_ioctl(struct drm_device *dev, void *data,
                            struct drm_file *file_priv)
{
    struct v3d_file_priv *v3d_priv = file_priv->driver_priv;
    struct drm_v3d_perfmon_create *req = data;
    struct v3d_dev *v3d = v3d_priv->v3d;
    struct v3d_perfmon *perfmon;
    unsigned int i;
    int ret;

    // 카운터 수 검증
    if (req->ncounters > DRM_V3D_MAX_PERF_COUNTERS || !req->ncounters)
        return -EINVAL;

    // 모든 카운터 ID 유효성 검사
    for (i = 0; i < req->ncounters; i++) {
        if (req->counters[i] >= v3d->perfmon_info.max_counters)
            return -EINVAL;
    }

    // 성능 모니터 할당 (카운터 값 배열 포함)
    perfmon = kzalloc(struct_size(perfmon, values, req->ncounters), GFP_KERNEL);
    if (!perfmon)
        return -ENOMEM;

    // 카운터 설정 복사
    for (i = 0; i < req->ncounters; i++)
        perfmon->counters[i] = req->counters[i];

    perfmon->ncounters = req->ncounters;
    refcount_set(&perfmon->refcnt, 1);
    mutex_init(&perfmon->lock);

    // 프로세스별 IDR에 등록
    mutex_lock(&v3d_priv->perfmon.lock);
    ret = idr_alloc(&v3d_priv->perfmon.idr, perfmon,
                   V3D_PERFMONID_MIN, V3D_PERFMONID_MAX, GFP_KERNEL);
    mutex_unlock(&v3d_priv->perfmon.lock);

    if (ret < 0) {
        mutex_destroy(&perfmon->lock);
        kfree(perfmon);
        return ret;
    }

    req->id = ret;  // 할당된 ID 반환
    return 0;
}
```

**생명주기 관리**:
- **프로세스별 격리**: 각 프로세스마다 독립적인 성능 모니터
- **참조 카운팅**: 안전한 메모리 관리 및 공유
- **ID 할당**: 유니크한 ID를 통한 모니터 식별

### 2. 하드웨어 카운터 시작

```c
void v3d_perfmon_start(struct v3d_dev *v3d, struct v3d_perfmon *perfmon)
{
    unsigned int i;
    u32 mask;
    u8 ncounters;

    if (WARN_ON_ONCE(!perfmon || v3d->active_perfmon))
        return;

    ncounters = perfmon->ncounters;
    mask = GENMASK(ncounters - 1, 0);

    // 하드웨어 카운터 소스 설정 (4개씩 그룹화)
    for (i = 0; i < ncounters; i++) {
        u32 source = i / 4;  // 소스 레지스터 인덱스
        u32 channel = V3D_SET_FIELD_VER(perfmon->counters[i], V3D_PCTR_S0, v3d->ver);

        // 4개 채널을 하나의 레지스터에 패킹
        i++;
        channel |= V3D_SET_FIELD_VER(i < ncounters ? perfmon->counters[i] : 0,
                                     V3D_PCTR_S1, v3d->ver);
        i++;
        channel |= V3D_SET_FIELD_VER(i < ncounters ? perfmon->counters[i] : 0,
                                     V3D_PCTR_S2, v3d->ver);
        i++;
        channel |= V3D_SET_FIELD_VER(i < ncounters ? perfmon->counters[i] : 0,
                                     V3D_PCTR_S3, v3d->ver);

        // 하드웨어 레지스터에 소스 설정
        V3D_CORE_WRITE(0, V3D_V4_PCTR_0_SRC_X(source), channel);
    }

    // 카운터 활성화 및 초기화
    V3D_CORE_WRITE(0, V3D_V4_PCTR_0_EN, mask);     // 활성화 마스크
    V3D_CORE_WRITE(0, V3D_V4_PCTR_0_CLR, mask);    // 카운터 클리어
    V3D_CORE_WRITE(0, V3D_PCTR_0_OVERFLOW, mask);  // 오버플로우 클리어

    v3d->active_perfmon = perfmon;
}
```

**하드웨어 설정 세부사항**:
- **멀티플렉싱**: 4개 카운터가 하나의 32비트 레지스터에 패킹
- **버전별 호환성**: V3D 버전에 따른 레지스터 주소 및 필드 차이 처리
- **원자적 시작**: 모든 카운터를 동시에 시작하여 일관성 보장
- **오버플로우 준비**: 64비트 카운터의 오버플로우 감지 초기화

### 3. 성능 데이터 수집

```c
void v3d_perfmon_stop(struct v3d_dev *v3d, struct v3d_perfmon *perfmon,
                     bool capture)
{
    unsigned int i;

    if (!perfmon || !v3d->active_perfmon)
        return;

    mutex_lock(&perfmon->lock);
    if (perfmon != v3d->active_perfmon) {
        mutex_unlock(&perfmon->lock);
        return;
    }

    // 카운터 값 읽기 및 누적
    if (capture) {
        for (i = 0; i < perfmon->ncounters; i++) {
            u64 current_value = V3D_CORE_READ(0, V3D_PCTR_0_PCTRX(i));
            perfmon->values[i] += current_value;  // 누적값에 추가
        }
    }

    // 하드웨어 카운터 비활성화
    V3D_CORE_WRITE(0, V3D_V4_PCTR_0_EN, 0);

    v3d->active_perfmon = NULL;
    mutex_unlock(&perfmon->lock);
}
```

**데이터 수집 특징**:
- **누적 방식**: 여러 작업에 걸친 누적 성능 데이터
- **원자적 읽기**: 모든 카운터를 동시에 읽어 일관성 보장
- **선택적 수집**: capture 플래그로 데이터 수집 여부 제어
- **스레드 안전**: 뮤텍스를 통한 동시 접근 보호

## 글로벌 성능 모니터링

### 1. 글로벌 모니터 설정

```c
int v3d_perfmon_set_global_ioctl(struct drm_device *dev, void *data,
                                struct drm_file *file_priv)
{
    struct drm_v3d_perfmon_set_global *req = data;
    struct v3d_dev *v3d = to_v3d_dev(dev);
    struct v3d_perfmon *perfmon;

    // 글로벌 모니터 해제
    if (req->flags & DRM_V3D_PERFMON_CLEAR_GLOBAL) {
        if (!v3d->global_perfmon)
            return -EINVAL;
        xchg(&v3d->global_perfmon, NULL);  // 원자적 해제
        return 0;
    }

    perfmon = v3d_perfmon_find(v3d_priv, req->id);
    if (!perfmon)
        return -EINVAL;

    // 원자적 설정 (이미 설정된 경우 실패)
    if (cmpxchg(&v3d->global_perfmon, NULL, perfmon))
        return -EBUSY;

    return 0;
}
```

**글로벌 모니터링 이점**:
- **시스템 전체 추적**: 모든 프로세스의 GPU 사용률 통합
- **배타적 접근**: 한 번에 하나의 글로벌 모니터만 활성
- **원자적 연산**: 멀티스레드 환경에서 안전한 설정/해제

### 2. 작업별 성능 모니터 전환

```c
// v3d_sched.c에서 호출
static void v3d_switch_perfmon(struct v3d_dev *v3d, struct v3d_job *job)
{
    struct v3d_perfmon *perfmon = v3d->global_perfmon;

    if (!perfmon)
        perfmon = job->perfmon;  // 작업별 모니터 사용

    if (perfmon == v3d->active_perfmon)
        return;  // 이미 활성화된 모니터

    // 이전 모니터 정지 (데이터 수집 포함)
    if (perfmon != v3d->active_perfmon)
        v3d_perfmon_stop(v3d, v3d->active_perfmon, true);

    // 새 모니터 시작
    if (perfmon && v3d->active_perfmon != perfmon)
        v3d_perfmon_start(v3d, perfmon);
}
```

**동적 모니터 전환**:
- **우선순위**: 글로벌 모니터가 작업별 모니터보다 우선
- **무중단 전환**: 작업 간 모니터 전환 시 데이터 손실 최소화
- **자동 관리**: 스케줄러에서 자동으로 모니터 전환 처리

## 성능 카운터 정보 제공

### 1. 카운터 메타데이터 조회

```c
int v3d_perfmon_get_counter_ioctl(struct drm_device *dev, void *data,
                                 struct drm_file *file_priv)
{
    struct drm_v3d_perfmon_get_counter *req = data;
    struct v3d_dev *v3d = to_v3d_dev(dev);
    const struct v3d_perf_counter_desc *counter;

    // 예약 필드 검증
    for (int i = 0; i < ARRAY_SIZE(req->reserved); i++) {
        if (req->reserved[i] != 0)
            return -EINVAL;
    }

    if (!v3d->perfmon_info.max_counters)
        return -EOPNOTSUPP;

    // 카운터 ID 유효성 검사
    if (req->counter >= v3d->perfmon_info.max_counters)
        return -EINVAL;

    counter = &v3d->perfmon_info.counters[req->counter];

    // 카운터 정보 복사
    strscpy(req->name, counter->name, sizeof(req->name));
    strscpy(req->category, counter->category, sizeof(req->category));
    strscpy(req->description, counter->description, sizeof(req->description));

    return 0;
}
```

**메타데이터 제공**:
- **카테고리**: 하드웨어 블록별 분류 (FEP, TLB, QPU 등)
- **이름**: 구체적인 카운터 식별자
- **설명**: 카운터가 측정하는 내용의 상세 설명

### 2. 버전별 카운터 초기화

```c
void v3d_perfmon_init(struct v3d_dev *v3d)
{
    const struct v3d_perf_counter_desc *counters = NULL;
    unsigned int max = 0;

    if (v3d->ver >= V3D_GEN_71) {
        counters = v3d_v71_performance_counters;
        max = ARRAY_SIZE(v3d_v71_performance_counters);
    } else if (v3d->ver >= V3D_GEN_42) {
        counters = v3d_v42_performance_counters;
        max = ARRAY_SIZE(v3d_v42_performance_counters);
    }

    v3d->perfmon_info.max_counters = max;
    v3d->perfmon_info.counters = counters;
}
```

**버전 호환성**:
- **자동 감지**: 하드웨어 버전에 따른 자동 카운터 세트 선택
- **하위 호환성**: 이전 버전 카운터의 연속성 보장
- **확장성**: 새로운 하드웨어 버전 추가 용이

## 성능 분석 활용

### 1. 실시간 성능 모니터링

```c
// 사용자공간 예시
struct drm_v3d_perfmon_create create = {
    .ncounters = 4,
    .counters = {
        COUNTER_L2T_CACHE_HIT,
        COUNTER_L2T_CACHE_MISS,
        COUNTER_QPU_ACTIVE,
        COUNTER_TMU_ACCESS
    }
};

ioctl(fd, DRM_IOCTL_V3D_PERFMON_CREATE, &create);

// 작업 제출 시 성능 모니터 연결
struct drm_v3d_submit_cl submit = {
    .perfmon_id = create.id,
    // ... 기타 매개변수
};

ioctl(fd, DRM_IOCTL_V3D_SUBMIT_CL, &submit);

// 성능 데이터 수집
struct drm_v3d_perfmon_get_values values = {
    .id = create.id,
    .values_ptr = (uintptr_t)counter_values
};

ioctl(fd, DRM_IOCTL_V3D_PERFMON_GET_VALUES, &values);
```

### 2. 성능 병목 분석

**일반적인 분석 패턴**:
```c
// 캐시 효율성 분석
cache_hit_rate = l2t_cache_hits / (l2t_cache_hits + l2t_cache_misses);

// QPU 활용률 분석
qpu_utilization = qpu_active_cycles / total_cycles;

// 메모리 대역폭 분석
memory_bandwidth = axi_bytes_transferred / execution_time;

// 텍스처 캐시 성능
tmu_cache_efficiency = tmu_cache_hits / tmu_total_accesses;
```

**최적화 지침**:
- **L2T 미스율 높음**: 메모리 접근 패턴 최적화 필요
- **QPU 유휴 시간 높음**: 셰이더 워크로드 불균형 해결
- **TMU 대기 시간 높음**: 텍스처 크기 또는 포맷 최적화
- **AXI 대역폭 포화**: 메모리 압축 또는 타일링 활용

## 요약

`v3d_perfmon.c`는 V3D GPU의 하드웨어 성능 카운터를 완전히 활용하여 정밀한 성능 분석과 최적화를 가능하게 하는 포괄적인 모니터링 시스템입니다. 99개(V3D 4.2) 또는 96개(V3D 7.1)의 세밀한 하드웨어 카운터를 통해 GPU의 모든 주요 블록(FEP, TLB, QPU, TMU, L2T, AXI)의 성능을 실시간으로 추적할 수 있으며, 글로벌 및 프로세스별 모니터링을 지원하여 다양한 성능 분석 요구사항을 만족시킵니다.