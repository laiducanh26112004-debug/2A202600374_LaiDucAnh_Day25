# Day 10 Reliability Report

## 1. Tóm tắt kiến trúc

Mô tả gateway, circuit breaker, chuỗi fallback, và các lớp cache của bạn.
Bao gồm một sơ đồ đơn giản (text/ASCII là được):

```
User Request
    |
    v
[Gateway] ---> [Cache check] ---> HIT? return cached
    |                                 |
    v                                 v MISS
[Circuit Breaker: Primary] -------> Provider A
    |  (OPEN? skip)
    v
[Circuit Breaker: Backup] --------> Provider B
    |  (OPEN? skip)
    v
[Static fallback message]
```

## 2. Cấu hình

| Setting | Value | Reason |
|---|---:|---|
| failure_threshold | TODO | TODO |
| reset_timeout_seconds | TODO | TODO |
| success_threshold | TODO | TODO |
| cache TTL | TODO | TODO |
| similarity_threshold | TODO | TODO |
| load_test requests | TODO | TODO |

## 3. Định nghĩa SLO

Định nghĩa SLO mục tiêu và kiểm tra xem hệ thống có đáp ứng không:

| SLI | SLO target | Actual value | Met? |
|---|---|---|---|
| Availability | >= 99% | TODO | TODO |
| Latency P95 | < 2500 ms | TODO | TODO |
| Fallback success rate | >= 95% | TODO | TODO |
| Cache hit rate | >= 10% | TODO | TODO |
| Recovery time | < 5000 ms | TODO | TODO |

## 4. Số liệu

Sao chép hoặc tóm tắt `reports/metrics.json`.

| Metric | Value |
|---|---:|
| availability | TODO |
| error_rate | TODO |
| latency_p50_ms | TODO |
| latency_p95_ms | TODO |
| latency_p99_ms | TODO |
| fallback_success_rate | TODO |
| cache_hit_rate | TODO |
| estimated_cost_saved | TODO |
| circuit_open_count | TODO |
| recovery_time_ms | TODO |

## 5. So sánh cache

Chạy mô phỏng với cache bật và tắt. Điền cả hai cột:

| Metric | Without cache | With cache | Delta |
|---|---:|---:|---|
| latency_p50_ms | TODO | TODO | TODO |
| latency_p95_ms | TODO | TODO | TODO |
| estimated_cost | TODO | TODO | TODO |
| cache_hit_rate | 0 | TODO | TODO |

## 6. Redis shared cache

Giải thích tại sao shared cache quan trọng cho production:

- Vì sao in-memory cache không đủ cho triển khai đa instance: TODO
- Cách `SharedRedisCache` giải quyết: TODO

### Bằng chứng shared state

Chứng minh hai instance cache riêng có thể thấy cùng dữ liệu:

```
# Paste test output hoặc script output showing shared state
TODO
```

### Redis CLI output

```bash
# docker compose exec redis redis-cli KEYS "rl:cache:*"
TODO
```

### So sánh latency In-memory vs Redis (tùy chọn)

| Metric | In-memory cache | Redis cache | Notes |
|---|---:|---:|---|
| latency_p50_ms | TODO | TODO | |
| latency_p95_ms | TODO | TODO | |

## 7. Chaos scenarios

| Scenario | Expected behavior | Observed behavior | Pass/Fail |
|---|---|---|---|
| primary_timeout_100 | All traffic fallback to backup, circuit opens | TODO | TODO |
| primary_flaky_50 | Circuit oscillates, mix of primary and fallback | TODO | TODO |
| all_healthy | All requests via primary, no circuit opens | TODO | TODO |
| (your own scenario) | TODO | TODO | TODO |

## 8. Phân tích thất bại

Giải thích một điểm yếu còn lại và cách sửa trước production.

- Điều gì vẫn có thể sảy ra?
- Bạn sẽ thay đổi gì? (ví dụ: "Add Redis circuit state", "Move circuit state to Redis for multi-instance")

## 9. Các bước tiếp theo

Liệt kê 2-3 cải tiến cụ thể sẽ thực hiện:

1. TODO
2. TODO
3. TODO