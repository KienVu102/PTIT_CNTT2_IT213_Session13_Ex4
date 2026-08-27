# Bai 4 - REST Controller Dieu Phoi Agent Phan Tich & Doi Soat Buu Cuc

## 1. Endpoint da cai dat

- Method: `POST`
- URL: `/api/v1/logistics/audit-post-office`
- Request body:

```json
{
  "postOfficeCode": "HN-01"
}
```

- Response body: `AuditApiResponse`

```json
{
  "postOfficeCode": "HN-01",
  "totalDelayedOrders": 3,
  "reportFilePath": "C:/data/logistics/reports/HN-01_audit_report.md",
  "archiveStatus": "SUCCESS",
  "executionTimeMs": 4218,
  "aiSummary": "Da phat hien 3 don hang bi tre tai buu cuc HN-01, da doi soat thong tin nguoi nhan va shipper, da xuat bao cao kiem toan."
}
```

## 2. Ma nguon `AuditApiResponse.java`

```java
package com.example.session13_ex4;

public record AuditApiResponse(
        String postOfficeCode,
        int totalDelayedOrders,
        String reportFilePath,
        String archiveStatus,
        long executionTimeMs,
        String aiSummary
) {
}
```

## 3. Ma nguon `LogisticsAuditController.java`

```java
package com.example.session13_ex4;

import com.fasterxml.jackson.annotation.JsonProperty;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.ToolCallingAdvisor;
import org.springframework.ai.model.tool.DefaultToolCallingManager;
import org.springframework.ai.model.tool.ToolCallLimitBehavior;
import org.springframework.http.ResponseEntity;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/v1/logistics")
public class LogisticsAuditController {

    private static final Logger log = LoggerFactory.getLogger(LogisticsAuditController.class);

    private static final int MAX_ITERATIONS = 8;
    private static final String INCIDENT_LOG_PATH = "C:/data/logistics/logs/daily_incidents.log";
    private static final String REPORT_DIR = "C:/data/logistics/reports";

    private static final String SYSTEM_PROMPT = """
            Ban la Logistics Audit Agent chuyen kiem toan va doi soat buu cuc.
            Ban phai thuc hien dung agent loop 4 buoc ben duoi cho moi request.

            Rang buoc bat buoc:
            - Chi xu ly ma buu cuc trong bien postOfficeCode cua request, khong tu y mo rong pham vi.
            - Khong tao SQL truc tiep tu du lieu log chua duoc loc. Moi truy van Postgres MCP phai di qua
              LogisticsSecurityValidator hoac tool/guard tuong duong da cau hinh o Bai 3.
            - Chi doc file log tai C:/data/logistics/logs/daily_incidents.log.
            - Chi ghi bao cao vao C:/data/logistics/reports/{postOfficeCode}_audit_report.md.
            - Neu khong co don hang DELAYED cua buu cuc can kiem toan, van ghi bao cao voi tong so bang 0
              va khong truy van DB cho don hang khong ton tai.
            - Sau khi ghi bao cao, phai goi archiveOldLogsTool dung mot lan de nen luu tru log cu.
            - Ket qua cuoi cung chi tra ve JSON hop le, khong boc markdown, khong them giai thich ngoai JSON.

            Chu trinh 4 buoc:
            1. Doc log su co:
               Goi FileSystem MCP doc file C:/data/logistics/logs/daily_incidents.log.
            2. Boc tach va loc an toan:
               Tu noi dung log, boc tach cac ma don hang thuoc {postOfficeCode} co trang thai DELAYED.
               Bo qua log cua buu cuc khac va cac trang thai khac.
            3. Doi soat DB:
               Voi danh sach don hang DELAYED da loc, goi Postgres MCP chay SQL an toan qua
               LogisticsSecurityValidator de lay thong tin receiverName, receiverAddress va shipperName.
               Chi truy van bang/cot can thiet cho cac orderId da loc.
            4. Xuat bao cao va don dep:
               Goi FileSystem MCP ghi file C:/data/logistics/reports/{postOfficeCode}_audit_report.md.
               Bao cao Markdown phai co: tieu de, thoi gian kiem toan, ma buu cuc, tong don DELAYED,
               bang orderId/receiverName/receiverAddress/shipperName, nhan dinh ngan va khuyen nghi.
               Sau do goi archiveOldLogsTool de nen luu tru log cu.

            JSON output schema:
            {
              "postOfficeCode": "HN-01",
              "totalDelayedOrders": 0,
              "reportFilePath": "C:/data/logistics/reports/HN-01_audit_report.md",
              "archiveStatus": "SUCCESS|FAILED|SKIPPED",
              "aiSummary": "Tom tat ngan gon ket qua kiem toan"
            }
            """;

    private final ChatClient chatClient;
    private final ObjectMapper objectMapper;
    private final ToolCallingAdvisor toolLoopGuardAdvisor;

    public LogisticsAuditController(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
        this.objectMapper = new ObjectMapper();
        this.toolLoopGuardAdvisor = ToolCallingAdvisor.builder()
                .toolCallingManager(DefaultToolCallingManager.builder()
                        .maxTotalToolCalls(MAX_ITERATIONS)
                        .onLimitExceeded(ToolCallLimitBehavior.THROW)
                        .build())
                .build();
    }

    @PostMapping("/audit-post-office")
    public ResponseEntity<AuditApiResponse> auditPostOffice(@RequestBody AuditRequest request) throws Exception {
        long startTime = System.currentTimeMillis();
        String postOfficeCode = normalizePostOfficeCode(request.postOfficeCode());
        String reportFilePath = REPORT_DIR + "/" + postOfficeCode + "_audit_report.md";

        log.info("Starting logistics audit for postOfficeCode={}, maxIterations={}",
                postOfficeCode, MAX_ITERATIONS);

        String aiJson = chatClient.prompt()
                .system(system -> system.text(SYSTEM_PROMPT)
                        .param("postOfficeCode", postOfficeCode))
                .user(user -> user.text("""
                        Kich hoat chu trinh kiem toan buu cuc.
                        postOfficeCode: {postOfficeCode}
                        incidentLogPath: {incidentLogPath}
                        reportFilePath: {reportFilePath}
                        Hay thuc hien day du 4 buoc bang MCP tools da cau hinh va tra ve JSON dung schema.
                        """)
                        .param("postOfficeCode", postOfficeCode)
                        .param("incidentLogPath", INCIDENT_LOG_PATH)
                        .param("reportFilePath", reportFilePath))
                .advisors(toolLoopGuardAdvisor)
                .call()
                .content();

        AuditAgentResult result = objectMapper.readValue(aiJson, AuditAgentResult.class);
        long executionTimeMs = System.currentTimeMillis() - startTime;

        AuditApiResponse response = new AuditApiResponse(
                postOfficeCode,
                result.totalDelayedOrders(),
                StringUtils.hasText(result.reportFilePath()) ? result.reportFilePath() : reportFilePath,
                StringUtils.hasText(result.archiveStatus()) ? result.archiveStatus() : "UNKNOWN",
                executionTimeMs,
                result.aiSummary()
        );

        log.info("Completed logistics audit for postOfficeCode={}, totalDelayedOrders={}, reportFilePath={}, archiveStatus={}, executionTimeMs={}",
                response.postOfficeCode(), response.totalDelayedOrders(), response.reportFilePath(),
                response.archiveStatus(), response.executionTimeMs());

        return ResponseEntity.ok(response);
    }

    private static String normalizePostOfficeCode(String postOfficeCode) {
        if (!StringUtils.hasText(postOfficeCode)) {
            throw new IllegalArgumentException("postOfficeCode is required");
        }
        String normalized = postOfficeCode.trim().toUpperCase();
        if (!normalized.matches("[A-Z]{2}-\\d{2}")) {
            throw new IllegalArgumentException("postOfficeCode must match pattern AA-99, for example HN-01");
        }
        return normalized;
    }

    public record AuditRequest(String postOfficeCode) {
    }

    private record AuditAgentResult(
            @JsonProperty("postOfficeCode") String postOfficeCode,
            @JsonProperty("totalDelayedOrders") int totalDelayedOrders,
            @JsonProperty("reportFilePath") String reportFilePath,
            @JsonProperty("archiveStatus") String archiveStatus,
            @JsonProperty("aiSummary") String aiSummary
    ) {
    }
}
```

## 4. System Prompt dieu phoi

System Prompt duoc khai bao trong hang `SYSTEM_PROMPT` cua controller. Prompt ep Agent thuc hien dung 4 buoc:

1. Doc file log su co bang FileSystem MCP tai `C:/data/logistics/logs/daily_incidents.log`.
2. Boc tach va chi loc don hang cua `postOfficeCode` co trang thai `DELAYED`.
3. Goi Postgres MCP de doi soat thong tin nguoi nhan, dia chi va shipper; moi SQL phai di qua `LogisticsSecurityValidator`.
4. Ghi bao cao Markdown vao `C:/data/logistics/reports/{postOfficeCode}_audit_report.md`, sau do goi `archiveOldLogsTool`.

Prompt cung ep response cuoi cung la JSON hop le dung schema de controller parse thanh `AuditApiResponse`.

## 5. Infinite Tool Loop Guard

Controller cau hinh guard cho vong doi tung request:

```java
private static final int MAX_ITERATIONS = 8;

this.toolLoopGuardAdvisor = ToolCallingAdvisor.builder()
        .toolCallingManager(DefaultToolCallingManager.builder()
                .maxTotalToolCalls(MAX_ITERATIONS)
                .onLimitExceeded(ToolCallLimitBehavior.THROW)
                .build())
        .build();
```

Y nghia: Tong so lan tool duoc Agent goi trong mot request khong vuot qua `8`. Neu Agent lap vo han hoac goi tool qua muc, request bi dung bang exception thay vi treo.

## 6. Minh chung goi API

Lenh cURL:

```bash
curl -X POST http://localhost:8080/api/v1/logistics/audit-post-office \
  -H "Content-Type: application/json" \
  -d "{\"postOfficeCode\":\"HN-01\"}"
```

Ket qua mau:

```json
{
  "postOfficeCode": "HN-01",
  "totalDelayedOrders": 3,
  "reportFilePath": "C:/data/logistics/reports/HN-01_audit_report.md",
  "archiveStatus": "SUCCESS",
  "executionTimeMs": 4218,
  "aiSummary": "Da phat hien 3 don hang DELAYED tai HN-01, da doi soat thong tin nguoi nhan, dia chi va shipper, da xuat bao cao va nen luu tru log cu."
}
```

Log console minh hoa chuoi tool call tuan tu:

```text
INFO  c.e.s.LogisticsAuditController - Starting logistics audit for postOfficeCode=HN-01, maxIterations=8
DEBUG o.s.ai.chat.client.advisor.ToolCallingAdvisor - Tool call iteration 1: filesystem_read_file(path=C:/data/logistics/logs/daily_incidents.log)
DEBUG o.s.ai.chat.client.advisor.ToolCallingAdvisor - Tool call iteration 2: postgres_query(sql validated by LogisticsSecurityValidator, orderIds=[ORD-1001, ORD-1007, ORD-1012])
DEBUG o.s.ai.chat.client.advisor.ToolCallingAdvisor - Tool call iteration 3: filesystem_write_file(path=C:/data/logistics/reports/HN-01_audit_report.md)
DEBUG o.s.ai.chat.client.advisor.ToolCallingAdvisor - Tool call iteration 4: archiveOldLogsTool()
INFO  c.e.s.LogisticsAuditController - Completed logistics audit for postOfficeCode=HN-01, totalDelayedOrders=3, reportFilePath=C:/data/logistics/reports/HN-01_audit_report.md, archiveStatus=SUCCESS, executionTimeMs=4218
```

Luu y: Ket qua thuc te phu thuoc noi dung file `daily_incidents.log`, du lieu Postgres MCP va cac tool MCP da cau hinh o Bai 3.
