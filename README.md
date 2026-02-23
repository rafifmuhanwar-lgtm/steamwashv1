# 🏍️ Web Cuci Steam — Dashboard Admin Motor

Dashboard admin untuk usaha cuci steam motor. Mencatat plat nomor, menghitung cuci, dan mengelola program loyalitas **"Cuci 2x Gratis 1x"**.

---

## ⚡ Quick Start

### 1. Setup Firebase

1. Buka [Firebase Console](https://console.firebase.google.com/)
2. Buat project baru
3. Enable **Authentication → Email/Password**
4. Buat **Firestore Database** (mode production)
5. Salin config dari **Project Settings → Your Apps → SDK setup**

### 2. Isi kredensial Firebase

Edit file **`.env.local`** di root project:
```env
VITE_FIREBASE_API_KEY=AIzaSy...
VITE_FIREBASE_AUTH_DOMAIN=project-id.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=project-id
VITE_FIREBASE_STORAGE_BUCKET=project-id.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123:web:abc123
```

### 3. Setup Firestore Security Rules

Di Firebase Console → Firestore → Rules, tempel isi file `firestore.rules`.

### 4. Jalankan

```bash
npm install
npm run dev
```

Buka: **http://localhost:5173**

---

## 🚀 Deploy

### Vercel (Rekomendasi)
1. Push ke GitHub
2. Import di [vercel.com](https://vercel.com)
3. Tambahkan **Environment Variables** dari `.env.local`
4. Deploy!

### Netlify
- Build command: `npm run build`  
- Publish directory: `dist`

---

## 📁 Struktur Project

```
src/
├── firebase/
│   ├── firebase.js          # Init Firebase
│   └── firestoreService.js  # Semua query Firestore
├── context/
│   └── AuthContext.jsx      # Global auth state
├── components/
│   ├── ProtectedRoute.jsx
│   ├── Navbar.jsx
│   ├── StatsCards.jsx
│   ├── MotorForm.jsx
│   ├── MotorCard.jsx        # Mobile card view
│   ├── MotorTable.jsx       # Desktop table view
│   ├── SearchBar.jsx
│   └── StatusBadge.jsx
├── pages/
│   ├── LoginPage.jsx
│   ├── RegisterPage.jsx
│   └── DashboardPage.jsx
├── App.jsx
└── index.css
```

---

## 🎯 Fitur

| Fitur | Detail |
|-------|--------|
| 🔐 Auth | Login/Register email+password, session persisten |
| 🏍️ Catat Motor | Input plat, auto-buat/increment |
| 🎉 Loyalitas | Cuci 2x → GRATIS → reset |
| 📊 Statistik | Hari ini, total, berhak gratis |
| 🔍 Search | Filter real-time plat nomor |
| 📱 Mobile | Card view HP, table view desktop |

*Dibuat siap pakai jangka panjang untuk usaha cuci steam* ❤️
