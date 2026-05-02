# 📦 Image Upload Server

A scalable image upload backend using Node.js, an NGINX load balancer, and AWS S3 storage. No database required.

---

## 🏗 Architecture
Client (curl / Postman)
│
▼
┌───────────┐
│ NGINX :80 │  ← round-robin load balancer
└─────┬─────┘
│
┌────┴─────┐
│          │
▼          ▼
:3001       :3002    ← Node.js instances
│          │
└────┬─────┘
│
▼
AWS S3 Bucket

---

## ⚙️ Setup Steps

### 1. Clone the repository
```bash
git clone https://github.com/PriyankGautam/pep-Project-Image-Upload.git
cd pep-Project-Image-Upload
```

### 2. Install dependencies
```bash
npm install
```

### 3. Create `.env` file
Create a `.env` file in the root directory and add your AWS credentials:
```env
AWS_REGION=your-region-here
AWS_ACCESS_KEY_ID=your-access-key-here
AWS_SECRET_ACCESS_KEY=your-secret-key-here
S3_BUCKET_NAME=your-bucket-name
```

### 4. Install & Configure NGINX
**On Windows:**
1. Download NGINX for Windows from [nginx.org](https://nginx.org/en/download.html).
2. Extract the zip file to `C:\nginx`.
3. Copy the configuration file from this repository into the NGINX conf folder:
   ```cmd
   copy nginx\nginx.conf C:\nginx\conf\nginx.conf
   ```
4. Start NGINX by running `nginx.exe` in the `C:\nginx` folder.

**On Mac (using Homebrew):**
```bash
brew install nginx
sudo cp nginx/nginx.conf /opt/homebrew/etc/nginx/nginx.conf
sudo nginx
```

---

## 🚀 How to Run Multiple Instances

Open **two separate terminal windows** to start the backend instances:

**Terminal 1:**
```bash
npm run start:3001
```

**Terminal 2:**
```bash
npm run start:3002
```

You will see:
```text
[instance-1] Server running on port 3001
[instance-2] Server running on port 3002
```

---

## 🔁 NGINX Load Balancing

How the configuration works (`nginx/nginx.conf`):
- NGINX listens on **port 80**.
- All requests are forwarded to either **:3001** or **:3002**.
- Uses **round-robin** by default — requests alternate between instances to distribute traffic.
- The maximum file upload size is set to **3MB** in NGINX (`client_max_body_size 3M`), allowing the 2MB app limit to correctly reject oversized files.

---

## ⚡ API Reference

### GET /health
Check if server is running and which instance handled the request.

**Response:**
```json
{
  "status": "ok",
  "instance": "instance-1",
  "port": 3001
}
```

### POST /upload
Upload an image to S3.

| Field | Type | Rules |
|-------|------|-------|
| image | file | JPG or PNG only, max 2MB |

**Success Response:**
```json
{
  "url": "https://my-bucket.s3.amazonaws.com/uploads/1720000000-abc123.jpg",
  "signedUrl": "https://my-bucket.s3.us-east-1.amazonaws.com/...",
  "expiresIn": "1 hour"
}
```

**Error Responses:**

| Status | Reason |
|--------|--------|
| 400 | No file attached |
| 400 | Wrong file type |
| 413 | File over 2MB |
| 500 | Server or S3 error |

---

## 🧪 Sample Request & Response

### Upload an image
**Windows (PowerShell / Command Prompt):**
```powershell
curl -X POST -F "image=@C:\path\to\photo.jpg" http://localhost/upload
```

**Mac / Linux:**
```bash
curl -X POST -F "image=@/path/to/photo.jpg" http://localhost/upload
```

*(Note: We are making requests to `http://localhost/` which hits NGINX on port 80, not the backend ports directly).*

---

## 🔬 GitHub Actions CI Pipeline

File: `.github/workflows/ci.yml`

Runs automatically on every **push** and **pull request**. The pipeline ensures the project builds and runs correctly.

### Jobs:

**1. Build & Test**
- Sets up an Ubuntu Node.js environment.
- Installs dependencies using `npm ci`.
- Runs Linter checks (`npm run lint`).
- Runs Jest unit tests (`npm test`).
- Uses Mocked AWS credentials so no real S3 bucket is needed for tests.
- **Starts both instances (`:3001` and `:3002`) and hits their `/health` endpoints to verify the server successfully builds and runs.**
- The workflow **fails** if the instances don't boot up or any test fails.

---

## ⭐ Bonus Features

| Feature | Details |
|---------|---------|
| Image resizing | Images resized to max 1920px before upload using sharp |
| Unique filenames | timestamp + UUID ensures no collisions |
| Signed URLs | Secure access with 1-hour expiration |

---

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| Node.js + Express | Backend server |
| Multer | File upload handling |
| AWS S3 | Image storage |
| Sharp | Image resizing |
| NGINX | Load balancer |
| Jest + Supertest | Testing |
| GitHub Actions | CI pipeline |