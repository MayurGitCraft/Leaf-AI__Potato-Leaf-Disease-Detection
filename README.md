# Leaf AI - Potato Leaf Disease Detector

> An AI-powered web application for detecting potato leaf diseases using deep learning models. Upload an image of a potato leaf and get instant predictions using VGG16, ResNet50, and a custom CNN model.

[![Next.js](https://img.shields.io/badge/Next.js-14+-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0+-orange?style=flat-square&logo=tensorflow)](https://www.tensorflow.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)

---
## Project Url : [Leaf AI](https://leafai.zentor.site)
---
## 📋 Table of Contents

- [Features](#features)
- [Model Accuracy Ranking](#model-accuracy-ranking)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Usage](#usage)
- [Model Training](#model-training)
- [Deployment](#deployment)
- [Team](#team)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

- **Multi-Model Ensemble**: Get predictions from three independent models (VGG16, ResNet50, Custom CNN) with averaged confidence scores
- **Real-Time Processing**: Instant disease classification from uploaded images
- **Responsive UI**: Beautiful, mobile-friendly interface built with Next.js and Tailwind CSS
- **Disease Classification**: Detects three potato leaf conditions:
  - 🟢 **Healthy** - No disease detected
  - 🟡 **Early Blight** - Early-stage fungal infection
  - 🔴 **Late Blight** - Advanced fungal infection
- **Model Comparison Dashboard**: Visual comparison of predictions from all three models
- **Team Page**: Meet the project contributors with social links
- **SEO Optimized**: Production-ready metadata and semantic HTML
- **Cross-Platform**: Fully responsive design for desktop, tablet, and mobile

---

## 🏆 Model Accuracy Ranking

Based on validation metrics across the potato disease dataset:

| Rank | Model | Architecture | Accuracy | Best For |
|------|-------|--------------|----------|----------|
| 🥇 1st | **VGG16** | Transfer Learning (ImageNet pre-trained) | Highest | Production deployment |
| 🥈 2nd | **ResNet50** | Deep Residual Network (ImageNet pre-trained) | High | Balanced performance |
| 🥉 3rd | **Custom CNN** | Lightweight convolutional network | Good | Low-latency inference |

**Recommendation**: Use VGG16 for the most accurate predictions in production. The ensemble averages all three for robust results.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [Next.js 14+](https://nextjs.org/) - React meta-framework with SSR/SSG
- **Language**: [TypeScript](https://www.typescriptlang.org/) - Type-safe JavaScript
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- **UI Components**: Custom + [shadcn/ui](https://ui.shadcn.com/) inspired components
- **Package Manager**: [pnpm](https://pnpm.io/)
- **Analytics**: [Vercel Analytics](https://vercel.com/analytics)

### Backend
- **Framework**: [FastAPI](https://fastapi.tiangolo.com/) - Modern Python async web framework
- **Deep Learning**: [TensorFlow 2.0+](https://www.tensorflow.org/) + [Keras](https://keras.io/)
- **Image Processing**: [Pillow](https://pillow.readthedocs.io/), NumPy
- **Server**: [Uvicorn](https://www.uvicorn.org/) - ASGI web server
- **CORS**: FastAPI middleware for cross-origin requests

### Models
- **VGG16**: Transfer learning with ImageNet pre-trained weights
- **ResNet50**: Deep residual network with fine-tuning
- **Custom CNN**: Lightweight convolutional architecture for rapid inference

---

## 📁 Project Structure

```
WebApp/
├── app/
│   ├── layout.tsx                    # Root layout with metadata & footer
│   ├── page.tsx                      # Homepage - upload & prediction flow
│   ├── team/
│   │   └── page.tsx                  # Team members page
│   ├── globals.css                   # Global styles
│   └── page-old.tsx
├── components/
│   ├── image-uploader.tsx            # Image upload with drag-drop
│   ├── prediction-results.tsx        # Results display with charts
│   ├── footer.tsx                    # Footer with model ranking note
│   ├── theme-provider.tsx            # Theme configuration
│   └── ui/                           # Reusable UI components
│       ├── button.tsx
│       ├── card.tsx
│       ├── badge.tsx
│       ├── alert.tsx
│       └── ... (other UI components)
├── lib/
│   └── utils.ts                      # Utility functions
├── public/                           # Static assets
├── hooks/
│   ├── use-toast.ts
│   └── use-mobile.ts
├── backend/
│   ├── main.py                       # FastAPI application entry point
│   ├── model_loader.py               # Model loading with caching
│   ├── preprocessor.py               # Image preprocessing pipeline
│   ├── models/                       # Pre-trained model files
│   │   ├── vgg16_fine_tune_best_model.keras
│   │   ├── resnet50_fine_tune_best_model.keras
│   │   └── model.h5                  # Custom CNN
│   ├── requirements.txt              # Python dependencies
│   ├── potatoEnv/                    # Virtual environment
│   └── README.md                     # Backend-specific documentation
├── Actual_models_Code/
│   ├── CNN_POTATO_LEAF_CLASSIFICATION.ipynb
│   ├── UsingResnetmodel.ipynb
│   └── VGG16.ipynb
├── package.json                      # Frontend dependencies
├── pnpm-lock.yaml                    # Dependency lock file
├── tsconfig.json                     # TypeScript configuration
├── next.config.mjs                   # Next.js configuration
├── tailwind.config.ts                # Tailwind CSS configuration
├── postcss.config.mjs                # PostCSS configuration
└── README.md                         # This file
```

---

## 📦 Prerequisites

Ensure you have the following installed:

- **Node.js** 18+ and **pnpm** (or npm/yarn)
- **Python** 3.9+ with `pip`
- **Git** for version control
- **FFmpeg** (optional, for video processing if needed)

### Check Versions

```powershell
node --version
npm --version
python --version
```

---

## ⚙️ Installation & Setup

### Backend Setup

1. **Navigate to backend directory**:
   ```powershell
   cd backend
   ```

2. **Create and activate virtual environment**:
   ```powershell
   # Windows
   python -m venv potatoEnv
   .\potatoEnv\Scripts\Activate.ps1
   
   # macOS/Linux
   python -m venv potatoEnv
   source potatoEnv/bin/activate
   ```

3. **Install Python dependencies**:
   ```powershell
   pip install -r requirements.txt
   ```

4. **Verify model files exist**:
   ```powershell
   ls models/
   ```
   Should show:
   - `vgg16_fine_tune_best_model.keras`
   - `resnet50_fine_tune_best_model.keras`
   - `model.h5`

### Frontend Setup

1. **Navigate to root directory**:
   ```powershell
   cd ..
   ```

2. **Install Node dependencies**:
   ```powershell
   pnpm install
   # or: npm install / yarn install
   ```

3. **Create `.env.local` file** (optional, for custom API URL):
   ```bash
   NEXT_PUBLIC_API_URL=http://localhost:8000
   ```

---

## 🚀 Running the Application

### Start Backend Server

```powershell
# From WebApp/backend directory
. .\potatoEnv\Scripts\Activate.ps1
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

**Expected output**:
```
INFO:     Uvicorn running on http://0.0.0.0:8000
INFO:     Application startup complete
```

### Start Frontend Development Server

```powershell
# From WebApp root directory
pnpm dev
# or: npm run dev / yarn dev
```

**Expected output**:
```
  ▲ Next.js
  - ready - started server on 0.0.0.0:3000
  - event compiled client and server successfully
```

### Access Application

- **Frontend**: [http://localhost:3000](http://localhost:3000)
- **API Documentation**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **Team Page**: [http://localhost:3000/team](http://localhost:3000/team)

---

## 📡 API Documentation

### Base URL
```
http://localhost:8000
```

### Endpoints

#### 1. Health Check
```http
GET /
```

**Response**:
```json
{
  "message": "Potato Disease Classification API",
  "available_models": ["vgg16", "resnet50", "custom_cnn"],
  "classes": ["Early Blight", "Healthy", "Late Blight"]
}
```

#### 2. Single Model Prediction
```http
POST /predict
Content-Type: multipart/form-data

Parameters:
  - file: Image file (JPG, PNG, etc.)
  - model_name: Model to use (vgg16, resnet50, custom_cnn) [default: vgg16]
```

**Response**:
```json
{
  "model": "vgg16",
  "class_name": "Healthy",
  "confidence": 0.987,
  "all_predictions": {
    "Early Blight": 0.003,
    "Healthy": 0.987,
    "Late Blight": 0.010
  }
}
```

#### 3. Ensemble Prediction (Recommended)
```http
POST /predict-ensemble
Content-Type: multipart/form-data

Parameters:
  - file: Image file (JPG, PNG, etc.)
```

**Response**:
```json
{
  "ensemble_prediction": "Healthy",
  "ensemble_confidence": 0.96,
  "predictions": [
    {
      "model": "vgg16",
      "prediction": "Healthy",
      "confidence": 0.987,
      "class_name": "Healthy",
      "all_predictions": {
        "Early Blight": 0.003,
        "Healthy": 0.987,
        "Late Blight": 0.010
      }
    },
    {
      "model": "resnet50",
      "prediction": "Healthy",
      "confidence": 0.95,
      "class_name": "Healthy",
      "all_predictions": {
        "Early Blight": 0.02,
        "Healthy": 0.95,
        "Late Blight": 0.03
      }
    },
    {
      "model": "custom_cnn",
      "prediction": "Healthy",
      "confidence": 0.94,
      "class_name": "Healthy",
      "all_predictions": {
        "Early Blight": 0.04,
        "Healthy": 0.94,
        "Late Blight": 0.02
      }
    }
  ]
}
```

### Error Responses

```json
{
  "detail": "File must be an image"
}
```

For detailed API docs, visit [http://localhost:8000/docs](http://localhost:8000/docs) (Swagger UI)

---

## 💻 Usage

### Web Application Workflow

1. **Open the App**: Navigate to [http://localhost:3000](http://localhost:3000)
2. **Upload Image**: Drag & drop or click to select a potato leaf image
3. **View Preview**: Image preview appears below the upload area
4. **Click Predict**: Button becomes active once an image is selected
5. **View Results**: 
   - Ensemble prediction at the top
   - Individual model predictions
   - Confidence bar chart
   - All class probabilities breakdown

### Programmatic Usage

#### Python Example
```python
import requests
from pathlib import Path

# Send image for ensemble prediction
with open("leaf_sample.jpg", "rb") as f:
    response = requests.post(
        "http://localhost:8000/predict-ensemble",
        files={"file": f}
    )

result = response.json()
print(f"Prediction: {result['ensemble_prediction']}")
print(f"Confidence: {result['ensemble_confidence']:.2%}")
```

#### JavaScript/TypeScript Example
```typescript
const formData = new FormData();
formData.append("file", imageFile);

const response = await fetch("http://localhost:8000/predict-ensemble", {
  method: "POST",
  body: formData,
});

const result = await response.json();
console.log(`Prediction: ${result.ensemble_prediction}`);
console.log(`Confidence: ${(result.ensemble_confidence * 100).toFixed(2)}%`);
```

---

## 🧠 Model Training

### Training Notebooks

The project includes Jupyter notebooks documenting the model training process:

- **`Actual_models_Code/VGG16.ipynb`**: VGG16 transfer learning and fine-tuning
- **`Actual_models_Code/UsingResnetmodel.ipynb`**: ResNet50 fine-tuning pipeline
- **`Actual_models_Code/CNN_POTATO_LEAF_CLASSIFICATION.ipynb`**: Custom CNN training

### Dataset Structure

```
PotatoDataset/
├── Train/
│   ├── Early Blight/
│   ├── Healthy/
│   └── Late Blight/
├── Val/
│   ├── Early Blight/
│   ├── Healthy/
│   └── Late Blight/
└── Test/
    ├── Early Blight/
    ├── Healthy/
    └── Late Blight/
```

### Key Training Parameters

| Parameter | Value |
|-----------|-------|
| Image Size | 256×256 pixels |
| Batch Size | 32 |
| Number of Classes | 3 |
| Preprocessing | ImageNet normalization |
| Data Augmentation | Flip, rotation, zoom, translation, contrast |

---

## 🌍 Deployment

### Pre-Deployment Checklist

- [ ] Update `NEXT_PUBLIC_API_URL` in `.env.production.local` to your backend URL
- [ ] Update `metadata.openGraph.url` in `app/layout.tsx`
- [ ] Replace placeholder team photos in `public/team/`
- [ ] Update team member links in `app/team/page.tsx`
- [ ] Set `CORS` origins in `backend/main.py` to your frontend domain
- [ ] Test `/predict-ensemble` endpoint with sample images

### Frontend Deployment (Vercel)

```powershell
pnpm install -g vercel
vercel
```

Or push to GitHub and connect to Vercel for automatic deployments.

### Backend Deployment (Options)

#### Option 1: Docker
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```powershell
docker build -t potato-api .
docker run -p 8000:8000 potato-api
```

#### Option 2: Railway / Render
- Push backend folder to GitHub
- Connect repo to Railway/Render dashboard
- Set environment variables and deploy

#### Option 3: Cloud Functions (AWS Lambda, Google Cloud Functions)
- Package FastAPI app with serverless framework
- Deploy with appropriate memory and timeout settings

### Environment Variables

**Backend** (`backend/.env`):
```
DEBUG=False
CORS_ORIGINS=https://your-frontend-domain.com
```

**Frontend** (`.env.production.local`):
```
NEXT_PUBLIC_API_URL=https://your-backend-domain.com
```

---

## 👥 Team

This project was developed by a dedicated team. Visit [/team](http://localhost:3000/team) page to meet the contributors!

### How to Update Team Members

Edit `app/team/page.tsx`:

```typescript
const team = [
  {
    name: "Your Name",
    role: "Your Role",
    linkedin: "https://www.linkedin.com/in/yourprofile",
    github: "https://github.com/yourprofile",
    photo: "/team/your-photo.jpg",
  },
  // Add more members...
];
```

Place photos in `public/team/` directory.

---

## 🤝 Contributing

We welcome contributions! To contribute:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Commit your changes** (`git commit -m 'Add amazing feature'`)
4. **Push to the branch** (`git push origin feature/amazing-feature`)
5. **Open a Pull Request**

### Development Guidelines

- Follow existing code style and naming conventions
- Add comments for complex logic
- Test changes locally before submitting
- Update documentation if needed

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🔗 Resources

- **Next.js Documentation**: https://nextjs.org/docs
- **FastAPI Documentation**: https://fastapi.tiangolo.com/
- **TensorFlow/Keras**: https://www.tensorflow.org/guide/keras
- **Tailwind CSS**: https://tailwindcss.com/docs
- **Potato Disease Dataset**: [Available on Kaggle](https://www.kaggle.com/datasets/arjunprasadsarkhel/potato-leaf-disease-dataset)

---

## ⚠️ Troubleshooting

### Backend won't start
- Ensure all dependencies are installed: `pip install -r requirements.txt`
- Check that port 8000 is not in use
- Verify model files exist in `backend/models/`

### Frontend won't start
- Clear `.next` cache: `rm -r .next`
- Reinstall dependencies: `pnpm install`
- Check Node.js version (requires 18+)

### CORS errors
- Ensure backend is running on `http://localhost:8000`
- Update `NEXT_PUBLIC_API_URL` environment variable if using different URL
- Check CORS middleware in `backend/main.py`

### Prediction errors
- Verify image format (JPG, PNG)
- Ensure image size is reasonable (< 10MB)
- Check backend logs for preprocessing errors
- Try with different model names (`vgg16`, `resnet50`, `custom_cnn`)

---

## 📧 Support

For issues, questions, or feedback:
- Open an issue on GitHub
- Contact the team through LinkedIn (see [/team](http://leafai.zentor.site/team))
- Check existing documentation and FAQs

---

**Made with ❤️ by the Leaf AI Team**

Last updated: November 2025
