# Deploying a Flask API

This is the project starter repo for the course **Server Deployment, Containerization, and Testing**.

In this project, you will containerize and deploy a Flask API to a Kubernetes cluster using **Docker**, **AWS EKS**, **CodePipeline**, and **CodeBuild**.

The Flask app used in this project includes a simple API with three endpoints:

* `GET '/'`: A simple health check that returns the response `'Healthy'`.
* `POST '/auth'`: Accepts email and password as JSON arguments and returns a JWT based on a custom secret.
* `GET '/contents'`: Requires a valid JWT and returns the unencrypted contents of the token.

The app uses a secret set as the environment variable `JWT_SECRET` to produce a JWT. The built-in Flask server is suitable for local development, but in production, you will use the production-ready [Gunicorn](https://gunicorn.org/) server.

---

## 🔧 Prerequisites

* **Docker Desktop** - [Install Docker](https://docs.docker.com/install/)

* **Git** - [Download Git](https://git-scm.com/downloads)

* **Code editor** - [Download VS Code](https://code.visualstudio.com/download)

* **AWS Account**

* **Python** (v3.7 - v3.9)

  ```bash
  python --version
  ```

  [Download Python](https://www.python.org/downloads/)

* **PIP** 19.x or higher

  ```bash
  pip --version
  pip install --upgrade pip==20.2.3
  ```

* **Terminal**

  * Mac/Linux: Default terminal
  * Windows: GitBash or WSL

* **Command line utilities**

  * **AWS CLI** - Configured with:

    ```bash
    aws configure
    aws configure set region us-east-2
    ```

    *(Avoid `us-east-1` due to potential provisioning issues)*

  * **EKSCTL** - [Install eksctl](https://eksctl.io/introduction/#installation)

  * **KUBECTL** - [Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

---

## 🚀 Initial Setup

**Project file structure**

   ```bash
   .
   ├── Dockerfile 
   ├── README.md
   ├── aws-auth-patch.yml       # ToDo
   ├── buildspec.yml            # ToDo
   ├── ci-cd-codepipeline.cfn.yml  # ToDo
   ├── iam-role-policy.json     # ToDo
   ├── main.py
   ├── requirements.txt
   ├── simple_jwt_api.yml
   ├── test_main.py             # ToDo
   └── trust.json               # ToDo 
   ```

---

## ✅ Project Steps

1. Create a `Dockerfile` for the Flask app
2. Build and test the Docker image locally
3. Create an **EKS** cluster
4. Store a secret in **AWS Parameter Store**
5. Set up **AWS CodePipeline** with GitHub integration
6. Create a **CodeBuild** stage to build, test, and deploy the app

---

## 🌐 Application Endpoint

**Deployed EKS Endpoint URL**:
👉 [https://6E20A4EE0F78779110029A9A626F46E1.gr7.us-east-1.eks.amazonaws.com](https://6E20A4EE0F78779110029A9A626F46E1.gr7.us-east-1.eks.amazonaws.com)

---

Let me know if you want this saved to a file or pushed to your GitHub repo automatically.
