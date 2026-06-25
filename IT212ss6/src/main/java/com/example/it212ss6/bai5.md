# BÀI 5: THỰC HÀNH THIẾT KẾ HỆ THỐNG HƯỚNG SỰ KIỆN VÀ XỬ LÝ ĐƠN HÀNG (CREATIVE/ADVANCED)

# 1. Mô tả ý đồ thiết kế quy trình 3 bước

Bài toán yêu cầu xây dựng hệ thống xử lý hậu đơn hàng theo kiến trúc Event-Driven Architecture (EDA).

Sau khi đơn hàng hoàn tất, hệ thống cần thực hiện nhiều tác vụ:

* Gửi Email xác nhận.
* Cộng điểm thành viên.
* Thông báo cho kho đóng gói.

Nếu thực hiện trực tiếp trong API:

```text
Order API
 ├─ Send Email
 ├─ Add Loyalty Point
 └─ Notify Warehouse
```

thì thời gian phản hồi sẽ tăng lên và các dịch vụ bị phụ thuộc lẫn nhau.

Vì vậy cần:

```text
Order Service
      │
      ▼
Message Broker
      │
 ┌────┼─────┐
 ▼    ▼     ▼
Email Loyalty Warehouse
```

Quy trình 3 bước được thiết kế nhằm:

### Bước 1

Lựa chọn Message Broker phù hợp.

### Bước 2

Xử lý các tình huống thực tế khi dịch vụ tiêu thụ bị sập.

### Bước 3

Sinh mã nguồn Production-ready có khả năng:

* Retry.
* Idempotency.
* Dead Letter Queue.
* Logging.

---

# 2. BƯỚC 1 - Prompt lựa chọn Broker (Options & Trade-offs)

## Prompt

Bạn là Solution Architect chuyên thiết kế hệ thống Event-Driven Architecture.

Bối cảnh:

SpeedyCart cần phát sự kiện:

```text
OrderCompletedEvent
```

cho các service:

* Email Service
* Loyalty Service
* Warehouse Service

Hãy:

1. Đề xuất 2 giải pháp:

* Apache Kafka
* RabbitMQ

2. Lập bảng so sánh:

* Throughput
* Latency
* Scalability
* Reliability
* Ordering
* Persistence
* Retry Support
* Learning Curve
* Use Cases

3. Đưa ra khuyến nghị cuối cùng cho hệ thống thương mại điện tử có 10 triệu đơn hàng/tháng.

4. Trình bày bằng Markdown.

---

# 3. Minh chứng chạy thực tế - Bước 1

## So sánh Kafka và RabbitMQ

| Tiêu chí        | Apache Kafka   | RabbitMQ   |
| --------------- | -------------- | ---------- |
| Throughput      | Rất cao        | Cao        |
| Latency         | Thấp           | Thấp       |
| Scalability     | Rất cao        | Trung bình |
| Reliability     | Cao            | Cao        |
| Ordering        | Theo Partition | Theo Queue |
| Persistence     | Mạnh           | Tốt        |
| Replay Event    | Có             | Hạn chế    |
| Event Streaming | Rất mạnh       | Trung bình |
| Retry           | Cần cấu hình   | Dễ         |
| Learning Curve  | Khó hơn        | Dễ hơn     |

---

## Khi nào dùng RabbitMQ

Phù hợp:

* Hệ thống vừa và nhỏ.
* Task Queue.
* Email Queue.
* Notification Queue.

---

## Khi nào dùng Kafka

Phù hợp:

* Big Data.
* Event Streaming.
* Microservices quy mô lớn.
* Hàng triệu sự kiện/ngày.

---

## Khuyến nghị

Với:

```text
10.000.000 đơn hàng/tháng
```

nên lựa chọn:

```text
Apache Kafka
```

vì:

* Throughput cao.
* Replay Event.
* Scale tốt.
* Phù hợp Event-Driven Architecture.

---

# 4. BƯỚC 2 - Prompt What-if Scenario

## Prompt

Tiếp tục với kiến trúc Kafka.

Giả sử:

Email Service bị sập hoàn toàn trong 3 giờ.

Hãy phân tích:

1. Event trên Kafka có bị mất không?

2. Khi Email Service hoạt động trở lại:

* Làm sao để xử lý lại event?

3. Làm sao đảm bảo:

```text
Mỗi đơn hàng chỉ gửi đúng 1 email
```

4. Đề xuất giải pháp:

* Redis
* Idempotency Key
* TTL
* Offset Management

5. Minh họa luồng xử lý bằng sơ đồ ASCII.

6. Trình bày như tài liệu kỹ thuật.

---

# 5. Minh chứng chạy thực tế - Bước 2

## Event có bị mất không?

Không.

Kafka lưu event trên đĩa.

Ví dụ:

```text
Retention = 7 ngày
```

Email Service ngừng hoạt động:

```text
13:00 → 16:00
```

thì toàn bộ event vẫn còn trên Kafka.

---

## Khi Service hoạt động lại

Consumer đọc tiếp từ Offset cuối cùng:

```text
Offset 1000
Offset 1001
Offset 1002
...
```

không bị mất dữ liệu.

---

## Vấn đề gửi trùng Email

Ví dụ:

```text
Order #1001
```

đã gửi email thành công.

Nhưng Consumer crash trước khi commit offset.

Khi khởi động lại:

```text
Kafka gửi lại event
```

=> khách hàng nhận 2 email.

---

## Giải pháp Redis Idempotency

Key:

```text
email:order:1001
```

Consumer xử lý:

```text
IF key exists
    Skip
ELSE
    Send Email
    Save Key
```

---

## TTL

```text
TTL = 30 ngày
```

Ví dụ:

```text
SET email:order:1001 SENT EX 2592000
```

---

## Luồng xử lý

```text
Kafka Topic
      │
      ▼
OrderEventListener
      │
      ▼
Check Redis
      │
 ┌────┴────┐
 │         │
Exists   Not Exists
 │         │
Skip   Send Email
           │
           ▼
      Save Redis Key
           │
           ▼
     Commit Offset
```

---

# 6. BƯỚC 3 - Prompt sinh mã nguồn CoT

## Prompt

Bạn là Senior Java Developer.

Hãy suy luận từng bước (Chain-of-Thought) trước khi sinh mã nguồn.

Bối cảnh:

Kafka Consumer nhận:

```java
OrderCompletedEvent
```

Yêu cầu:

1. Sử dụng:

```java
@KafkaListener
```

2. Kiểm tra Redis Idempotency Key.

3. Nếu Event đã xử lý:

* ghi log
* bỏ qua

4. Nếu chưa xử lý:

* gửi email

5. Sau khi gửi thành công:

* lưu Redis Key

6. Retry tối đa:

```text
3 lần
```

nếu Mail Server lỗi.

7. Sau 3 lần thất bại:

* chuyển sang DLQ

8. Sử dụng:

* Spring Kafka
* RedisTemplate
* Lombok @Slf4j

9. Trả về mã nguồn Production-ready.

---

# 7. Minh chứng chạy thực tế - Bước 3

## OrderEventListener

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.annotation.RetryableTopic;

import org.springframework.kafka.retrytopic.DltStrategy;
import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;

@Component
@RequiredArgsConstructor
@Slf4j
public class OrderEventListener {

    private final RedisTemplate<String, String> redisTemplate;

    private final EmailService emailService;

    private static final long TTL_DAYS = 30;

    @RetryableTopic(
            attempts = "3",
            dltStrategy = DltStrategy.FAIL_ON_ERROR
    )
    @KafkaListener(
            topics = "order-completed-topic",
            groupId = "email-service-group"
    )
    public void handleOrderCompleted(
            OrderCompletedEvent event) {

        String key =
                "email:order:" + event.getOrderId();

        Boolean exists =
                redisTemplate.hasKey(key);

        if (Boolean.TRUE.equals(exists)) {

            log.info(
                    "Event already processed. orderId={}",
                    event.getOrderId());

            return;
        }

        log.info(
                "Processing order {}",
                event.getOrderId());

        emailService.sendOrderConfirmation(event);

        redisTemplate.opsForValue().set(
                key,
                "SENT",
                TTL_DAYS,
                TimeUnit.DAYS);

        log.info(
                "Email sent successfully for order {}",
                event.getOrderId());
    }
}
```

---

## Dead Letter Consumer

```java
import lombok.extern.slf4j.Slf4j;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Component
@Slf4j
public class OrderEmailDLQConsumer {

    @KafkaListener(
            topics = "order-completed-topic-dlt",
            groupId = "email-dlt-group"
    )
    public void consumeDeadLetter(
            OrderCompletedEvent event) {

        log.error(
                "DLQ Event received. orderId={}",
                event.getOrderId());

        // lưu DB hoặc gửi cảnh báo DevOps
    }
}
```

---

## EmailService

```java
public interface EmailService {

    void sendOrderConfirmation(
            OrderCompletedEvent event);
}
```

---

# Kiến trúc cuối cùng

```text
Order Service
      │
      ▼
Kafka Topic
      │
      ▼
OrderEventListener
      │
      ▼
Redis Idempotency Check
      │
 ┌────┴────┐
 │         │
Processed New Event
 │         │
Skip   Send Email
           │
           ▼
     Save Redis Key
           │
           ▼
       Success
           │
           ▼
     Commit Offset

Nếu lỗi Mail Server
           │
           ▼
       Retry x3
           │
           ▼
          DLQ
```

---

# Kết luận

Giải pháp cuối cùng sử dụng:

* Apache Kafka làm Message Broker.
* Redis làm Idempotency Store.
* Kafka Retry Topic để tự động retry.
* Dead Letter Queue (DLQ) xử lý sự cố.
* @KafkaListener để tiêu thụ sự kiện.
* Logging bằng @Slf4j.

Hệ thống đạt được:

* Hiệu năng cao.
* Khả năng mở rộng tốt.
* Không mất dữ liệu khi service bị sập.
* Không gửi trùng email.
* Dễ giám sát và vận hành trong môi trường Production.
