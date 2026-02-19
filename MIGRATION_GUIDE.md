# Migration Guide: React to Flutter

This guide helps you understand how the original React/TypeScript application was converted to Flutter/Dart.

## Component Mapping

### React Components → Flutter Widgets

| React Component | Flutter Widget | Notes |
|---|---|---|
| `<div>` | `Container` / `Column` | Basic layout containers |
| `<button>` | `ElevatedButton` | Primary actions |
| `<input>` | `TextField` | Text input fields |
| React Router | Go Router | Navigation package |
| Context API | Provider Package | State management |
| Tailwind CSS | Material Design Theme | Styling system |
| `useState` | `State` class | Stateful widgets |
| `useEffect` | `initState/dispose` | Lifecycle methods |

## Features Mapping

### User Features

| Feature | React Path | Flutter Route | Status |
|---|---|---|---|
| Login | `/login` | `/login` | ✅ Complete |
| Signup | `/signup` | `/signup` | ✅ Complete |
| Home | `/` | `/home` | ✅ Complete |
| Search Buses | `/search` | `/search` | ✅ Complete |
| Bus List | `/buses` | `/buses` | ✅ Complete |
| Seat Selection | `/seats/:busId` | `/seat-selection/:busId` | ✅ Complete |
| Payment | `/payment` | `/payment` | ✅ Complete |
| Booking Details | `/ticket/:bookingId` | `/booking/:bookingId` | ✅ Complete |
| My Bookings | `/bookings` | `/bookings` | ✅ Complete |
| Profile | `/profile` | `/profile` | ✅ Complete |

### Agent Features

| Feature | React Path | Flutter Route | Status |
|---|---|---|---|
| Agent Login | `/agent/login` | `/agent-login` | ✅ Complete |
| Dashboard | `/agent/dashboard` | `/agent-dashboard` | ✅ Complete |
| Wallet | `/agent/wallet` | `/agent-wallet` | ✅ Complete |
| Commissions | `/agent/commissions` | `/agent-commissions` | ✅ Complete |
| Bookings | `/agent/bookings` | `/agent-bookings` | ✅ Complete |
| Reports | `/agent/reports` | `/agent-reports` | ✅ Complete |
| Settings | `/agent/settings` | `/agent-settings` | ✅ Complete |

## State Management Comparison

### React (Original)
```typescript
// Using Context API + useContext
const [user, setUser] = useContext(AppContext);
```

### Flutter (New)
```dart
// Using Provider package
final user = context.read<AuthProvider>().currentUser;
```

## Data Models Conversion

### React TypeScript
```typescript
interface User {
  id: string;
  name: string;
  email: string;
  phone: string;
  avatar: string;
}
```

### Flutter Dart
```dart
class User {
  final String id;
  final String name;
  final String email;
  final String phone;
  final String avatar;
}
```

## Styling Conversion

### React (Tailwind CSS)
```jsx
<div className="max-w-md bg-white rounded-lg shadow-md p-4">
```

### Flutter (Material Theme)
```dart
Container(
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(8),
    boxShadow: [...],
  ),
  padding: EdgeInsets.all(16),
)
```

## Navigation Comparison

### React
```typescript
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Index />} />
    <Route path="/login" element={<LoginPage />} />
  </Routes>
</BrowserRouter>
```

### Flutter
```dart
GoRouter createRouter() {
  return GoRouter(
    initialLocation: '/',
    routes: [
      GoRoute(
        path: '/',
        builder: (context, state) => SplashScreen(),
      ),
      GoRoute(
        path: '/login',
        builder: (context, state) => LoginScreen(),
      ),
    ],
  );
}
```

## API Integration

### React
```typescript
const { data } = await axios.get('/api/buses');
```

### Flutter
```dart
final response = await http.get(Uri.parse('$baseUrl/buses'));
final data = Bus.fromJson(jsonDecode(response.body));
```

## Key Differences to Remember

1. **No HTML/CSS**: Flutter uses Dart widgets instead of HTML/CSS
2. **Native Performance**: Flutter compiles to native code for better performance
3. **Single Codebase**: One Flutter app runs on both Android and iOS
4. **Hot Reload**: Faster development with Hot Reload feature
5. **Built-in Widgets**: Rich set of Material Design widgets
6. **Type Safety**: Strong type system in Dart
7. **Package Management**: pubspec.yaml instead of package.json

## Next Steps

1. Install Flutter dependencies: `flutter pub get`
2. Test the app: `flutter run`
3. Build APK: `flutter build apk --release`
4. Build iOS: `flutter build ipa --release`

## Common Issues During Migration

### Issue 1: Navigation not working
**Solution**: Ensure GoRouter is properly initialized in main.dart

### Issue 2: State not updating
**Solution**: Use `notifyListeners()` in providers after state changes

### Issue 3: Hot reload showing errors
**Solution**: Use `flutter clean` and rebuild

## Performance Considerations

- Flutter apps are generally faster than React web apps
- Use `const` constructors for better performance
- Optimize rebuild cycles with `Consumer` widgets
- Use `FutureBuilder` for async operations

## Testing

The Flutter app includes mock data for testing. Before deployment:
1. Implement real API endpoints
2. Set up proper error handling
3. Add unit and widget tests
4. Test on real devices

## Support

For more information on Flutter development, visit:
- https://flutter.dev/docs
- https://pub.dev (Flutter packages)
- https://api.flutter.dev (Flutter API reference)
