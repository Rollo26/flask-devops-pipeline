# Flask DevOps Pipeline

A production-ready Flask application demonstrating DevOps best practices using GitHub Actions, Docker, automated testing with Pytest, and continuous integration (CI).

## Project Overview

This project showcases a simple Flask web application integrated with a modern DevOps workflow. Every code change pushed to GitHub automatically triggers a CI pipeline that installs dependencies and runs automated tests to ensure code quality.

## Features

- Flask web application
- Automated testing with Pytest
- Continuous Integration using GitHub Actions
- Docker containerization
- Dependency management with pip
- Git version control
- Clean project structure

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Python 3.11 | Programming Language |
| Flask | Web Framework |
| Pytest | Automated Testing |
| GitHub Actions | Continuous Integration |
| Docker | Containerization |
| Git | Version Control |

---

## Project Structure

```
flask-devops-pipeline/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── app/
│   ├── app.py
│   └── __init__.py
│
├── tests/
│   └── test_app.py
│
├── Dockerfile
├── requirements.txt
├── pytest.ini
├── .gitignore
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Rollo26/flask-devops-pipeline.git
```

Navigate into the project:

```bash
cd flask-devops-pipeline
```

Create a virtual environment:

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux/macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Application

Start the Flask application:

```bash
python app/app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

## Running Tests

Execute the automated tests:

```bash
pytest
```

---

## Continuous Integration

This project uses **GitHub Actions** to automatically:

- Install Python
- Install project dependencies
- Execute Pytest
- Validate every push to the `main` branch

The workflow configuration is located in:

```
.github/workflows/ci.yml
```

---

## Docker

Build the Docker image:

```bash
docker build -t flask-devops-pipeline .
```

Run the container:

```bash
docker run -p 5000:5000 flask-devops-pipeline
```

---

## Skills Demonstrated

- Python Development
- Flask Web Development
- Git & GitHub
- Continuous Integration (CI)
- GitHub Actions
- Docker
- Automated Testing
- DevOps Fundamentals
- Software Development Best Practices

---

## Future Improvements

- Deploy to Azure App Service
- Add Continuous Deployment (CD)
- Integrate Docker Hub
- Add code coverage reporting
- Add linting with Flake8
- Add security scanning
- Deploy with Kubernetes

---

## Author

**Roland Kutukesidi**

Software Engineering Student | DevOps Enthusiast | Automation Learner

GitHub: https://github.com/Rollo26

---

## License

This project is licensed under the MIT License.
## 🐳 Docker

### Build the Docker image

```bash
docker build -t flask-devops-pipeline .
```

### Run the Docker container

```bash
docker run -d -p 5000:5000 flask-devops-pipeline
```

### Access the application

Open your browser and visit:

```
http://localhost:5000
```

## Docker Image Information

- **Image Name:** `flask-devops-pipeline`
- **Base Image:** Python 3.11 Slim
- **Exposed Port:** 5000
