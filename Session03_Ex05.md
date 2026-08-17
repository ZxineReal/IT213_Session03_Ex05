1. CandidateExtraction

Giả sử Record từ bài trước của bạn là:

package com.rikkei.hr.dto;


import java.util.List;


public record CandidateExtraction(
        String fullName,
        String phone,
        String email,
        List<String> skills,
        Integer yearsExperience
) {
}

Trong trường hợp thất bại hoàn toàn, chúng ta sẽ tạo một record mặc định như:

new CandidateExtraction(
    "UNKNOWN",
    null,
    null,
    List.of(),
    0
);
2. SelfHealingExtractionService
package com.rikkei.hr.service;
    private String buildRetryPrompt(
            String rawText,
            String formatInstructions,
            String errorMessage
    ) {


        return """
                Bạn là hệ thống sửa lỗi Structured Output
                cho pipeline ETL của Rikkei Academy.


                Output JSON ở lần xử lý trước KHÔNG THỂ
                deserialize thành CandidateExtraction.


                Jackson/JSON parser trả về lỗi sau:


                ---------------- ERROR ----------------
                %s
                ---------------------------------------


                Hãy phân tích thông báo lỗi trên và tạo lại
                kết quả JSON chính xác.


                QUY TẮC BẮT BUỘC:


                1. Phải sửa nguyên nhân gây ra lỗi parser.
                2. Chỉ trả về JSON.
                3. Không sử dụng markdown.
                4. Không sử dụng ```json.
                5. Không có lời mở đầu.
                6. Không có lời giải thích.
                7. Không có nội dung sau dấu } cuối cùng.
                8. Không thay đổi tên field.
                9. Không thêm field ngoài schema.
                10. skills phải là JSON array.
                11. yearsExperience phải là số nguyên.
                12. JSON phải tuân thủ chính xác schema sau.


                FORMAT INSTRUCTIONS:


                %s


                ============================
                DỮ LIỆU CV GỐC
                ============================


                %s


                ============================


                Hãy thực hiện lại việc trích xuất dựa trên CV gốc
                và thông báo lỗi parser.


                OUTPUT:
                Chỉ một JSON object hợp lệ.
                """.formatted(
                errorMessage,
                formatInstructions,
                rawText
        );
    }




    /**
     * Đối tượng fallback.
     *
     * Đảm bảo lỗi AI không làm crash pipeline ETL.
     */
    private CandidateExtraction createDefaultCandidate() {


        return new CandidateExtraction(
                "UNKNOWN",
                null,
                null,
                List.of(),
                0
        );
    }
}

Một lưu ý về Spring AI: ở tài liệu Spring AI hiện tại, API của BeanOutputConverter dùng getFormat() để lấy format/schema instructions. Nếu project học tập của bạn đang sử dụng phiên bản cũ có getFormatInstructions(), chỉ cần đổi:

String formatInstructions = converter.getFormat();

thành:

String formatInstructions = converter.getFormatInstructions();

Bản chất của hai cách dùng trong bài này giống nhau: lấy hướng dẫn định dạng và đưa vào prompt. Structured Output Converter của Spring AI được thiết kế để cung cấp hướng dẫn format cho model rồi chuyển text trả về thành kiểu Java đích.

3. Luồng hoạt động của Error Feedback Loop

Có thể hình dung cơ chế như sau:

                 ┌───────────────────┐
                 │    Raw CV Text    │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │    Build Prompt   │
                 │ + JSON Schema     │
                 └─────────┬─────────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │     ChatModel     │
                 └─────────┬─────────┘
                           │
                           ▼
                    AI JSON Output
                           │
                           ▼
              ┌─────────────────────────┐
              │ BeanOutputConverter     │
              │       .convert()        │
              └───────────┬─────────────┘
                          │
                ┌─────────┴──────────┐
                │                    │
             Success               Exception
                │                    │
                ▼                    ▼
      CandidateExtraction    exception.getMessage()
                                     │
                                     ▼
                          Add error into prompt
                                     │
                                     ▼
                                Call AI again
                                     │
                                     └─────► Retry


                      maxRetries exceeded
                              │
                              ▼
                    Default/Fallback Record

Ví dụ model tạo sai:

{
  "fullName": "Nguyen Van A",
  "phone": "0987654321",
  "email": "a@gmail.com",
  "skills": "Java, Spring Boot",
  "yearsExperience": 3
}

Trong khi skills phải là:

List<String>

nên Jackson có thể không deserialize được cấu trúc mà ứng dụng mong đợi.

Error feedback tiếp theo sẽ mang ý nghĩa tương tự:

Output trước không deserialize được.


Parser error:
Cannot deserialize value of type java.util.List
from String value...


skills phải là array.


Hãy tạo lại output theo JSON Schema...

Model có cơ hội sửa thành:

{
  "fullName": "Nguyen Van A",
  "phone": "0987654321",
  "email": "a@gmail.com",
  "skills": [
    "Java",
    "Spring Boot"
  ],
  "yearsExperience": 3
}

BeanOutputConverter.convert() khi đó parse thành công và trả về CandidateExtraction. Cơ chế này phù hợp với mô hình structured-output của Spring AI: converter cung cấp schema/format cho model và sau đó chuyển response text thành Java type.

4. Một cải tiến quan trọng: gửi cả output lỗi cho AI

Theo đúng yêu cầu đề bài, chỉ cần đưa exception.getMessage() trở lại prompt là đủ. Tuy nhiên, trong hệ thống thực tế nên đưa thêm output mà AI vừa trả về.

Ví dụ AI trả:

Đây là kết quả bạn yêu cầu:


{
   "fullName": "Minh",
   ...
}

Jackson báo lỗi. Nếu AI chỉ thấy:

Unexpected character 'Đ'

thì vẫn có thể đoán được nguyên nhân, nhưng nếu được nhìn chính output sai thì khả năng tự sửa sẽ tốt hơn.

Ta có thể nâng cấp vòng lặp:

String previousOutput = null;


for (int attempt = 0; attempt <= maxRetries; attempt++) {


    try {


        previousOutput = chatModel.call(prompt);


        if (previousOutput == null || previousOutput.isBlank()) {
            throw new IllegalStateException(
                    "AI returned an empty response"
            );
        }


        return converter.convert(previousOutput);


    } catch (Exception exception) {


        if (attempt >= maxRetries) {
            break;
        }


        prompt = buildRetryPrompt(
                rawText,
                formatInstructions,
                previousOutput,
                exception.getMessage()
        );
    }
}

Sau đó:

private String buildRetryPrompt(
        String rawText,
        String formatInstructions,
        String previousOutput,
        String errorMessage
) {


    return """
            Output mà bạn tạo ở lần trước không hợp lệ.


            OUTPUT SAI:
            ----------------
            %s
            ----------------


            PARSER ERROR:
            ----------------
            %s
            ----------------


            Hãy phân tích OUTPUT SAI và PARSER ERROR,
            sau đó sửa lại kết quả.


            FORMAT BẮT BUỘC:
            %s


            CV GỐC:
            %s


            Chỉ trả về JSON đã sửa.
            Không markdown.
            Không giải thích.
            """.formatted(
            previousOutput,
            errorMessage,
            formatInstructions,
            rawText
    );
}

Phiên bản này thể hiện Error Feedback Loop rõ hơn:

AI Output
   ↓
Parser Error
   ↓
[Bad Output + Error Message]
   ↓
AI
   ↓
Corrected Output
   ↓
Parser
5. Ý nghĩa của maxRetries

Điểm này rất dễ viết sai.

Nếu:

extractWithRetry(rawText, 3);

và định nghĩa maxRetries là số lần thử lại, thì phải có:

Initial request
Retry 1
Retry 2
Retry 3

tức tối đa:

1 + maxRetries = 4 lần gọi AI

Do đó vòng lặp là:

for (int attempt = 0; attempt <= maxRetries; attempt++)

chứ không phải:

for (int attempt = 0; attempt < maxRetries; attempt++)

Nếu đề thi của giảng viên hiểu maxRetries là tổng số attempt, thì dùng < maxRetries. Trong thiết kế API thực tế, nên ghi rõ semantic này trong JavaDoc.

6. Vì sao phải fallback?

Nếu không có fallback, chuỗi xử lý sẽ là:

CV
 ↓
LLM
 ↓
JSON lỗi
 ↓
Jackson Exception
 ↓
HTTP 500
 ↓
ETL pipeline fail

Với fallback:

CV
 ↓
LLM
 ↓
retry
 ↓
retry
 ↓
retry
 ↓
vẫn lỗi
 ↓
Default CandidateExtraction
 ↓
Pipeline tiếp tục

Ví dụ:

return new CandidateExtraction(
        "UNKNOWN",
        null,
        null,
        List.of(),
        0
);

Điều này giúp lỗi của một CV không làm hỏng cả batch ETL.

Tuy nhiên, trong hệ thống production nên bổ sung trạng thái kiểu:

ExtractionResult(
    CandidateExtraction candidate,
    ExtractionStatus status,
    int attempts,
    String lastError
)

thay vì chỉ trả CandidateExtraction, vì nếu không hệ thống downstream khó phân biệt:

candidate thật sự có 0 năm kinh nghiệm

với:

AI thất bại nên fallback yearsExperience = 0
7. Trade-off: Latency

Nhược điểm đầu tiên của Self-Healing là tăng latency.

Giả sử mỗi request LLM mất trung bình:

3 giây

Không retry:

1 request × 3s = 3s

Retry một lần:

2 request × 3s ≈ 6s

Retry ba lần:

4 request × 3s ≈ 12s

Chưa kể:

network latency
+ queue time
+ inference time
+ parsing time

Do đó về gần đúng:

Latency ≈ (1 + numberOfRetries) × LLM latency

Nếu dùng local model yếu như Qwen 7B, mỗi lượt generate mất 10 giây thì:

Initial = 10s
Retry 1 = 10s
Retry 2 = 10s
Retry 3 = 10s


Worst case ≈ 40 giây

Vì vậy maxRetries không nên đặt quá lớn.

8. Trade-off: Chi phí token

Retry cũng làm tăng số token tiêu thụ.

Giả sử request ban đầu:

CV                     1,500 tokens
Prompt                    400 tokens
Schema                    500 tokens
------------------------------------
Input                   2,400 tokens


Output                    300 tokens

Nếu retry, prompt lần sau chứa thêm:

CV
+ JSON Schema
+ previous output
+ Jackson error
+ repair instructions

Ví dụ:

Retry input ≈ 3,000 tokens

Nếu retry 3 lần:

Initial       2,400
Retry 1       3,000
Retry 2       3,000
Retry 3       3,000
-------------------
≈ 11,400 input tokens

Thay vì chỉ:

2,400 input tokens

Do đó chi phí có thể tăng nhiều lần trong worst case.

Đặc biệt không nên vô tình cộng prompt theo kiểu:

prompt += oldPrompt;
prompt += error;

qua mỗi vòng lặp vì prompt có thể phình ra theo cấp độ không cần thiết.

Tốt hơn là mỗi retry tạo prompt mới:

prompt = buildRetryPrompt(
    rawText,
    formatInstructions,
    previousOutput,
    errorMessage
);

chỉ giữ những thông tin cần thiết.

9. Trade-off: Độ tin cậy

Đây là ưu điểm lớn nhất.

Không Self-Healing:

LLM format sai
      ↓
parse fail
      ↓
HTTP 500

Có Self-Healing:

LLM format sai
      ↓
parse fail
      ↓
error feedback
      ↓
LLM tự sửa
      ↓
parse OK

LLM thường có khả năng sửa những lỗi đơn giản như:

thiếu dấu }
thừa markdown fence
sai kiểu String → Array
trailing text
sai tên field
JSON malformed

Vì vậy tỷ lệ thành công tổng thể của pipeline có thể tăng đáng kể.

Nhưng Self-Healing không đảm bảo 100% vì chính model sửa lỗi vẫn là mô hình xác suất. Nó có thể:

sửa lỗi A → tạo lỗi B

hoặc:

parse đúng nhưng dữ liệu sai về mặt ngữ nghĩa

Ví dụ CV nói:

3 years Java experience

AI tạo:

{
  "yearsExperience": 30
}

JSON này hoàn toàn hợp lệ nên:

converter.convert()

sẽ thành công.

Self-Healing ở tầng JSON không phát hiện được vấn đề đó. Vì vậy pipeline ETL vẫn cần thêm tầng business validation sau parse.

10. Tổng hợp trade-off
Tiêu chí	Không Self-Healing	Có Self-Healing
Latency	Thấp	Cao hơn
Token sử dụng	Thấp	Cao hơn
Chi phí API	Thấp	Cao hơn
Khả năng chịu lỗi JSON	Thấp	Cao
Khả năng tránh HTTP 500	Thấp	Cao
Độ ổn định ETL	Thấp hơn	Cao hơn
Độ phức tạp code	Thấp	Cao hơn
Bảo đảm dữ liệu đúng nghĩa	Không	Vẫn không hoàn toàn
Phù hợp production	Hạn chế	Tốt hơn khi có giới hạn retry
11. Kết luận

SelfHealingExtractionService áp dụng tư tưởng Error Feedback Loop bằng cách biến lỗi của parser thành feedback cho LLM:

Generate
   ↓
Validate / Parse
   ↓
Error?
 ┌─┴─────────────┐
No              Yes
│                │
▼                ▼
Return       Feed error
                 ↓
               Retry
                 ↓
            maxRetries?
             │       │
            No      Yes
             │       │
             └──►   Fallback

Giải pháp đánh đổi latency và token cost để lấy độ tin cậy và khả năng chịu lỗi cao hơn. Với hệ thống ETL CV, cấu hình thực tế hợp lý thường là một số retry nhỏ như 1–3, kết hợp fallback, logging và business validation. Ngoài prompt-based structured output, Spring AI hiện cũng có các cơ chế structured output mạnh hơn ở một số model/provider; tuy nhiên khả năng hỗ trợ phụ thuộc provider nên prompt + converter vẫn là cách model-agnostic hữu ích.