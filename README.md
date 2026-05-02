# 📦 Image Upload Server

A simple and scalable image upload backend using Node.js and AWS S3 storage. No database required.

---

## 🏗 Architecture
Client (curl / Postman)
│
▼
┌────────────┐
│ Node.js    │ :3001
└─────┬──────┘
│
▼
AWS S3 Bucket

---

## ⚙️ Setup Steps

### 1. Clone the repository
```bash
git clone https://github.com/param20h/-Image-Upload-.git
cd Image-Upload-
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
PORT=3001
```

---

## 🚀 How to Run

Start the server:
```bash
npm start
```
*(or run `node src/server.js`)*

You will see:
```text
Server running on port 3001
```

---

## ⚡ API Reference

### GET /health
Check if server is running.

**Response:**
```json
{
  "status": "ok",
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
curl -X POST -F "image=@C:\path\to\photo.jpg" http://localhost:3001/upload
```

**Mac / Linux:**
```bash
curl -X POST -F "image=@/path/to/photo.jpg" http://localhost:3001/upload
```

### Response
```json
{
  "url": "https://my-upload-bucket.s3.amazonaws.com/uploads/1777736696532-0af48554-6ae1-47af-85ca-a223580bacd0.png",
  "signedUrl": "https://my-upload-bucket.s3.us-east-1.amazonaws.com/uploads/1777736696532-0af48554-6ae1-47af-85ca-a223580bacd0.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&...",
  "expiresIn": "1 hour"
}
```

---

## 🔬 GitHub Actions CI Pipeline

File: `.github/workflows/ci.yml`

Runs automatically on every **push** and **pull request**.

### Jobs:

**1. Test**
- Installs dependencies
- Runs Jest tests
- S3 is mocked — no real AWS needed
- Fails pipeline if any test fails

---

## 🧪 Running Tests Locally
```bash
npm test
```

Expected output:
```text
PASS tests/upload.test.js
✓ returns 200
✓ 400 when no file
✓ 400 for wrong file type
✓ 413 for file over 2MB
✓ 200 and url for valid PNG
✓ two uploads produce unique URLs
Tests: 6 passed
```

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
| Jest + Supertest | Testing |
| GitHub Actions | CI pipeline |