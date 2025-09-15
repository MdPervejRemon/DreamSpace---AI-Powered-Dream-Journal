# DreamSpace - AI-Powered Dream Journal

<div align="center">

![DreamSpace Logo](https://img.shields.io/badge/DreamSpace-Dream%20Journal-purple?style=for-the-badge)

**A beautiful, cross-platform Flutter application for capturing, analyzing, and exploring your dreams with voice-to-text capabilities and intelligent interpretation.**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](https://dart.dev)
[![Web](https://img.shields.io/badge/Web-Ready-green?style=flat-square)](https://flutter.dev/web)
[![Android](https://img.shields.io/badge/Android-Ready-green?style=flat-square&logo=android)](https://flutter.dev/android)
[![iOS](https://img.shields.io/badge/iOS-Ready-green?style=flat-square&logo=apple)](https://flutter.dev/ios)

</div>

## Screenshots

### Home Screen & Dream Library
<div align="center">
<img src="images/Screenshot_20250915_065759.png" width="250" alt="Home Screen"/>
<img src="images/Screenshot_20250915_065812.png" width="250" alt="Dream Library"/>
<img src="images/Screenshot_20250915_065822.png" width="250" alt="Dream List View"/>
</div>

### Dream Details & Voice Recording
<div align="center">
<img src="images/Screenshot_20250915_065833.png" width="250" alt="Dream Details"/>
<img src="images/Screenshot_20250915_065903.png" width="250" alt="Voice Recording"/>
<img src="images/Screenshot_20250915_065912.png" width="250" alt="Dream Input"/>
</div>

### Dream Creation & Analysis
<div align="center">
<img src="images/Screenshot_20250915_065940.png" width="250" alt="New Dream Creation"/>
<img src="images/Screenshot_20250915_065947.png" width="250" alt="Dream Analysis"/>
<img src="images/Screenshot_20250915_070005.png" width="250" alt="Dream Interpretation"/>
</div>

## Features

### Core Functionality
- **Dream Archive**: Complete CRUD operations for dream management with persistent storage
- **Voice-to-Dream Capture**: Record dreams using speech-to-text with audio fallback
- **AI-Powered Interpretation**: Intelligent analysis of dream symbols and meanings using rule-based engine
- **Cross-Platform**: Runs on Android, iOS, and Web (Chrome optimized)

### User Interface
- **Home Screen**: Beautiful dashboard with recent dreams, statistics, and quick actions
- **New Dream Screen**: Multi-tab interface for dream capture with voice recording
- **Library Screen**: Advanced search and filtering capabilities with tag-based organization
- **Dream Detail Screen**: Comprehensive view with interpretations and audio playback
- **Modern Design**: Material Design 3 with smooth animations and transitions

### Voice Features
- **Real-time Speech-to-Text**: Convert speech to text as you speak
- **Audio Recording**: Fallback recording with WAV format for web compatibility
- **Web Support**: Full voice recording functionality in Chrome browser
- **Permission Handling**: Automatic microphone permission requests
- **Multiple Formats**: Support for various audio formats across platforms

### Dream Analysis Engine
- **15+ Symbol Categories**: Comprehensive dream symbol database
- **Keyword Matching**: Advanced pattern recognition for dream interpretation
- **Confidence Scoring**: Reliability indicators for interpretations
- **Expandable Cards**: Detailed interpretation views with categories
- **Smart Tagging**: Automatic and manual tag suggestions

### Search & Organization
- **Full-Text Search**: Search across all dream content and metadata
- **Mood Filtering**: Filter dreams by emotional states with emoji indicators
- **Date Range Filters**: Find dreams from specific time periods
- **Tag-Based Organization**: Categorize and filter dreams by custom tags
- **Dream Statistics**: Track your dreaming patterns and insights

## Technical Stack

### Framework & Architecture
- **Flutter 3.10+**: Google's UI toolkit for cross-platform development
- **Riverpod 2.4+**: Advanced state management with compile-time safety
- **Clean Architecture**: Feature-based modular structure for maintainability
- **JSON Serialization**: Type-safe data persistence and transfer

### Database & Storage
- **SharedPreferences**: Cross-platform local storage for web compatibility
- **JSON Storage**: Structured data persistence with type safety
- **Local-First**: All data stored on-device for complete privacy
- **Web Compatible**: IndexedDB backend for web platform support

### Voice Processing
- **Speech-to-Text 6.6+**: Real-time voice transcription with multiple language support
- **Record 5.0+**: High-quality audio recording with web compatibility
- **Audio Players 5.2+**: Playback functionality for recorded dreams
- **Permission Handler**: Runtime permission management across platforms

### Navigation & Routing
- **Go Router 12.1+**: Declarative routing with deep linking support
- **Type-Safe Navigation**: Compile-time route validation
- **Context Extensions**: Convenient navigation methods

### UI Components
- **Material Design 3**: Latest Google design system
- **Custom Widgets**: Reusable dream cards, mood chips, and tag components
- **Responsive Design**: Adaptive layouts for all screen sizes
- **Dark/Light Themes**: System-aware theme switching

## Project Structure

```
lib/
├── main.dart                          # App entry point with SharedPreferences initialization
├── core/                             # Core functionality and shared services
│   ├── database/                     # Database service with SharedPreferences
│   ├── router/                       # Navigation configuration and extensions
│   ├── theme/                        # Material Design 3 theme configuration
│   └── sample_data/                  # Pre-loaded sample dreams for demo
├── features/                         # Feature-based modular architecture
│   ├── dreams/                       # Dream management feature
│   │   ├── data/
│   │   │   ├── models/               # Dream model with JSON serialization
│   │   │   └── repositories/         # Dream CRUD operations and business logic
│   │   └── presentation/
│   │       ├── providers/            # Riverpod state providers
│   │       ├── screens/              # Main app screens (Home, Library, Detail, New)
│   │       └── widgets/              # Reusable UI components
│   ├── voice/                        # Voice recording and STT feature
│   │   ├── data/
│   │   │   └── services/             # Voice service with web compatibility
│   │   └── presentation/
│   │       └── widgets/              # Voice recorder UI with waveform
│   └── interpretation/               # Dream symbol interpretation feature
│       ├── data/
│       │   ├── models/               # Dream symbol and interpretation models
│       │   └── services/             # Rule-based interpretation engine
│       └── presentation/
│           └── widgets/              # Interpretation display components
└── assets/
    ├── data/
    │   └── dream_symbols.json        # Comprehensive dream symbol database
    └── images/                       # App icons and imagery
```

## Getting Started

### Prerequisites
- **Flutter SDK**: `>=3.10.0`
- **Dart SDK**: `>=3.0.0`
- **Development Environment**: Android Studio, VS Code, or IntelliJ with Flutter plugins
- **Target Platforms**: Android device/emulator, iOS device/simulator, or Chrome browser

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/dreamspace.git
   cd dreamspace
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Generate code** (for JSON serialization)
   ```bash
   dart run build_runner build
   ```

4. **Run the app**
   ```bash
   # For mobile development
   flutter run
   
   # For web development (Chrome optimized)
   flutter run -d chrome --web-port 8080
   
   # For specific platform
   flutter run -d android
   flutter run -d ios
   ```

### Build for Production

**Android:**
```bash
flutter build apk --release                 # APK for direct installation
flutter build appbundle --release           # App Bundle for Play Store
```

**iOS:**
```bash
flutter build ios --release                 # iOS build for App Store
```

**Web:**
```bash
flutter build web --release                 # Optimized web build
```

## Development Setup

### Code Generation
The app uses code generation for JSON serialization. After modifying model classes:

```bash
# Watch for changes and auto-generate
dart run build_runner watch

# One-time generation
dart run build_runner build

# Clean and regenerate
dart run build_runner build --delete-conflicting-outputs
```

### Testing
```bash
# Run all tests
flutter test

# Run tests with coverage
flutter test --coverage

# Widget tests
flutter test test/widget_test.dart
```

## Permissions

### Android (`android/app/src/main/AndroidManifest.xml`)
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.INTERNET" />
```

### iOS (`ios/Runner/Info.plist`)
```xml
<key>NSMicrophoneUsageDescription</key>
<string>This app needs microphone access to record your dreams</string>
<key>NSSpeechRecognitionUsageDescription</key>
<string>This app needs speech recognition to convert your voice to text</string>
```

### Web
- Automatic microphone permission request in browser
- No additional configuration required

## Privacy & Security

- **100% Local Storage**: All dream data remains on your device
- **No Cloud Sync**: Complete privacy with offline-first architecture
- **No Analytics**: Zero tracking or data collection
- **Secure Storage**: Dreams stored in platform-native secure storage
- **Web Privacy**: Browser-based storage with no server communication

## Dream Symbol Database

The app includes a comprehensive database with **15+ categories** of dream symbols:

| Category | Examples | Interpretations |
|----------|----------|-----------------|
| **Emotions & Feelings** | Joy, sadness, anger | Emotional processing and awareness |
| **Freedom & Liberation** | Flying, open spaces | Desire for independence and growth |
| **Anxiety & Fear** | Falling, being chased | Stress and unresolved concerns |
| **Change & Growth** | Butterflies, seasons | Personal transformation |
| **Instincts & Nature** | Animals, wilderness | Connection to primal self |
| **Self & Identity** | Mirrors, faces | Self-reflection and identity |
| **Control & Direction** | Driving, leading | Life direction and autonomy |

Each symbol includes:
- **Keywords**: For automatic pattern matching
- **Symbolic Meaning**: Core interpretation
- **Detailed Analysis**: In-depth explanation
- **Category Classification**: Organized grouping

## Contributing

We welcome contributions! Here's how to get started:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Make your changes** following the existing code style
4. **Test your changes**
   ```bash
   flutter test
   dart run build_runner build
   ```
5. **Commit your changes**
   ```bash
   git commit -m 'Add some amazing feature'
   ```
6. **Push to the branch**
   ```bash
   git push origin feature/amazing-feature
   ```
7. **Open a Pull Request**

### Code Style Guidelines
- Follow Dart/Flutter best practices
- Use meaningful variable and function names
- Add comments for complex logic
- Maintain consistent formatting with `dart format`
- Add tests for new features

## Architecture Decisions

### State Management
- **Riverpod**: Chosen for compile-time safety and excellent developer experience
- **Provider Pattern**: Dependency injection throughout the app
- **StateNotifier**: For complex state management scenarios
- **FutureProvider**: For asynchronous data loading

### Database Choice
- **SharedPreferences**: Selected for cross-platform compatibility, especially web
- **JSON Serialization**: Type-safe data persistence with code generation
- **Local-First**: Privacy-focused offline-first architecture
- **Web Compatible**: Works seamlessly across all Flutter platforms

### Voice Processing
- **Speech-to-Text + Record**: Dual approach ensures reliability across platforms
- **Real-time Transcription**: Immediate feedback for better user experience
- **Web Optimization**: Special handling for browser-based recording
- **Format Flexibility**: Adaptive audio formats based on platform capabilities

### UI/UX Design
- **Material Design 3**: Modern, accessible interface following Google's latest design
- **Responsive Design**: Adaptive layouts supporting phones, tablets, and web
- **Smooth Animations**: Delightful micro-interactions and transitions
- **Theme System**: Comprehensive dark/light theme support with system awareness

## Deployment

### Mobile App Stores

**Google Play Store:**
1. Build app bundle: `flutter build appbundle --release`
2. Upload to Google Play Console
3. Configure store listing and pricing
4. Submit for review

**Apple App Store:**
1. Build iOS: `flutter build ios --release`
2. Archive in Xcode
3. Upload to App Store Connect
4. Configure metadata and submit for review

### Web Deployment

**Firebase Hosting:**
```bash
flutter build web --release
firebase init hosting
firebase deploy
```

**GitHub Pages:**
```bash
flutter build web --release --base-href "/dreamspace/"
# Deploy build/web/ contents to gh-pages branch
```

## Future Enhancements

- [ ] **Optional Cloud Backup**: Encrypted cloud sync for multiple devices
- [ ] **Dream Sharing**: Share interesting dreams with community (privacy-focused)
- [ ] **Advanced Analytics**: Dream pattern recognition and insights
- [ ] **AI Enhancement**: Machine learning for better interpretation accuracy
- [ ] **Export Functionality**: PDF, text, and JSON export options
- [ ] **Smart Reminders**: Intelligent dream journaling reminders
- [ ] **Internationalization**: Multiple language support for global users
- [ ] **Data Visualization**: Charts and graphs for dream pattern analysis
- [ ] **API Integration**: Connect with sleep tracking devices
- [ ] **Theme Customization**: User-customizable color schemes

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Flutter Team** for the incredible cross-platform framework
- **Riverpod Team** for excellent state management solutions
- **Material Design Team** for the beautiful design system
- **Open Source Community** for the amazing packages and tools
- **Dream Research Community** for interpretation methodologies and symbolism studies
- **Beta Testers** for valuable feedback and bug reports

## Support

- **Bug Reports**: [GitHub Issues](https://github.com/yourusername/dreamspace/issues)
- **Feature Requests**: [GitHub Discussions](https://github.com/yourusername/dreamspace/discussions)
- **Contact**: your.email@example.com
- **Documentation**: [Wiki](https://github.com/yourusername/dreamspace/wiki)

---

<div align="center">

**DreamSpace - Where your dreams come to life through technology**

*Made with ❤️ using Flutter*

[![GitHub stars](https://img.shields.io/github/stars/yourusername/dreamspace?style=social)](https://github.com/yourusername/dreamspace)
[![GitHub forks](https://img.shields.io/github/forks/yourusername/dreamspace?style=social)](https://github.com/yourusername/dreamspace)

</div>