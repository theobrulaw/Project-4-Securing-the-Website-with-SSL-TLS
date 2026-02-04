# Project 4: Securing the Website with SSL/TLS

## Objective

This lab demonstrates how to secure a web application by enabling HTTPS using AWS Certificate Manager (ACM) and configuring SSL/TLS termination at the Elastic Load Balancer (ELB).

The project reflects real-world cloud security practices used to encrypt data in transit, protect user information, and meet compliance and trust requirements for production web applications.

---

## Architecture / Environment Overview

The environment consists of:

- AWS Certificate Manager (ACM) issued SSL/TLS certificate  
- Application Load Balancer (ALB) handling HTTPS connections  
- EC2 instances behind the load balancer serving application content  
- Amazon Route 53 domain routing (from Project 3)  
- Multi-AZ high availability architecture  

### Secure Traffic Flow

User (HTTPS) → ALB (SSL Termination) → EC2 (HTTP)


### Core Components

- **ACM Certificate:** Manages public SSL/TLS certificates  
- **Application Load Balancer:** Terminates HTTPS and forwards traffic  
- **Route 53:** Routes domain traffic securely to ALB  
- **EC2 Backend:** Serves content without managing certificates  

---

## Prerequisites

- Registered domain configured in Route 53  
- Existing ALB with EC2 target group  
- AWS account with ACM and ELB permissions  
- Basic understanding of HTTPS and TLS concepts  

---

## Steps Performed

1. Requested a public SSL/TLS certificate using ACM  
2. Validated domain ownership via DNS validation  
3. Attached ACM certificate to the ALB HTTPS listener  
4. Configured HTTP to HTTPS redirection  
5. Updated security groups to allow port 443 traffic  
6. Tested secure site access  
7. Verified certificate trust and encryption  

---

## Validation & Verification

Security was confirmed by:

- Successful HTTPS connection to the website  
- Browser trust indicator (lock icon) showing valid certificate  
- ACM certificate status marked as issued  
- HTTP requests automatically redirected to HTTPS  

### Key Observations

- SSL termination offloaded encryption from EC2 instances  
- No manual certificate renewal required with ACM  
- Improved performance and security posture  

---

## Security & Operational Considerations

- Encrypted data in transit prevents interception  
- Centralized certificate management reduces risk  
- Automatic certificate renewal via ACM  
- Load balancer simplifies HTTPS operations  

### Operational Trade-offs

- Slight latency overhead from TLS handshake  
- Dependence on ALB for encryption layer  
- Requires proper DNS validation  

---

## Lessons Learned

- HTTPS is mandatory for production-grade applications  
- ACM simplifies certificate lifecycle management  
- SSL termination improves scalability and maintainability  

### Future Improvements

- Enforce modern TLS policies  
- Add AWS WAF for application-layer protection  
- Implement HSTS headers  
- Monitor TLS metrics in CloudWatch  

---

## Project Summary

Enabled secure HTTPS communication by integrating AWS Certificate Manager with an Elastic Load Balancer to perform SSL/TLS termination and protect user data in transit.

This project demonstrates cloud-native security best practices for production web applications.
