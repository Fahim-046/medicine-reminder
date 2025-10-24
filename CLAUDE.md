# Claude Code Configuration

This file contains project-specific rules and guidance for Claude Code when working on the Medicine Reminder app.

## Project Overview
Flutter-based medicine reminder app with family management capabilities using Clean Architecture with BLoC pattern. Focus on accessibility, elderly users, and caregivers.

## Architecture Guidelines

### Clean Architecture Structure
Follow the three-layer Clean Architecture pattern:

```
lib/
├── core/                         # Shared utilities and constants
│   ├── error/                    # Error handling
│   ├── network/                  # Network utilities
│   ├── usecases/                 # Base use case classes
│   └── utils/                    # Helper functions, constants
├── features/                     # Feature-first organization
│   ├── medication/
│   │   ├── data/                 # Data layer
│   │   │   ├── datasources/      # Remote/local data sources
│   │   │   ├── models/           # Data models (DTOs)
│   │   │   └── repositories/     # Repository implementations
│   │   ├── domain/               # Domain layer (Pure Dart)
│   │   │   ├── entities/         # Business entities
│   │   │   ├── repositories/     # Repository interfaces
│   │   │   └── usecases/         # Business use cases
│   │   └── presentation/         # Presentation layer
│   │       ├── bloc/             # BLoC state management
│   │       ├── pages/            # Screen widgets
│   │       └── widgets/          # Feature-specific widgets
│   ├── family/
│   ├── reminders/
│   └── reports/
└── injection_container.dart      # Dependency injection setup
```

### BLoC Pattern Best Practices

#### State Management Rules
- **Single Responsibility**: Each BLoC handles one specific feature/domain
- **Immutable States**: All states must be immutable using `equatable`
- **Clean Separation**: Business logic stays in BLoC, UI logic in widgets
- **Event-Driven**: Use Events to trigger state changes, never call BLoC methods directly from UI

#### BLoC Structure Per Feature
```dart
// Events
abstract class MedicationEvent extends Equatable {}

// States
abstract class MedicationState extends Equatable {}

// BLoC
class MedicationBloc extends Bloc<MedicationEvent, MedicationState> {
  // Use emit() for state transitions
  // Handle API calls here, not in UI
}
```

#### Stream Management
- Always close streams in `close()` method
- Use `StreamSubscription` cancellation to prevent memory leaks
- Avoid direct stream manipulation in widgets

## Development Guidelines

### Code Style & Standards
- Follow Flutter/Dart conventions with `dart format`
- Use meaningful, descriptive names following clean code principles
- Prioritize accessibility (44pt minimum touch targets, high contrast, screen reader support)
- Write self-documenting code with minimal but meaningful comments
- Use `flutter analyze` and maintain zero warnings

### Dependency Injection
- Use `get_it` for dependency injection and service location
- Register dependencies in `injection_container.dart`
- Follow dependency inversion principle (depend on abstractions, not concretions)
- Inject repositories and use cases into BLoCs

### Testing Strategy
- **Unit Tests**: Test each layer independently
- **Widget Tests**: Test UI components in isolation
- **Integration Tests**: Test feature flows end-to-end
- Mock dependencies using `mockito` or `mocktail`
- Achieve >80% code coverage for business logic

### Performance & Memory
- Use `const` constructors where possible
- Implement proper disposal in `StatefulWidget.dispose()`
- Use `ListView.builder` for large lists
- Cache expensive computations
- Profile memory usage regularly

## Security & Privacy Guidelines

### Health Data Protection
- Never commit API keys, tokens, or sensitive data to version control
- Use `flutter_secure_storage` for sensitive information
- Implement proper data encryption for health information
- Follow HIPAA compliance guidelines for health data
- Validate all user inputs to prevent injection attacks

### Data Architecture
- Keep sensitive data in secure storage only
- Implement proper data retention policies
- Provide clear data sharing notifications
- Support easy data export and deletion (GDPR compliance)

## User Experience Focus

### Accessibility Requirements
- **Elderly Users Priority**: Large fonts (minimum 16sp), high contrast ratios (4.5:1)
- **Touch Targets**: Minimum 44pt touch targets for all interactive elements
- **Screen Reader**: Provide semantic labels for all interactive elements
- **Navigation**: Simple, consistent navigation patterns
- **Error Handling**: Clear, non-technical error messages

### Family & Health Data UX
- Respect privacy boundaries between family members
- Implement granular permission controls
- Non-judgmental, supportive tone in all messaging
- Clear visual indicators for medication status
- Simple confirmation flows for critical actions

## Commands to Run

### Development
```bash
flutter run --flavor dev
flutter run --hot                 # Hot reload enabled
flutter pub get                   # Install dependencies
```

### Code Quality
```bash
flutter test                      # Run all tests
flutter test --coverage          # Run tests with coverage
dart format .                     # Format code
flutter analyze                   # Static analysis
flutter pub deps                  # Check dependencies
```

### Build & Release
```bash
flutter build apk --release       # Android release build
flutter build ios --release       # iOS release build
flutter build web --release       # Web release build
```

## Required Dependencies

### Core Architecture
```yaml
# State Management
flutter_bloc: ^8.1.0
equatable: ^2.0.5

# Dependency Injection
get_it: ^7.6.0
injectable: ^2.1.0

# Local Database
drift: ^2.14.0
sqlite3_flutter_libs: ^0.5.0

# Secure Storage
flutter_secure_storage: ^9.0.0

# Notifications
flutter_local_notifications: ^16.0.0

# Navigation
go_router: ^12.0.0

# Network
dio: ^5.3.0
connectivity_plus: ^5.0.0

# Testing
mockito: ^5.4.0
build_runner: ^2.4.0
```

### Development Dependencies
```yaml
flutter_lints: ^3.0.0
injectable_generator: ^2.1.0
drift_dev: ^2.14.0
```

## Testing Guidelines

### Unit Testing Structure
```dart
// Test BLoCs with mock dependencies
group('MedicationBloc', () {
  late MedicationBloc bloc;
  late MockGetMedications mockGetMedications;

  setUp(() {
    mockGetMedications = MockGetMedications();
    bloc = MedicationBloc(getMedications: mockGetMedications);
  });

  // Test initial state, events, and state transitions
});
```

### Widget Testing Approach
- Test widget behavior, not implementation details
- Use `tester.pumpWidget()` for widget testing
- Mock BLoCs using `MockBloc` from `bloc_test`
- Test accessibility features (semantic labels, contrast)

## Performance Guidelines

### State Management Optimization
- Use `BlocBuilder` instead of `BlocListener` when only UI updates are needed
- Implement `buildWhen` conditions to prevent unnecessary rebuilds
- Use `BlocSelector` for granular state subscriptions
- Avoid creating new objects in build methods

### Memory Management
- Dispose of controllers, streams, and subscriptions properly
- Use `AutomaticKeepAliveClientMixin` sparingly
- Profile app memory usage during development
- Implement proper pagination for large data sets

## Notes & Reminders

- **Accessibility First**: Every feature must consider elderly users and accessibility needs
- **Offline First**: Core medication reminder functionality must work offline
- **Privacy by Design**: Implement privacy controls from the beginning, not as an afterthought
- **Test Early, Test Often**: Write tests alongside feature development
- **Clean Code**: Prioritize readability and maintainability over cleverness
- **User Safety**: For health apps, always err on the side of caution and clear communication
- Write unit test for every feature.