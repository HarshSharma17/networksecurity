# 🛡️ Network Security - End-to-End Machine Learning Project

\<p align="center">   \<b>An End-to-End Machine Learning Pipeline for Network Security and Phishing Data Classification\</b> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.13-blue?logo=python](https://img.shields.io/badge/Python-3.13-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange?logo=scikitlearn](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange?logo=scikitlearn)" />   \<img src="[https://img.shields.io/badge/Database-MongoDB-green?logo=mongodb](https://img.shields.io/badge/Database-MongoDB-green?logo=mongodb)" />   \<img src="[https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi)" />   \<img src="[https://img.shields.io/badge/Experiment%20Tracking-MLflow-blue?logo=mlflow](https://img.shields.io/badge/Experiment%20Tracking-MLflow-blue?logo=mlflow)" />   \<img src="[https://img.shields.io/badge/Container-Docker-2496ED?logo=docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker)" />   \<img src="[https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws](https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws)" />   \<img src="[https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions)" /> \</p>

---

## 📌 Project Overview

Network Security is an end-to-end Machine Learning project designed to build an automated data processing and classification pipeline for network security-related data.

The project focuses on transforming raw data into meaningful features, validating datasets, training machine learning models, and making predictions through a web-based API.

Unlike a standalone machine learning notebook, this project follows a modular, production-oriented architecture that integrates data ingestion, validation, transformation, model training, experiment tracking, API development, containerization, and cloud deployment.

The application also integrates MongoDB Atlas for data storage and uses AWS infrastructure with Docker and GitHub Actions to support deployment automation.

## 🎯 Project Objectives

- Build a modular and reusable machine learning pipeline.
- Automate data ingestion from MongoDB Atlas.
- Validate incoming datasets against predefined schemas.
- Perform data transformation and preprocessing.
- Train and evaluate machine learning models.
- Track machine learning experiments using MLflow.
- Develop a FastAPI application for model predictions.
- Containerize the application using Docker.
- Deploy the application on AWS EC2 using Amazon ECR.
- Implement CI/CD automation using GitHub Actions.

## 🏗️ System Architecture

The project follows a modular pipeline architecture.

```mermaid
flowchart TD
    A[Raw Network Security Data] --> B[MongoDB Atlas]
    B --> C[Data Ingestion]
    C --> D[Data Validation]
    D --> E[Data Transformation]
    E --> F[Model Training]
    F --> G[Model Artifacts]
    F --> H[MLflow Experiment Tracking]
    G --> I[FastAPI Application]
    I --> J[Prediction Interface]
    J --> K[Prediction Results]
    I --> L[Docker Container]
    L --> M[Amazon ECR]
    M --> N[AWS EC2]
    O[GitHub Actions] --> M
    O --> N
```

### Pipeline Workflow

1. **Data Ingestion:** Retrieves raw data from MongoDB Atlas and prepares it for further processing.
2. **Data Validation:** Checks incoming datasets against the predefined data schema.
3. **Data Transformation:** Performs preprocessing and prepares features for machine learning.
4. **Model Training:** Trains machine learning models using the processed dataset.
5. **Experiment Tracking:** Uses MLflow to track machine learning experiments.
6. **Model Persistence:** Saves trained models and preprocessing objects as serialized artifacts.
7. **Prediction:** Loads the trained model and generates predictions through the FastAPI application.
8. **Deployment:** Packages the application into a Docker image and deploys it on AWS infrastructure.

## 🛠️ Technology Stack

| Category             | Technologies    |
| -------------------- | --------------- |
| Programming Language | Python 3.13     |
| Data Processing      | Pandas, NumPy   |
| Machine Learning     | Scikit-learn    |
| Experiment Tracking  | MLflow, DagsHub |
| Database             | MongoDB Atlas   |
| API Development      | FastAPI         |
| API Server           | Uvicorn         |
| Serialization        | Dill            |
| Containerization     | Docker          |
| Cloud Infrastructure | AWS EC2         |
| Container Registry   | Amazon ECR      |
| CI/CD                | GitHub Actions  |
| Version Control      | Git & GitHub    |

## 📂 Project Structure

```text
NetworkSecurity/
│
├── .github/
│   └── workflows/             # CI/CD workflow configurations
│
├── data_schema/                # Dataset schema definitions
│
├── networksecurity/
│   │
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_validation.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   │
│   ├── constant/               # Project constants
│   ├── entity/                 # Configuration and artifact entities
│   ├── exception/              # Custom exception handling
│   ├── logging/                # Logging configuration
│   ├── pipeline/               # Training pipeline orchestration
│   └── utils/                  # Utility and ML helper functions
│
├── templates/                  # HTML prediction templates
│
├── final_model/                # Saved model and preprocessing artifacts
│
├── app.py                      # FastAPI application
├── main.py                     # Training pipeline entry point
├── push_data.py                # MongoDB data ingestion utility
│
├── Dockerfile                  # Docker image configuration
├── requirements.txt            # Python dependencies
├── setup.py                    # Package configuration
├── .gitignore
├── .dockerignore
└── README.md
```

## 🔄 Machine Learning Pipeline

### 1. Data Ingestion

- Connects to MongoDB Atlas using environment-based configuration.
- Retrieves the source dataset.
- Converts the retrieved records into a format suitable for processing.
- Creates training and testing datasets for subsequent pipeline stages.

### 2. Data Validation

- Uses a predefined data schema.
- Validates the structure and expected features of incoming data.
- Checks data consistency before allowing subsequent processing.
- Generates validation artifacts.

### 3. Data Transformation

- Performs data preprocessing.
- Handles numerical and categorical features.
- Applies feature transformation techniques.
- Creates the preprocessing object required during training and prediction.

### 4. Model Training

- Uses Scikit-learn for machine learning model development.
- Trains candidate classification models.
- Evaluates trained models.
- Saves the selected model and preprocessing artifacts for future predictions.

### 5. Experiment Tracking with MLflow

MLflow is integrated to support experiment tracking and model development.

It helps maintain experiment information and provides visibility into the model training process.

DagsHub is included in the project dependencies for experiment-tracking integration.

## 🌐 FastAPI Application

The project includes a FastAPI application that provides training and prediction endpoints.

### Available Endpoints

| Method | Endpoint   | Description                                  |
| ------ | ---------- | -------------------------------------------- |
| GET    | `/`        | Redirects to API documentation               |
| GET    | `/docs`    | Interactive Swagger API documentation        |
| GET    | `/train`   | Executes the training pipeline               |
| POST   | `/predict` | Accepts a CSV file and generates predictions |

### Prediction Workflow

1. Upload a CSV file through the prediction endpoint.
2. The application reads the uploaded dataset.
3. Loads the saved preprocessing object.
4. Loads the trained machine learning model.
5. Generates predictions.
6. Adds the predicted output to the dataset.
7. Saves the prediction output and renders the results through an HTML template.

## 🐳 Docker Containerization

Docker is used to package the application and its dependencies into a container.

The Dockerfile:

- Uses Python 3.13 as its base image.
- Sets the application working directory.
- Installs required dependencies.
- Configures the application startup command.

This makes the application easier to deploy across different environments.

## ☁️ AWS Cloud Deployment

The application is deployed using AWS infrastructure.

### AWS Services Used

**Amazon EC2**

- Hosts the application.
- Runs the Dockerized application.
- Provides the compute environment for deployment.

**Amazon Elastic Container Registry (ECR)**

- Stores Docker images.
- Maintains container images used during deployment.
- Provides an image registry for the EC2 deployment environment.

### Deployment Flow

```mermaid
flowchart TD
    A[Developer Pushes Code] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Build Docker Image]
    D --> E[Push Image to Amazon ECR]
    E --> F[AWS EC2]
    F --> G[Pull Docker Image]
    G --> H[Run Container]
    H --> I[Running FastAPI Application]
```

## ⚙️ CI/CD Pipeline

GitHub Actions is used to automate the deployment workflow.

The deployment process includes:

1. Pushing updated code to GitHub.
2. Triggering the configured GitHub Actions workflow.
3. Building the Docker image.
4. Authenticating with Amazon ECR using securely configured credentials.
5. Pushing the image to the ECR repository.
6. Deploying the updated container on the EC2 instance.

AWS credentials and other sensitive configuration values should be maintained through GitHub Secrets and environment variables rather than hardcoded in the source code.

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.13
- Git
- Docker
- MongoDB Atlas account
- AWS account (only required for cloud deployment)

### 1. Clone the Repository

```bash
git clone https://github.com/HarshSharma17/networksecurity.git

cd networksecurity
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

Example:

```env
MONGODB_URL_KEY=your_mongodb_connection_string
MONGODB_URI=your_mongodb_connection_string
```

Replace the placeholder values with your own configuration.

**Never commit your actual `.env` file or credentials to GitHub.**

### 5. Execute the Training Pipeline

```bash
python main.py
```

This starts the data ingestion, validation, transformation, and model training workflow.

### 6. Start the FastAPI Application

```bash
python app.py
```

The application will run on:

```text
http://localhost:8000
```

Access the interactive API documentation:

```text
http://localhost:8000/docs
```

### 7. Run Using Docker

Build the Docker image:

```bash
docker build -t networksecurity .
```

Run the container:

```bash
docker run -p 8000:8000 --env-file .env networksecurity
```

Open the API documentation:

```text
http://localhost:8000/docs
```

## 📊 Model Artifacts

The project uses serialized artifacts for model inference.

| Artifact           | Purpose                                   |
| ------------------ | ----------------------------------------- |
| `model.pkl`        | Stores the trained machine learning model |
| `preprocessor.pkl` | Stores the preprocessing pipeline         |

These artifacts allow the application to perform predictions without retraining the model for every request.

## 🔐 Security Practices

The project follows environment-based configuration practices.

- Sensitive credentials should be stored in environment variables.
- `.env` files should be excluded from version control.
- AWS credentials should be stored in GitHub Secrets.
- Docker build context should exclude unnecessary local files.
- Database credentials should never be printed in application logs.

## 📚 Key Learning Outcomes

Working on this project provided practical experience with:

- Designing modular machine learning pipelines.
- Building data ingestion and validation workflows.
- Working with MongoDB Atlas and cloud databases.
- Performing feature engineering and data transformation.
- Training and evaluating machine learning models.
- Tracking experiments using MLflow.
- Building APIs using FastAPI.
- Saving and loading machine learning artifacts.
- Containerizing Python applications using Docker.
- Deploying applications on AWS EC2.
- Managing Docker images using Amazon ECR.
- Automating deployment workflows using GitHub Actions.

## 🔮 Future Improvements

- Implement authentication and authorization for sensitive endpoints.
- Add automated unit and integration tests.
- Introduce model performance monitoring.
- Add data drift detection.
- Improve API input validation and error handling.
- Add structured logging and monitoring.
- Implement automated model retraining.
- Improve deployment security and infrastructure automation.

## 👨‍💻 Author

**Harsh Sharma**

Aspiring Data Scientist | Machine Learning Enthusiast | Python Developer

- GitHub: [HarshSharma17](https://github.com/HarshSharma17)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/harsh-sharma-sh/)

---

\<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving the repository a star!
\</p>

\<p align="center">
&#x20; \<b>Built with Python, Machine Learning, Docker, and AWS.\</b>
\</p>
