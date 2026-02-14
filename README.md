# CallRec - Automatic Call Recorder

An intelligent Flutter application that automatically records phone calls with advanced features like call log integration, audio playback, and smart storage management.

## 📱 Screenshots
> Add screenshots here

## 🎥 Demo
> Add demo video/GIF here

## 📖 Description

CallRec is a powerful automatic call recording application built for Android that captures all incoming and outgoing phone calls seamlessly. The app runs in the background using foreground services and provides an intuitive interface to manage, play, and organize recorded calls. Perfect for professionals, businesses, or anyone who needs to keep track of important phone conversations.

## ✨ Features

### Core Recording Features
- **Automatic Call Recording**: Records all calls automatically without user intervention
- **Foreground Service**: Reliable background operation with persistent notification
- **High-Quality Audio**: Clear audio recording with optimized compression
- **Dual-side Recording**: Attempts to record both caller and receiver audio
- **Phone State Monitoring**: Detects call states (incoming, outgoing, active, ended)

### Call Management
- **Call Log Integration**: Syncs with device call logs to match recordings
- **Contact Integration**: Displays contact names with recordings
- **Search & Filter**: Quickly find specific recordings
- **Sort Options**: Sort by date, duration, or contact name
- **Recording Details**: View call duration, date, time, and phone number

### Audio Playback
- **Built-in Audio Player**: High-quality playback with Just Audio
- **Playback Controls**: Play, pause, seek, and speed control
- **Audio Visualization**: Waveform or progress indicators
- **Background Playback**: Continue listening while using other apps

### Storage Management
- **Smart Storage**: Automatic file organization
- **Storage Stats**: View total storage used by recordings
- **Bulk Delete**: Delete multiple recordings at once
- **Auto-cleanup**: Optional automatic deletion of old recordings
- **Export Options**: Share or export recordings

### Security & Privacy
- **Permission Management**: Proper handling of required Android permissions
- **Secure Storage**: Encrypted local storage options
- **Privacy Controls**: Select which calls to record
- **PIN Protection**: (Optional) Lock app with PIN

## 🛠 Tech Stack

- **Framework**: Flutter 3.2+
- **Language**: Dart
- **Platform**: Android (Native features)
- **State Management**: Provider
- **Audio Recording**: 
  - Record package (^4.4.4)
  - Phone State package (^1.0.4)
- **Audio Playback**:
  - Just Audio (^0.9.34)
  - Audioplayers (^5.2.1)
- **Background Services**:
  - Flutter Foreground Task (^4.0.0)
  - Flutter Isolate (^2.0.4)
  - Android Alarm Manager Plus (^2.1.1)
- **Permissions**: Permission Handler (^10.2.0)
- **Call Detection**:
  - Telephony (^0.2.0)
  - Call Log (^3.0.2)
- **UI**: 
  - Google Fonts
  - Material Design
  - Custom animations
- **Storage**: 
  - Path (^1.8.0)
  - UUID (^4.0.0)

## 🏗 Architecture

### Project Structure
```
lib/
├── main.dart
├── models/
│   ├── call_record.dart
│   └── call_log_entry.dart
├── screens/
│   ├── home/              # Main recordings list
│   ├── player/            # Audio playback screen
│   ├── settings/          # App settings
│   └── permissions/       # Permission requests
├── services/
│   ├── recording_service.dart
│   ├── call_detection_service.dart
│   ├── storage_service.dart
│   └── permission_service.dart
├── providers/
│   ├── recording_provider.dart
│   └── settings_provider.dart
├── widgets/               # Reusable components
│   ├── call_tile.dart
│   ├── audio_player_widget.dart
│   └── permission_widget.dart
└── utils/
    ├── constants.dart
    └── helpers.dart
```

### Recording Flow
```
1. App starts → Request permissions
2. Start foreground service
3. Monitor phone state changes
4. Detect incoming/outgoing call
5. Start recording when call is active
6. Stop recording when call ends
7. Save file with metadata
8. Update UI with new recording
```

## 👨‍💻 My Role & Contributions

**Position**: Solo Developer & Architect

### Key Responsibilities
- Designed and developed complete call recording system
- Implemented reliable background service architecture
- Built audio recording and playback system
- Integrated with Android telephony APIs
- Created intuitive UI for recording management
- Handled complex Android permission management
- Optimized battery usage for background operation

### Technical Contributions
- Architected foreground service for reliable call detection
- Implemented phone state listener using Android APIs
- Built efficient audio recording with compression
- Created custom audio player with advanced controls
- Developed call log synchronization system
- Implemented storage management with auto-cleanup
- Optimized app for minimal battery drain

### Challenges Solved
- Android 10+ call recording restrictions
- Dual-side audio capture on various devices
- Background service reliability
- Permission handling across Android versions
- Audio file size optimization
- Battery optimization while maintaining service reliability

## 🚀 Getting Started

### Prerequisites
```bash
flutter --version  # Flutter 3.2 or higher
Android SDK 21+    # Android 5.0 and above
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/callrec.git
cd callrec
```

2. Install dependencies
```bash
flutter pub get
```

3. Configure Android permissions
   - Update `AndroidManifest.xml` with required permissions
   - Configure foreground service

4. Run the app
```bash
flutter run
```

## 📦 Dependencies

Key dependencies:
- `record: ^4.4.4` - Audio recording
- `phone_state: ^1.0.4` - Phone state detection
- `just_audio: ^0.9.34` - Audio playback
- `audioplayers: ^5.2.1` - Alternative audio player
- `flutter_foreground_task: ^4.0.0` - Foreground service
- `flutter_isolate: ^2.0.4` - Background isolates
- `permission_handler: ^10.2.0` - Permission management
- `telephony: ^0.2.0` - SMS and telephony access
- `call_log: ^3.0.2` - Call log access
- `provider: ^6.0.0` - State management
- `google_fonts: ^4.0.0` - Typography
- `intl: ^0.18.1` - Date formatting
- `path: ^1.8.0` - File path utilities
- `uuid: ^4.0.0` - Unique ID generation

## 📱 Required Permissions

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.READ_CALL_LOG" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

## ⚠️ Important Notes

### Android Version Compatibility
- **Android 9 and below**: Full functionality including dual-side recording
- **Android 10+**: Limited to single-side (microphone) recording due to Google's privacy restrictions
- **Android 11+**: Additional storage access restrictions

### Device-Specific Behavior
- Recording quality varies by device manufacturer
- Some manufacturers block call recording entirely
- Root access may provide better recording quality (not required)

## 🔐 Privacy & Security

- All recordings stored locally on device
- No cloud upload without user consent
- Encrypted storage option available
- User controls which calls to record
- Compliance with local recording laws is user's responsibility

## 📊 Performance

- Minimal battery impact with optimized foreground service
- Efficient audio compression for storage
- Lazy loading of recordings for better performance
- Background operation with minimal memory footprint

## 🌍 Legal Disclaimer

**Important**: Call recording laws vary by country and region. Users are responsible for:
- Obtaining consent before recording calls (where required)
- Complying with local and national laws
- Using recordings ethically and legally

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](../LICENSE) file for details.

## 📧 Contact

**Developer**: Shoeb
**Project Link**: [https://github.com/yourusername/callrec](https://github.com/yourusername/callrec)

---

Built with ❤️ using Flutter
