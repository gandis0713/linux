# v3d_trace_points.c - V3D GPU 트레이싱 시스템

## 파일 개요

`v3d_trace_points.c`는 V3D GPU 드라이버의 트레이스 포인트(trace points)를 활성화하는 핵심 파일입니다. 리눅스 커널의 ftrace 프레임워크와 통합되어 GPU 작업의 실시간 추적, 성능 분석, 디버깅을 위한 상세한 이벤트 로깅을 제공합니다.

## 트레이스 시스템 아키텍처

### 1. 트레이스 포인트 활성화

```c
#ifndef __CHECKER__
#define CREATE_TRACE_POINTS
#include "v3d_trace.h"
#endif
```

**핵심 매크로**:
- **CREATE_TRACE_POINTS**: 트레이스 포인트의 실제 구현체 생성
- **v3d_trace.h**: 모든 V3D 트레이스 이벤트 정의 포함
- **__CHECKER__ 제외**: sparse 정적 분석 도구 실행 시 제외

### 2. 트레이스 포인트 구조

```c
// v3d_trace.h에서 정의되는 주요 트레이스 이벤트들

// 작업 제출 추적
TRACE_EVENT(v3d_submit_cl_ioctl,
    TP_PROTO(struct drm_device *dev, u32 ct1qba, u32 ct1qea),
    TP_ARGS(dev, ct1qba, ct1qea),
    TP_STRUCT__entry(
        __field(u32, dev)
        __field(u32, ct1qba)
        __field(u32, ct1qea)
    ),
    TP_fast_assign(
        __entry->dev = dev->primary->index;
        __entry->ct1qba = ct1qba;
        __entry->ct1qea = ct1qea;
    ),
    TP_printk("dev=%u, RCL 0x%08x..0x%08x",
              __entry->dev, __entry->ct1qba, __entry->ct1qea)
);

// TFU 작업 추적
TRACE_EVENT(v3d_submit_tfu_ioctl,
    TP_PROTO(struct drm_device *dev, u32 iia),
    TP_ARGS(dev, iia),
    TP_STRUCT__entry(
        __field(u32, dev)
        __field(u32, iia)
    ),
    TP_fast_assign(
        __entry->dev = dev->primary->index;
        __entry->iia = iia;
    ),
    TP_printk("dev=%u, IIA 0x%08x", __entry->dev, __entry->iia)
);

// CSD 작업 추적
TRACE_EVENT(v3d_submit_csd_ioctl,
    TP_PROTO(struct drm_device *dev, u32 cfg5, u32 cfg6),
    TP_ARGS(dev, cfg5, cfg6),
    TP_STRUCT__entry(
        __field(u32, dev)
        __field(u32, cfg5)
        __field(u32, cfg6)
    ),
    TP_fast_assign(
        __entry->dev = dev->primary->index;
        __entry->cfg5 = cfg5;
        __entry->cfg6 = cfg6;
    ),
    TP_printk("dev=%u, CFG5/6 0x%08x 0x%08x",
              __entry->dev, __entry->cfg5, __entry->cfg6)
);
```

## 주요 트레이스 이벤트

### 1. 작업 제출 이벤트

```c
// v3d_submit.c에서 호출되는 트레이스 포인트들

// 3D 렌더링 작업 제출
trace_v3d_submit_cl_ioctl(&v3d->drm, args->rcl_start, args->rcl_end);

// TFU 작업 제출
trace_v3d_submit_tfu_ioctl(&v3d->drm, args->iia);

// 컴퓨트 셰이더 작업 제출
trace_v3d_submit_csd_ioctl(&v3d->drm, args->cfg[5], args->cfg[6]);

// CPU 작업 제출
trace_v3d_submit_cpu_ioctl(&v3d->drm, cpu_job->job_type);
```

**추적 정보**:
- **디바이스 인덱스**: 멀티 GPU 환경에서 GPU 구분
- **명령어 리스트 주소**: BCL/RCL 시작 및 끝 주소
- **TFU 매개변수**: 입력 이미지 주소 등 TFU 설정
- **CSD 설정**: 워크그룹 크기 및 배치 설정
- **CPU 작업 타입**: 간접 디스패치, 쿼리 등 CPU 작업 종류

### 2. 하드웨어 이벤트 추적

```c
// v3d_sched.c에서 호출되는 스케줄링 이벤트

// 명령어 리스트 제출
trace_v3d_submit_cl(dev, false, to_v3d_fence(fence)->seqno,
                    job->start, job->end);

// CPU 작업 시작/종료
trace_v3d_cpu_job_begin(&v3d->drm, job->job_type);
trace_v3d_cpu_job_end(&v3d->drm, job->job_type);
```

### 3. 인터럽트 및 완료 이벤트

```c
// v3d_irq.c에서 호출되는 하드웨어 이벤트

// 하드웨어 인터럽트 발생
trace_v3d_int(dev, intsts);

// 작업 완료
trace_v3d_job_complete(dev, queue, fence->seqno);

// MMU 위반
trace_v3d_mmu_violation(dev, v3d_mmu_vio_addr, v3d_mmu_vio_id);
```

## ftrace 시스템 통합

### 1. 트레이스 활성화

```bash
# V3D 트레이스 이벤트 확인
ls /sys/kernel/tracing/events/v3d/
# v3d_submit_cl_ioctl/  v3d_submit_tfu_ioctl/  v3d_submit_csd_ioctl/
# v3d_cpu_job_begin/    v3d_cpu_job_end/       v3d_int/

# 모든 V3D 이벤트 활성화
echo 1 > /sys/kernel/tracing/events/v3d/enable

# 특정 이벤트만 활성화
echo 1 > /sys/kernel/tracing/events/v3d/v3d_submit_cl_ioctl/enable

# 트레이스 버퍼 크기 조정
echo 32768 > /sys/kernel/tracing/buffer_size_kb

# 실시간 트레이스 출력
cat /sys/kernel/tracing/trace_pipe
```

### 2. 트레이스 출력 예시

```
# tracer: nop
#
# entries-in-buffer/entries-written: 245/245   #P:4
#
#                              _-----=> irqs-off
#                             / _----=> need-resched
#                            | / _---=> hardirq/softirq
#                            || / _--=> preempt-depth
#                            ||| /     delay
#           TASK-PID   CPU#  ||||    TIMESTAMP  FUNCTION
#              | |       |   ||||       |         |
     glmark2-es2-1234  [001] ....  1234.567890: v3d_submit_cl_ioctl: dev=0, RCL 0x12345000..0x12345100
     glmark2-es2-1234  [001] ....  1234.567895: v3d_submit_cl: dev=0, is_render=1, seqno=42, CL 0x12345000..0x12345100
           <idle>-0     [002] d.h.  1234.567920: v3d_int: dev=0, intsts=0x00000001
           <idle>-0     [002] d.h.  1234.567925: v3d_job_complete: dev=0, queue=1, seqno=42

     compute_app-5678  [003] ....  1234.568000: v3d_submit_csd_ioctl: dev=0, CFG5/6 0x00001000 0x00000100
     compute_app-5678  [003] ....  1234.568005: v3d_cpu_job_begin: dev=0, job_type=2
     compute_app-5678  [003] ....  1234.568010: v3d_cpu_job_end: dev=0, job_type=2
           <idle>-0     [002] d.h.  1234.568050: v3d_int: dev=0, intsts=0x00000008
```

### 3. 필터링 및 분석

```bash
# 특정 프로세스만 추적
echo "comm == \"glmark2-es2\"" > /sys/kernel/tracing/events/v3d/filter

# 특정 디바이스만 추적
echo "dev == 0" > /sys/kernel/tracing/events/v3d/filter

# 렌더링 작업만 추적
grep "submit_cl" /sys/kernel/tracing/trace | grep "is_render=1"

# 타임라인 분석 (작업 제출부터 완료까지)
awk '/v3d_submit_cl_ioctl.*seqno=([0-9]+)/ {
    submit[$1] = $0
}
/v3d_job_complete.*seqno=([0-9]+)/ {
    if ($1 in submit) {
        print "Job", $1, "duration:", $5 - submit_time[$1]
    }
}' /sys/kernel/tracing/trace
```

## 성능 분석 활용

### 1. GPU 활용률 분석

```bash
#!/bin/bash
# GPU 큐별 활용률 분석 스크립트

analyze_gpu_utilization() {
    echo 1 > /sys/kernel/tracing/events/v3d/enable
    timeout 60 cat /sys/kernel/tracing/trace_pipe > gpu_trace.log
    echo 0 > /sys/kernel/tracing/events/v3d/enable

    # 큐별 작업 시간 분석
    awk '
    /v3d_submit_.*_ioctl/ {
        queue = $2
        start_time[queue] = $5
    }
    /v3d_job_complete/ {
        queue = $2
        if (queue in start_time) {
            duration = $5 - start_time[queue]
            total_time[queue] += duration
            job_count[queue]++
        }
    }
    END {
        for (queue in total_time) {
            avg_time = total_time[queue] / job_count[queue]
            printf "Queue %s: %d jobs, avg %.3f ms\n",
                   queue, job_count[queue], avg_time * 1000
        }
    }' gpu_trace.log
}
```

### 2. 병목 지점 식별

```bash
# 작업 제출 간격 분석
analyze_submission_gaps() {
    grep "v3d_submit_.*_ioctl" /sys/kernel/tracing/trace | awk '
    {
        timestamp = $5
        if (prev_timestamp) {
            gap = timestamp - prev_timestamp
            if (gap > 0.01) {  # 10ms 이상 간격
                printf "Large gap: %.3f ms at %s\n", gap * 1000, $0
            }
        }
        prev_timestamp = timestamp
    }'
}

# 인터럽트 지연 분석
analyze_interrupt_latency() {
    awk '
    /v3d_submit_cl:.*seqno=([0-9]+)/ {
        submit_time[$7] = $5
    }
    /v3d_int:/ {
        int_time = $5
    }
    /v3d_job_complete:.*seqno=([0-9]+)/ {
        seqno = $7
        if (seqno in submit_time) {
            latency = int_time - submit_time[seqno]
            printf "Job %s latency: %.3f ms\n", seqno, latency * 1000
        }
    }' /sys/kernel/tracing/trace
}
```

### 3. 메모리 접근 패턴 분석

```bash
# MMU 위반 및 메모리 접근 추적
analyze_memory_access() {
    echo 1 > /sys/kernel/tracing/events/v3d/v3d_mmu_violation/enable

    # MMU 위반 발생 감지
    timeout 30 cat /sys/kernel/tracing/trace_pipe | while read line; do
        if echo "$line" | grep -q "v3d_mmu_violation"; then
            echo "MMU VIOLATION DETECTED: $line"

            # 위반 주소 추출
            vio_addr=$(echo "$line" | sed 's/.*addr=0x\([0-9a-f]*\).*/\1/')
            echo "Violation address: 0x$vio_addr"

            # 현재 메모리 매핑 상태 확인
            cat /sys/kernel/debug/dri/0/v3d_mm
        fi
    done
}
```

## 디버깅 워크플로우

### 1. GPU 행 디버깅

```bash
#!/bin/bash
# GPU 행 발생 시 자동 트레이스 수집

gpu_hang_debug() {
    # 모든 트레이스 이벤트 활성화
    echo 1 > /sys/kernel/tracing/events/v3d/enable
    echo 1 > /sys/kernel/tracing/events/fence/enable

    # 트레이스 시작
    echo > /sys/kernel/tracing/trace

    echo "Monitoring for GPU hang..."

    # 10초간 트레이스 수집
    timeout 10 cat /sys/kernel/tracing/trace_pipe > hang_trace.log &

    # GPU 상태 덤프
    cat /sys/kernel/debug/dri/0/v3d_regs > hang_regs.log
    cat /sys/kernel/debug/dri/0/v3d_mm > hang_mm.log

    wait

    echo "Trace collected. Analyzing..."

    # 마지막 작업들 분석
    tail -50 hang_trace.log | grep "v3d_submit"

    # 완료되지 않은 작업 찾기
    awk '
    /v3d_submit_.*seqno=([0-9]+)/ { pending[$NF] = $0 }
    /v3d_job_complete.*seqno=([0-9]+)/ { delete pending[$NF] }
    END {
        print "Pending jobs:"
        for (seqno in pending) print pending[seqno]
    }' hang_trace.log
}
```

### 2. 성능 회귀 분석

```bash
# 성능 회귀 자동 감지
performance_regression_check() {
    baseline_trace="baseline_trace.log"
    current_trace="current_trace.log"

    # 기준 성능 측정
    collect_performance_baseline() {
        echo 1 > /sys/kernel/tracing/events/v3d/enable
        timeout 60 cat /sys/kernel/tracing/trace_pipe > "$baseline_trace"
        echo 0 > /sys/kernel/tracing/events/v3d/enable
    }

    # 현재 성능 측정
    collect_current_performance() {
        echo 1 > /sys/kernel/tracing/events/v3d/enable
        timeout 60 cat /sys/kernel/tracing/trace_pipe > "$current_trace"
        echo 0 > /sys/kernel/tracing/events/v3d/enable
    }

    # 성능 비교
    compare_performance() {
        baseline_avg=$(awk '/v3d_job_complete/ { count++; total += $5 }
                           END { print total/count }' "$baseline_trace")
        current_avg=$(awk '/v3d_job_complete/ { count++; total += $5 }
                          END { print total/count }' "$current_trace")

        regression=$(echo "$current_avg / $baseline_avg" | bc -l)

        if (( $(echo "$regression > 1.1" | bc -l) )); then
            echo "PERFORMANCE REGRESSION DETECTED: ${regression}x slower"
            return 1
        else
            echo "Performance OK: ${regression}x"
            return 0
        fi
    }
}
```

## 커스텀 트레이스 이벤트

### 1. 사용자 정의 트레이스 포인트

```c
// v3d_trace.h에 추가할 수 있는 커스텀 이벤트

TRACE_EVENT(v3d_cache_flush,
    TP_PROTO(struct drm_device *dev, u32 cache_type, u32 size),
    TP_ARGS(dev, cache_type, size),
    TP_STRUCT__entry(
        __field(u32, dev)
        __field(u32, cache_type)
        __field(u32, size)
    ),
    TP_fast_assign(
        __entry->dev = dev->primary->index;
        __entry->cache_type = cache_type;
        __entry->size = size;
    ),
    TP_printk("dev=%u, cache_type=%u, size=%u",
              __entry->dev, __entry->cache_type, __entry->size)
);

// 코드에서 사용
trace_v3d_cache_flush(&v3d->drm, V3D_L2T_CACHE, cache_size);
```

### 2. 조건부 트레이싱

```c
// 성능에 민감한 경로에서 조건부 트레이싱
if (trace_v3d_detailed_timing_enabled()) {
    u64 start_time = ktime_get_ns();

    // 작업 수행
    perform_gpu_operation();

    u64 end_time = ktime_get_ns();
    trace_v3d_detailed_timing(dev, operation_type, end_time - start_time);
}
```

## 요약

`v3d_trace_points.c`는 V3D GPU 드라이버의 완전한 트레이싱 시스템을 구현하는 핵심 파일입니다. 리눅스 ftrace 프레임워크와의 완벽한 통합을 통해 GPU 작업의 전체 생명주기를 실시간으로 추적할 수 있으며, 성능 분석, 디버깅, 병목 지점 식별에 필수적인 상세 정보를 제공합니다. 이를 통해 개발자는 GPU 드라이버의 동작을 정확히 이해하고 성능 최적화를 수행할 수 있습니다.