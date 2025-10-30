# Bharat Pashudhan App - Frontend

Cattle & Buffalo Breed Recognition System - React Frontend

## 🚀 Quick Start

### Prerequisites
- Node.js 14+ and Yarn
- Backend API running at `https://ai-crop-doctor-backend.onrender.com`

### Installation

```bash
# Install dependencies
yarn install

# Start development server
yarn start
```

The app will open at `http://localhost:3000`

## 📁 Project Structure

```
src/
├── components/          # React components
│   ├── ui/             # Shadcn UI components
│   ├── Navbar.js       # Navigation bar
│   └── ProtectedRoute.js
├── contexts/           # React contexts
│   └── AuthContext.js  # Authentication context
├── pages/              # Page components
│   ├── Login.js
│   ├── Register.js
│   ├── Dashboard.js
│   ├── Upload.js       # Image upload & prediction
│   ├── History.js      # Prediction history
│   └── Help.js         # Help & FAQs
├── services/           # API services
│   └── api.js          # Backend API calls
├── hooks/              # Custom hooks
└── App.js              # Main app component
```

## 🎨 Features

- ✅ User Authentication (Login/Register)
- ✅ Image Upload for Breed Identification
- ✅ AI Breed Prediction (6 Indian breeds)
- ✅ Prediction History with Images
- ✅ Help & FAQ Section
- ✅ Responsive Design
- ✅ Modern UI with Tailwind CSS & Shadcn

## 🔧 Technologies Used

- **React 19** - Frontend framework
- **React Router** - Navigation
- **Tailwind CSS** - Styling
- **Shadcn UI** - Component library
- **Axios** - HTTP client
- **Lucide React** - Icons

## 🌐 Backend API

The app connects to: `https://ai-crop-doctor-backend.onrender.com`

### API Endpoints Used:
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/predict/upload` - Upload image (Mock mode)
- `GET /api/v1/predict/history/:userId` - Get history (Mock mode)

**Note:** Prediction endpoints currently use mock data. Real backend implementation pending.

## 📦 Build for Production

```bash
yarn build
```

Builds the app for production to the `build` folder.

## 🎯 Indian Cattle & Buffalo Breeds Supported (Mock)

1. **Gir Cow** - Gujarat origin, high milk production
2. **Sahiwal Cow** - Punjab region, heat-tolerant
3. **Red Sindhi Cow** - Pakistan origin, hardy breed
4. **Tharparkar Cow** - Thar Desert, dual-purpose
5. **Murrah Buffalo** - Haryana/Punjab, high butterfat
6. **Jaffarabadi Buffalo** - Gujarat, large dairy breed

## 📝 Environment Variables

Create `.env` file in frontend directory:

```env
REACT_APP_BACKEND_URL=https://ai-crop-doctor-backend.onrender.com
```

## 👤 Author

Capstone Project - Bharat Pashudhan App (BPA)
Image-based breed recognition for cattle and buffaloes of India

## 📄 License

All rights reserved © 2025
