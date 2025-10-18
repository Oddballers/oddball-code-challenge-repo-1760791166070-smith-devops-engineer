# oddball-code-challenge-repo-1760791166070-smith-devops-engineer

# Coding Challenge

## Problem Description
Jane, as part of your application for the DevOps Engineer position at our company, we have created a coding challenge that reflects the responsibilities and skills required for a senior level role. In this challenge, you will be tasked with automating the deployment of a sample application using AWS, Terraform, and Docker.

## Requirements
- Create a Terraform script to provision an AWS EC2 instance.
- Use Docker to containerize a simple web application.
- Write a CI/CD pipeline using Jenkins to automate deployment to the EC2 instance.
- Ensure that the application is accessible via HTTP.

## Technical Specifications  
- Use Terraform 1.0 or higher.
- The EC2 instance should run a supported version of Ubuntu.
- The Docker container must expose port 80.
- The CI/CD pipeline should include build, test, and deployment stages.

## Starter Files

### File 1: `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0" # Ubuntu 20.04 LTS
  instance_type = "t2.micro"

  tags = {
    Name = "WebServer"
  }
}

resource "aws_security_group" "allow_http" {
  name        = "allow_http"
  description = "Allow HTTP traffic"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### File 2: `Dockerfile`
```dockerfile
FROM ubuntu:20.04

RUN apt-get update && apt-get install -y \
    python3 \
    python3-flask

COPY app.py /app.py

CMD ["python3", "/app.py"]
```

### File 3: `app.py`
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello, World!"

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=80)
```

## Sample Data (if applicable)
Not applicable for this challenge.

## Evaluation Criteria
- Correctness of the Terraform script.
- Proper Docker containerization of the application.
- Functionality of the CI/CD pipeline in Jenkins.
- Accessibility of the deployed application via HTTP.

## Submission Instructions
Please submit your solution as a zip file containing the Terraform script, Dockerfile, and application code. Ensure that all files are included and that your code is well-organized.