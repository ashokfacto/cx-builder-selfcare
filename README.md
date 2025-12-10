# CX Builder - Telco Self-Care Platform

A comprehensive no-code platform for building Telco Self-Care mobile applications with 41 pre-built screens, TMForum API integration, gamification, loyalty programs, and more.

![CX Builder](https://img.shields.io/badge/Version-1.0.0-blue)
![React](https://img.shields.io/badge/React-18.2.0-61dafb)
![License](https://img.shields.io/badge/License-MIT-green)

## 🚀 Features

### 41 Pre-Built Screens

| Category | Screens | Description |
|----------|---------|-------------|
| **🚀 Onboarding** | 5 | Splash, OTP, CIAM Login, Tour, Permissions |
| **🏠 Home** | 4 | Prepaid/Postpaid Dashboards, Linked Accounts |
| **📦 Bundles** | 5 | Catalog, Custom Builder, eSIM, Roaming |
| **💰 Recharge** | 3 | Top-up, QR/Voucher, Transaction History |
| **💳 Payments** | 5 | Payment Methods, Wallet, Cards, Banking |
| **🎮 Gamification** | 3 | Daily Challenges, Leaderboard, Rewards |
| **⭐ Loyalty** | 3 | Points, Partner Offers, Redemption |
| **🔔 Notifications** | 3 | Center, In-App, Actionable Alerts |
| **🆘 Support** | 3 | Help Center, Live Chat, Store Locator |
| **📢 Promotions** | 3 | Banners, Personalized Offers, Campaigns |
| **⚙️ Settings** | 4 | Menu, Profile, Language, Search |

### Enterprise SSO Integration
- Google Workspace
- Microsoft Entra (Azure AD)
- Okta
- PingIdentity

### Multi-Cloud Infrastructure
- **AWS** - 5 regions including Middle East & Africa
- **Azure** - 4 regions with UAE North
- **GCP** - 3 regions
- **Private Cloud** - On-premise deployment

### TMForum Open APIs
- TMF629 Customer Management
- TMF632 Party Management  
- TMF637 Product Inventory
- TMF666 Account Management
- TMF678 Customer Bill
- TMF676 Payment Management

### SDK Integrations
- Firebase Analytics
- Crashlytics
- FCM Push Notifications
- Google Maps
- Biometric Authentication
- A/B Testing
- Deep Linking
- Digital KPIs

## 📦 Installation

### Prerequisites
- Node.js 16.x or higher
- npm 8.x or higher

### Quick Start

1. **Extract the project**
```bash
unzip cx-builder-telco-selfcare.zip
cd cx-builder-selfcare
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm start
```

4. **Open browser**
Navigate to [http://localhost:3000](http://localhost:3000)

## 🏗️ Project Structure

```
cx-builder-selfcare/
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── components/
│   │   └── CXBuilderTelco.jsx  # Main component (2000+ lines)
│   ├── App.js              # App entry
│   ├── index.js            # React DOM render
│   └── index.css           # Global styles
├── package.json
├── .gitignore
└── README.md
```

## 🖥️ User Interface

### Login Screen
- Enterprise SSO buttons
- Email/Password fallback
- Professional gradient background

### Setup Screen
- Project info card with screen count
- Infrastructure provider selection (AWS/Azure/GCP/Private)
- Region selector with latency info
- Feature overview grid

### Builder Interface
- **Left Panel**: Screen tree, Design elements, API connectors, SDKs
- **Center Panel**: Device preview (Mobile/Tablet/Desktop)
- **Right Panel**: AI Builder, Manual editor, CMS management, KPI dashboard
- **Header**: Language selector, notifications, publish button

## 🎨 Screen Previews

The builder includes interactive previews for:
- ✅ Splash Screen (animated)
- ✅ OTP Verification (with timer)
- ✅ Home Prepaid (full dashboard)
- ✅ Bundles Catalog (with filters)
- ✅ Daily Challenges (progress tracking)
- ✅ Live Chat (conversation UI)

## 📊 Digital KPIs Dashboard

### Engagement Metrics
- DAU: 125K (+12%)
- MAU: 1.2M (+8%)
- Session Duration: 4.2 min
- Sessions/User: 3.8

### Conversion Metrics
- Recharge Rate: 34%
- Bundle Purchase: 28%
- App Rating: 4.6
- NPS Score: 52

### Technical Metrics
- Crash-Free Rate: 99.95%
- API Latency: 124ms
- App Load Time: 1.8s
- Push Delivery: 98.5%

## 🔧 Customization

### Adding New Screens

Edit `src/components/CXBuilderTelco.jsx`:

```javascript
const selfcareScreens = {
  // Add to existing category
  home: [
    ...existingScreens,
    { 
      id: 'new-screen', 
      name: 'New Screen', 
      icon: '🆕', 
      description: 'Description here',
      fields: 15 
    },
  ],
};
```

### Modifying Colors

Update the `designTokens.colors` array:

```javascript
const designTokens = {
  colors: [
    { name: 'Primary', value: '#0066cc', category: 'brand' },
    // Add or modify colors
  ],
};
```

### Adding Screen Previews

Add a new condition in `ScreenPreview` component:

```javascript
if (screen.id === 'new-screen') {
  return (
    <div>
      {/* Your preview JSX */}
    </div>
  );
}
```

## 🚀 Building for Production

```bash
npm run build
```

This creates an optimized build in the `build/` folder ready for deployment.

## 📱 Supported Platforms

- iOS App Store
- Google Play Store
- Huawei AppGallery
- Progressive Web App (PWA)

## 🌐 Supported Languages

The platform supports 15+ languages:
- English, Arabic, French, Hindi
- Spanish, Portuguese, German
- And more...

## 🔒 Security Features

- Enterprise SSO integration
- Biometric authentication support
- PIN/OTP verification
- Session management
- Encrypted data storage

## 📄 License

MIT License - See LICENSE file for details

## 🤝 Support

For questions or support, please contact:
- Email: support@cxbuilder.com
- Documentation: https://docs.cxbuilder.com

---

Built with ❤️ using React and Lucide Icons
"# cx-builder-selfcare" 
