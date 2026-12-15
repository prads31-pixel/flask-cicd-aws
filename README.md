# Student Registration System

A simple **Flask** web application to manage student records with **MongoDB** as the backend database. Users can **add, view, update, and delete** student details.

---

## Features

* List all students on the home page
* Add a new student
* Update existing student details
* Delete a student with confirmation
* Simple and responsive UI using Bootstrap

---

## Tech Stack

* **Backend:** Python, Flask
* **Database:** MongoDB (via Flask-PyMongo)
* **Frontend:** HTML, Jinja2 templates, Bootstrap 5
* **Environment Variables:** Managed via `.env` file

---

## Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <repo-folder>
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
# Activate venv
# Windows:
venv\Scripts\activate
# Linux / Mac:
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

**`requirements.txt` example:**

```
Flask
Flask-PyMongo
python-dotenv
bson
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```
MONGO_URI=<your-mongodb-connection-string>
SECRET_KEY=<your-secret-key>
```

### 5. Run the application

```bash
python app.py
```

Open your browser at: [http://localhost:8000](http://localhost:8000)

---

## Project Structure

```
project/
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── add_student.html
│   ├── update_student.html
│
├── app.py
├── requirements.txt
└── .env
```

---

## Screenshots

**Home Page**
Lists all students with Edit/Delete buttons.
- <img width="1902" height="607" alt="image" src="https://github.com/user-attachments/assets/a58a6a6d-4978-4769-8074-232e4d31e69d" />


**Add Student**
Form to add a new student.
- <img width="1897" height="801" alt="image" src="https://github.com/user-attachments/assets/d65d25c3-ebb5-410a-adb1-e130ad7c5878" />


**Update Student**
Form pre-filled with student details.
- <img width="1905" height="897" alt="image" src="https://github.com/user-attachments/assets/04febf01-879f-431f-ab07-abcfb993acf1" />



---

## Notes

* Make sure MongoDB is running and accessible via the URI in `.env`
* Delete action includes a confirmation page to prevent accidental deletion
* Uses `ObjectId` from `bson` to work with MongoDB document IDs
* If you use MongoDB Atlas on macOS, install dependencies again (`pip install -r requirements.txt`). This project now uses `certifi` CA bundle explicitly to avoid common TLS certificate verification failures with `pymongo`.

---

## License

MIT License

---



---

## CI/CD Pipeline & AWS Deployment Documentation

### 1. Prerequisites & AWS Setup

#### A. Amazon ECR Repository
1. Open the **Amazon ECR** console in `ap-south-1` (Mumbai).
2. Create a private repository named **`flask-cicd-aws`**.
3. Note the repository URI (`<aws_account_id>about:sanitized`).

#### B. IAM Permissions
1. **EC2 Instance Role (`EC2-ECR-Pull-Role`):**
   * Create an IAM Role for EC2 with the **`AmazonEC2ContainerRegistryReadOnly`** managed policy attached.
   * Attach this role to the target EC2 instance so it can pull images from ECR without storing AWS credentials on the host.
2. **CI/CD Pipeline IAM User (`github-actions-ecr-user`):**
   * Create a dedicated IAM user for GitHub Actions with **`AmazonEC2ContainerRegistryPowerUser`** permissions to authenticate and push Docker images to ECR.
   * Generate an Access Key ID and Secret Access Key for GitHub Secrets.

#### C. Amazon EC2 Setup
1. Launch an **Ubuntu 24.04 LTS** EC2 instance (`t2.micro` or `t3.micro`) with the **`EC2-ECR-Pull-Role`** instance profile attached.
2. **Security Group Inbound Rules:**
   * **TCP Port 22 (SSH):** Allows GitHub Actions to connect and run deployment commands.
   * **TCP Port 8000 (Custom TCP):** Exposes the Flask Student Registration application.
3. **Server Preparation (run once via SSH):**
   ```bash
   sudo apt update && sudo apt install -y docker.io awscli curl
   sudo systemctl enable --now docker
   sudo usermod -aG docker ubuntu
