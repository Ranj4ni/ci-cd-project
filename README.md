# CI/CD Pipeline Project

🚀 **End-to-End CI/CD Pipeline using Jenkins, Docker, Terraform, and AWS**

This project demonstrates a full **CI/CD pipeline** where a Flask web application is automatically built, Dockerized, deployed, and hosted on an AWS EC2 instance using Jenkins and Terraform.

---

## **Features**

- Automated CI/CD pipeline with Jenkins.
- Dockerized Flask application for consistent deployment.
- AWS EC2 hosting provisioned via Terraform.
- Version control with Git & GitHub.
- Automatic build & deployment when code is pushed to GitHub.
- Example message shows on browser:  
  `🚀 CI/CD Pipeline Working Successfully!`

---

## **Technologies Used**

| Technology | Purpose |
|------------|---------|
| Jenkins | Automate build, test, and deployment |
| Docker | Containerize the application |
| Terraform | Provision cloud infrastructure on AWS |
| AWS EC2 | Host the application |
| Python Flask | Sample web application |
| Git & GitHub | Version control |

---

## **Project Structure**

ci-cd-project/
├── app/ # Flask application
│ └── app.py
├── Dockerfile # Docker build instructions
├── Jenkinsfile # Jenkins pipeline definition
├── main.tf # Terraform configuration
├── variables.tf # Terraform variables
├── outputs.tf # Terraform outputs
├── README.md # This documentation

---

## **Prerequisites**

- **AWS Account** with IAM user having EC2 permissions.
- **Terraform** installed locally.
- **Docker** installed locally or on the Jenkins server.
- **Jenkins** installed on EC2 or local server.
- Git installed.

---

## **Step 1: Clone the Repository**

```bash
git clone https://github.com/Ranj4ni/ci-cd-project.git
cd ci-cd-project
Step 2: Provision AWS Infrastructure with Terraform
terraform init
terraform apply
Step 3: Copy Project to EC2 (Optional if using Git)

If you want to copy the project manually:

scp -i /path/to/ubuntu-newkey.pem -r ~/ci-cd-project ubuntu@<EC2_PUBLIC_IP>:/home/ubuntu/

Step 4: Build and Run Docker Container
cd app
docker build -t myapp:latest .
docker run -d -p 5000:5000 myapp:latest


Access the app in browser: http://<EC2_PUBLIC_IP>:5000

You should see:

🚀 CI/CD Pipeline Working Successfully!
Running on: <docker_container_id>

Step 5: Configure Jenkins Pipeline

Open Jenkins Dashboard: http://<EC2_PUBLIC_IP>:8080

Create a New Pipeline.

Select Pipeline from SCM → Git.

Repository URL: https://github.com/Ranj4ni/ci-cd-project.git

Credentials: Add your GitHub credentials or Personal Access Token.

Pipeline script path: Jenkinsfile

Save and run.

Jenkins will:

Pull code from GitHub

Build Docker image

Run Docker container on EC2

Deploy the Flask app

Step 6: Test the Pipeline

Push a change to GitHub:

git add .
git commit -m "Test pipeline"
git push origin main
Jenkins automatically triggers the pipeline.

Verify the app is updated at: http://<EC2_PUBLIC_IP>:5000
