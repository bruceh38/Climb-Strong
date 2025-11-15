# ClimbStrong: Tension Training App Documentation

## Table of Contents
1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Data Models](#data-models)
4. [API Endpoints](#api-endpoints)
5. [iOS App Modules](#ios-app-modules)
6. [User Flows](#user-flows)
7. [Technical Stack](#technical-stack)

---

## Overview

ClimbStrong is a full-stack iOS application designed to help rock climbers track and optimize their tension training on hangboards and other climbing-specific equipment. The app provides workout tracking, progress analytics, customizable training programs, and social features.

### Core Features
- Customizable hangboard workouts with timers
- Exercise library with grip types and hold configurations
- Workout history and progress tracking
- Performance analytics and graphs
- Training program templates
- Rest timer with audio cues
- Video recording and form analysis
- Social features and leaderboards

---

## System Architecture

### High-Level Architecture

```
┌─────────────────┐
│   iOS Client    │
│   (SwiftUI)     │
└────────┬────────┘
         │ HTTPS/REST
         │
┌────────▼────────┐
│   API Gateway   │
│   (Load Bal.)   │
└────────┬────────┘
         │
┌────────▼────────┐
│  Backend API    │
│  (Node.js/Go)   │
└────┬───────┬────┘
     │       │
     │       └──────────┐
     │                  │
┌────▼────┐      ┌──────▼──────┐
│Database │      │   Storage   │
│(Postgres│      │     (S3)    │
│  /MySQL)│      │  Videos/Imgs│
└─────────┘      └─────────────┘
```

### Technology Stack Recommendations
- **iOS Frontend**: SwiftUI, Combine, AVFoundation
- **Backend**: Node.js (Express) or Go (Gin)
- **Database**: PostgreSQL or MySQL
- **Storage**: AWS S3 or CloudKit
- **Authentication**: JWT tokens
- **Push Notifications**: APNs (Apple Push Notification service)

---

## Data Models

### User
```json
{
  "id": "uuid",
  "email": "string",
  "username": "string",
  "password_hash": "string",
  "first_name": "string",
  "last_name": "string",
  "weight": "float (kg)",
  "climbing_grade": "string",
  "profile_image_url": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

### Exercise
```json
{
  "id": "uuid",
  "name": "string",
  "description": "string",
  "grip_type": "enum (crimp, open_hand, pinch, sloper, pocket)",
  "hold_type": "string",
  "difficulty_level": "int (1-10)",
  "image_url": "string",
  "video_url": "string",
  "created_by_user_id": "uuid",
  "is_public": "boolean",
  "created_at": "timestamp"
}
```

### Workout
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "name": "string",
  "description": "string",
  "scheduled_date": "timestamp",
  "completed_at": "timestamp",
  "duration_seconds": "int",
  "notes": "text",
  "perceived_difficulty": "int (1-10)",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

### WorkoutSet
```json
{
  "id": "uuid",
  "workout_id": "uuid",
  "exercise_id": "uuid",
  "set_number": "int",
  "reps": "int",
  "duration_seconds": "int",
  "rest_seconds": "int",
  "added_weight": "float (kg)",
  "completed": "boolean",
  "notes": "string",
  "created_at": "timestamp"
}
```

### TrainingProgram
```json
{
  "id": "uuid",
  "name": "string",
  "description": "text",
  "duration_weeks": "int",
  "difficulty_level": "enum (beginner, intermediate, advanced, elite)",
  "created_by_user_id": "uuid",
  "is_public": "boolean",
  "downloads_count": "int",
  "created_at": "timestamp"
}
```

### ProgramWorkout
```json
{
  "id": "uuid",
  "program_id": "uuid",
  "week_number": "int",
  "day_number": "int",
  "workout_template": "json",
  "order": "int"
}
```

### UserProgress
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "exercise_id": "uuid",
  "date": "date",
  "max_hang_time": "int (seconds)",
  "max_weight": "float (kg)",
  "notes": "string",
  "created_at": "timestamp"
}
```

### WorkoutMedia
```json
{
  "id": "uuid",
  "workout_id": "uuid",
  "user_id": "uuid",
  "media_type": "enum (video, image)",
  "url": "string",
  "thumbnail_url": "string",
  "duration": "int (seconds, for videos)",
  "uploaded_at": "timestamp"
}
```

---

## API Endpoints

### Authentication

#### POST /api/v1/auth/register
Register a new user
```json
Request:
{
  "email": "string",
  "username": "string",
  "password": "string",
  "first_name": "string",
  "last_name": "string"
}

Response: 201 Created
{
  "user": {User object},
  "token": "jwt_token"
}
```

#### POST /api/v1/auth/login
Authenticate user
```json
Request:
{
  "email": "string",
  "password": "string"
}

Response: 200 OK
{
  "user": {User object},
  "token": "jwt_token"
}
```

#### POST /api/v1/auth/refresh
Refresh authentication token
```json
Request:
{
  "refresh_token": "string"
}

Response: 200 OK
{
  "token": "jwt_token"
}
```

#### POST /api/v1/auth/logout
Logout user (invalidate token)
```json
Response: 200 OK
{
  "message": "Successfully logged out"
}
```

---

### Users

#### GET /api/v1/users/:id
Get user profile
```json
Response: 200 OK
{User object}
```

#### PUT /api/v1/users/:id
Update user profile
```json
Request:
{
  "first_name": "string",
  "last_name": "string",
  "weight": "float",
  "climbing_grade": "string"
}

Response: 200 OK
{Updated User object}
```

#### GET /api/v1/users/:id/stats
Get user statistics
```json
Response: 200 OK
{
  "total_workouts": "int",
  "total_duration_minutes": "int",
  "current_streak_days": "int",
  "favorite_exercises": [Exercise objects],
  "progress_summary": {
    "improvements": [ProgressPoint objects]
  }
}
```

#### POST /api/v1/users/:id/profile-image
Upload profile image
```json
Request: multipart/form-data
{
  "image": "file"
}

Response: 200 OK
{
  "profile_image_url": "string"
}
```

---

### Exercises

#### GET /api/v1/exercises
Get all exercises (with filters)
```json
Query Parameters:
- grip_type: string (optional)
- difficulty_level: int (optional)
- search: string (optional)
- page: int (default: 1)
- limit: int (default: 20)

Response: 200 OK
{
  "exercises": [Exercise objects],
  "total": "int",
  "page": "int",
  "pages": "int"
}
```

#### GET /api/v1/exercises/:id
Get single exercise
```json
Response: 200 OK
{Exercise object with related media}
```

#### POST /api/v1/exercises
Create new exercise
```json
Request:
{
  "name": "string",
  "description": "string",
  "grip_type": "string",
  "hold_type": "string",
  "difficulty_level": "int",
  "is_public": "boolean"
}

Response: 201 Created
{Exercise object}
```

#### PUT /api/v1/exercises/:id
Update exercise
```json
Request:
{
  "name": "string",
  "description": "string",
  "difficulty_level": "int"
}

Response: 200 OK
{Updated Exercise object}
```

#### DELETE /api/v1/exercises/:id
Delete exercise
```json
Response: 204 No Content
```

---

### Workouts

#### GET /api/v1/workouts
Get all workouts for current user
```json
Query Parameters:
- start_date: date (optional)
- end_date: date (optional)
- completed: boolean (optional)
- page: int (default: 1)
- limit: int (default: 20)

Response: 200 OK
{
  "workouts": [Workout objects with sets],
  "total": "int",
  "page": "int",
  "pages": "int"
}
```

#### GET /api/v1/workouts/:id
Get single workout with details
```json
Response: 200 OK
{
  "workout": {Workout object},
  "sets": [WorkoutSet objects],
  "media": [WorkoutMedia objects]
}
```

#### POST /api/v1/workouts
Create new workout
```json
Request:
{
  "name": "string",
  "description": "string",
  "scheduled_date": "timestamp",
  "sets": [
    {
      "exercise_id": "uuid",
      "set_number": "int",
      "reps": "int",
      "duration_seconds": "int",
      "rest_seconds": "int",
      "added_weight": "float"
    }
  ]
}

Response: 201 Created
{
  "workout": {Workout object},
  "sets": [WorkoutSet objects]
}
```

#### PUT /api/v1/workouts/:id
Update workout
```json
Request:
{
  "name": "string",
  "description": "string",
  "notes": "string"
}

Response: 200 OK
{Updated Workout object}
```

#### POST /api/v1/workouts/:id/complete
Mark workout as completed
```json
Request:
{
  "completed_at": "timestamp",
  "duration_seconds": "int",
  "perceived_difficulty": "int",
  "notes": "string"
}

Response: 200 OK
{Updated Workout object}
```

#### DELETE /api/v1/workouts/:id
Delete workout
```json
Response: 204 No Content
```

---

### Workout Sets

#### PUT /api/v1/workout-sets/:id
Update workout set
```json
Request:
{
  "reps": "int",
  "duration_seconds": "int",
  "added_weight": "float",
  "completed": "boolean",
  "notes": "string"
}

Response: 200 OK
{Updated WorkoutSet object}
```

#### POST /api/v1/workout-sets/:id/complete
Mark set as completed
```json
Request:
{
  "completed": "boolean",
  "actual_duration": "int"
}

Response: 200 OK
{Updated WorkoutSet object}
```

---

### Training Programs

#### GET /api/v1/programs
Get all training programs
```json
Query Parameters:
- difficulty_level: string (optional)
- search: string (optional)
- is_public: boolean (optional)
- page: int (default: 1)
- limit: int (default: 20)

Response: 200 OK
{
  "programs": [TrainingProgram objects],
  "total": "int",
  "page": "int",
  "pages": "int"
}
```

#### GET /api/v1/programs/:id
Get single program with workouts
```json
Response: 200 OK
{
  "program": {TrainingProgram object},
  "workouts": [ProgramWorkout objects grouped by week]
}
```

#### POST /api/v1/programs
Create new training program
```json
Request:
{
  "name": "string",
  "description": "string",
  "duration_weeks": "int",
  "difficulty_level": "string",
  "is_public": "boolean",
  "workouts": [
    {
      "week_number": "int",
      "day_number": "int",
      "workout_template": {workout structure}
    }
  ]
}

Response: 201 Created
{TrainingProgram object}
```

#### POST /api/v1/programs/:id/start
Start a training program
```json
Request:
{
  "start_date": "date"
}

Response: 200 OK
{
  "message": "Program started",
  "scheduled_workouts": [Workout objects]
}
```

---

### Progress Tracking

#### GET /api/v1/progress
Get user progress data
```json
Query Parameters:
- exercise_id: uuid (optional)
- start_date: date (optional)
- end_date: date (optional)

Response: 200 OK
{
  "progress": [UserProgress objects],
  "trends": {
    "hang_time_trend": "string (improving/declining/stable)",
    "weight_trend": "string"
  }
}
```

#### POST /api/v1/progress
Record progress entry
```json
Request:
{
  "exercise_id": "uuid",
  "date": "date",
  "max_hang_time": "int",
  "max_weight": "float",
  "notes": "string"
}

Response: 201 Created
{UserProgress object}
```

#### GET /api/v1/progress/charts
Get progress chart data
```json
Query Parameters:
- exercise_id: uuid (optional)
- metric: string (hang_time, weight)
- period: string (week, month, year)

Response: 200 OK
{
  "data_points": [
    {
      "date": "date",
      "value": "float"
    }
  ]
}
```

---

### Media

#### POST /api/v1/workouts/:id/media
Upload workout media
```json
Request: multipart/form-data
{
  "media": "file",
  "media_type": "string (video/image)"
}

Response: 201 Created
{WorkoutMedia object}
```

#### DELETE /api/v1/media/:id
Delete media
```json
Response: 204 No Content
```

---

### Social Features

#### GET /api/v1/leaderboard
Get leaderboard
```json
Query Parameters:
- exercise_id: uuid (optional)
- metric: string (hang_time, weight)
- period: string (week, month, all_time)

Response: 200 OK
{
  "rankings": [
    {
      "rank": "int",
      "user": {User object},
      "value": "float",
      "date": "date"
    }
  ]
}
```

#### GET /api/v1/feed
Get activity feed
```json
Query Parameters:
- page: int (default: 1)
- limit: int (default: 20)

Response: 200 OK
{
  "activities": [
    {
      "user": {User object},
      "activity_type": "string",
      "workout": {Workout object},
      "timestamp": "timestamp"
    }
  ]
}
```

---

## iOS App Modules

### 1. Authentication Module
**Views:**
- `LoginView` - Email/password login
- `RegisterView` - New user registration
- `ForgotPasswordView` - Password recovery

**ViewModels:**
- `AuthenticationViewModel` - Manages auth state, login/logout

**Services:**
- `AuthService` - API calls for authentication
- `KeychainManager` - Secure token storage

---

### 2. Home/Dashboard Module
**Views:**
- `HomeView` - Main dashboard showing upcoming workouts, stats
- `QuickStartWorkoutView` - Quick workout initiation
- `StatsCardView` - Individual stat components

**ViewModels:**
- `HomeViewModel` - Fetches dashboard data

**Components:**
- `WorkoutCalendarView` - Calendar showing scheduled workouts
- `ProgressChartView` - Mini progress graphs
- `StreakBadgeView` - Workout streak display

---

### 3. Workout Module
**Views:**
- `WorkoutListView` - List of all workouts
- `WorkoutDetailView` - Single workout details
- `CreateWorkoutView` - Create/edit workout
- `ActiveWorkoutView` - Live workout tracking
- `ExerciseSelectionView` - Choose exercises for workout

**ViewModels:**
- `WorkoutListViewModel` - Manages workout list
- `WorkoutDetailViewModel` - Single workout management
- `ActiveWorkoutViewModel` - Timer and set tracking

**Components:**
- `WorkoutTimerView` - Countdown timer with audio
- `SetRowView` - Individual set display/edit
- `RestTimerView` - Rest period countdown
- `WorkoutControlsView` - Play/pause/skip controls

**Services:**
- `WorkoutService` - Workout CRUD operations
- `TimerService` - Manages workout timers
- `AudioService` - Timer audio cues

---

### 4. Exercise Library Module
**Views:**
- `ExerciseLibraryView` - Grid/list of exercises
- `ExerciseDetailView` - Exercise info and demos
- `CreateExerciseView` - Custom exercise creation
- `ExerciseFilterView` - Filter by grip type, difficulty

**ViewModels:**
- `ExerciseLibraryViewModel` - Exercise list management
- `ExerciseDetailViewModel` - Single exercise data

**Components:**
- `ExerciseCardView` - Exercise preview card
- `GripTypeFilterView` - Filter controls
- `ExerciseVideoPlayer` - Video demonstration player

---

### 5. Training Programs Module
**Views:**
- `ProgramLibraryView` - Browse training programs
- `ProgramDetailView` - Program overview and weeks
- `ActiveProgramView` - Current program progress
- `CreateProgramView` - Build custom program

**ViewModels:**
- `ProgramLibraryViewModel` - Program list
- `ProgramDetailViewModel` - Program details
- `ActiveProgramViewModel` - Track program progress

**Components:**
- `ProgramWeekView` - Week overview with workouts
- `ProgramProgressView` - Visual progress indicator
- `WorkoutTemplateView` - Workout within program

---

### 6. Progress Tracking Module
**Views:**
- `ProgressDashboardView` - Overview of all progress
- `ExerciseProgressView` - Progress for specific exercise
- `ProgressChartDetailView` - Detailed chart view
- `LogProgressView` - Manual progress entry

**ViewModels:**
- `ProgressViewModel` - Progress data management
- `ChartViewModel` - Chart data processing

**Components:**
- `LineChartView` - Progress line charts
- `BarChartView` - Comparison bar charts
- `ProgressMetricCard` - Individual metric display
- `PersonalRecordBadge` - PR indicator

**Services:**
- `ProgressService` - Progress API calls
- `ChartDataService` - Chart data formatting

---

### 7. Media/Recording Module
**Views:**
- `CameraView` - Video recording interface
- `VideoReviewView` - Review recorded video
- `MediaGalleryView` - All workout media

**ViewModels:**
- `CameraViewModel` - Camera controls
- `MediaGalleryViewModel` - Media management

**Services:**
- `CameraService` - AVFoundation camera interface
- `MediaUploadService` - Upload videos/images
- `VideoCompressionService` - Compress before upload

---

### 8. Profile Module
**Views:**
- `ProfileView` - User profile display
- `EditProfileView` - Edit user info
- `SettingsView` - App settings
- `StatsView` - Detailed user statistics

**ViewModels:**
- `ProfileViewModel` - User data management
- `SettingsViewModel` - Settings state

**Components:**
- `ProfileHeaderView` - Profile photo and basic info
- `StatisticsGridView` - Stats overview
- `AchievementBadgeView` - Achievement display

---

### 9. Social Module
**Views:**
- `LeaderboardView` - Rankings and leaderboards
- `ActivityFeedView` - Social activity feed
- `UserSearchView` - Find other climbers

**ViewModels:**
- `LeaderboardViewModel` - Leaderboard data
- `FeedViewModel` - Activity feed

**Components:**
- `LeaderboardRowView` - Single ranking entry
- `ActivityCardView` - Feed activity card
- `UserCardView` - User preview card

---

### 10. Core/Shared Module
**Managers:**
- `NetworkManager` - HTTP client wrapper
- `CacheManager` - Local data caching
- `NotificationManager` - Push notifications
- `HapticManager` - Haptic feedback

**Models:**
- All data models matching API schemas
- `APIError` - Error handling
- `NetworkResponse` - Generic response wrapper

**Extensions:**
- Date extensions for formatting
- Color extensions for theme
- View extensions for common modifiers

**Utilities:**
- `Constants` - App constants
- `Validators` - Input validation
- `Formatters` - Data formatters

---

## User Flows

### 1. First-Time User Flow
```
Launch App
  → Onboarding Screens
  → Register Account
  → Set Profile (weight, climbing grade)
  → Browse Exercise Library
  → Start First Workout or Choose Program
```

### 2. Quick Workout Flow
```
Home Screen
  → Tap "Quick Start"
  → Select Exercises
  → Configure Sets/Duration
  → Start Workout
  → Timer Interface
  → Complete Sets
  → Log Notes/Media
  → Save Workout
```

### 3. Program-Based Training Flow
```
Programs Tab
  → Browse Programs
  → View Program Details
  → Start Program
  → Calendar Populated
  → Complete Scheduled Workouts
  → Track Progress
  → Complete Program
```

### 4. Progress Tracking Flow
```
Progress Tab
  → View Overall Progress
  → Select Exercise
  → View Historical Data
  → Add Manual Progress Entry
  → View Charts/Trends
  → Set New Goals
```

---

## Technical Stack

### iOS Application
- **Language**: Swift 5.9+
- **UI Framework**: SwiftUI
- **Reactive**: Combine
- **Networking**: URLSession / Alamofire
- **Storage**: CoreData / Realm
- **Media**: AVFoundation
- **Charts**: Swift Charts
- **Minimum iOS**: 16.0

### Backend
- **Runtime**: Node.js 18+ / Go 1.21+
- **Framework**: Express.js / Gin
- **Database**: PostgreSQL 14+
- **ORM**: Prisma / TypeORM / GORM
- **Authentication**: JWT
- **File Storage**: AWS S3 / CloudKit
- **Caching**: Redis

### DevOps
- **CI/CD**: GitHub Actions / Fastlane
- **Hosting**: AWS EC2 / Heroku / DigitalOcean
- **Monitoring**: Sentry
- **Analytics**: Firebase Analytics / Mixpanel

---

## Security Considerations

### Authentication
- JWT tokens with expiration
- Refresh token rotation
- Secure token storage in Keychain
- HTTPS only communication

### Data Privacy
- User data encrypted at rest
- Media files access-controlled
- GDPR compliance for data export/deletion
- Optional private profiles

### API Security
- Rate limiting on endpoints
- Input validation and sanitization
- SQL injection prevention
- CORS configuration
- API versioning for breaking changes

---

## Performance Optimization

### iOS App
- Image lazy loading
- Pagination for lists
- Local caching with expiration
- Background workout sync
- Optimized video compression
- Reduce network calls with batch requests

### Backend
- Database indexing on foreign keys
- Query optimization
- CDN for static assets
- Response caching
- Connection pooling
- Horizontal scaling capability

---

## Future Enhancements

- Apple Watch companion app
- Bluetooth hangboard integration
- AI-powered form analysis
- Social challenges and competitions
- Gym/facility integration
- Nutrition tracking
- Injury prevention recommendations
- Augmented reality exercise demos
- Voice commands during workouts
- Integration with climbing apps (27 Crags, Mountain Project)

---

## Version History

**v1.0.0** - Initial Release
- Basic workout tracking
- Exercise library
- Progress charts
- User authentication

**v1.1.0** - Training Programs
- Pre-built programs
- Custom program creator
- Program scheduling

**v1.2.0** - Social Features
- Leaderboards
- Activity feed
- User profiles

**v1.3.0** - Media & Analysis
- Video recording
- Form analysis
- Media gallery

---

## Contact & Support

For technical documentation updates or API questions, refer to:
- API Documentation: `/api/docs`
- Developer Portal: `https://developers.climbstrong.app`
- Support Email: `support@climbstrong.app`