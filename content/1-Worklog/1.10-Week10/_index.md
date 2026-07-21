---
title: "Week 10 Worklog"
date: 2026-07-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Test invoice OCR with sample documents.
* Extract key fields such as store name, invoice date, and total amount.
* Try Amazon Bedrock for simple spending analysis.
* Save the results into the database for review.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Test invoice recognition using Amazon Textract with sample files. <br> - Review the extracted fields. | 06/07/2026 | 06/07/2026 | [Amazon Bedrock Model Access](https://000039.awsstudygroup.com/vi/2-lbed/2.2/2.2.2/) |
| 3 | - Extract and verify key information such as store name, date, and total amount. | 07/07/2026 | 07/07/2026 | Tài liệu dự án FinVantage |
| 4 | - Review how invoice content can be grouped into spending categories. | 08/07/2026 | 08/07/2026 | Tài liệu dự án FinVantage |
| 5 | - Try Amazon Bedrock to generate simple spending insights and recommendations. | 09/07/2026 | 09/07/2026 | [Amazon Bedrock Model Access](https://000039.awsstudygroup.com/vi/2-lbed/2.2/2.2.2/) |
| 6 | - Save the extracted and processed data into PostgreSQL and check the stored result. | 10/07/2026 | 10/07/2026 | [RDS PostgreSQL](https://000116.awsstudygroup.com/vi/) |

### Week 10 Achievements:

* I tested OCR on sample invoices and extracted several important fields such as store name, date, and total amount.

* I started grouping transaction information into simple spending categories.

* I also tried Bedrock for basic analysis and suggestion generation before saving the results into the database.

* The process worked on sample data, but accuracy still depended on the quality of the invoice image.

* I understood that the pipeline from invoice data to analysis still needed more improvement.