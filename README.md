# README - BusBuddy Connect Flutter App

A modern Flutter mobile application for bus booking with separate user and agent platforms.

## Features

### User Features
- **Bus Search & Booking**: Search available buses by route and date
- **Seat Selection**: Interactive seat selection interface
- **Payment Processing**: Multiple payment options (Credit Card, Debit Card, UPI, Digital Wallets)
- **Booking Management**: View and manage all bookings
- **Ticket Generation**: Download and share tickets
- **User Profile**: Manage personal information
- **Real-time Updates**: Get notifications on booking status

### Agent Features
- **Dashboard**: Overall statistics and earnings overview
- **Booking Management**: View all bookings made through your platform
- **Commission Tracking**: Monitor commissions earned
- **Wallet Management**: Withdraw and manage earnings
- **Reports & Analytics**: View sales reports and performance metrics
- **Settings**: Manage account preferences and profile

## Project Structure

```
lib/
├── main.dart                 # App entry point
├── models/
│   └── models.dart          # Data models
├── providers/
│   ├── auth_provider.dart   # Authentication state management
│   ├── app_provider.dart    # General app state
│   └── agent_provider.dart  # Agent-specific state
├── screens/
│   ├── splash_screen.dart
│   ├── user/
│   │   ├── login_screen.dart
│   │   ├── signup_screen.dart
│   │   ├── home_screen.dart
│   │   ├── search_screen.dart
│   │   ├── bus_list_screen.dart
│   │   ├── seat_selection_screen.dart
│   │   ├── payment_screen.dart
│   │   ├── booking_detail_screen.dart
│   │   ├── bookings_screen.dart
│   │   └── profile_screen.dart
│   └── agent/
│       ├── agent_login_screen.dart
│       ├── agent_dashboard_screen.dart
│       ├── agent_wallet_screen.dart
│       ├── agent_commissions_screen.dart
│       ├── agent_bookings_screen.dart
│       ├── agent_reports_screen.dart
│       └── agent_settings_screen.dart
├── widgets/
│   ├── bus_card.dart
│   ├── bottom_nav.dart
│   └── bottom_nav_agent.dart
├── routes/
│   └── app_routes.dart      # Navigation routing
├── services/
│   └── (API services - future implementation)
└── utils/
    ├── theme.dart           # App theming
    └── constants.dart       # Constants
```

## Getting Started

### Prerequisites
- Flutter SDK (3.0.0 or higher)
- Dart SDK
- Android Studio / Xcode
- An emulator or physical device

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd BusBuddyConnect-Flutter
```

2. **Install dependencies**
```bash
flutter pub get
```

3. **Run the app**
```bash
flutter run
```

### Build APK

```bash
flutter build apk --release
```

## Packages Used

- **provider**: State management
- **go_router**: Navigation and routing
- **http**: API calls
- **shared_preferences**: Local storage
- **intl**: Date & time formatting
- **json_serializable**: JSON serialization
- **qr_flutter**: QR code generation

## API Integration

The app uses mock data for demonstration. To integrate with a real backend:

1. Update API endpoints in `constants.dart`
2. Implement actual API calls in `services/`
3. Replace mock data providers with real API calls

## Architecture

This app follows the **Provider Pattern** for state management:

- **Providers**: Manage app state (auth, bookings, commissions)
- **Services**: Handle API calls and data fetching
- **Screens**: UI layer with state consumption
- **Models**: Data structures

## Color Scheme

- **Primary**: #6366F1 (Indigo)
- **Secondary**: #10B981 (Emerald)
- **Danger**: #EF4444 (Red)
- **Warning**: #FBAF24 (Amber)

## Future Enhancements

- [ ] Real API integration
- [ ] Real-time notifications
- [ ] Payment gateway integration
- [ ] Rating & reviews system
- [ ] Multiple language support
- [ ] Dark mode
- [ ] Advanced search filters
- [ ] Loyalty program

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For questions or support, please contact support@busbuddyconnect.com or open an issue in the repository.

---

**Happy coding! 🚌📱**
