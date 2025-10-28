# 📚 eBook Reader App

A beautiful and feature-rich e-book reader application built with Flutter and Dart. This app provides an intuitive reading experience with library management, bookmarks, offline reading, and multi-language support.

## ✨ Features

### 📱 Core Screens
- **Splash Screen** - Animated welcome screen with smooth transitions
- **Login/Signup** - User authentication with form validation
- **Home/Dashboard** - Personalized library with continue reading and favorites
- **Explore/List** - Browse books by categories with animated cards
- **Book Detail** - Comprehensive book information with reading progress
- **Add Book** - Create new book entries with cover image upload
- **Search** - Real-time search across books, authors, and categories
- **Profile** - User profile with statistics and photo upload
- **Settings** - Customizable preferences and configurations
- **Help** - Complete tutorials, FAQ, and support information

### 🎨 Design & UX
- ✅ **Dark Mode** - Toggle between light and dark themes
- ✅ **Beautiful Animations** - Smooth transitions and micro-interactions using `animate_do` and `flutter_staggered_animations`
- ✅ **Modern UI** - Material Design 3 with custom color schemes
- ✅ **Responsive Layout** - Adapts to different screen sizes

### 🌍 Internationalization
- ✅ **Multi-language Support** - English, Spanish, and French
- ✅ **Real-time Language Switching** - Change language without restarting
- ✅ **Localized UI** - All strings properly translated

### 📖 Reading Features
- ✅ **Library Management** - Add, edit, and organize books
- ✅ **Bookmarks** - Save important pages with notes
- ✅ **Reading Progress** - Track your progress through each book
- ✅ **Favorites** - Mark books as favorites for quick access
- ✅ **Categories** - Organize books by genre/category
- ✅ **Offline Reading** - All data stored locally

### 👤 Profile & Settings
- ✅ **Profile Photo Upload** - Customize your profile with image picker
- ✅ **User Statistics** - Track total books, favorites, and completed books
- ✅ **Edit Profile** - Update name and email
- ✅ **Language Selection** - Choose from 3 supported languages
- ✅ **Theme Toggle** - Switch between light and dark modes

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>=3.0.0)
- Dart SDK
- Android Studio / VS Code with Flutter extensions
- Android/iOS device or emulator

### Installation

1. **Clone or navigate to the project directory:**
```bash
cd C:\Users\admin\OneDrive\Desktop\flutterapp
```

2. **Install dependencies:**
```bash
flutter pub get
```

3. **Run the app:**
```bash
flutter run
```

## 📦 Dependencies

The app uses the following packages:

```yaml
dependencies:
  # State Management
  provider: ^6.1.1
  
  # Local Storage
  shared_preferences: ^2.2.2
  path_provider: ^2.1.1
  
  # Image Handling
  image_picker: ^1.0.4
  cached_network_image: ^3.3.0
  
  # UI & Animations
  animate_do: ^3.1.2
  flutter_staggered_animations: ^1.1.1
  lottie: ^2.7.0
  
  # Internationalization
  intl: ^0.18.1
```

## 🏗️ Project Structure

```
lib/
├── main.dart                    # App entry point with theme configuration
├── models/
│   ├── book.dart               # Book data model with bookmarks
│   └── user.dart               # User data model
├── providers/
│   └── app_state.dart          # State management with Provider
├── screens/
│   ├── splash_screen.dart      # Animated splash screen
│   ├── login_screen.dart       # User login with validation
│   ├── signup_screen.dart      # User registration
│   ├── home_screen.dart        # Dashboard with navigation
│   ├── explore_screen.dart     # Browse books and categories
│   ├── search_screen.dart      # Search functionality
│   ├── book_detail_screen.dart # Book details with bookmarks
│   ├── add_book_screen.dart    # Add new books
│   ├── profile_screen.dart     # User profile with photo upload
│   ├── settings_screen.dart    # App settings and preferences
│   └── help_screen.dart        # Help, FAQ, and support
└── utils/
    └── app_localizations.dart  # Localization strings (en, es, fr)
```

## 🎯 Key Features Implementation

### Dark Mode
- Toggle in Settings screen
- Persists across app restarts
- Smooth transition between themes
- Custom light and dark color schemes

### Multi-language Support
- English, Spanish, and French
- Change language in Settings
- Instant UI updates
- Comprehensive translations for all screens

### Book Management
- Add books with cover images
- Track reading progress
- Add/remove bookmarks with notes
- Mark favorites
- Categorize books
- Search across library

### Profile Management
- Upload profile photo from gallery
- Edit name and email
- View reading statistics
- Logout functionality

### Help System
- Getting Started tutorial
- Comprehensive FAQ section
- Contact support information
- Support hours and channels

## 📱 Screenshots

The app includes:
- Animated splash screen with logo
- Beautiful login/signup forms
- Grid and list views for books
- Detailed book screens with progress bars
- Animated search results
- Profile with statistics
- Settings with theme toggle
- Tabbed help screen

## 🔧 Customization

### Adding New Languages
1. Add translations to `lib/utils/app_localizations.dart`
2. Update supported locales in `main.dart`
3. Add language option in Settings screen

### Changing Theme Colors
Modify the color schemes in `main.dart`:
- Light theme: `_buildLightTheme()`
- Dark theme: `_buildDarkTheme()`

### Adding New Book Categories
Categories are automatically generated from existing books. Simply add books with new categories.

## 📝 Notes

- All data is stored locally using SharedPreferences
- Book covers use placeholder images from picsum.photos
- Image uploads simulate server upload (in production, implement actual upload)
- Sample books are pre-loaded on first launch

## 🤝 Contributing

This is a demonstration project. Feel free to:
- Fork the repository
- Create feature branches
- Submit pull requests
- Report issues

## 📄 License

This project is created for educational purposes.

## 🆘 Support

For questions or issues:
- Check the Help screen in the app
- Review the FAQ section
- Contact support (mock implementation)

## 🎓 Learning Resources

This app demonstrates:
- Flutter state management with Provider
- Local data persistence
- Image handling and uploads
- Animations and transitions
- Internationalization (i18n)
- Material Design 3
- Form validation
- Navigation patterns

---

**Built with ❤️ using Flutter**
