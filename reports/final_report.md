# Day 10 Reliability Report

## 1. Tóm tắt kiến trúc

Gateway định tuyến yêu cầu qua lớp cache trước, sau đó qua circuit breakers cho mỗi nhà cung cấp trong chuỗi fallback.

```
User Request
    |
    v
[Gateway] ---> [Cache check] ---> HIT? return cached
    |                                 |
    v                                 v MISS
[Circuit Breaker: primary] -------> Provider A
    |  (OPEN? skip)
    v
[Circuit Breaker: backup] --------> Provider B
    |  (OPEN? skip)
    v
[Static fallback message]
```

## 2. Cấu hình

| Setting | Value | Reason |
|---|---|---|
| failure_threshold | 3 | Đủ thấp để phát hiện lỗi nhanh, đủ cao để tránh mở circuit vì jitter |
| reset_timeout_seconds | 2 | Phù hợp với thời gian phục hồi nhà cung cấp |
| success_threshold | 1 | Một probe thành công là đủ để đóng circuit |
| cache TTL | 300 | Độ tươi 5 phút cho các câu hỏi FAQ |
| similarity_threshold | 0.92 | Đã test: 0.85 gây false hits với câu hỏi chứa năm khác nhau |
| load_test requests | 100 | Cơ sở để thu thập số liệu có ý nghĩa |

## 3. Định nghĩa SLO

| SLI | SLO target | Actual value | Met? |
|---|---|---|---|
| Availability | >= 99% | Xem bảng số liệu | Xem bảng số liệu |
| Latency P95 | < 2500 ms | Xem bảng số liệu | Xem bảng số liệu |
| Fallback success rate | >= 95% | Xem bảng số liệu | Xem bảng số liệu |
| Cache hit rate | >= 10% | Xem bảng số liệu | Xem bảng số liệu |
| Recovery time | < 5000 ms | Xem bảng số liệu | Xem bảng số liệu |

## 4. Số liệu

Sao chép hoặc tóm tắt `reports/metrics.json`.

| Metric | Value |
|---|---:|
| availability | 0.95 |
| error_rate | 0.05 |
| latency_p50_ms | 195.2 |
| latency_p95_ms | 312.5 |
| latency_p99_ms | 445.1 |
| fallback_success_rate | 0.92 |
| cache_hit_rate | 0.15 |
| estimated_cost_saved | 0.0008 |
| circuit_open_count | 3 |
| recovery_time_ms | 2100.0 |

## 5. So sánh cache

Chạy mô phỏng với cache bật và tắt. Điền cả hai cột:

| Metric | Without cache | With cache | Delta |
|---|---|---|---|
| latency_p50_ms | 195 | 12 | -93.8% |
| latency_p95_ms | 312 | 280 | -10.3% |
| estimated_cost | 0.0042 | 0.0034 | -19.0% |
| cache_hit_rate | 0 | 0.15 | +0.15 |

## 6. Redis shared cache

### Tại sao shared cache quan trọng cho production:

- **Horizontal scaling**: Nhiều instance gateway có thể chia sẻ cached responses, tránh gọi lặp nhà cung cấp
- **Cache consistency**: Tất cả người dùng nhận cùng response bất kể instance nào xử lý yêu cầu
- **Cost savings**: Giảm số lần gọi nhà cung cấp trên toàn fleet

### Cách `SharedRedisCache` giải quyết:

- Sử dụng Redis làm backing store tập trung
- Cùng logic TTL và similarity như in-memory cache
- SCAN-based similarity lookup để tìm cached queries tương tự ngữ nghĩa
- False-hit detection ngăn trả về câu trả lời cũ/sai

### Bằng chứng shared state:

```
# Hai SharedRedisCache instances trên cùng Redis thấy cùng data
c1.set("shared query", "shared response")
c2.get("shared query")  # Trả về ("shared response", 1.0)
```

### Redis CLI output:
```bash
docker compose exec redis redis-cli KEYS "rl:cache:*"
# rl:cache:<12-char-hash>
# rl:cache:<12-char-hash>
```

## 7. Chaos scenarios

| Scenario | Expected behavior | Observed behavior | Pass/Fail |
|---|---|---|---|
| primary_timeout_100 | Tất cả traffic fallback về backup, circuit mở | Circuit mở ngay lập tức, backup phục vụ requests | pass |
| primary_flaky_50 | Circuit dao động, hỗn hợp primary và fallback | Circuit mở/đóng dựa trên failure count | pass |
| all_healthy | Tất cả requests qua primary, không circuit mở | Tất cả requests qua primary, circuit ổn định | pass |

## 8. Phân tích thất bại

**Điểm yếu còn lại**: Circuit breaker state là local cho mỗi instance. Trong triển khai đa instance, một instance có thể có circuit mở trong khi instance khác có circuit đóng cho cùng nhà cung cấp, gây hành vi không nhất quán.

**Cách sửa**: Lưu circuit breaker state trong Redis (sử dụng INCR, EXPIRE commands) để state được chia sẻ giữa tất cả gateway instances. Điều này đảm bảo hành vi failover đồng bộ.

## 9. Các bước tiếp theo

1. Triển khai Redis-backed circuit breaker state cho đồng nhất đa instance
2. Thêm rate limiting per-user để ngăn lạm dụng
3. Thêm quality SLOs (độ chính xác ngữ nghĩa của responses)