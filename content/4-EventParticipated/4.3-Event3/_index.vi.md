---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Cloud Mastery”

Cloud Mastery là một buổi chia sẻ kỹ thuật ngắn về cách xây dựng ứng dụng Generative AI trên AWS. Nội dung đi từ nền tảng mô hình với Amazon Bedrock và Amazon SageMaker, đến xây dựng chatbot RAG trên dữ liệu nội bộ, rồi tới AI agent kết nối với công cụ nghiệp vụ qua MCP (Model Context Protocol), trong đó Amazon Bedrock AgentCore đóng vai trò lớp trung gian giữa agent và hệ thống của doanh nghiệp.

## Mục Đích Của Sự Kiện

- Giới thiệu cách chọn giữa Amazon Bedrock và Amazon SageMaker khi xây dựng ứng dụng GenAI
- Hướng dẫn xây dựng RAG để mô hình trả lời dựa trên tài liệu của doanh nghiệp
- Giới thiệu Amazon Bedrock Agents và Amazon Bedrock AgentCore để xây dựng AI agent
- Giải thích cách MCP chuẩn hóa việc agent gọi công cụ
- Chia sẻ cách quản lý danh tính, phân quyền và giám sát khi agent thực hiện hành động thật
- Giới thiệu cách áp dụng DevOps và MLOps để triển khai, vận hành ứng dụng GenAI ổn định

## Nội Dung Nổi Bật

### Nền tảng GenAI: Amazon Bedrock và Amazon SageMaker

- **Amazon Bedrock:** truy cập nhiều foundation model qua một API thống nhất, không cần quản lý hạ tầng; phù hợp khi muốn đưa GenAI vào ứng dụng nhanh.
- **Amazon SageMaker AI:** dùng khi cần kiểm soát sâu hơn, như fine-tune mô hình trên dữ liệu riêng, chọn mô hình mã nguồn mở từ SageMaker JumpStart và triển khai lên endpoint riêng.
- **Amazon SageMaker Unified Studio:** một không gian làm việc chung cho dữ liệu, phân tích và phát triển ứng dụng GenAI, kết nối được với Bedrock.
- **Cách chọn:** bắt đầu với Bedrock cho phần lớn bài toán; chuyển sang SageMaker khi cần tùy biến mô hình, tối ưu chi phí ở quy mô lớn hoặc yêu cầu riêng về hạ tầng.

### Xây dựng RAG

- **Bedrock Knowledge Bases:** nạp tài liệu từ Amazon S3, tự chia đoạn (chunking), tạo embedding và lưu vào vector store như Amazon OpenSearch Serverless hoặc Amazon S3 Vectors.
- **RetrieveAndGenerate:** tìm các đoạn liên quan rồi đưa cho mô hình làm ngữ cảnh, trả về câu trả lời kèm nguồn trích dẫn.
- **Metadata filtering:** lọc tài liệu theo phòng ban, ngày hiệu lực hoặc quyền truy cập để trả lời đúng phạm vi.
- **Bedrock Guardrails:** lọc nội dung đầu vào, đầu ra không an toàn và hạn chế lộ thông tin nhạy cảm.
- **Đánh giá:** dùng Bedrock Evaluations để so sánh chất lượng câu trả lời giữa các mô hình và cấu hình truy xuất.

### AI Agent và MCP

- **Amazon Bedrock Agents:** định nghĩa action group và dùng RETURN_CONTROL để ứng dụng tự xử lý lời gọi công cụ.
- **AgentCore Gateway – lớp trung gian MCP:** chuyển Lambda và OpenAPI thành MCP tool sau một endpoint chung, giúp agent gọi hệ thống nghiệp vụ qua một điểm truy cập có kiểm soát.
- **AgentCore Identity:** tách xác thực chiều vào (JWT của người dùng hoặc IAM của ứng dụng) với thông tin xác thực chiều ra khi gọi hệ thống đích, không đưa API key vào mã nguồn và prompt.
- **AgentCore Runtime và Memory:** triển khai agent viết bằng Strands Agents hoặc LangGraph, lưu bộ nhớ ngắn hạn và dài hạn giữa các phiên.
- **AgentCore Observability với CloudWatch:** theo dõi từng bước của agent, gồm tool nào được gọi, với tham số gì và mất bao lâu.

### DevOps và MLOps cho ứng dụng GenAI

- **Infrastructure as Code:** dùng AWS CloudFormation, AWS CDK hoặc Terraform để mô tả hạ tầng (S3, Knowledge Base, Lambda, API Gateway), dễ dựng lại cho các môi trường dev và prod.
- **CI/CD với AWS CodePipeline và AWS CodeBuild:** tự động kiểm tra, build và triển khai mỗi khi có thay đổi trên GitHub; thêm bước phê duyệt thủ công trước khi lên prod.
- **Container với Amazon ECR và Amazon ECS:** đóng gói backend hoặc agent thành container image, lưu trên ECR và chạy trên ECS với AWS Fargate.
- **MLOps với SageMaker Pipelines và Model Registry:** tự động hóa các bước chuẩn bị dữ liệu, fine-tune, đánh giá và đăng ký phiên bản mô hình trước khi triển khai lên endpoint.
- **Quản lý cấu hình và bí mật:** lưu prompt, model ID và tham số trong AWS Systems Manager Parameter Store; lưu API key trong AWS Secrets Manager thay vì để trong mã nguồn.
- **Giám sát:** dùng Amazon CloudWatch (log, metric, alarm) và AWS X-Ray để theo dõi độ trễ, lỗi và số token tiêu thụ; đặt cảnh báo chi phí với AWS Budgets.

### Demo

Trợ lý HR trả lời câu hỏi về quy định nghỉ phép bằng RAG trên Bedrock Knowledge Bases, sau đó tra cứu ngày phép và tạo đơn nghỉ thông qua các MCP tool sau AgentCore Gateway.

## Những Gì Học Được

- Bedrock giúp bắt đầu GenAI nhanh; SageMaker phù hợp khi cần tùy biến và kiểm soát mô hình sâu hơn. Hai dịch vụ có thể dùng kết hợp.
- RAG giúp mô hình trả lời theo dữ liệu mới nhất của doanh nghiệp mà không cần huấn luyện lại; chất lượng phụ thuộc nhiều vào cách chuẩn bị tài liệu và metadata.
- MCP cung cấp cách dùng công cụ chung cho agent, còn AgentCore Gateway giúp doanh nghiệp tận dụng API có sẵn thay vì viết lại.
- Danh tính và phân quyền cần được thiết kế theo từng công cụ; nên bắt đầu với công cụ chỉ đọc trước khi mở quyền ghi hoặc xóa dữ liệu.
- Ứng dụng GenAI cũng cần quy trình DevOps như ứng dụng thông thường: hạ tầng viết bằng code, pipeline có kiểm tra và phê duyệt, cùng với giám sát chi phí và chất lượng sau khi triển khai.

## Trải nghiệm trong event

Dù buổi chia sẻ khá ngắn nhưng nội dung rất thực tế. Tôi hiểu rõ hơn khi nào nên dùng Bedrock, khi nào cần SageMaker, và cách một ứng dụng đi từ chatbot RAG lên AI agent gọi công cụ thật qua AgentCore Gateway. Những nội dung này cũng liên quan trực tiếp đến các chủ đề tôi viết trong các bài blog.

### Một số hình ảnh khi tham gia sự kiện

<!--![Tham gia Cloud Mastery, DD/MM/YYYY](/images/4-EventParticipated/event3/DD-MM.jpg)-->
