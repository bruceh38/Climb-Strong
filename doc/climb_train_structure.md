# ClimbStrong: Complete Project File Structure

## Project Root
```
ClimbStrong/
├── Backend/                          # Node.js/Express Backend
├── iOS/                              # Swift iOS Application
├── Documentation/
├── .gitignore
└── README.md
```

---

## Backend Structure

```
Backend/
├── src/
│   ├── config/
│   │   ├── database.js               # Database connection config
│   │   ├── jwt.js                    # JWT configuration
│   │   ├── storage.js                # S3/storage configuration
│   │   └── environment.js            # Environment variables
│   │
│   ├── models/
│   │   ├── User.js                   # User model
│   │   ├── Exercise.js               # Exercise model
│   │   ├── Workout.js                # Workout model
│   │   ├── WorkoutSet.js             # WorkoutSet model
│   │   ├── TrainingProgram.js        # TrainingProgram model
│   │   ├── ProgramWorkout.js         # ProgramWorkout model
│   │   ├── UserProgress.js           # UserProgress model
│   │   ├── WorkoutMedia.js           # WorkoutMedia model
│   │   ├── UserPreferences.js        # UserPreferences model
│   │   └── DeviceToken.js            # DeviceToken model
│   │
│   ├── controllers/
│   │   ├── authController.js         # Authentication logic
│   │   ├── userController.js         # User management
│   │   ├── exerciseController.js     # Exercise CRUD
│   │   ├── workoutController.js      # Workout management
│   │   ├── workoutSetController.js   # Workout set operations
│   │   ├── programController.js      # Training program management
│   │   ├── progressController.js     # Progress tracking
│   │   ├── mediaController.js        # Media upload/management
│   │   ├── socialController.js       # Leaderboard and feed
│   │   └── notificationController.js # Push notifications
│   │
│   ├── routes/
│   │   ├── index.js                  # Main router
│   │   ├── auth.js                   # Auth routes
│   │   ├── users.js                  # User routes
│   │   ├── exercises.js              # Exercise routes
│   │   ├── workouts.js               # Workout routes
│   │   ├── workoutSets.js            # Workout set routes
│   │   ├── programs.js               # Program routes
│   │   ├── progress.js               # Progress routes
│   │   ├── media.js                  # Media routes
│   │   ├── social.js                 # Social routes
│   │   └── notifications.js          # Notification routes
│   │
│   ├── middleware/
│   │   ├── auth.js                   # JWT verification
│   │   ├── validation.js             # Input validation
│   │   ├── errorHandler.js           # Error handling
│   │   ├── rateLimiter.js            # Rate limiting
│   │   └── upload.js                 # File upload handling
│   │
│   ├── services/
│   │   ├── authService.js            # Auth business logic
│   │   ├── storageService.js         # File storage operations
│   │   ├── notificationService.js    # Push notification service
│   │   └── emailService.js           # Email service
│   │
│   ├── utils/
│   │   ├── jwt.js                    # JWT utilities
│   │   ├── validators.js             # Validation helpers
│   │   ├── formatters.js             # Data formatters
│   │   └── logger.js                 # Logging utility
│   │
│   ├── migrations/
│   │   ├── 001_create_users.sql
│   │   ├── 002_create_exercises.sql
│   │   ├── 003_create_workouts.sql
│   │   ├── 004_create_workout_sets.sql
│   │   ├── 005_create_training_programs.sql
│   │   ├── 006_create_program_workouts.sql
│   │   ├── 007_create_user_progress.sql
│   │   ├── 008_create_workout_media.sql
│   │   ├── 009_create_user_preferences.sql
│   │   ├── 010_create_device_tokens.sql
│   │   └── 011_add_indexes.sql
│   │
│   ├── tests/
│   │   ├── unit/
│   │   │   ├── authController.test.js
│   │   │   ├── exerciseController.test.js
│   │   │   └── workoutController.test.js
│   │   ├── integration/
│   │   │   ├── auth.test.js
│   │   │   ├── exercises.test.js
│   │   │   └── workouts.test.js
│   │   └── setup.js
│   │
│   └── server.js                     # Express server entry point
│
├── package.json
├── package-lock.json
├── .env.example
├── .env
├── .gitignore
└── README.md
```

---

## iOS Application Structure

```
iOS/
├── ClimbStrong/
│   ├── ClimbStrong.xcodeproj
│   ├── ClimbStrong.xcworkspace
│   │
│   ├── App/
│   │   ├── ClimbStrongApp.swift     # App entry point (@main)
│   │   ├── AppDelegate.swift        # App delegate
│   │   └── SceneDelegate.swift      # Scene delegate (if needed)
│   │
│   ├── Core/
│   │   ├── Models/
│   │   │   ├── User.swift
│   │   │   ├── Exercise.swift
│   │   │   ├── Workout.swift
│   │   │   ├── WorkoutSet.swift
│   │   │   ├── TrainingProgram.swift
│   │   │   ├── ProgramWorkout.swift
│   │   │   ├── UserProgress.swift
│   │   │   ├── WorkoutMedia.swift
│   │   │   ├── UserPreferences.swift
│   │   │   ├── UserStats.swift
│   │   │   ├── LeaderboardEntry.swift
│   │   │   ├── ActivityFeedItem.swift
│   │   │   ├── AuthResponse.swift
│   │   │   ├── ExerciseListResponse.swift
│   │   │   ├── WorkoutListResponse.swift
│   │   │   ├── CreateWorkoutRequest.swift
│   │   │   └── APIError.swift
│   │   │
│   │   ├── Services/
│   │   │   ├── Networking/
│   │   │   │   ├── NetworkManager.swift
│   │   │   │   ├── APIEndpoint.swift
│   │   │   │   └── HTTPMethod.swift
│   │   │   │
│   │   │   ├── AuthService.swift
│   │   │   ├── ExerciseService.swift
│   │   │   ├── WorkoutService.swift
│   │   │   ├── ProgramService.swift
│   │   │   ├── ProgressService.swift
│   │   │   ├── MediaService.swift
│   │   │   ├── SocialService.swift
│   │   │   └── UserService.swift
│   │   │
│   │   ├── Managers/
│   │   │   ├── KeychainManager.swift
│   │   │   ├── CacheManager.swift
│   │   │   ├── NotificationManager.swift
│   │   │   ├── HapticManager.swift
│   │   │   ├── AudioManager.swift
│   │   │   ├── TimerManager.swift
│   │   │   ├── SyncManager.swift
│   │   │   └── PermissionManager.swift
│   │   │
│   │   ├── Utilities/
│   │   │   ├── Constants.swift
│   │   │   ├── Validators.swift
│   │   │   ├── Formatters.swift
│   │   │   ├── DateExtensions.swift
│   │   │   ├── ColorExtensions.swift
│   │   │   ├── ViewExtensions.swift
│   │   │   └── StringExtensions.swift
│   │   │
│   │   └── Persistence/
│   │       ├── ClimbStrong.xcdatamodeld  # Core Data model
│   │       ├── PersistenceController.swift
│   │       ├── CachedWorkout+CoreDataClass.swift
│   │       ├── CachedWorkout+CoreDataProperties.swift
│   │       ├── CachedExercise+CoreDataClass.swift
│   │       └── CachedExercise+CoreDataProperties.swift
│   │
│   ├── Features/
│   │   ├── Authentication/
│   │   │   ├── ViewModels/
│   │   │   │   └── AuthenticationViewModel.swift
│   │   │   └── Views/
│   │   │       ├── LoginView.swift
│   │   │       ├── RegisterView.swift
│   │   │       └── ForgotPasswordView.swift
│   │   │
│   │   ├── Home/
│   │   │   ├── ViewModels/
│   │   │   │   └── HomeViewModel.swift
│   │   │   ├── Views/
│   │   │   │   └── HomeView.swift
│   │   │   └── Components/
│   │   │       ├── StatsCardView.swift
│   │   │       ├── StreakBadgeView.swift
│   │   │       ├── UpcomingWorkoutRow.swift
│   │   │       └── QuickStartButton.swift
│   │   │
│   │   ├── Exercises/
│   │   │   ├── ViewModels/
│   │   │   │   ├── ExerciseLibraryViewModel.swift
│   │   │   │   └── ExerciseDetailViewModel.swift
│   │   │   ├── Views/
│   │   │   │   ├── ExerciseLibraryView.swift
│   │   │   │   ├── ExerciseDetailView.swift
│   │   │   │   ├── CreateExerciseView.swift
│   │   │   │   └── ExerciseFilterView.swift
│   │   │   └── Components/
│   │   │       ├── ExerciseCardView.swift
│   │   │       ├── ExerciseVideoPlayer.swift
│   │   │       └── GripTypeFilterView.swift
│   │   │
│   │   ├── Workouts/
│   │   │   ├── ViewModels/
│   │   │   │   ├── WorkoutListViewModel.swift
│   │   │   │   ├── WorkoutDetailViewModel.swift
│   │   │   │   ├── CreateWorkoutViewModel.swift
│   │   │   │   └── ActiveWorkoutViewModel.swift
│   │   │   ├── Views/
│   │   │   │   ├── WorkoutListView.swift
│   │   │   │   ├── WorkoutDetailView.swift
│   │   │   │   ├── CreateWorkoutView.swift
│   │   │   │   ├── ActiveWorkoutView.swift
│   │   │   │   ├── ExerciseSelectionView.swift
│   │   │   │   ├── SetConfigurationView.swift
│   │   │   │   └── WorkoutSummaryView.swift
│   │   │   └── Components/
│   │   │       ├── WorkoutCardView.swift
│   │   │       ├── WorkoutTimerView.swift
│   │   │       ├── SetRowView.swift
│   │   │       ├── RestTimerView.swift
│   │   │       └── WorkoutControlsView.swift
│   │   │
│   │   ├── Programs/
│   │   │   ├── ViewModels/
│   │   │   │   ├── ProgramLibraryViewModel.swift
│   │   │   │   └── ProgramDetailViewModel.swift
│   │   │   ├── Views/
│   │   │   │   ├── ProgramLibraryView.swift
│   │   │   │   ├── ProgramDetailView.swift
│   │   │   │   ├── ActiveProgramView.swift
│   │   │   │   └── CreateProgramView.swift
│   │   │   └── Components/
│   │   │       ├── ProgramCardView.swift
│   │   │       ├── ProgramWeekView.swift
│   │   │       ├── ProgramProgressView.swift
│   │   │       └── WorkoutTemplateView.swift
│   │   │
│   │   ├── Progress/
│   │   │   ├── ViewModels/
│   │   │   │   ├── ProgressViewModel.swift
│   │   │   │   └── ChartViewModel.swift
│   │   │   ├── Views/
│   │   │   │   ├── ProgressDashboardView.swift
│   │   │   │   ├── ExerciseProgressView.swift
│   │   │   │   ├── ProgressChartDetailView.swift
│   │   │   │   └── LogProgressView.swift
│   │   │   └── Components/
│   │   │       ├── LineChartView.swift
│   │   │       ├── BarChartView.swift
│   │   │       ├── ProgressMetricCard.swift
│   │   │       ├── PersonalRecordBadge.swift
│   │   │       └── ProgressChartView.swift
│   │   │
│   │   ├── Media/
│   │   │   ├── ViewModels/
│   │   │   │   ├── CameraViewModel.swift
│   │   │   │   └── MediaGalleryViewModel.swift
│   │   │   ├── Views/
│   │   │   │   ├── CameraView.swift
│   │   │   │   ├── VideoReviewView.swift
│   │   │   │   └── MediaGalleryView.swift
│   │   │   └── Components/
│   │   │       ├── CameraPreviewView.swift
│   │   │       ├── VideoPlayerView.swift
│   │   │       └── MediaThumbnailView.swift
│   │   │
│   │   ├── Profile/
│   │   │   ├── ViewModels/
│   │   │   │   └── ProfileViewModel.swift
│   │   │   ├── Views/
│   │   │   │   ├── ProfileView.swift
│   │   │   │   ├── EditProfileView.swift
│   │   │   │   └── StatsView.swift
│   │   │   └── Components/
│   │   │       ├── ProfileHeaderView.swift
│   │   │       ├── StatisticsGridView.swift
│   │   │       └── AchievementBadgeView.swift
│   │   │
│   │   ├── Settings/
│   │   │   ├── ViewModels/
│   │   │   │   └── SettingsViewModel.swift
│   │   │   └── Views/
│   │   │       ├── SettingsView.swift
│   │   │       ├── NotificationSettingsView.swift
│   │   │       └── AboutView.swift
│   │   │
│   │   └── Social/
│   │       ├── ViewModels/
│   │       │   ├── LeaderboardViewModel.swift
│   │       │   └── FeedViewModel.swift
│   │       ├── Views/
│   │       │   ├── LeaderboardView.swift
│   │       │   ├── ActivityFeedView.swift
│   │       │   └── UserSearchView.swift
│   │       └── Components/
│   │           ├── LeaderboardRowView.swift
│   │           ├── ActivityCardView.swift
│   │           └── UserCardView.swift
│   │
│   ├── Navigation/
│   │   ├── MainTabView.swift
│   │   ├── TabBarItem.swift
│   │   └── Router.swift
│   │
│   ├── Resources/
│   │   ├── Assets.xcassets/
│   │   │   ├── AppIcon.appiconset/
│   │   │   ├── Colors/
│   │   │   │   ├── Primary.colorset/
│   │   │   │   ├── Secondary.colorset/
│   │   │   │   ├── Background.colorset/
│   │   │   │   └── Accent.colorset/
│   │   │   ├── Images/
│   │   │   └── Icons/
│   │   │
│   │   ├── Sounds/
│   │   │   ├── set_start.mp3
│   │   │   ├── set_complete.mp3
│   │   │   └── rest_complete.mp3
│   │   │
│   │   ├── Fonts/
│   │   │   └── CustomFonts.swift
│   │   │
│   │   └── Localizable/
│   │       ├── en.lproj/
│   │       │   └── Localizable.strings
│   │       └── es.lproj/
│   │           └── Localizable.strings
│   │
│   ├── Configuration/
│   │   ├── Info.plist
│   │   ├── Config.xcconfig
│   │   ├── Debug.xcconfig
│   │   └── Release.xcconfig
│   │
│   └── Supporting Files/
│       ├── LaunchScreen.storyboard
│       └── Preview Content/
│           └── Preview Assets.xcassets/
│
├── ClimbStrongTests/
│   ├── ModelTests/
│   │   ├── UserTests.swift
│   │   ├── ExerciseTests.swift
│   │   └── WorkoutTests.swift
│   │
│   ├── ViewModelTests/
│   │   ├── AuthenticationViewModelTests.swift
│   │   ├── ExerciseLibraryViewModelTests.swift
│   │   ├── WorkoutListViewModelTests.swift
│   │   └── MockNetworkManager.swift
│   │
│   ├── ServiceTests/
│   │   ├── NetworkManagerTests.swift
│   │   ├── AuthServiceTests.swift
│   │   └── WorkoutServiceTests.swift
│   │
│   └── UtilityTests/
│       ├── ValidatorsTests.swift
│       └── FormattersTests.swift
│
├── ClimbStrongUITests/
│   ├── AuthenticationUITests.swift
│   ├── WorkoutFlowUITests.swift
│   ├── ExerciseLibraryUITests.swift
│   └── LaunchTests.swift
│
├── Podfile (if using CocoaPods)
├── Package.swift (if using SPM)
├── .gitignore
└── README.md
```

---

## Shared Documentation

```
Documentation/
├── API/
│   ├── Authentication.md
│   ├── Exercises.md
│   ├── Workouts.md
│   ├── Programs.md
│   ├── Progress.md
│   └── Social.md
│
├── iOS/
│   ├── Architecture.md
│   ├── Coding-Standards.md
│   ├── Testing-Guide.md
│   └── Build-Instructions.md
│
├── Backend/
│   ├── Database-Schema.md
│   ├── API-Documentation.md
│   ├── Deployment.md
│   └── Testing-Guide.md
│
├── Design/
│   ├── UI-Mockups/
│   ├── Style-Guide.md
│   └── User-Flows.md
│
└── Project-Management/
    ├── tasks.md
    ├── Sprint-Planning.md
    └── Release-Notes.md
```

---

## Key File Details

### iOS App Entry Point
```swift
// ClimbStrongApp.swift
import SwiftUI

@main
struct ClimbStrongApp: App {
    let persistenceController = PersistenceController.shared
    @StateObject private var authViewModel = AuthenticationViewModel()
    
    var body: some Scene {
        WindowGroup {
            if authViewModel.isAuthenticated {
                MainTabView()
                    .environment(\.managedObjectContext, persistenceController.container.viewContext)
            } else {
                LoginView()
            }
        }
    }
}
```

### Network Manager Structure
```swift
// NetworkManager.swift
class NetworkManager {
    static let shared = NetworkManager()
    private let baseURL: String
    private let session: URLSession
    
    // API Methods
    func register(...) async throws -> AuthResponse
    func login(...) async throws -> AuthResponse
    func fetchExercises(...) async throws -> ExerciseListResponse
    func createWorkout(...) async throws -> Workout
    // ... all other endpoints
}
```

### View Model Pattern
```swift
// ExerciseLibraryViewModel.swift
@MainActor
class ExerciseLibraryViewModel: ObservableObject {
    @Published var exercises: [Exercise] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    private let exerciseService: ExerciseService
    
    func fetchExercises() async {
        // Implementation
    }
}
```

---

## Configuration Files

### .gitignore (iOS)
```
# Xcode
*.xcodeproj/*
!*.xcodeproj/project.pbxproj
*.xcworkspace/*
!*.xcworkspace/contents.xcworkspacedata
DerivedData/
*.hmap
*.ipa
*.dSYM.zip
*.dSYM

# CocoaPods
Pods/

# Swift Package Manager
.swiftpm/
.build/

# API Keys
Config.xcconfig
Secrets.swift

# Core Data
*.xcdatamodeld

# User settings
xcuserdata/
```

### .gitignore (Backend)
```
# Dependencies
node_modules/

# Environment
.env
.env.local
.env.production

# Logs
logs/
*.log

# Database
*.sqlite
*.db

# Uploads
uploads/
media/

# Testing
coverage/

# Build
dist/
build/
```

---

## Notes

1. **MVVM Architecture**: iOS app follows Model-View-ViewModel pattern
2. **Service Layer**: All network calls go through dedicated services
3. **Managers**: Utilities and cross-cutting concerns (auth, cache, etc.)
4. **Feature-Based Organization**: Each feature has its own folder with ViewModels, Views, and Components
5. **Core Data**: Used for offline caching
6. **Swift Package Manager**: Recommended for dependencies (Alamofire alternative is URLSession)
7. **SwiftUI**: 100% SwiftUI, no UIKit except for camera (AVFoundation)
8. **Testability**: Separate test targets for unit and UI tests

This structure supports all 250+ tasks and scales as the app grows.