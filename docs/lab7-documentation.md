# Lab 7 - DevOps and Automation

## 1. Git and GitHub
A GitHub repository was created to maintain project files and track changes.
Git supports version control, commits, branches, and collaboration.

## 2. Docker
A Dockerfile was created using the Nginx Alpine image.
It copies the HTML application into the Nginx web directory.

## 3. Terraform
Terraform configuration was created in main.tf.
It demonstrates Infrastructure as Code through project output values.

## 4. GitHub Actions
A CI workflow was created in .github/workflows/ci.yml.
It checks required files and performs basic HTML validation on pushes
and pull requests to the main branch.

## 5. CI and CD
Continuous Integration (CI) automatically checks code changes.
Continuous Delivery/Deployment (CD) automates preparing or releasing
the application.

## 6. Security
Secrets and passwords should never be stored directly in repository files.
Sensitive deployment credentials should be stored as GitHub Actions secrets.

## 7. Conclusion
This lab demonstrates the basic DevOps workflow using Git, GitHub,
Docker, Terraform, and GitHub Actions.