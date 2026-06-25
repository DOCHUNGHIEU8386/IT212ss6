# BÀI 1: THỰC HÀNH TỐI ƯU HÓA LƯU TRỮ GIỎ HÀNG (WHAT-IF SCENARIO & MULTIPLE OPTIONS)

## 1. Phân tích bối cảnh

Hệ thống SpeedyCart có lượng truy cập lớn, thao tác thêm/xóa/cập nhật sản phẩm trong giỏ hàng diễn ra liên tục. Nếu mọi thay đổi đều được ghi trực tiếp xuống cơ sở dữ liệu quan hệ (MySQL/PostgreSQL), hệ thống sẽ phát sinh nhiều truy vấn ghi, gây nghẽn kết nối và làm tăng thời gian phản hồi.

Vì vậy cần đánh giá nhiều phương án lưu trữ khác nhau để lựa chọn giải pháp phù hợp giữa hiệu năng, độ tin cậy dữ liệu và chi phí triển khai.

Bài toán này yêu cầu thiết kế Prompt đa chiều vì không chỉ cần lựa chọn công nghệ mà còn phải:

* So sánh nhiều phương án khác nhau.
* Phân tích ưu nhược điểm (Trade-offs).
* Xử lý tình huống sự cố thực tế (What-if Scenario).
* Sinh mã nguồn triển khai cụ thể.

---

# 2. Prompt tối ưu

## Role

Bạn là System Architect có hơn 10 năm kinh nghiệm thiết kế hệ thống E-commerce quy mô lớn (Amazon, Shopee, Lazada).

## Context

Hệ thống SpeedyCart đang gặp tình trạng nghẽn cơ sở dữ liệu vì giỏ hàng của khách hàng được ghi trực tiếp vào SQL Database mỗi khi thêm, xóa hoặc thay đổi số lượng sản phẩm.

Tần suất đọc/ghi dữ liệu giỏ hàng rất lớn.

Mục tiêu:

* Giảm độ trễ.
* Tăng khả năng mở rộng.
* Đảm bảo dữ liệu không bị mất khi xảy ra sự cố.

## Task

Thực hiện các nhiệm vụ sau:

### Nhiệm vụ 1

Đề xuất ít nhất 3 phương án lưu trữ giỏ hàng:

* SQL Database
* Redis In-memory Cache
* Client-side Session/Cookie

Có thể đề xuất thêm giải pháp khác nếu phù hợp.

### Nhiệm vụ 2

Lập bảng so sánh các phương án theo các tiêu chí:

* Tốc độ đọc
* Tốc độ ghi
* Tính đồng nhất dữ liệu
* Khả năng chịu lỗi
* Nguy cơ mất dữ liệu
* Khả năng mở rộng
* Độ phức tạp triển khai

### Nhiệm vụ 3

Phân tích tình huống:

"Điều gì xảy ra nếu Redis Cluster bị crash hoặc mất điện đột ngột?"

Giải thích:

* Rủi ro mất dữ liệu
* Redis Persistence RDB
* Redis Persistence AOF
* Hybrid Persistence
* Redis Replication
* Sentinel
* Cluster Mode

Đề xuất cơ chế fallback ghi dữ liệu xuống SQL Database.

### Nhiệm vụ 4

Sinh mã nguồn Java Spring Boot cấu hình RedisTemplate an toàn:

Yêu cầu:

* Sử dụng Lettuce Connection Factory
* Jackson JSON Serializer
* Timeout hợp lý
* Password Authentication
* Bean RedisTemplate
* Bean ObjectMapper

## Expected Output

1. Tổng quan giải pháp.
2. Bảng so sánh công nghệ.
3. Phân tích What-if Scenario.
4. Kiến trúc đề xuất.
5. Mã nguồn Java Spring Boot hoàn chỉnh.

## Format

Trình bày bằng Markdown.
Sử dụng bảng cho phần so sánh.
Giải thích chi tiết nhưng dễ hiểu.
Đưa ra khuyến nghị cuối cùng.
-----------------------------

# 3. Minh chứng chạy thực tế (Mẫu phản hồi AI)

## Đề xuất các phương án lưu trữ

### Phương án 1: SQL Database

Ưu điểm:

* ACID mạnh.
* Độ bền dữ liệu cao.
* Dễ backup.

Nhược điểm:

* Chậm khi số lượng ghi lớn.
* Tạo áp lực lên DB chính.

---

### Phương án 2: Redis Cache

Ưu điểm:

* Tốc độ cực nhanh (microseconds).
* Hỗ trợ cấu trúc dữ liệu Hash/List.

Nhược điểm:

* Dữ liệu lưu trên RAM.
* Có nguy cơ mất dữ liệu nếu cấu hình không phù hợp.

---

### Phương án 3: Client-side Session/Cookie

Ưu điểm:

* Không tải cho server.
* Triển khai đơn giản.

Nhược điểm:

* Bị giới hạn dung lượng.
* Không an toàn cho dữ liệu lớn.

---

## Bảng so sánh

| Tiêu chí            | SQL Database | Redis      | Session/Cookie        |
| ------------------- | ------------ | ---------- | --------------------- |
| Tốc độ đọc          | Trung bình   | Rất cao    | Cao                   |
| Tốc độ ghi          | Trung bình   | Rất cao    | Cao                   |
| Đồng nhất dữ liệu   | Rất cao      | Trung bình | Thấp                  |
| Chịu lỗi            | Cao          | Trung bình | Phụ thuộc trình duyệt |
| Nguy cơ mất dữ liệu | Thấp         | Trung bình | Cao                   |
| Khả năng mở rộng    | Trung bình   | Cao        | Cao                   |
| Độ phức tạp         | Thấp         | Trung bình | Thấp                  |

---

## What-if Scenario

### Redis bị crash

Nếu Redis chạy hoàn toàn trên RAM và chưa kịp ghi dữ liệu xuống đĩa:

* Toàn bộ giỏ hàng mới cập nhật có thể mất.
* Người dùng phải thêm lại sản phẩm.

### Giải pháp

#### RDB

Snapshot định kỳ:

```bash
save 900 1
save 300 10
save 60 10000
```

Ưu điểm:

* File nhỏ.
* Khôi phục nhanh.

Nhược điểm:

* Có thể mất dữ liệu giữa 2 lần snapshot.

#### AOF

Ghi mọi thao tác xuống log:

```bash
appendonly yes
appendfsync everysec
```

Ưu điểm:

* Mất tối đa khoảng 1 giây dữ liệu.

Nhược điểm:

* File lớn hơn.

#### Hybrid Persistence

```bash
aof-use-rdb-preamble yes
```

Kết hợp cả RDB và AOF.

#### Fallback SQL

Khi người dùng cập nhật giỏ hàng:

1. Ghi Redis.
2. Đẩy Event.
3. Worker đồng bộ xuống SQL.

Nếu Redis mất dữ liệu:

* Khôi phục từ SQL.
* Người dùng vẫn giữ được giỏ hàng gần nhất.

---

## Cấu hình RedisTemplate

```java
@Configuration
public class RedisConfig {

    @Bean
    public LettuceConnectionFactory redisConnectionFactory() {

        RedisStandaloneConfiguration config =
                new RedisStandaloneConfiguration();

        config.setHostName("localhost");
        config.setPort(6379);
        config.setPassword("strong-password");

        return new LettuceConnectionFactory(config);
    }

    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.findAndRegisterModules();
        return mapper;
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory,
            ObjectMapper objectMapper) {

        RedisTemplate<String, Object> template =
                new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        Jackson2JsonRedisSerializer<Object> serializer =
                new Jackson2JsonRedisSerializer<>(objectMapper, Object.class);

        template.setKeySerializer(
                new StringRedisSerializer());

        template.setValueSerializer(serializer);

        template.setHashKeySerializer(
                new StringRedisSerializer());

        template.setHashValueSerializer(serializer);

        template.afterPropertiesSet();

        return template;
    }
}
```

## Kết luận

Giải pháp tối ưu nhất là:

Redis + AOF Persistence + Replica + Sentinel + Fallback SQL Database.

Giải pháp này đảm bảo:

* Hiệu năng cao.
* Khả năng mở rộng tốt.
* Giảm nguy cơ mất dữ liệu.
* Phù hợp hệ thống thương mại điện tử lớn.
 