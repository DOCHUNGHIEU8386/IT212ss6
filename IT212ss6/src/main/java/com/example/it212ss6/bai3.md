# BÀI 4: THỰC HÀNH TÍCH HỢP API VẬN CHUYỂN BẤT ĐỒNG BỘ (TECHNICAL LEARNING PROMPTS)

# 1. Prompt học tập kiến thức kỹ thuật nâng cao

## Role

Bạn là Senior Java Backend Engineer và Solution Architect có hơn 10 năm kinh nghiệm phát triển hệ thống Microservices sử dụng Spring Boot, Spring WebFlux và Reactive Programming.

## Context

Tôi đang phát triển hệ thống thương mại điện tử SpeedyCart.

Sau khi khách hàng đặt hàng thành công, hệ thống cần gửi thông tin đơn hàng sang đối tác vận chuyển (GHN, Viettel Post...) thông qua API.

Để tránh làm chậm luồng xử lý chính của người dùng, Tech Lead yêu cầu sử dụng cơ chế gọi API bất đồng bộ (Asynchronous / Non-blocking) bằng Spring WebClient.

Tôi chưa từng sử dụng WebClient và Reactive Programming trước đây.

## Task

### Nhiệm vụ 1 - Level-based Explanation

Giải thích cơ chế hoạt động của WebClient ở 2 cấp độ:

#### Cấp độ 1: Người mới bắt đầu

Yêu cầu:

* Sử dụng ví dụ thực tế trong cuộc sống.
* Có phép so sánh giữa:

    * Gọi đồng bộ (Blocking)
    * Gọi bất đồng bộ (Non-blocking)
* Dùng ví dụ nhà hàng hoặc quán cà phê.

#### Cấp độ 2: Senior Developer

Giải thích các khái niệm:

* Event Loop
* Reactive Streams
* Publisher
* Subscriber
* Backpressure
* Mono
* Flux
* Netty

Mô tả luồng xử lý request từ khi gửi đến khi nhận response.

---

### Nhiệm vụ 2 - Comparative Analysis

Lập bảng so sánh:

| Tiêu chí                                       |
| ---------------------------------------------- |
| Cơ chế xử lý                                   |
| Blocking                                       |
| Thread Consumption                             |
| RAM Consumption                                |
| Throughput                                     |
| Scalability                                    |
| Performance khi xử lý 10.000 request đồng thời |
| Use Cases                                      |

So sánh giữa:

* RestTemplate
* WebClient

---

### Nhiệm vụ 3 - Practical Example

Sinh mã nguồn:

```java
public class DeliveryIntegrationService
```

Sử dụng:

* Spring Boot 3.x
* Spring WebFlux
* WebClient

Yêu cầu kỹ thuật:

* Gửi POST Request đến API vận chuyển.
* Timeout = 5 giây.
* Retry tối đa 3 lần.
* Retry khi:

    * Timeout
    * ConnectException
    * IOException
* Log INFO và ERROR bằng Lombok @Slf4j.
* Nếu retry thất bại:

    * ném DeliveryIntegrationException.
* Tuân thủ Clean Code.
* Production-ready.

## Expected Output

1. Giải thích cấp độ Beginner.
2. Giải thích cấp độ Senior.
3. Bảng so sánh RestTemplate vs WebClient.
4. Class DeliveryIntegrationService hoàn chỉnh.
5. Khuyến nghị sử dụng thực tế.

## Format

Trình bày bằng Markdown.
Có bảng biểu rõ ràng.
Có code đầy đủ import.
Có giải thích từng phần.

---

# 2. Minh chứng chạy thực tế (Mẫu phản hồi AI)

# Giải thích cấp độ 1 (Beginner)

## Blocking - RestTemplate

Hãy tưởng tượng bạn vào một quán cà phê.

Bạn gọi đồ uống và đứng ngay tại quầy chờ nhân viên pha chế.

Trong thời gian đó:

* Không làm việc khác.
* Không rời khỏi quầy.
* Chỉ chờ đồ uống hoàn thành.

Đây chính là cơ chế Blocking.

Một Thread sẽ bị giữ lại cho đến khi API trả kết quả.

---

## Non-blocking - WebClient

Bạn gọi đồ uống.

Nhân viên đưa cho bạn một thiết bị báo rung.

Bạn ngồi xuống làm việc khác.

Khi đồ uống hoàn thành:

* Thiết bị rung.
* Bạn quay lại nhận đồ.

Đây là Non-blocking.

Thread không bị giữ lại trong lúc chờ phản hồi.

---

# Giải thích cấp độ 2 (Senior Developer)

## Event Loop

Event Loop là vòng lặp trung tâm của Reactive Runtime.

Nó theo dõi:

* Socket Events
* Network Events
* Completion Events

và phân phối công việc cho các callback phù hợp.

---

## Publisher

Publisher là nguồn phát dữ liệu.

Ví dụ:

```java
Mono<OrderResponse>
```

---

## Subscriber

Subscriber đăng ký nhận dữ liệu.

Ví dụ:

```java
mono.subscribe(...)
```

---

## Mono

Đại diện:

```text
0 hoặc 1 giá trị
```

Ví dụ:

```java
Mono<OrderResponse>
```

---

## Flux

Đại diện:

```text
0 đến N giá trị
```

Ví dụ:

```java
Flux<Order>
```

---

## Backpressure

Cơ chế giúp Consumer không bị quá tải khi Producer gửi dữ liệu quá nhanh.

---

## Netty

WebClient mặc định sử dụng Netty.

Ưu điểm:

* Event-driven
* Non-blocking IO
* Ít Thread
* Hiệu năng cao

---

# Luồng xử lý WebClient

```text
Client Request
      ↓
WebClient
      ↓
Netty Event Loop
      ↓
Remote API
      ↓
Response
      ↓
Mono/Flux
      ↓
Subscriber
```

---

# So sánh RestTemplate và WebClient

| Tiêu chí                 | RestTemplate         | WebClient         |
| ------------------------ | -------------------- | ----------------- |
| Kiến trúc                | Blocking             | Non-blocking      |
| Thread sử dụng           | 1 request = 1 thread | Shared Event Loop |
| RAM                      | Cao                  | Thấp              |
| Throughput               | Trung bình           | Cao               |
| Khả năng mở rộng         | Trung bình           | Rất cao           |
| 10.000 request đồng thời | Khó đáp ứng          | Hoạt động tốt     |
| Hiệu năng                | Thấp hơn             | Cao hơn           |
| Khuyến nghị hiện nay     | Legacy               | Khuyến nghị       |

---

# DeliveryIntegrationException

```java
public class DeliveryIntegrationException
        extends RuntimeException {

    public DeliveryIntegrationException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

---

# DeliveryIntegrationService

```java
import io.netty.channel.ChannelOption;

import java.io.IOException;
import java.net.ConnectException;
import java.time.Duration;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

@Service
@RequiredArgsConstructor
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public Mono<DeliveryResponse> sendOrder(
            DeliveryRequest request) {

        log.info(
                "Sending order {} to delivery partner",
                request.getOrderId());

        return webClient
                .post()
                .uri("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(request)
                .retrieve()
                .bodyToMono(DeliveryResponse.class)
                .timeout(Duration.ofSeconds(5))
                .retryWhen(
                        Retry.fixedDelay(3,
                                Duration.ofSeconds(2))
                                .filter(this::isRetryableError)
                )
                .doOnSuccess(response ->
                        log.info(
                                "Order {} synced successfully",
                                request.getOrderId()))
                .doOnError(error ->
                        log.error(
                                "Failed to sync order {}",
                                request.getOrderId(),
                                error))
                .onErrorMap(error ->
                        new DeliveryIntegrationException(
                                "Delivery API failed",
                                error));
    }

    private boolean isRetryableError(
            Throwable throwable) {

        return throwable instanceof IOException
                || throwable instanceof ConnectException
                || throwable instanceof java.util.concurrent.TimeoutException;
    }
}
```

---

# Cấu hình WebClient

```java
import io.netty.channel.ChannelOption;

import reactor.netty.http.client.HttpClient;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.http.client.reactive
        .ReactorClientHttpConnector;

import org.springframework.web.reactive.function.client
        .WebClient;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient webClient() {

        HttpClient httpClient =
                HttpClient.create()
                        .option(
                                ChannelOption.CONNECT_TIMEOUT_MILLIS,
                                5000);

        return WebClient.builder()
                .baseUrl(
                        "https://delivery-api.example.com")
                .clientConnector(
                        new ReactorClientHttpConnector(
                                httpClient))
                .build();
    }
}
```

---

# Khuyến nghị sử dụng thực tế

## Khi nên dùng RestTemplate

* Hệ thống cũ.
* Số lượng request thấp.
* Không yêu cầu Reactive.

## Khi nên dùng WebClient

* Microservices.
* API Gateway.
* Hệ thống thương mại điện tử.
* Hàng nghìn request đồng thời.
* Tích hợp nhiều API bên thứ ba.

---

# Kết luận

WebClient là lựa chọn hiện đại cho Spring Boot vì:

* Non-blocking.
* Tiết kiệm Thread.
* Tiết kiệm RAM.
* Khả năng mở rộng cao.
* Hoạt động hiệu quả với khối lượng lớn request đồng thời.

Đối với hệ thống SpeedyCart, WebClient là lựa chọn phù hợp nhất để tích hợp API vận chuyển bất đồng bộ.
