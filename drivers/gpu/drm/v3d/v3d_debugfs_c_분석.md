# v3d_debugfs.c - V3D GPU 디버깅 인터페이스

## 파일 개요

`v3d_debugfs.c`는 V3D GPU의 종합적인 디버깅 인터페이스를 제공합니다. debugfs 파일 시스템을 통해 하드웨어 레지스터 덤프, 시스템 식별 정보, 실시간 클록 측정, 버퍼 객체 통계, MMU 가상주소 공간 상태 등을 실시간으로 조회할 수 있는 기능을 구현합니다.

## 하드웨어 레지스터 관리

### 1. 버전별 레지스터 정의

```c
#define REGDEF(min_ver, max_ver, reg) { min_ver, max_ver, reg, #reg }

struct v3d_reg_def {
    u32 min_ver;     // 최소 지원 버전
    u32 max_ver;     // 최대 지원 버전
    u32 reg;         // 레지스터 오프셋
    const char *name; // 레지스터 이름
};

static const struct v3d_reg_def v3d_hub_reg_defs[] = {
    REGDEF(V3D_GEN_33, V3D_GEN_42, V3D_HUB_AXICFG),      // AXI 설정
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_HUB_UIFCFG),      // UIF 설정
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_HUB_IDENT0),      // 하드웨어 식별 0
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_HUB_IDENT1),      // 하드웨어 식별 1
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_HUB_IDENT2),      // 하드웨어 식별 2
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_HUB_IDENT3),      // 하드웨어 식별 3
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_HUB_INT_STS),     // 인터럽트 상태
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_HUB_INT_MSK_STS), // 인터럽트 마스크 상태

    // MMU 관련 레지스터
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_MMU_CTL),         // MMU 제어
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_MMU_VIO_ADDR),    // MMU 위반 주소
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_MMU_VIO_ID),      // MMU 위반 ID
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_MMU_DEBUG_INFO),  // MMU 디버그 정보

    // V3D 7.1 전용 GMP 레지스터
    REGDEF(V3D_GEN_71, V3D_GEN_71, V3D_GMP_STATUS(71)),
    REGDEF(V3D_GEN_71, V3D_GEN_71, V3D_GMP_CFG(71)),
    REGDEF(V3D_GEN_71, V3D_GEN_71, V3D_GMP_VIO_ADDR(71)),
};
```

**계층적 레지스터 구조**:
- **HUB 레지스터**: 전체 GPU 시스템 제어 및 상태
- **GCA 레지스터**: 글로벌 클록 및 전력 관리
- **Core 레지스터**: 개별 코어의 실행 엔진 상태
- **CSD 레지스터**: 컴퓨트 셰이더 디스패치 상태

### 2. 레지스터 덤프 구현

```c
static int v3d_v3d_debugfs_regs(struct seq_file *m, void *unused)
{
    struct drm_debugfs_entry *entry = m->private;
    struct drm_device *dev = entry->dev;
    struct v3d_dev *v3d = to_v3d_dev(dev);
    int i, core;

    // HUB 레지스터 출력
    for (i = 0; i < ARRAY_SIZE(v3d_hub_reg_defs); i++) {
        const struct v3d_reg_def *def = &v3d_hub_reg_defs[i];

        // 버전 호환성 확인
        if (v3d->ver >= def->min_ver && v3d->ver <= def->max_ver) {
            seq_printf(m, "%s (0x%04x): 0x%08x\n",
                      def->name, def->reg, V3D_READ(def->reg));
        }
    }

    // GCA 레지스터 출력 (V3D 3.3만 해당)
    for (i = 0; i < ARRAY_SIZE(v3d_gca_reg_defs); i++) {
        const struct v3d_reg_def *def = &v3d_gca_reg_defs[i];

        if (v3d->ver >= def->min_ver && v3d->ver <= def->max_ver) {
            seq_printf(m, "%s (0x%04x): 0x%08x\n",
                      def->name, def->reg, V3D_GCA_READ(def->reg));
        }
    }

    // 코어별 레지스터 출력
    for (core = 0; core < v3d->cores; core++) {
        for (i = 0; i < ARRAY_SIZE(v3d_core_reg_defs); i++) {
            const struct v3d_reg_def *def = &v3d_core_reg_defs[i];

            if (v3d->ver >= def->min_ver && v3d->ver <= def->max_ver) {
                seq_printf(m, "core %d %s (0x%04x): 0x%08x\n",
                          core, def->name, def->reg,
                          V3D_CORE_READ(core, def->reg));
            }
        }

        // CSD 레지스터 (V3D 4.1+)
        for (i = 0; i < ARRAY_SIZE(v3d_csd_reg_defs); i++) {
            const struct v3d_reg_def *def = &v3d_csd_reg_defs[i];

            if (v3d->ver >= def->min_ver && v3d->ver <= def->max_ver) {
                seq_printf(m, "core %d %s (0x%04x): 0x%08x\n",
                          core, def->name, def->reg,
                          V3D_CORE_READ(core, def->reg));
            }
        }
    }

    return 0;
}
```

**실시간 하드웨어 상태**:
- **버전별 필터링**: 하드웨어 버전에 따른 선택적 레지스터 표시
- **코어별 상태**: 멀티코어 GPU의 개별 코어 상태 추적
- **즉시 읽기**: 현재 하드웨어 상태의 실시간 캡처
- **표준 포맷**: 레지스터명(오프셋): 값 형식으로 일관된 출력

### 3. 주요 레지스터 카테고리

```c
static const struct v3d_reg_def v3d_core_reg_defs[] = {
    // 제어 및 식별 레지스터
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CTL_IDENT0),      // 코어 식별 0
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CTL_IDENT1),      // 코어 식별 1
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CTL_IDENT2),      // 코어 식별 2
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CTL_MISCCFG),     // 기타 설정
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CTL_INT_STS),     // 인터럽트 상태
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CTL_INT_MSK_STS), // 인터럽트 마스크

    // 명령어 리스트 엔진 레지스터
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CLE_CT0CS),       // 비닝 제어 상태
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CLE_CT0CA),       // 비닝 현재 주소
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CLE_CT0EA),       // 비닝 끝 주소
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CLE_CT1CS),       // 렌더링 제어 상태
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CLE_CT1CA),       // 렌더링 현재 주소
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_CLE_CT1EA),       // 렌더링 끝 주소

    // 프리미티브 타일 비닝 레지스터
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_PTB_BPCA),        // 비닝 풀 현재 주소
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_PTB_BPCS),        // 비닝 풀 제어 상태

    // 오류 및 디버그 레지스터
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_ERR_FDBGO),       // 오류 디버그 출력
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_ERR_FDBGB),       // 오류 디버그 버스
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_ERR_FDBGS),       // 오류 디버그 상태
    REGDEF(V3D_GEN_33, V3D_GEN_71, V3D_ERR_STAT),        // 오류 상태
};
```

**레지스터 기능별 분류**:
- **식별 레지스터**: 하드웨어 버전, 기능, 리소스 정보
- **제어 레지스터**: 엔진 활성화, 설정, 모드 제어
- **상태 레지스터**: 현재 실행 상태, 진행률, 오류 상황
- **주소 레지스터**: 명령어 리스트, 버퍼 주소 추적

## 하드웨어 식별 및 능력 보고

### 1. 시스템 식별 정보

```c
static int v3d_v3d_debugfs_ident(struct seq_file *m, void *unused)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);
    u32 ident0, ident1, ident2, ident3, cores;

    // HUB 식별 레지스터 읽기
    ident0 = V3D_READ(V3D_HUB_IDENT0);
    ident1 = V3D_READ(V3D_HUB_IDENT1);
    ident2 = V3D_READ(V3D_HUB_IDENT2);
    ident3 = V3D_READ(V3D_HUB_IDENT3);
    cores = V3D_GET_FIELD(ident1, V3D_HUB_IDENT1_NCORES);

    // 하드웨어 리비전 정보
    seq_printf(m, "Revision:   %d.%d.%d.%d\n",
               V3D_GET_FIELD(ident1, V3D_HUB_IDENT1_TVER),    // 기술 버전
               V3D_GET_FIELD(ident1, V3D_HUB_IDENT1_REV),     // 리비전
               V3D_GET_FIELD(ident3, V3D_HUB_IDENT3_IPREV),   // IP 리비전
               V3D_GET_FIELD(ident3, V3D_HUB_IDENT3_IPIDX));  // IP 인덱스

    // 하드웨어 기능 지원 여부
    seq_printf(m, "MMU:        %s\n",
               str_yes_no(ident2 & V3D_HUB_IDENT2_WITH_MMU));
    seq_printf(m, "TFU:        %s\n",
               str_yes_no(ident1 & V3D_HUB_IDENT1_WITH_TFU));
    if (v3d->ver <= V3D_GEN_42) {
        seq_printf(m, "TSY:        %s\n",
                   str_yes_no(ident1 & V3D_HUB_IDENT1_WITH_TSY));
    }
    seq_printf(m, "MSO:        %s\n",
               str_yes_no(ident1 & V3D_HUB_IDENT1_WITH_MSO));
    seq_printf(m, "L3C:        %s (%dkb)\n",
               str_yes_no(ident1 & V3D_HUB_IDENT1_WITH_L3C),
               V3D_GET_FIELD(ident2, V3D_HUB_IDENT2_L3C_NKB));

    // 코어별 세부 정보
    for (core = 0; core < cores; core++) {
        u32 nslc, ntmu, qups;

        ident0 = V3D_CORE_READ(core, V3D_CTL_IDENT0);
        ident1 = V3D_CORE_READ(core, V3D_CTL_IDENT1);
        ident2 = V3D_CORE_READ(core, V3D_CTL_IDENT2);

        nslc = V3D_GET_FIELD(ident1, V3D_IDENT1_NSLC);  // 슬라이스 수
        ntmu = V3D_GET_FIELD(ident1, V3D_IDENT1_NTMU);  // TMU 수 (슬라이스당)
        qups = V3D_GET_FIELD(ident1, V3D_IDENT1_QUPS);  // QPU 수 (슬라이스당)

        seq_printf(m, "Core %d:\n", core);
        seq_printf(m, "  Revision:     %d.%d\n",
                   V3D_GET_FIELD(ident0, V3D_IDENT0_VER),
                   V3D_GET_FIELD(ident1, V3D_IDENT1_REV));
        seq_printf(m, "  Slices:       %d\n", nslc);
        seq_printf(m, "  TMUs:         %d\n", nslc * ntmu);     // 총 TMU 수
        seq_printf(m, "  QPUs:         %d\n", nslc * qups);     // 총 QPU 수
        seq_printf(m, "  Semaphores:   %d\n",
                   V3D_GET_FIELD(ident1, V3D_IDENT1_NSEM));
    }

    return 0;
}
```

**출력 예시**:
```
Revision:   4.2.14.0
MMU:        yes
TFU:        yes
TSY:        yes
MSO:        yes
L3C:        yes (512kb)
Core 0:
  Revision:     4.2
  Slices:       1
  TMUs:         2
  QPUs:         16
  Semaphores:   16
```

**하드웨어 능력 정보**:
- **MMU**: 4GB 가상 주소 공간 지원
- **TFU**: 텍스처 포맷팅 유닛 지원
- **TSY**: 타일 동기화 유닛 (V3D 4.2까지)
- **MSO**: 멀티샘플 출력 지원
- **L3C**: 레벨 3 캐시 크기
- **슬라이스/TMU/QPU**: 병렬 처리 능력

## 실시간 성능 측정

### 1. GPU 클록 측정

```c
static int v3d_measure_clock(struct seq_file *m, void *unused)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);
    uint32_t cycles;
    int core = 0;
    int measure_ms = 1000;  // 1초간 측정

    // V3D 4.1+ 성능 카운터 사용
    if (v3d->ver >= V3D_GEN_41) {
        int cycle_count_reg = V3D_PCTR_CYCLE_COUNT(v3d->ver);

        // 사이클 카운터를 첫 번째 성능 카운터로 설정
        V3D_CORE_WRITE(core, V3D_V4_PCTR_0_SRC_0_3,
                       V3D_SET_FIELD_VER(cycle_count_reg, V3D_PCTR_S0, v3d->ver));
        V3D_CORE_WRITE(core, V3D_V4_PCTR_0_CLR, 1);    // 카운터 클리어
        V3D_CORE_WRITE(core, V3D_V4_PCTR_0_EN, 1);     // 카운터 활성화
    } else {
        // V3D 3.x 레거시 인터페이스
        V3D_CORE_WRITE(core, V3D_V3_PCTR_0_PCTRS0, V3D_PCTR_CYCLE_COUNT(v3d->ver));
        V3D_CORE_WRITE(core, V3D_V3_PCTR_0_CLR, 1);
        V3D_CORE_WRITE(core, V3D_V3_PCTR_0_EN,
                       V3D_V3_PCTR_0_EN_ENABLE | 1);
    }

    msleep(measure_ms);  // 지정된 시간 대기

    // 사이클 수 읽기
    cycles = V3D_CORE_READ(core, V3D_PCTR_0_PCTR0);

    // 주파수 계산 및 출력
    seq_printf(m, "cycles: %d (%d.%d Mhz)\n",
               cycles,
               cycles / (measure_ms * 1000),        // MHz 정수부
               (cycles / (measure_ms * 100)) % 10); // MHz 소수부

    return 0;
}
```

**실시간 클록 측정**:
- **정확한 측정**: 1초간 하드웨어 사이클 카운트
- **버전 호환성**: V3D 3.x와 4.x+ 인터페이스 차이 처리
- **DVFS 상태**: 현재 동적 전압/주파수 스케일링 상태 확인
- **클록 게이팅**: GPU 유휴 시 클록 게이팅 효과 측정

### 2. 메모리 관리 상태

```c
static int v3d_debugfs_mm(struct seq_file *m, void *unused)
{
    struct drm_printer p = drm_seq_file_printer(m);
    struct v3d_dev *v3d = to_v3d_dev(dev);

    // MMU 가상주소 공간 상태 출력
    spin_lock(&v3d->mm_lock);
    drm_mm_print(&v3d->mm, &p);
    spin_unlock(&v3d->mm_lock);

    return 0;
}
```

**메모리 상태 정보**:
- **할당된 영역**: 현재 사용 중인 가상주소 범위
- **빈 공간**: 할당 가능한 가상주소 공간
- **단편화 상태**: 메모리 단편화 정도 및 영향
- **큰 할당**: 대용량 버퍼 할당 현황

### 3. 버퍼 객체 통계

```c
static int v3d_debugfs_bo_stats(struct seq_file *m, void *unused)
{
    struct v3d_dev *v3d = to_v3d_dev(dev);

    mutex_lock(&v3d->bo_lock);
    seq_printf(m, "allocated bos:          %d\n",
               v3d->bo_stats.num_allocated);
    seq_printf(m, "allocated bo size (kb): %ld\n",
               (long)v3d->bo_stats.pages_allocated << (V3D_MMU_PAGE_SHIFT - 10));
    mutex_unlock(&v3d->bo_lock);

    return 0;
}
```

**메모리 사용률**:
- **할당된 BO 수**: 현재 활성 버퍼 객체 개수
- **메모리 사용량**: KB 단위 총 메모리 사용량
- **메모리 누수**: 비정상적인 메모리 증가 감지
- **시스템 압박**: 메모리 부족 상황 분석

## 디버깅 인터페이스 등록

### 1. debugfs 파일 정의

```c
static const struct drm_debugfs_info v3d_debugfs_list[] = {
    {"v3d_ident", v3d_v3d_debugfs_ident, 0},      // 하드웨어 식별 정보
    {"v3d_regs", v3d_v3d_debugfs_regs, 0},        // 레지스터 덤프
    {"measure_clock", v3d_measure_clock, 0},       // 클록 측정
    {"bo_stats", v3d_debugfs_bo_stats, 0},        // 버퍼 객체 통계
    {"v3d_mm", v3d_debugfs_mm, 0},               // MMU 메모리 관리
};

void v3d_debugfs_init(struct drm_minor *minor)
{
    drm_debugfs_add_files(minor->dev, v3d_debugfs_list,
                         ARRAY_SIZE(v3d_debugfs_list));
}
```

### 2. 파일 시스템 접근

```bash
# debugfs 마운트 (보통 자동으로 마운트됨)
mount -t debugfs none /sys/kernel/debug

# V3D 디버그 정보 접근
cd /sys/kernel/debug/dri/0/

# 하드웨어 식별 정보
cat v3d_ident

# 레지스터 상태
cat v3d_regs

# 실시간 클록 측정
cat measure_clock

# 버퍼 객체 통계
cat bo_stats

# MMU 메모리 상태
cat v3d_mm
```

### 3. 디버깅 워크플로우

**일반적인 디버깅 절차**:
1. **하드웨어 확인**: `v3d_ident`로 정확한 하드웨어 버전 및 기능 확인
2. **상태 점검**: `v3d_regs`로 현재 하드웨어 상태 및 오류 확인
3. **성능 측정**: `measure_clock`으로 클록 상태 및 성능 확인
4. **메모리 분석**: `bo_stats`와 `v3d_mm`으로 메모리 사용 상태 분석
5. **문제 격리**: 특정 레지스터 값과 알려진 문제 패턴 비교

**오류 진단 예시**:
```bash
# GPU 행 의심 시
echo "=== GPU Hang Analysis ==="
echo "Current time: $(date)"
echo "=== Hardware Status ==="
cat /sys/kernel/debug/dri/0/v3d_regs | grep -E "(CT[01]CS|ERR_STAT|INT_STS)"
echo "=== Memory Status ==="
cat /sys/kernel/debug/dri/0/bo_stats
echo "=== Clock Status ==="
cat /sys/kernel/debug/dri/0/measure_clock
```

## 성능 분석 활용

### 1. 벤치마크 모니터링

```bash
# 벤치마크 실행 전후 상태 비교
cat /sys/kernel/debug/dri/0/bo_stats > before_stats
./gpu_benchmark
cat /sys/kernel/debug/dri/0/bo_stats > after_stats
diff before_stats after_stats
```

### 2. 메모리 누수 감지

```bash
# 주기적 메모리 모니터링
while true; do
    echo "$(date): $(cat /sys/kernel/debug/dri/0/bo_stats)"
    sleep 10
done
```

### 3. 클록 스케일링 분석

```bash
# DVFS 동작 확인
for i in {1..10}; do
    echo "Measurement $i: $(cat /sys/kernel/debug/dri/0/measure_clock)"
    sleep 1
done
```

## 요약

`v3d_debugfs.c`는 V3D GPU의 완전한 디버깅 및 모니터링 인터페이스를 제공하는 필수적인 도구입니다. 하드웨어 버전별 호환성을 유지하면서도 모든 주요 하드웨어 블록의 상태를 실시간으로 추적할 수 있으며, 개발자와 시스템 관리자가 GPU 성능을 분석하고 문제를 진단할 수 있는 종합적인 정보를 제공합니다. 특히 버전별 레지스터 지원과 실시간 성능 측정 기능을 통해 다양한 V3D 하드웨어에서 일관된 디버깅 경험을 제공합니다.