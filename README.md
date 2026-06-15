# AWS Serverless URL Shortener

**A fully functional serverless URL shortener built with AWS Lambda, DynamoDB, and API Gateway**

![Redirect Working](redirect-working.png)

---

## 📋 Project Summary

Built a complete **serverless URL shortener** that converts long URLs into short, shareable links. Visiting the short link automatically redirects users to the original URL.

**Live Example**: `https://f96sxt7l0f.execute-api.us-east-1.amazonaws.com/prod/{yO8E7d}`

**Status**: Fully Working | Serverless Architecture

---

## 🎯 Objectives & Achievements

- Designed and implemented a complete serverless backend
- Used DynamoDB for persistent storage
- Built business logic in AWS Lambda (Python)
- Created RESTful API with API Gateway (POST + dynamic routing)
- Handled redirects using HTTP 301
- Configured CORS and proper error handling

---

## 🛠️ Technologies Used

- **AWS Lambda** (Python 3.12)
- **Amazon DynamoDB**
- **Amazon API Gateway** (REST + Proxy)
- **Serverless Architecture**

---

## 📸 Project Highlights

### 1. Creating Short URL
![Create Short URL](create-short-url.png)

### 2. Redirect in Action
![Redirect Working](redirect-working.png)

### 3. Lambda Function
![Lambda Code](lambda-code.png)

### 4. DynamoDB Storage
![DynamoDB](dynamodb-table.png)

### 5. API Gateway Setup
![API Gateway](api-gateway-resources.png)

### 6. Testing
![Testing](testing.png)

---

## 🧩 Architecture

- `POST /shorten` → Generates short code + saves to DynamoDB
- `GET /{yO8E7d}` → Looks up URL and returns 301 Redirect

Fully serverless — scales automatically and costs nearly nothing.

---

## 💡 Skills Demonstrated

- Serverless application design
- Event-driven architecture
- NoSQL data modeling
- API Gateway + Lambda integration
- CORS configuration
- HTTP redirects and error handling

---

## 🚀 How to Replicate

1. Create DynamoDB table `urls`
2. Create Lambda with the provided code
3. Set up API Gateway with proxy resource `{short_code+}`
4. Grant Lambda DynamoDB permissions
5. Deploy and test

---

**Built with ❤️ on AWS Free Tier**  
**Completed**: June 2026
