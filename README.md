# AI-Powered-Procurement-Assistant
A complete, serverless automation project that uses AWS AI services to intelligently process vendor invoices, validate them against simulated SAP data, and handle exceptions.

💡 Project Summary
Manual invoice processing is a common business bottleneck—it's slow, prone to human error, and costly. This project tackles that problem by creating an automated pipeline on AWS. The system ingests vendor invoices, uses AI to extract key data, validates this data against procurement records, stores the result, and alerts staff about any discrepancies, all without human intervention.

✨ Key Features
Serverless Ingestion: Automatically triggers processing when an invoice (PDF, JPG, PNG) is uploaded to an S3 bucket.
AI-Powered Data Extraction: Uses Amazon Textract to accurately extract invoice details like Invoice ID and Total Amount, regardless of the invoice layout.
Enterprise Data Validation: Simulates a three-way match by validating the extracted data against a mock SAP system (built with a second Lambda function).
Persistent Storage: Records the outcome of every transaction (MATCH/MISMATCH) in a DynamoDB table for auditing and tracking.
Automated Exception Handling: If a validation mismatch occurs, an alert is automatically sent to the procurement team via Amazon SNS (email).
Generative AI Summarization: Leverages Amazon Bedrock (Anthropic Claude) to create a concise, human-readable summary of the processing result.

🏗️ Tech Stack
Compute: AWS Lambda
Storage: Amazon S3, Amazon DynamoDB
AI/ML: Amazon Textract, Amazon Bedrock
Messaging: Amazon SNS
Security: AWS IAM
Language: Python 3.9
