# InfluencerApp

A comprehensive React Native application built with Expo that serves as a complete platform for connecting influencers with brands, managing marketing campaigns, and facilitating collaborations. This app provides a seamless experience for both content creators and businesses to discover, connect, and work together on promotional campaigns.

## 🎯 What is InfluencerApp?

InfluencerApp is a modern mobile application designed to bridge the gap between influencers and brands in the digital marketing ecosystem. The app serves as a marketplace where:

- **For Influencers**: Discover brand collaboration opportunities, manage campaigns, track earnings, and build their professional network
- **For Brands**: Find the right influencers for their marketing campaigns, create offers, manage collaborations, and track campaign performance

The app features a dual-role system where users can switch between being an influencer or a brand, making it a versatile platform for all stakeholders in the influencer marketing industry.

## 📱 Features

- **Dashboard**: Main interface for users to manage their activities
- **Campaign Management**: Create and manage marketing campaigns
- **Offer System**: Create and explore collaboration offers
- **Active Orders**: Track ongoing collaborations
- **Proposals**: Submit and manage collaboration proposals
- **Wallet**: Manage earnings and payments
- **Messaging**: Communication between influencers and brands
- **Profile Management**: Creator profiles and reviews
- **Role Selection**: Choose between influencer and brand roles

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI
- Expo Go app on your mobile device (for testing)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/influencerApp.git
cd influencerApp
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

### Running the App

- **Web**: `npm run web`
- **Android**: `npm run android`
- **iOS**: `npm run ios`

## 📱 Mobile Testing

1. Install Expo Go on your mobile device
2. Scan the QR code displayed in your terminal
3. The app will load on your device

## 🛠️ Tech Stack

- **React Native**: Cross-platform mobile development
- **Expo**: Development platform and tools
- **React Navigation**: Navigation library
- **React Native Paper**: Material Design components
- **Firebase**: Backend services
- **AsyncStorage**: Local data persistence
- **Axios**: HTTP client
- **JWT Decode**: Token handling

## 📁 Project Structure

```
influencerApp/
├── components/           # React components
│   ├── Dashboard.js
│   ├── CampaignDetails.js
│   ├── CreateCampaign.js
│   ├── CreateOffer.js
│   ├── ActiveOrders.js
│   ├── Proposals.js
│   ├── ExploreOffers.js
│   ├── Wallet.js
│   ├── Messages.js
│   ├── LeaveReview.js
│   ├── CreatorProfile.js
│   ├── Campaigns.js
│   ├── ChooseRole.js
│   └── OnboardingScreen.js
├── assets/              # Images and icons
├── App.js              # Main application component
├── index.js            # Entry point
└── package.json        # Dependencies and scripts
```

## 🔧 Available Scripts

- `npm start` - Start the Expo development server
- `npm run android` - Run on Android device/emulator
- `npm run ios` - Run on iOS simulator
- `npm run web` - Run in web browser

## 📦 Dependencies

### Core Dependencies
- `expo`: ~54.0.20
- `react`: 19.1.0
- `react-native`: 0.81.5

### Navigation
- `@react-navigation/native`: ^7.1.18
- `@react-navigation/stack`: ^7.5.0

### UI Components
- `react-native-paper`: ^5.14.5
- `react-native-vector-icons`: ^10.3.0

### Backend & Storage
- `firebase`: ^12.4.0
- `@react-native-async-storage/async-storage`: ^2.2.0
- `expo-secure-store`: ~15.0.7

### Utilities
- `axios`: ^1.12.2
- `jwt-decode`: ^4.0.0

## 🎨 UI Components

The app uses React Native Paper for Material Design components and includes:
- Custom dashboard layouts
- Campaign creation forms
- Profile management screens
- Messaging interface
- Wallet and payment screens

## 🔐 Security Features

- Secure token storage using Expo SecureStore
- JWT token handling
- Firebase authentication integration

## 📱 Platform Support

- **iOS**: Full support with tablet compatibility
- **Android**: Full support with adaptive icons
- **Web**: Progressive web app support

## 🚀 Deployment

### Building for Production

1. **Android APK**:
```bash
expo build:android
```

2. **iOS App**:
```bash
expo build:ios
```

3. **Web Deployment**:
```bash
expo build:web
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the 0BSD License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support, email your-email@example.com or create an issue in this repository.

## 🔄 Version History

- **v1.0.0** - Initial release with core features

---

Made with ❤️ using React Native and Expo
