# AWS Deployment Guide

This guide explains how to deploy the Earthquake Prediction project to an AWS EC2 instance using Docker.

## Prerequisites

1.  An AWS Account.
2.  An EC2 Instance (Ubuntu 22.04 LTS recommended, t2.medium or larger).
3.  Security Group configured to allow traffic on port **80** (HTTP) and **5000** (if not using a reverse proxy).

## Step-by-Step Deployment

### 1. Launch and Connect to EC2
- Launch an EC2 instance.
- Connect via SSH: `ssh -i your-key.pem ubuntu@your-ec2-ip`

### 2. Install Docker and Docker Compose
```bash
sudo apt update
sudo apt install -y docker.io docker-compose
sudo usermod -aG docker $USER
# Logout and login again for group changes to take effect
```

### 3. Clone the Repository
```bash
git clone <your-repo-url>
cd earthquake_project
```

### 4. Train the Model (Optional)
If you want to re-train the models with your latest dataset on the server:
```bash
# Install python and dependencies locally or use a one-off docker container
docker run -it --rm -v $(pwd):/app python:3.13-slim bash -c "cd /app && pip install -r requirements.txt && python model/train.py"
```

### 5. Run the Application
Start the application using Docker Compose:
```bash
docker-compose up -d
```
This will start:
- **Flask App**: Accessible at `http://your-ec2-ip:5000`
- **MySQL Database**: Running internally for the app.

### 6. Verify Deployment
- Open `http://your-ec2-ip:5000` in your browser.
- You should see the dashboard.
- Try a prediction to ensure the backend is connected.

## Troubleshooting

### Prediction not happening
- Check if the models are present in `model/artifacts/`.
- Check backend logs: `docker-compose logs app`.

### Images not showing
- Ensure the training script has run and generated images in `report/charts/`.
- Verify the backend route `/charts/filename.png` is working.

### Database connection issues
- Ensure the `db` service is healthy: `docker-compose ps`.
- Check if `schema.sql` was correctly initialized.
