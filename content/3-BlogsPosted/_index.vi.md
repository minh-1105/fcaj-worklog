---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tại đây là danh sách các blog mình đã đăng trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj). Ba bài viết nối tiếp nhau thành một series: chatbot RAG, kết nối công cụ cho AI agent, rồi quản lý hạ tầng bằng Terraform.

### [Blog 1 - Chatbot RAG trên AWS: hỏi tài liệu nội bộ, trả lời kèm nguồn](3.1-Blog1/)

Blog này trình bày kiến trúc chatbot RAG trên Amazon Bedrock để hỏi đáp tài liệu nội bộ và trả lời kèm nguồn trích dẫn. Bài viết đi qua luồng nạp tài liệu (S3, EventBridge, Lambda, Bedrock Knowledge Base), luồng hỏi đáp (CloudFront, WAF, API Gateway, Lambda, RetrieveAndGenerate, DynamoDB), phân quyền tài liệu với Cognito và những gì cần theo dõi khi đưa vào sử dụng thật.

### [Blog 2 - Kết nối MCP tool cho AI agent doanh nghiệp trên AWS: chọn cách nào?](3.2-Blog2/)

Blog này giải thích cách cho AI agent sử dụng công cụ nghiệp vụ qua MCP và Amazon Bedrock AgentCore Gateway. Bài viết so sánh ba cách xây dựng lớp agent (Bedrock Agents với RETURN_CONTROL, Responses API gọi tool phía máy chủ, và agent tự xây trên AgentCore Runtime), đồng thời trình bày cách kiểm soát hành động bằng xác thực chiều vào/chiều ra và AgentCore Policy.

### [Blog 3 - Dựng chatbot RAG trên AWS bằng Terraform: từ sơ đồ đến hạ tầng có thể triển khai lại](3.3-Blog3/)

Blog này chuyển kiến trúc chatbot RAG sang Terraform, chia thành sáu module, dùng state chung trên S3 có khóa. Bài viết mô tả pipeline GitHub Actions dùng OIDC, tách role plan/apply và phê duyệt khi lên prod, cùng các điểm dễ bỏ sót như trạng thái ingestion, số chiều vector index, WAF tại us-east-1 và xử lý drift.
