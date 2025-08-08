# Waiter Service ⚡

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 專案介紹

這是一個基於 Spring Boot 的咖啡館服務系統，提供完整的咖啡管理和訂單處理功能。此專案專注於展示 Spring Boot 可執行 JAR 包的特性，包含完整的 RESTful API、資料庫操作、快取機制和監控功能。

**主要功能**：
- 咖啡品項管理（新增、查詢、批次上傳）
- 訂單管理系統（建立訂單、查詢訂單狀態）
- 效能監控與健康檢查
- 可執行 JAR 包部署

**解決的問題**：
- 咖啡館日常營運的數位化管理
- 提供高效能的 API 服務
- 展示 Spring Boot 微服務架構最佳實踐

**目標使用者**：
- Spring Boot 學習者
- 微服務架構開發者
- 咖啡館管理系統開發團隊

> 💡 **為什麼選擇此專案？**
> - 完整的企業級應用架構設計
> - 支援可執行 JAR 包直接部署
> - 整合多種 Spring Boot 核心功能
> - 提供完整的 API 文件與測試

### 🎯 專案特色

- **可執行 JAR 包**：支援 `java -jar` 直接執行和服務化部署
- **完整的 RESTful API**：包含咖啡管理和訂單處理 API
- **效能監控**：內建 Spring Boot Actuator 健康檢查
- **快取機制**：使用 Spring Cache 提升查詢效能
- **資料持久化**：整合 JPA/Hibernate 與 H2 資料庫

## 技術棧

### 核心框架
- **Spring Boot 3.4.5** - 主要應用框架
- **Spring Data JPA** - 資料存取層框架
- **Spring Web MVC** - Web 層框架
- **Spring Cache** - 快取抽象層
- **Spring Boot Actuator** - 應用監控與管理

### 開發工具與輔助
- **Hibernate 6** - ORM 框架實作
- **H2 Database** - 內嵌式關聯資料庫
- **Lombok** - 減少重複程式碼工具
- **Joda Money** - 金額處理工具庫
- **Jackson** - JSON 序列化/反序列化
- **Apache Commons Lang3** - 通用工具類庫
- **Jakarta Validation** - Bean 驗證框架

## 專案結構

```
jar-demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── tw/fengqing/spring/springbucks/waiter/
│   │   │       ├── controller/          # REST 控制器層
│   │   │       │   ├── request/         # 請求物件定義
│   │   │       │   ├── CoffeeController.java
│   │   │       │   ├── CoffeeOrderController.java
│   │   │       │   └── PerformanceInteceptor.java
│   │   │       ├── model/               # 實體模型層
│   │   │       │   ├── BaseEntity.java
│   │   │       │   ├── Coffee.java
│   │   │       │   ├── CoffeeOrder.java
│   │   │       │   ├── MoneyConverter.java
│   │   │       │   └── OrderState.java
│   │   │       ├── repository/          # 資料存取層
│   │   │       │   ├── CoffeeRepository.java
│   │   │       │   └── CoffeeOrderRepository.java
│   │   │       ├── service/             # 業務邏輯層
│   │   │       │   ├── CoffeeService.java
│   │   │       │   └── CoffeeOrderService.java
│   │   │       ├── support/             # 輔助工具類
│   │   │       │   ├── CoffeeIndicator.java
│   │   │       │   ├── MoneyDeserializer.java
│   │   │       │   ├── MoneyFormatter.java
│   │   │       │   └── MoneySerializer.java
│   │   │       └── WaiterServiceApplication.java
│   │   └── resources/
│   │       ├── application.properties   # 應用程式設定檔
│   │       ├── schema.sql              # 資料庫表結構
│   │       ├── data.sql               # 初始化資料
│   │       └── coffee.txt             # 批次上傳範例檔案
│   └── test/
│       └── java/
│           └── tw/fengqing/spring/springbucks/waiter/
│               └── WaiterServiceApplicationTests.java
├── target/                             # Maven 建置輸出目錄
├── pom.xml                             # Maven 專案設定檔
├── waiter-service.conf                 # 服務啟動設定檔
└── README.md
```

## 快速開始

### 前置需求
- **Java 21** 或更新版本
- **Maven 3.6+** 建置工具
- **Git** 版本控制工具

### 安裝與執行

1. **克隆此倉庫：**
```bash
git clone https://github.com/username/jar-demo.git
```

2. **進入專案目錄：**
```bash
cd jar-demo
```

3. **編譯專案：**
```bash
mvn compile
```

4. **打包專案：**
```bash
mvn clean package -DskipTests
```

5. **執行應用程式：**
```bash
# 方式 1：使用 java -jar 執行
java -jar target/waiter-service-0.0.1-SNAPSHOT.jar

# 方式 2：直接執行（因為設定了 executable=true）
./target/waiter-service-0.0.1-SNAPSHOT.jar

# 方式 3：使用 Maven 插件執行
mvn spring-boot:run
```

## 可執行 JAR 包結構

本專案生成的可執行 JAR 包包含以下組件：

```
waiter-service-0.0.1-SNAPSHOT.jar (57MB)
├── META-INF/
│   └── MANIFEST.MF              # JAR 檔案清單，指定 Main-Class
├── org/springframework/boot/loader/  # Spring Boot Loader
├── BOOT-INF/
│   ├── classes/                 # 專案編譯後的 class 檔案
│   │   ├── tw/fengqing/spring/springbucks/waiter/
│   │   ├── application.properties
│   │   ├── schema.sql
│   │   └── data.sql
│   └── lib/                     # 專案相依的 JAR 檔案
│       ├── spring-boot-starter-web-3.4.5.jar
│       ├── spring-boot-starter-data-jpa-3.4.5.jar
│       └── ... (其他相依套件)
└── startup script               # 可執行腳本（檔案開頭）
```

### 🚀 進階執行方式

#### 使用設定檔執行
```bash
# 建立設定檔 waiter-service.conf
echo "JAVA_OPTS=-Xmx1024m -Dspring.profiles.active=prod" > waiter-service.conf

# 執行應用程式
./target/waiter-service-0.0.1-SNAPSHOT.jar
```

#### 系統服務化部署
```bash
# 複製到系統目錄
sudo cp target/waiter-service-0.0.1-SNAPSHOT.jar /opt/waiter-service.jar
sudo cp waiter-service.conf /opt/waiter-service.conf

# 建立 systemd 服務檔案
sudo tee /etc/systemd/system/waiter-service.service > /dev/null <<EOF
[Unit]
Description=Waiter Service
After=syslog.target

[Service]
User=spring
ExecStart=/opt/waiter-service.jar
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
EOF

# 啟動服務
sudo systemctl enable waiter-service.service
sudo systemctl start waiter-service.service
```

## 常用管理指令

### 🔍 監控與除錯指令

#### 檢查 Java 程序
```bash
ps aux | grep java
```
**指令說明**：
- `ps aux`：顯示系統中所有正在執行的程序詳細資訊
  - `a`：顯示所有使用者的程序
  - `u`：以使用者為主的格式顯示
  - `x`：顯示沒有控制終端的程序
- `grep java`：篩選出包含 "java" 關鍵字的程序
- **用途**：檢查 Java 應用程式是否正在執行、查看 JVM 參數設定、監控記憶體使用量

**輸出範例**：
```
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
aaron    12345  2.5 15.2 3456789 987654 ?     Sl   10:30   0:45 java -Xmx1024m -jar waiter-service-0.0.1-SNAPSHOT.jar
```

#### 檢視 JAR 包內容
```bash
less target/waiter-service-0.0.1-SNAPSHOT.jar
```
**指令說明**：
- `less`：分頁檢視檔案內容的工具
- **注意事項**：由於 JAR 檔案是二進位格式，使用 `less` 會顯示亂碼
- **替代方案**：
  ```bash
  # 檢視 JAR 包內檔案清單
  jar -tf target/waiter-service-0.0.1-SNAPSHOT.jar
  
  # 檢視 JAR 包詳細資訊
  unzip -l target/waiter-service-0.0.1-SNAPSHOT.jar
  
  # 檢視 MANIFEST.MF 檔案
  jar -xf target/waiter-service-0.0.1-SNAPSHOT.jar META-INF/MANIFEST.MF
  cat META-INF/MANIFEST.MF
  ```

**實用的 JAR 檢視指令**：
```bash
# 檢視 JAR 包大小
ls -lh target/*.jar

# 檢視 JAR 包結構（前 20 行）
jar -tf target/waiter-service-0.0.1-SNAPSHOT.jar | head -20

# 搜尋特定檔案
jar -tf target/waiter-service-0.0.1-SNAPSHOT.jar | grep -i "application.properties"

# 解壓縮檢視內容
mkdir temp-extract
cd temp-extract
jar -xf ../target/waiter-service-0.0.1-SNAPSHOT.jar
tree . | head -30  # 顯示目錄結構
```

## API 文件

### 咖啡管理 API

#### 新增咖啡（表單格式）
```http
POST /coffee/
Content-Type: application/x-www-form-urlencoded

name=Americano&price=TWD 125.0
```

#### 新增咖啡（JSON 格式）
```http
POST /coffee/
Content-Type: application/json

{
    "name": "Latte",
    "price": "TWD 150.0"
}
```

#### 批次上傳咖啡
```http
POST /coffee/
Content-Type: multipart/form-data

file: coffee.txt (格式：name price，每行一筆)
```

#### 查詢所有咖啡
```http
GET /coffee/
```

#### 依名稱查詢咖啡
```http
GET /coffee/?name=Americano
```

#### 依 ID 查詢咖啡
```http
GET /coffee/1
```

### 訂單管理 API

#### 建立訂單
```http
POST /order/
Content-Type: application/json

{
    "customer": "張三",
    "items": ["Americano", "Latte"]
}
```

#### 查詢訂單
```http
GET /order/1
```

### 監控 API

#### 健康檢查
```http
GET /actuator/health
```

#### 應用資訊
```http
GET /actuator/info
```

#### 效能指標
```http
GET /actuator/metrics
```

## 進階說明

### 環境變數設定
```properties
# 必要設定
SPRING_PROFILES_ACTIVE=prod
SPRING_DATASOURCE_URL=jdbc:h2:mem:testdb

# 選用設定
JAVA_OPTS=-Xmx1024m -Xms512m
LOGGING_LEVEL_ROOT=INFO
SERVER_PORT=8080
```

### 設定檔說明
```properties
# application.properties 主要設定

# JPA/Hibernate 設定
spring.jpa.hibernate.ddl-auto=none          # 不自動建立資料表
spring.jpa.properties.hibernate.show_sql=true       # 顯示 SQL 語句
spring.jpa.properties.hibernate.format_sql=true     # 格式化 SQL 輸出

# Actuator 監控設定
management.endpoints.web.exposure.include=*         # 暴露所有監控端點
management.endpoint.health.show-details=always      # 顯示詳細健康資訊

# 應用資訊設定
info.app.author=DigitalSonic                        # 應用作者
info.app.encoding=@project.build.sourceEncoding@    # 專案編碼
```

### 重要程式碼區塊說明

#### 主應用程式類別 - WaiterServiceApplication.java
```java
@SpringBootApplication
@EnableJpaRepositories    // 啟用 JPA Repository 自動掃描
@EnableCaching           // 啟用 Spring Cache 功能
public class WaiterServiceApplication implements WebMvcConfigurer {
    
    /**
     * 設定 Hibernate6 模組，用於處理 JPA 實體的 JSON 序列化
     * 避免延遲載入(Lazy Loading)造成的序列化問題
     */
    @Bean
    public Hibernate6Module hibernate6Module() {
        return new Hibernate6Module();
    }
    
    /**
     * 自訂 Jackson ObjectMapper 設定
     * 統一設定 JSON 輸出格式和時區
     */
    @Bean
    public Jackson2ObjectMapperBuilderCustomizer jacksonBuilderCustomizer() {
        return builder -> {
            builder.indentOutput(true);                          // 格式化 JSON 輸出
            builder.timeZone(TimeZone.getTimeZone("Asia/Taipei")); // 設定台北時區
        };
    }
}
```

#### 貨幣轉換器 - MoneyConverter.java
```java
/**
 * JPA 屬性轉換器
 * 用於在資料庫和 Java 物件之間轉換 Money 類型
 * 將 Joda Money 物件轉換為資料庫可儲存的長整數格式
 */
@Converter(autoApply = true)  // 自動套用到所有 Money 類型欄位
public class MoneyConverter implements AttributeConverter<Money, Long> {
    
    /**
     * 將 Money 物件轉換為資料庫中的長整數值
     * 將金額轉換為最小貨幣單位（分）避免浮點數精度問題
     */
    @Override
    public Long convertToDatabaseColumn(Money attribute) {
        return attribute == null ? null : attribute.getAmountMinorLong();
    }
    
    /**
     * 將資料庫中的長整數值轉換為 Money 物件
     * 將最小貨幣單位（分）轉換為台幣 Money 物件
     */
    @Override
    public Money convertToEntityAttribute(Long dbData) {
        return dbData == null ? null : Money.ofMinor(CurrencyUnit.of("TWD"), dbData);
    }
}
```

#### 效能攔截器 - PerformanceInteceptor.java
```java
/**
 * 效能監控攔截器
 * 記錄 HTTP 請求的處理時間，用於效能分析和優化
 */
@Slf4j
public class PerformanceInteceptor implements HandlerInterceptor {
    
    // 使用 ThreadLocal 確保多執行緒環境下的資料隔離
    private ThreadLocal<StopWatch> stopWatch = new ThreadLocal<>();
    
    /**
     * 請求開始前啟動計時器
     */
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        StopWatch sw = new StopWatch();
        stopWatch.set(sw);
        sw.start();
        return true;
    }
    
    /**
     * 請求完成後記錄效能資訊
     * 輸出格式：URI;處理類別.方法;回應狀態;異常類型;總時間;控制器時間;視圖渲染時間
     */
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, 
                               Object handler, Exception ex) throws Exception {
        StopWatch sw = stopWatch.get();
        sw.stop();
        
        // 取得處理方法資訊
        String method = handler.getClass().getSimpleName();
        if (handler instanceof HandlerMethod) {
            String beanType = ((HandlerMethod) handler).getBeanType().getName();
            String methodName = ((HandlerMethod) handler).getMethod().getName();
            method = beanType + "." + methodName;
        }
        
        // 記錄詳細的效能日誌
        log.info("{};{};{};{};{}ms;{}ms;{}ms", 
                request.getRequestURI(), method, response.getStatus(), 
                ex == null ? "-" : ex.getClass().getSimpleName(),
                sw.getTotalTimeMillis(), 
                sw.getTotalTimeMillis() - sw.getLastTaskTimeMillis(),
                sw.getLastTaskTimeMillis());
        
        stopWatch.remove(); // 清理 ThreadLocal 避免記憶體洩漏
    }
}
```

## 部署與監控

### 生產環境部署
1. **建置生產版本**
```bash
mvn clean package -Pprod -DskipTests
```

2. **設定環境變數**
```bash
export SPRING_PROFILES_ACTIVE=prod
export JAVA_OPTS="-Xmx2048m -Xms1024m"
```

3. **啟動服務**
```bash
nohup java $JAVA_OPTS -jar waiter-service-0.0.1-SNAPSHOT.jar > app.log 2>&1 &
```

### 服務化部署
```bash
# 建立服務使用者
sudo useradd -r -s /bin/false spring

# 設定檔案權限
sudo chown spring:spring /opt/waiter-service.jar
sudo chmod 500 /opt/waiter-service.jar

# 啟動並設定開機自動啟動
sudo systemctl enable waiter-service.service
sudo systemctl start waiter-service.service

# 檢查服務狀態
sudo systemctl status waiter-service.service
```

## 參考資源

- [Spring Boot 官方文件](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- [Spring Data JPA 參考指南](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [Spring Boot Actuator 指南](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [可執行 JAR 包文件](https://docs.spring.io/spring-boot/docs/current/reference/html/executable-jar.html)

## 注意事項與最佳實踐

### ⚠️ 重要提醒

| 項目 | 說明 | 建議做法 |
|------|------|----------|
| 記憶體管理 | 可執行 JAR 包含所有相依套件 | 適當設定 JVM 記憶體參數 |
| 安全性 | 生產環境部署安全 | 使用專用使用者帳號執行 |
| 效能監控 | 長時間運行監控 | 定期檢查 Actuator 健康端點 |
| 日誌管理 | 日誌檔案大小控制 | 設定日誌輪轉和保留政策 |
| 資料庫連線 | H2 為記憶體資料庫 | 生產環境建議使用 PostgreSQL 或 MySQL |

### 🔒 最佳實踐指南

- **分層架構**：嚴格遵守 Controller-Service-Repository 分層架構
- **異常處理**：使用 `@ControllerAdvice` 統一處理異常回應
- **參數驗證**：使用 `@Valid` 和 Jakarta Validation 驗證輸入參數
- **效能優化**：合理使用 `@Cacheable` 快取熱點資料
- **監控告警**：整合 Actuator 建立健康檢查機制
- **版本管理**：使用語意化版本號管理應用程式版本
- **設定外部化**：敏感資訊使用環境變數或設定檔管理
- **文件維護**：保持 API 文件和程式碼註解的即時更新

## 授權說明

本專案採用 MIT 授權條款，詳見 LICENSE 檔案。

## 關於我們

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。

## 聯繫我們

- **FB 粉絲頁**：[風清雲談 | Facebook](https://www.facebook.com/profile.php?id=61576838896062)
- **LinkedIn**：[linkedin.com/in/chu-kuo-lung](https://www.linkedin.com/in/chu-kuo-lung)
- **YouTube 頻道**：[雲談風清 - YouTube](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- **風清雲談 部落格**：[風清雲談](https://blog.fengqing.tw/)
- **電子郵件**：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**📅 最後更新：2025年8月8日**  
**👨‍💻 維護者：風清雲談團隊**