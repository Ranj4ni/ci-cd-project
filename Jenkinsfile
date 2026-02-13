pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "myapp:latest"                  // Docker image name
        EC2_IP = "3.91.7.79"                           // EC2 public IP
        SSH_KEY = credentials('ec2-ssh-key')           // SSH key stored in Jenkins
        GITHUB_CREDS = credentials('github-creds')     // GitHub credentials
        TERRAFORM_DIR = "terraform"                    // Terraform folder
    }

    options {
        timestamps()                                   // Adds timestamps to console logs
        ansiColor('xterm')                             // Colorful logs
        buildDiscarder(logRotator(numToKeepStr: '10')) // Keep last 10 builds
    }

    stages {

        // -----------------------------
        stage('Clone Repository') {
            steps {
                echo "Cloning repository from GitHub..."
                git branch: 'main',
                    url: 'https://github.com/Ranj4ni/ci-cd-project.git',
                    credentialsId: 'github-creds'
            }
        }

        // -----------------------------
        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t $DOCKER_IMAGE ./app'
            }
        }

        // -----------------------------
        stage('Deploy to EC2') {
            steps {
                echo "Deploying Docker container to EC2..."
                sshagent(['ec2-ssh-key']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ubuntu@$EC2_IP \\
                        'docker stop myapp || true && docker rm myapp || true'
                    
                    scp -o StrictHostKeyChecking=no -r ./app ubuntu@$EC2_IP:/home/ubuntu/
                    
                    ssh -o StrictHostKeyChecking=no ubuntu@$EC2_IP \\
                        'docker run -d --name myapp -p 5000:5000 $DOCKER_IMAGE'
                    """
                }
            }
        }

        // -----------------------------
        stage('Terraform Apply') {
            steps {
                echo "Applying Terraform configuration..."
                dir("$TERRAFORM_DIR") {
                    sh 'terraform init'
                    sh 'terraform apply -auto-approve'
                }
            }
        }
    }

    // -----------------------------
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please check logs.'
        }
    }
}
