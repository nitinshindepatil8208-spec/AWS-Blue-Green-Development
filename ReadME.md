# 🚀 AWS Blue-Green Deployment Project

### Cloud Deployment Project Using AWS EC2, Application Load Balancer and Target Groups

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![EC2](https://img.shields.io/badge/Compute-EC2-yellow)
![ALB](https://img.shields.io/badge/Networking-Application_Load_Balancer-blue)
![Deployment](https://img.shields.io/badge/Strategy-Blue--Green-brightgreen)

## 📌 Project Overview

This project demonstrates the implementation of a Blue-Green Deployment architecture on Amazon Web Services (AWS).

Blue-Green Deployment is a deployment strategy that uses two separate environments:

- **Blue Environment:** Current application environment.
- **Green Environment:** New application environment.

The project uses Amazon EC2 instances, Application Load Balancer (ALB), and separate Target Groups to manage application traffic and explore controlled deployments with minimal downtime.

## 🎯 Project Objectives

- Understand Blue-Green Deployment.
- Launch and configure Amazon EC2 instances.
- Configure an Application Load Balancer.
- Create separate Target Groups.
- Configure health checks.
- Configure Security Groups.
- Understand application traffic switching.

## 🏗️ Architecture

```text
                 Users / Clients
                       |
                       v
             Application Load Balancer
                       |
                       v
                Listener Rules
                       |
              +--------+--------+
              |                 |
              v                 v
        Blue Target Group  Green Target Group
              |                 |
              v                 v
           Blue EC2           Green EC2
        (Environment A)    (Environment B)
```

**Traffic Flow:** Users access the application through the Application Load Balancer. The ALB forwards requests to the configured Target Group, which routes traffic to healthy EC2 instances.

## 🛠️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts application environments |
| Application Load Balancer | Distributes incoming requests |
| Target Groups | Manage registered EC2 instances |
| Amazon VPC | Provides networking |
| Security Groups | Control network access |
| Health Checks | Monitor target health |

## 🔄 Implementation Steps

### 1. Create VPC

- Create AWS VPC.
- Configure public subnets.
- Create and attach Internet Gateway.
- Configure Route Table.

### 2. Create Blue Environment

- Launch Blue EC2 instance.
- Configure Security Group.
- Deploy the application.
- Register EC2 with Blue Target Group.

### 3. Create Green Environment

- Launch Green EC2 instance.
- Configure Security Group.
- Deploy the new application version.
- Register EC2 with Green Target Group.

### 4. Configure Application Load Balancer

- Create Application Load Balancer.
- Configure listener.
- Create separate Target Groups.
- Configure forwarding rules.
- Verify target health.

### 5. Traffic Switching

- Configure traffic routing between Blue and Green environments.
- Verify the destination environment.
- Test application availability through ALB DNS.

### 6. Testing and Validation

- Check EC2 instance status.
- Verify Target Group health.
- Open the application using ALB DNS.
- Confirm application connectivity.

## 📸 Project Screenshots

All project screenshots are available in the `Screenshot/` directory.

### 1. EC2 Instances

![EC2 Instances](Screenshot/ec2-instances.png.png)

### 2. Application Load Balancer

![Application Load Balancer](Screenshot/load-balancer.png.png)

### 3. Target Groups

![Target Groups](Screenshot/target-group.png.png)

### 4. Deployment Test

![Deployment Test](Screenshot/deployment-test.png.png)

### 5. Deployment Test 2

![Deployment Test 2](Screenshot/deployment-test2.png.png)

## 🔐 Security Considerations

- Allow only required network traffic.
- Restrict SSH access to trusted IP addresses.
- Configure appropriate Security Group rules.
- Never upload AWS access keys or private keys to GitHub.
- Delete unused AWS resources after testing to avoid unnecessary charges.

## 📚 Key Learnings

Through this project, I gained practical knowledge of:

- AWS EC2 configuration.
- Application Load Balancer.
- Target Group configuration.
- AWS VPC and networking.
- Security Group management.
- Application traffic routing.
- Blue-Green Deployment concepts.
- Cloud troubleshooting.

## 🚀 Future Improvements

- Automate deployments using Jenkins.
- Implement CI/CD pipelines.
- Use Terraform for Infrastructure as Code.
- Add CloudWatch monitoring.
- Implement automated rollback.

## 👨‍💻 Author

**Nitin Shinde**

Computer Engineering Graduate | Aspiring DevOps & Cloud Engineer

- GitHub: [nitinshindepatil8208-spec](https://github.com/nitinshindepatil8208-spec)
- LinkedIn: [Connect on LinkedIn](https://www.linkedin.com/in/nitin-shinde-854622301/)

## ⭐ Acknowledgements

This project was developed as part of my hands-on learning journey in AWS Cloud Computing and DevOps Engineering.

Thank you for visiting my project repository!