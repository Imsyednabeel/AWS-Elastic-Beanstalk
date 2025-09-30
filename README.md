# 🚀 Deploying a PHP Application on AWS Elastic Beanstalk  

## 📌 Project Overview  
This project demonstrates deploying a **PHP web application** on **AWS Elastic Beanstalk**.  
The environment is configured for **high availability**, **auto scaling**, and **load balancing**, ensuring reliability and fault tolerance.  

---

## 🏗️ Architecture  
- **Elastic Beanstalk Environment**: Web Server (PHP)  
- **EC2 Instances**: Auto Scaling group (1–2 instances) across multiple AZs  
- **Load Balancer**: Dedicated Application Load Balancer (ALB)  
- **Networking**: Custom VPC with public subnets (us-east-2a, us-east-2b)  
- **IAM Roles**: Service role & EC2 instance profile for EB operations  
- **Security**: Custom Security Group (`nab-CICD`)  
- **Code Deployment**: Local file upload (`index.php`)  

---

## ⚙️ Implementation Steps  

### 1. Environment Setup  
- Environment Tier: **Web Server Environment**  
- Application Name: `my-php-demo-app`  
- Environment Name: `my-php-demo-app-env`  
- Domain: `php-demo-app.us-east-2.elasticbeanstalk.com`  
- Description: *Contains a simple PHP website*  

### 2. Platform Configuration  
- Platform: **PHP**  
- Platform Branch: *PHP 8.4 on 64bit Amazon Linux 2023*  
- Version: `4.7.0 (Recommended)`  

### 3. Application Deployment  
- Uploaded `index.php` (local file, <500MB).  
- Versioned via Elastic Beanstalk application bundles.  

### 4. Service Access  
- Service Role: `Nab-aws-elasticbeanstalk-service-role`  
- EC2 Instance Profile: `Nab-aws-elasticbeanstalk-ec2-role`  
- EC2 Key Pair: `ci/cd`  

### 5. Networking & Security  
- VPC: `vpc-nabeel (10.0.0.0/16)`  
- Subnets:  
  - `us-east-2a (10.0.1.0/24)`  
  - `us-east-2b (10.0.2.0/24)`  
- Public IPs: Enabled  
- Security Group: `nab-CICD`  

### 6. Capacity & Auto Scaling  
- Environment Type: **Load Balanced**  
- Auto Scaling Group:  
  - Min Instances: **1**  
  - Max Instances: **2**  
- Fleet Composition: **On-Demand Instances**  

### 7. Load Balancer Configuration  
- **Type**: Dedicated Application Load Balancer (ALB)  
- Subnets: Public subnets across AZs  
- Listener: Port **80 (HTTP)** → Default process  

---

## ✅ Outcome  
- Successfully deployed a PHP application using Elastic Beanstalk.  
- Achieved **high availability** with auto scaling across AZs.  
- Application accessible at:  

👉 [php-demo-app.us-east-2.elasticbeanstalk.com](http://php-demo-app.us-east-2.elasticbeanstalk.com)  

---

## 📸 Screenshots  
*(Add your screenshots inside a `/screenshots` folder in the repo and reference them here)*  

```markdown
![Configure Environment](screenshots/config-env.png)  
![Platform Setup](screenshots/platform.png)  
![Application Deployment](screenshots/deploy.png)  
![Load Balancer](screenshots/load-balancer.png)  
```

---

## 🔑 Key Learnings  
- Elastic Beanstalk simplifies deployments while handling infrastructure automatically.  
- **IAM roles & security groups** are essential for secure operations.  
- Combining **Auto Scaling + Load Balancing** ensures uptime and reliability.  
- Networking choices (VPC, subnets) play a critical role in availability and security.  

---

## 📂 Repository Structure  
```
├── index.php
├── README.md
└── screenshots/
```

---

## 🛠️ Technologies Used  
- **AWS Elastic Beanstalk**  
- **Amazon EC2**  
- **Application Load Balancer**  
- **VPC, Subnets, Security Groups**  
- **IAM Roles & Policies**  
- **PHP 8.4 on Amazon Linux 2023**  

---

## 🌐 Author  
👤 **Syed Muhammad Nabeel Mustafa**  
- AWS Certified Cloud Practitioner ☁️  
- Advocate & Software Engineer ⚖️💻  
- Exploring **Cloud, AI & LegalTech** 🚀  
