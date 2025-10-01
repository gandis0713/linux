# v3d_sysfs.c - V3D GPU 시스템 통계 인터페이스

## 파일 개요

`v3d_sysfs.c`는 V3D GPU의 실시간 성능 통계를 표준 리눅스 sysfs 인터페이스를 통해 제공합니다. 큐별 작업 통계, 실행 시간, 활성 비율 등을 실시간으로 모니터링할 수 있는 시스템 레벨 인터페이스를 구현하여, 시스템 관리자와 모니터링 도구가 GPU 성능을 추적할 수 있게 합니다.

## sysfs 통계 시스템

### 1. GPU 통계 출력 구현

```c
static ssize_t
gpu_stats_show(struct device *dev, struct device_attribute *attr, char *buf)
{
    struct drm_device *drm = dev_get_drvdata(dev);
    struct v3d_dev *v3d = to_v3d_dev(drm);
    enum v3d_queue queue;
    u64 timestamp = local_clock();  // 현재 시간 (나노초)
    ssize_t len = 0;

    // 헤더 출력
    len += sysfs_emit(buf, "queue\ttimestamp\tjobs\truntime\n");

    // 각 큐별 통계 출력
    for (queue = 0; queue < V3D_MAX_QUEUES; queue++) {
        struct v3d_stats *stats = &v3d->queue[queue].stats;
        u64 active_runtime, jobs_completed;

        // 현재 시점의 통계 계산
        v3d_get_stats(stats, timestamp, &active_runtime, &jobs_completed);

        // 큐 이름, 타임스탬프, 작업 수, 런타임(나노초) 출력
        len += sysfs_emit_at(buf, len, "%s\t%llu\t%llu\t%llu\n",
                            v3d_queue_to_string(queue),
                            timestamp, jobs_completed, active_runtime);
    }

    return len;
}
static DEVICE_ATTR_RO(gpu_stats);  // 읽기 전용 디바이스 속성
```

**출력 형식**:
```
queue       timestamp       jobs    runtime
bin         239043069420    22620   17438164056
render      239043069420    22619   27284814161
tfu         239043069420    8763    394592566
csd         239043069420    3168    10787905530
cache_clean 239043069420    6127    237375940
```

**데이터 의미**:
- **queue**: 하드웨어 큐 이름 (bin, render, tfu, csd, cache_clean)
- **timestamp**: 측정 시점 (나노초 단위 시스템 클록)
- **jobs**: 해당 큐에서 완료된 총 작업 수
- **runtime**: 해당 큐가 활성 상태였던 총 시간 (나노초)

### 2. 큐별 통계 수집

```c
// v3d_drv.h에서 정의된 통계 구조체 활용
struct v3d_stats {
    u64 start_ns;           // 현재 작업 시작 시간
    u64 enabled_ns;         // 누적 활성 시간
    u64 jobs_completed;     // 완료된 작업 수
    seqcount_t lock;        // 원자적 읽기를 위한 시퀀스 락
};
```

**통계 업데이트 지점**:
- **작업 시작**: `v3d_job_start_stats()`에서 시작 시간 기록
- **작업 완료**: `v3d_job_update_stats()`에서 실행 시간 누적
- **통계 읽기**: `v3d_get_stats()`에서 원자적 읽기

### 3. 실시간 통계 계산

```c
// v3d_drv.c에서 구현된 통계 읽기 함수
void v3d_get_stats(const struct v3d_stats *stats, u64 timestamp,
                   u64 *active_runtime, u64 *jobs_completed)
{
    unsigned int seq;
    u64 enabled_ns, start_ns;

    do {
        seq = read_seqcount_begin(&stats->lock);
        enabled_ns = stats->enabled_ns;
        start_ns = stats->start_ns;
        *jobs_completed = stats->jobs_completed;
    } while (read_seqcount_retry(&stats->lock, seq));

    // 현재 실행 중인 작업의 시간도 포함
    if (start_ns) {
        *active_runtime = enabled_ns + (timestamp - start_ns);
    } else {
        *active_runtime = enabled_ns;
    }
}
```

**원자적 읽기 보장**:
- **시퀀스 락**: 쓰기 중간에 읽기가 발생해도 일관성 보장
- **현재 작업 포함**: 실행 중인 작업의 부분 시간도 런타임에 포함
- **높은 정밀도**: 나노초 단위 정확도로 미세한 성능 변화 감지

## 시스템 통합

### 1. sysfs 속성 그룹 등록

```c
static struct attribute *v3d_sysfs_entries[] = {
    &dev_attr_gpu_stats.attr,
    NULL,
};

static struct attribute_group v3d_sysfs_attr_group = {
    .attrs = v3d_sysfs_entries,
};

int v3d_sysfs_init(struct device *dev)
{
    return sysfs_create_group(&dev->kobj, &v3d_sysfs_attr_group);
}

void v3d_sysfs_destroy(struct device *dev)
{
    return sysfs_remove_group(&dev->kobj, &v3d_sysfs_attr_group);
}
```

**파일 시스템 경로**:
```bash
# PCI 디바이스의 경우
/sys/class/drm/card0/device/gpu_stats

# 플랫폼 디바이스의 경우
/sys/devices/platform/v3d/gpu_stats

# 또는 직접 디바이스 경로
/sys/devices/platform/soc/v3d/gpu_stats
```

### 2. 드라이버 생명주기 통합

```c
// v3d_drv.c에서 호출
static int v3d_platform_drm_probe(struct platform_device *pdev)
{
    // ... 드라이버 초기화 ...

    ret = v3d_sysfs_init(&pdev->dev);
    if (ret)
        goto sysfs_fail;

    // ... 나머지 초기화 ...
}

static int v3d_platform_drm_remove(struct platform_device *pdev)
{
    // ... 드라이버 정리 ...

    v3d_sysfs_destroy(&pdev->dev);

    // ... 나머지 정리 ...
}
```

**자동 관리**:
- **드라이버 로드**: sysfs 파일 자동 생성
- **드라이버 언로드**: sysfs 파일 자동 제거
- **권한 관리**: 읽기 전용 속성으로 안전성 보장

## 모니터링 활용

### 1. 실시간 모니터링

```bash
# 1초마다 GPU 통계 출력
watch -n 1 cat /sys/class/drm/card0/device/gpu_stats

# 특정 큐만 모니터링
watch -n 1 "cat /sys/class/drm/card0/device/gpu_stats | grep render"

# 활용률 계산 (간단한 스크립트)
#!/bin/bash
while true; do
    stats=$(cat /sys/class/drm/card0/device/gpu_stats)
    timestamp=$(echo "$stats" | awk 'NR==2 {print $2}')

    # 이전 측정값과 비교하여 활용률 계산
    if [ -n "$prev_timestamp" ]; then
        time_diff=$((timestamp - prev_timestamp))

        echo "$stats" | awk -v time_diff="$time_diff" '
        NR>1 {
            runtime_diff = $4 - prev_runtime[$1]
            utilization = (runtime_diff / time_diff) * 100
            printf "%s: %.1f%%\n", $1, utilization
            prev_runtime[$1] = $4
        }'
    fi

    prev_timestamp=$timestamp
    sleep 1
done
```

### 2. 시스템 도구 연동

```bash
# collectd 설정 예시
<Plugin exec>
    Exec "collectd:collectd" "/usr/local/bin/v3d_stats_collector"
</Plugin>

# v3d_stats_collector 스크립트
#!/bin/bash
HOSTNAME="${COLLECTD_HOSTNAME:-localhost}"
INTERVAL="${COLLECTD_INTERVAL:-1}"

while sleep "$INTERVAL"; do
    timestamp=$(date +%s)

    cat /sys/class/drm/card0/device/gpu_stats | awk -v host="$HOSTNAME" -v ts="$timestamp" '
    NR>1 {
        printf "PUTVAL %s/v3d/jobs-%s interval=%s %s:%s\n", host, $1, ENVIRON["INTERVAL"], ts, $3
        printf "PUTVAL %s/v3d/runtime-%s interval=%s %s:%s\n", host, $1, ENVIRON["INTERVAL"], ts, $4
    }'
done
```

### 3. 성능 분석 도구

```python
#!/usr/bin/env python3
import time
import re

class V3DMonitor:
    def __init__(self):
        self.stats_file = "/sys/class/drm/card0/device/gpu_stats"
        self.prev_stats = {}

    def read_stats(self):
        stats = {}
        with open(self.stats_file, 'r') as f:
            lines = f.readlines()

        timestamp = None
        for line in lines[1:]:  # 헤더 스킵
            parts = line.strip().split('\t')
            if len(parts) == 4:
                queue, ts, jobs, runtime = parts
                timestamp = int(ts)
                stats[queue] = {
                    'jobs': int(jobs),
                    'runtime': int(runtime)
                }

        return timestamp, stats

    def calculate_utilization(self, current_ts, current_stats):
        if not self.prev_stats:
            self.prev_stats = (current_ts, current_stats)
            return {}

        prev_ts, prev_stats = self.prev_stats
        time_diff = current_ts - prev_ts

        utilization = {}
        for queue in current_stats:
            if queue in prev_stats:
                runtime_diff = current_stats[queue]['runtime'] - prev_stats[queue]['runtime']
                jobs_diff = current_stats[queue]['jobs'] - prev_stats[queue]['jobs']

                util_percent = (runtime_diff / time_diff) * 100 if time_diff > 0 else 0
                jobs_per_sec = jobs_diff / (time_diff / 1e9) if time_diff > 0 else 0

                utilization[queue] = {
                    'utilization': util_percent,
                    'jobs_per_sec': jobs_per_sec
                }

        self.prev_stats = (current_ts, current_stats)
        return utilization

    def monitor(self, interval=1):
        while True:
            ts, stats = self.read_stats()
            util = self.calculate_utilization(ts, stats)

            if util:
                print(f"GPU Utilization at {time.ctime(ts/1e9)}")
                for queue, data in util.items():
                    print(f"  {queue:12}: {data['utilization']:6.1f}% ({data['jobs_per_sec']:6.1f} jobs/s)")
                print()

            time.sleep(interval)

if __name__ == "__main__":
    monitor = V3DMonitor()
    monitor.monitor()
```

## 성능 지표 해석

### 1. 큐별 활용률 분석

```
일반적인 3D 렌더링 워크로드:
- bin: 15-25% (지오메트리 복잡도에 따라)
- render: 60-80% (픽셀 처리량이 주 병목)
- tfu: 5-10% (텍스처 변환 가끔 사용)
- csd: 0-5% (컴퓨트 셰이더 선택적 사용)
- cache_clean: 1-3% (작업 간 정리)

컴퓨트 위주 워크로드:
- bin: 0-5% (3D 파이프라인 거의 미사용)
- render: 0-5%
- tfu: 0-2%
- csd: 70-90% (컴퓨트 셰이더가 주 작업)
- cache_clean: 5-10% (CSD 후 캐시 정리)
```

### 2. 병목 지점 식별

```bash
# 특정 큐의 활용률이 100%에 가까운 경우
if [ render_utilization > 95% ]; then
    echo "픽셀 처리 병목 - 해상도 감소 또는 셰이더 최적화 필요"
fi

if [ bin_utilization > 90% ]; then
    echo "지오메트리 병목 - 폴리곤 수 감소 또는 LOD 시스템 필요"
fi

if [ csd_utilization > 95% ]; then
    echo "컴퓨트 병목 - 워크그룹 크기 최적화 또는 알고리즘 개선 필요"
fi
```

### 3. 시스템 건강도 모니터링

```bash
# 비정상적인 패턴 감지
#!/bin/bash

check_gpu_health() {
    stats=$(cat /sys/class/drm/card0/device/gpu_stats)

    # 모든 큐가 0% 활용률인 경우 (GPU 유휴 또는 행)
    if echo "$stats" | awk 'NR>1 && $4>0 {found=1} END {exit !found}'; then
        echo "WARNING: GPU appears to be hung or idle"
    fi

    # 특정 큐만 과도하게 활성화된 경우
    total_runtime=$(echo "$stats" | awk 'NR>1 {sum+=$4} END {print sum}')
    echo "$stats" | awk -v total="$total_runtime" '
    NR>1 {
        if (total > 0 && $4/total > 0.8) {
            printf "WARNING: Queue %s consuming %.1f%% of total GPU time\n", $1, ($4/total)*100
        }
    }'
}

# 주기적 건강도 체크
while true; do
    check_gpu_health
    sleep 60
done
```

## 디버깅 및 문제 해결

### 1. 통계 일관성 검증

```bash
# 통계값이 단조 증가하는지 확인
check_monotonic() {
    prev_stats=$(cat /sys/class/drm/card0/device/gpu_stats)
    sleep 5
    curr_stats=$(cat /sys/class/drm/card0/device/gpu_stats)

    paste <(echo "$prev_stats") <(echo "$curr_stats") | awk '
    NR>1 {
        if ($3 > $7 || $4 > $8) {
            printf "ERROR: Non-monotonic stats for %s\n", $1
        }
    }'
}
```

### 2. 성능 이상 감지

```bash
# 급격한 성능 변화 감지
monitor_performance_changes() {
    baseline=$(cat /sys/class/drm/card0/device/gpu_stats)

    while true; do
        sleep 10
        current=$(cat /sys/class/drm/card0/device/gpu_stats)

        # 작업 완료율 급격한 변화 확인
        paste <(echo "$baseline") <(echo "$current") | awk '
        NR>1 {
            jobs_diff = $7 - $3
            if (jobs_diff < 0) {
                printf "WARNING: Job count decreased for %s\n", $1
            }
        }'

        baseline="$current"
    done
}
```

## 요약

`v3d_sysfs.c`는 V3D GPU의 성능을 실시간으로 모니터링할 수 있는 표준 리눅스 인터페이스를 제공합니다. sysfs를 통해 큐별 작업 통계와 실행 시간을 나노초 정밀도로 추적할 수 있으며, 시스템 관리 도구와 모니터링 시스템과의 완벽한 통합을 지원합니다. 이를 통해 GPU 성능 병목 지점을 식별하고, 시스템 건강도를 모니터링하며, 성능 최적화를 위한 데이터 기반 의사결정을 할 수 있습니다.