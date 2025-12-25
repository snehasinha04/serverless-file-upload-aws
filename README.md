
# Serverless File Upload & Processing System (AWS)
## Project Overview
This project is a serverless file upload application built using AWS services. Users upload files through a REST API created with AWS API Gateway. The uploaded files are securely stored in Amazon S3.

Whenever a file is uploaded, an AWS Lambda function is automatically triggered to process the data using an event-driven architecture. Application activity, execution details, and errors are monitored using Amazon CloudWatch Logs, helping track performance and troubleshoot issues.

The system is scalable, cost-efficient, and does not require server management, making it suitable for real-world production use.
## Tech Stack

- AWS Lambda 
- Amazon API Gateway (REST API)
- Amazon S3
- AWS IAM (Least Privilege Roles)
- Amazon CloudWatch

## Architecture
Client → API Gateway → Lambda → S3 → Lambda → CloudWatch

## AWS Services Used
- AWS Lambda
- Amazon API Gateway (POST/upload)
- Amazon S3
- AWS IAM
- Amazon CloudWatch Logs

## Key Features
- Secure REST API for file uploads
- Event-driven processing using AWS Lambda
- Least-privilege IAM roles
- Automatic scaling with serverless architecture
- Monitoring with CloudWatch

## API Testing
### Endpoint

```http
POST /prod/upload
```
### Deployed URL (AWS API Gateway):

```http
https://zmerz6ngb7.execute-api.ap-south-1.amazonaws.com/prod/upload
```

### Sample Request

```http
{
  "content": "Hello from Postman"
}
```

### Response

```#
{
  "message": "File uploaded successfully"
}
```

<p align="center">

<img src="https://github.com/user-attachments/assets/0c064eca-ebc9-4b11-a18d-793741c869c9"  width="400" alt="image" style="margin-right:50px;"/>
  
  
  <img src="https://github.com/user-attachments/assets/37139858-283c-47fe-ba91-b5672c754aaf" width="400" alt="image" />
</p>

Note: API Gateway must be deployed to the prod stage before testing.

## The following screenshots are included in this repository as proof of successful execution:
- API Gateway deployment

<img src="https://github.com/user-attachments/assets/65b6be90-d7bb-4f1c-9689-88eddeaa98a7" width="400" alt="image" />

- Postman test result (200 OK response)

<img src="https://github.com/user-attachments/assets/641dfd0c-ed7c-4821-8045-0adb0bd46be9" width="400" alt="image" />

- Uploaded file visible in Amazon S3
  
<img src="https://github.com/user-attachments/assets/0e9d84fa-8fbb-4c39-8d56-cae348483f24" width="400" alt="image" />

- AWS CloudWatch log streams confirming Lambda execution
  
<img src="https://github.com/user-attachments/assets/0832a697-4884-49d6-bb38-0bfe55f56451" width="400" alt="image" />



