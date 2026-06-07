# Cloud-Based Deployment of 2048 Game Using Docker and AWS

## 📌 Project Overview

This project demonstrates the cloud-based deployment of the popular **2048 Game** using modern **Cloud Computing** and **DevOps** technologies. The application is containerized using **Docker** and deployed on **Amazon Web Services (AWS)** using **EC2** and **Elastic Beanstalk**.

The primary objective of this project is to gain practical experience in cloud deployment, containerization, Linux server management, networking, and DevOps practices while hosting a web application in a real-world cloud environment.

---

## 🎯 Objectives

- Containerize a web application using Docker.
- Deploy the application on AWS EC2.
- Automate deployment using AWS Elastic Beanstalk.
- Understand cloud infrastructure and server management.
- Gain hands-on experience with DevOps workflows.
- Learn application hosting and deployment automation.

---

## 🛠 Technologies Used

| Technology | Purpose |
|------------|----------|
| Docker | Containerization |
| Dockerfile | Container Configuration |
| AWS EC2 | Virtual Cloud Server |
| AWS Elastic Beanstalk | Automated Deployment |
| Ubuntu Linux | Server Operating System |
| Nginx | Web Server |
| MobaXterm | SSH Connectivity |
| HTML, CSS, JavaScript | Frontend Development |

---

## ☁️ Cloud Architecture

```text
User
  │
  ▼
Web Browser
  │
  ▼
AWS Elastic Beanstalk
  │
  ▼
Docker Container
  │
  ▼
Nginx Web Server
  │
  ▼
2048 Game Application
```

---

## 📂 Project Workflow

1. Study Cloud Computing and DevOps concepts.
2. Install and configure Docker.
3. Create Dockerfile.
4. Build Docker Image.
5. Run and test container locally.
6. Create AWS EC2 instance.
7. Configure Security Groups.
8. Connect using SSH (MobaXterm).
9. Install Docker on EC2.
10. Transfer project files.
11. Deploy application on EC2.
12. Deploy using AWS Elastic Beanstalk.
13. Test and verify deployment.

---

## 🚀 Features

- Interactive 2048 Game Interface
- Docker Containerization
- Cloud Deployment on AWS
- AWS EC2 Integration
- Elastic Beanstalk Deployment
- Linux-Based Server Environment
- Remote Server Management via SSH
- Portable and Consistent Deployment Environment

---

## 📦 Docker Setup

### Build Docker Image

```bash
docker build -t 2048-game .
```

### Run Docker Container

```bash
docker run -d -p 80:80 2048-game
```

### Access Application

```text
http://localhost
```

---

## ☁️ AWS Deployment

### EC2 Deployment

1. Create an EC2 Instance (Ubuntu/Amazon Linux).
2. Configure Security Groups:
   - SSH (22)
   - HTTP (80)
   - HTTPS (443)
3. Connect using SSH.
4. Install Docker.
5. Transfer project files.
6. Build and run Docker container.
7. Access the application using the EC2 Public IP.

### Elastic Beanstalk Deployment

1. Create Elastic Beanstalk Application.
2. Select Docker Platform.
3. Upload Deployment Package.
4. Configure Environment.
5. Deploy Application.
6. Access the generated application URL.

---

## 📊 Project Outcomes

This project provided practical experience in:

- Cloud Computing
- Docker Containerization
- DevOps Practices
- Linux Server Administration
- Networking and Security Configuration
- AWS Infrastructure Management
- Web Application Hosting

---

## ⚠️ Limitations

- Supports deployment of a single application.
- No user authentication system.
- No database integration.
- Dependent on AWS services.
- No multiplayer functionality.
- No leaderboard or score storage.

---

## 🔮 Future Enhancements

- CI/CD Pipeline Integration
- Kubernetes Deployment
- Database Integration
- Multiplayer Support
- Mobile-Friendly Version
- HTTPS and Custom Domain Configuration
- AI-Based Gameplay Features
- Load Balancing and Scalability Improvements

---

## 📚 Learning Outcomes

Through this project, I gained hands-on experience in:

- AWS EC2 and Elastic Beanstalk
- Docker and Containerization
- Linux Server Management
- Networking Concepts
- Cloud-Based Application Deployment
- DevOps Workflow Implementation

---

## 👨‍💻 Author

**Paritosh Ashutosh Vadawale**  
B.Sc. Data Science, Semester VI  
GSFC University, Vadodara, Gujarat

---

## 📖 References

- Docker Documentation
- AWS Documentation
- AWS EC2 Documentation
- AWS Elastic Beanstalk Documentation
- Nginx Documentation
- Ubuntu Documentation

---

## 📄 License

This project was developed for educational and academic purposes as part of the Bachelor of Science in Data Science curriculum at GSFC University.
