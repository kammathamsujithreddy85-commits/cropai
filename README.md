# 🌾 AI Crop Recommendation System - Production Ready

[![Production Ready](https://img.shields.io/badge/status-production%20ready-brightgreen)]()
[![Accuracy](https://img.shields.io/badge/accuracy-99.55%25-blue)]()
[![Tech Stack](https://img.shields.io/badge/stack-Flask%20%7C%20React%20%7C%20TypeScript-orange)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()

## 🎯 Overview

**CropAI** is a full-stack, production-ready agricultural intelligence platform that combines machine learning, real-time market data, and AI-powered chatbot assistance to help farmers make data-driven decisions. Built with modern technologies and deployed-ready architecture.

---

## 📊 Model Performance Comparison

| Model | Accuracy | Training Time | F1-Score |
|-------|----------|---------------|----------|
| **Random Forest** 🏆 | **99.55%** | 1.23s | 0.996 |
| SVM | 96.36% | 3.45s | 0.964 |
| Logistic Regression | 94.09% | 0.52s | 0.941 |
| Decision Tree | 93.18% | 0.15s | 0.932 |
| KNN | 91.82% | 0.08s | 0.918 |

---

## ✨ Key Features

### 🔮 Smart Predictions
- ✅ **99.55% accuracy** crop recommendations using Random Forest
- ✅ Multi-input validation (N, P, K, temperature, humidity, pH, rainfall)
- ✅ Confidence scoring for each prediction
- ✅ Real-time soil health analysis

### 💬 AI Chatbot Assistant
- ✅ Powered by Llama 3 / Gemma via Ollama
- ✅ Contextual farming advice
- ✅ Graceful degradation when AI unavailable
- ✅ Natural language processing

### 📈 Market Intelligence
- ✅ Real-time market price tracking (AGMARKNET integration)
- ✅ Fallback mock data for 22+ crops
- ✅ Price trend visualization
- ✅ Seasonal crop calendar

### 🎨 Modern User Interface
- ✅ React + TypeScript frontend
- ✅ Responsive design (mobile-first)
- ✅ Video background hero section
- ✅ Interactive charts and visualizations
- ✅ Progressive Web App (PWA) ready

### 🛡️ Production Features
- ✅ Input validation with detailed error messages
- ✅ Rate limiting (flask-limiter)
- ✅ CORS configuration
- ✅ Comprehensive error handling (404, 500, 429)
- ✅ File + console logging
- ✅ Health check endpoints
- ✅ WSGI deployment ready

---

## 🛠️ Tech Stack

### Backend
- **Python 3.10+**
- **Flask** (REST API)
- **Scikit-Learn** (ML models)
- **Pandas & NumPy** (Data processing)
- **Matplotlib & Seaborn** (Visualizations)
- **Flask-CORS & Flask-Limiter** (Security)

### Frontend
- **React 18**
- **TypeScript**
- **Vite** (Build tool)
- **Tailwind CSS** (Styling)
- **Recharts** (Data visualization)

### ML & AI
- **Random Forest Classifier** (Primary model)
- **Ollama** (Llama 3/Gemma for chatbot)
- **Custom preprocessing pipeline**

### Infrastructure
- **Gunicorn** (Production WSGI server)
- **Nginx-ready** configuration
- **Docker-ready** (Dockerfile included)
- **CI/CD ready** (GitHub Actions templates)

---

## 🚀 Quick Start

### Prerequisites
```bash
- Python 3.10+
- Node.js 18+
- Git
```

### Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/cropai.git
cd cropai
```

#### 2. Setup Backend
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

#### 3. Setup Frontend
```bash
cd frontend
npm install
npm run build
cd ..
```

#### 4. Run Development Server
```bash
# Terminal 1: Backend
python app.py

# Terminal 2: Frontend (optional, if not using built files)
cd frontend && npm run dev
```

Visit `http://localhost:5000`

---

## 📁 Project Structure

```
cropai/
├── app/                    # Flask application package
│   ├── __init__.py        # App factory
│   ├── routes.py          # API endpoints
│   └── models.py          # ML model loader
├── frontend/              # React + TypeScript source
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Page components
│   │   ├── hooks/         # Custom React hooks
│   │   └── utils/         # Helper functions
│   └── dist/              # Production build
├── ml_training/           # Model training scripts
├── static/                # Static assets
├── templates/             # HTML templates
├── utils/                 # Utility functions
├── logs/                  # Application logs
├── app.py                 # Main Flask entry point
├── wsgi.py                # WSGI entry for production
├── requirements.txt       # Python dependencies
└── README.md              # This file
```

---

## 🌐 Deployment

### Deploy to Render
1. Connect your GitHub repository
2. Set environment variables:
   - `FLASK_ENV=production`
   - `FLASK_SECRET_KEY=your-secret-key`
   - `ALLOWED_ORIGINS=https://yourdomain.com`
3. Deploy command: `gunicorn wsgi:app`

### Deploy to Heroku
```bash
heroku create your-app-name
git push heroku main
heroku config:set FLASK_ENV=production
```

### Deploy with Docker
```bash
docker build -t cropai .
docker run -p 5000:5000 cropai
```

📖 See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed instructions.

---

## 🧪 Testing

```bash
# Run validation script
python validate_deployment.py

# Test API endpoints
curl http://localhost:5000/api/health
curl -X POST http://localhost:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{"N": 90, "P": 42, "K": 43, "temperature": 20.5, "humidity": 82, "pH": 6.5, "rainfall": 202}'
```

---

## 📊 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Health check with model status |
| `/api/predict` | POST | Get crop recommendation |
| `/api/market-prices` | GET | Fetch current market prices |
| `/api/chat` | POST | AI chatbot conversation |
| `/api/crop-calendar` | GET | Seasonal planting guide |

---

## 🎯 Roadmap

### ✅ Completed (v1.0)
- [x] ML model training & validation
- [x] Flask REST API
- [x] React + TypeScript frontend
- [x] Input validation & error handling
- [x] Rate limiting & CORS
- [x] Production build optimization
- [x] Logging & monitoring setup

### 🚧 In Progress (v1.1)
- [ ] User authentication (JWT)
- [ ] PostgreSQL database integration
- [ ] User prediction history
- [ ] Admin dashboard

### 📅 Planned (v2.0)
- [ ] Mobile app (React Native)
- [ ] SMS notifications
- [ ] Multi-language support
- [ ] Weather API integration
- [ ] Satellite imagery analysis

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors

- **Your Name** - *Initial work* - [YourGitHub](https://github.com/YourUsername)

---

## 🙏 Acknowledgments

- Dataset: [Kaggle Crop Recommendation Dataset](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset)
- Market Data: AGMARKNET Government of India
- AI Model: Meta Llama 3 via Ollama
- Inspiration: Sustainable agriculture & farmer empowerment

---

## 📞 Support

For issues, questions, or collaborations:
- 📧 Email: your.email@example.com
- 💬 GitHub Issues: [Create an issue](https://github.com/YourUsername/cropai/issues)
- 🌐 Website: https://yourdomain.com

---

<div align="center">

**Made with ❤️ for Farmers Everywhere**

[⭐ Star this repo](https://github.com/YourUsername/cropai) if you find it helpful!

</div>