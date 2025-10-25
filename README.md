# 🎯 Influencer App (React Native + Expo)

A two-sided **influencer marketplace mobile app** where **brands** can post campaigns and hire **creators** through bids, offers, and chat — all powered by **Expo (React Native)** with secure **Paystack payments**.

---

## 🚀 Features

### 👤 Authentication & Accounts
- Email signup, login, and password reset  
- JWT-based authentication  
- Role switching: **Brand ↔ Creator**  
- Profile management with portfolio & offers  

### 💼 Campaigns & Offers
- Brands create campaigns  
- Creators bid or send proposals  
- Public and custom offers (via chat)  
- Review system after campaign completion  

### 💬 Messaging (Firebase)
- 1-on-1 chat with media support  
- Read receipts & typing indicators  
- Push notifications for new messages, bids, hires  

### 💳 Payments & Escrow
- **Paystack** integration (Nigeria)  
- Secure escrow system (brand → escrow → creator)  
- Creators add bank details for payouts  

### ☁️ Backend Integration
- JWT-based backend APIs  
- Endpoints: Auth, Campaigns, Bids, Chat, Payments, Reviews, Notifications  

### 📲 Social Media Integration
- Instagram, Facebook, TikTok, Twitter (partial data)  
- Uses verified Facebook developer account  

### 🎨 UI/UX
- Clean, modern **light mode only**  
- Based on Figma design provided by client  

---

## 🧩 Tech Stack
- **Frontend:** React Native (Expo)
- **Database:** Firebase (chat & notifications)
- **Backend:** Custom API with JWT
- **Payments:** Paystack
- **Secure Storage:** Expo Secure Store / AsyncStorage

---

## ⚙️ Setup Instructions

1️⃣ **Clone the repository**
```bash
git clone https://github.com/behra527/InfluencerApp.git
cd InfluencerApp
