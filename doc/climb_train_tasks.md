# ClimbStrong: Incremental Development Task List

## Instructions for LLM Execution
- Execute tasks **ONE AT A TIME** in the exact order listed
- Complete each task fully before moving to the next
- Each task is isolated and testable
- Do not combine tasks or skip ahead
- Mark task as complete only when it passes its test criteria

---

## Phase 1: Project Foundation & Setup

### Task 1.1: Initialize Backend Project Structure
**Goal**: Set up basic Node.js/Express project with folder structure
**Deliverable**: 
- Package.json with Express dependency
- Basic folder structure: `/src`, `/src/routes`, `/src/controllers`, `/src/models`, `/src/middleware`, `/src/config`
- Server.js that starts on port 3000
**Test**: Server runs and responds to GET / with "Server running"

### Task 1.2: Setup Database Connection
**Goal**: Configure PostgreSQL database connection
**Deliverable**:
- Database configuration file in `/src/config/database.js`
- Connection test function
- Environment variables for database credentials
**Test**: Connection test successfully connects to database and logs success message

### Task 1.3: Create User Database Schema
**Goal**: Create users table in database
**Deliverable**:
- Migration file for users table with fields: id, email, username, password_hash, first_name, last_name, weight, climbing_grade, profile_image_url, created_at, updated_at
- Migration execution script
**Test**: Table exists in database with correct columns and types

### Task 1.4: Create Exercise Database Schema
**Goal**: Create exercises table in database
**Deliverable**:
- Migration file for exercises table with fields: id, name, description, grip_type, hold_type, difficulty_level, image_url, video_url, created_by_user_id, is_public, created_at
**Test**: Table exists with foreign key constraint to users table

### Task 1.5: Create Workout Database Schema
**Goal**: Create workouts table in database
**Deliverable**:
- Migration file for workouts table with fields: id, user_id, name, description, scheduled_date, completed_at, duration_seconds, notes, perceived_difficulty, created_at, updated_at
**Test**: Table exists with foreign key to users

### Task 1.6: Create WorkoutSet Database Schema
**Goal**: Create workout_sets table in database
**Deliverable**:
- Migration file for workout_sets table with fields: id, workout_id, exercise_id, set_number, reps, duration_seconds, rest_seconds, added_weight, completed, notes, created_at
**Test**: Table exists with foreign keys to workouts and exercises

### Task 1.7: Setup JWT Authentication Middleware
**Goal**: Create middleware to verify JWT tokens
**Deliverable**:
- `/src/middleware/auth.js` with verifyToken function
- Uses jsonwebtoken library
**Test**: Middleware correctly rejects invalid tokens and allows valid tokens

### Task 1.8: Initialize iOS Project
**Goal**: Create new iOS project with SwiftUI
**Deliverable**:
- Xcode project named "ClimbStrong"
- Minimum iOS 16.0 target
- Basic folder structure: Models, Views, ViewModels, Services, Utilities
**Test**: Project builds and runs empty app on simulator

### Task 1.9: Create iOS Network Manager Skeleton
**Goal**: Create basic network manager class
**Deliverable**:
- `NetworkManager.swift` in Services folder
- Singleton pattern
- Base URL configuration
**Test**: NetworkManager instantiates and stores base URL

### Task 1.10: Create iOS API Error Model
**Goal**: Define error handling structure
**Deliverable**:
- `APIError.swift` enum with cases: networkError, decodingError, serverError, unauthorized
**Test**: Can create and switch on error cases

---

## Phase 2: User Authentication Backend

### Task 2.1: Implement User Registration Endpoint
**Goal**: Create POST /api/v1/auth/register endpoint
**Deliverable**:
- Route handler in `/src/routes/auth.js`
- Controller function that accepts email, username, password
- Password hashing using bcrypt
- Insert user into database
**Test**: POST request creates user in database with hashed password

### Task 2.2: Implement JWT Token Generation
**Goal**: Create function to generate JWT tokens
**Deliverable**:
- Function in `/src/utils/jwt.js` that generates token with user id
- Token expires in 24 hours
**Test**: Function returns valid JWT token that can be decoded

### Task 2.3: Complete Registration with Token Response
**Goal**: Update registration endpoint to return JWT token
**Deliverable**:
- Registration endpoint returns user object and JWT token
- Exclude password_hash from response
**Test**: Registration returns 201 status with user and token

### Task 2.4: Implement Login Endpoint
**Goal**: Create POST /api/v1/auth/login endpoint
**Deliverable**:
- Route handler accepts email and password
- Verify password against hash
- Return JWT token on success
**Test**: Valid credentials return token, invalid credentials return 401

### Task 2.5: Implement Email Validation
**Goal**: Add email format validation to registration
**Deliverable**:
- Validation middleware checks email format
- Returns 400 if invalid
**Test**: Invalid email formats are rejected

### Task 2.6: Implement Username Uniqueness Check
**Goal**: Prevent duplicate usernames
**Deliverable**:
- Check if username exists before registration
- Return 409 Conflict if username taken
**Test**: Duplicate username registration fails with appropriate error

### Task 2.7: Implement Email Uniqueness Check
**Goal**: Prevent duplicate emails
**Deliverable**:
- Check if email exists before registration
- Return 409 Conflict if email taken
**Test**: Duplicate email registration fails with appropriate error

---

## Phase 3: User Authentication iOS

### Task 3.1: Create User Model
**Goal**: Define User Swift struct
**Deliverable**:
- `User.swift` model matching backend schema
- Codable conformance
**Test**: Can decode User from JSON

### Task 3.2: Create Auth Response Model
**Goal**: Define authentication response structure
**Deliverable**:
- `AuthResponse.swift` with user and token properties
- Codable conformance
**Test**: Can decode AuthResponse from JSON

### Task 3.3: Implement Registration Network Request
**Goal**: Add register method to NetworkManager
**Deliverable**:
- `register(email:username:password:)` async function
- Makes POST request to /api/v1/auth/register
- Returns AuthResponse
**Test**: Successfully calls registration endpoint and decodes response

### Task 3.4: Implement Login Network Request
**Goal**: Add login method to NetworkManager
**Deliverable**:
- `login(email:password:)` async function
- Makes POST request to /api/v1/auth/login
- Returns AuthResponse
**Test**: Successfully calls login endpoint and decodes response

### Task 3.5: Create Keychain Manager
**Goal**: Implement secure token storage
**Deliverable**:
- `KeychainManager.swift` utility class
- Save token method
- Retrieve token method
- Delete token method
**Test**: Can save and retrieve string from keychain

### Task 3.6: Create Auth Service
**Goal**: Create authentication service layer
**Deliverable**:
- `AuthService.swift` that wraps NetworkManager
- Saves token to keychain after login/register
**Test**: Login saves token to keychain

### Task 3.7: Create Authentication View Model
**Goal**: Create view model for auth state management
**Deliverable**:
- `AuthenticationViewModel.swift` as ObservableObject
- Published properties: isAuthenticated, errorMessage
- Login function
**Test**: Login updates isAuthenticated property

### Task 3.8: Create Login View UI
**Goal**: Build login screen UI only
**Deliverable**:
- `LoginView.swift` with email and password TextFields
- Login button
- No functionality yet
**Test**: View renders with all UI elements

### Task 3.9: Connect Login View to View Model
**Goal**: Wire login view to perform authentication
**Deliverable**:
- Login button calls view model login function
- Shows loading state during request
**Test**: Tapping login button triggers authentication

### Task 3.10: Display Login Errors
**Goal**: Show error messages to user
**Deliverable**:
- Display errorMessage from view model
- Alert or text display below form
**Test**: Invalid login shows error message

### Task 3.11: Create Registration View UI
**Goal**: Build registration screen UI
**Deliverable**:
- `RegisterView.swift` with fields: email, username, password, first_name, last_name
- Register button
**Test**: View renders with all input fields

### Task 3.12: Connect Registration View to View Model
**Goal**: Wire registration to authentication
**Deliverable**:
- Add register function to view model
- Connect register button to function
**Test**: Registration button triggers registration flow

### Task 3.13: Add Navigation Between Login and Register
**Goal**: Allow switching between login and register screens
**Deliverable**:
- Navigation links on both views
- Can switch between screens
**Test**: Tapping links navigates between views

---

## Phase 4: Exercise Management Backend

### Task 4.1: Create Get All Exercises Endpoint
**Goal**: Implement GET /api/v1/exercises
**Deliverable**:
- Route handler queries all exercises from database
- Returns array of exercises
**Test**: GET request returns list of exercises

### Task 4.2: Add Pagination to Exercises Endpoint
**Goal**: Add page and limit query parameters
**Deliverable**:
- Parse page and limit from query string
- Offset and limit database query
- Return total count and page info
**Test**: Pagination parameters correctly limit results

### Task 4.3: Add Grip Type Filter to Exercises
**Goal**: Filter exercises by grip_type
**Deliverable**:
- Accept grip_type query parameter
- Add WHERE clause to query
**Test**: Filtering by grip_type returns only matching exercises

### Task 4.4: Add Difficulty Filter to Exercises
**Goal**: Filter exercises by difficulty level
**Deliverable**:
- Accept difficulty_level query parameter
- Filter in database query
**Test**: Filtering by difficulty returns correct exercises

### Task 4.5: Add Search to Exercises Endpoint
**Goal**: Search exercises by name
**Deliverable**:
- Accept search query parameter
- Use LIKE/ILIKE query on name field
**Test**: Search returns exercises matching query

### Task 4.6: Create Get Single Exercise Endpoint
**Goal**: Implement GET /api/v1/exercises/:id
**Deliverable**:
- Route handler gets exercise by id
- Returns 404 if not found
**Test**: Valid id returns exercise, invalid id returns 404

### Task 4.7: Create Exercise Creation Endpoint
**Goal**: Implement POST /api/v1/exercises
**Deliverable**:
- Protected route requiring authentication
- Accepts name, description, grip_type, hold_type, difficulty_level, is_public
- Inserts into database with created_by_user_id from token
**Test**: Authenticated request creates exercise

### Task 4.8: Validate Exercise Input
**Goal**: Add validation to exercise creation
**Deliverable**:
- Validate required fields are present
- Validate grip_type is valid enum value
- Validate difficulty_level is 1-10
**Test**: Invalid input returns 400 with error message

### Task 4.9: Create Exercise Update Endpoint
**Goal**: Implement PUT /api/v1/exercises/:id
**Deliverable**:
- Protected route
- Update exercise fields
- Only allow creator to update (check created_by_user_id)
**Test**: Creator can update, non-creator receives 403

### Task 4.10: Create Exercise Delete Endpoint
**Goal**: Implement DELETE /api/v1/exercises/:id
**Deliverable**:
- Protected route
- Delete exercise from database
- Only allow creator to delete
**Test**: Creator can delete, non-creator receives 403

---

## Phase 5: Exercise Management iOS

### Task 5.1: Create Exercise Model
**Goal**: Define Exercise Swift struct
**Deliverable**:
- `Exercise.swift` model matching backend
- Codable conformance
- All fields from API
**Test**: Can decode Exercise from JSON

### Task 5.2: Create Exercise List Response Model
**Goal**: Define paginated response structure
**Deliverable**:
- `ExerciseListResponse.swift` with exercises array, total, page, pages
**Test**: Can decode response from API JSON

### Task 5.3: Add Fetch Exercises to Network Manager
**Goal**: Implement exercises fetch request
**Deliverable**:
- `fetchExercises(page:limit:gripType:difficulty:search:)` async function
- Returns ExerciseListResponse
**Test**: Successfully fetches exercises from API

### Task 5.4: Create Exercise Service
**Goal**: Create service layer for exercises
**Deliverable**:
- `ExerciseService.swift` wrapping network calls
- Includes auth token in headers
**Test**: Service correctly calls API with token

### Task 5.5: Create Exercise Library View Model
**Goal**: Create view model for exercise list
**Deliverable**:
- `ExerciseLibraryViewModel.swift` as ObservableObject
- Published exercises array
- fetchExercises method
**Test**: View model populates exercises array

### Task 5.6: Create Exercise Card View Component
**Goal**: Build reusable exercise card UI
**Deliverable**:
- `ExerciseCardView.swift` displaying exercise name, grip type, difficulty
- No interaction yet
**Test**: Card view renders with exercise data

### Task 5.7: Create Exercise Library List View
**Goal**: Build list of exercises
**Deliverable**:
- `ExerciseLibraryView.swift` with List of ExerciseCardViews
- Uses view model
**Test**: List displays exercises from view model

### Task 5.8: Add Pull to Refresh
**Goal**: Allow refreshing exercise list
**Deliverable**:
- Add refreshable modifier to list
- Calls fetchExercises on pull
**Test**: Pulling down refreshes exercise list

### Task 5.9: Add Loading State to Exercise List
**Goal**: Show loading indicator
**Deliverable**:
- Add isLoading published property to view model
- Show ProgressView when loading
**Test**: Loading indicator appears during fetch

### Task 5.10: Add Error Handling to Exercise List
**Goal**: Display fetch errors
**Deliverable**:
- Add errorMessage published property
- Show alert when error occurs
**Test**: API error displays alert to user

### Task 5.11: Create Exercise Detail View Model
**Goal**: View model for single exercise
**Deliverable**:
- `ExerciseDetailViewModel.swift`
- Fetches single exercise by id
**Test**: View model loads exercise data

### Task 5.12: Create Exercise Detail View UI
**Goal**: Build detail screen UI
**Deliverable**:
- `ExerciseDetailView.swift` showing all exercise fields
- Scrollable layout
**Test**: Detail view displays exercise information

### Task 5.13: Add Navigation to Exercise Detail
**Goal**: Navigate from list to detail
**Deliverable**:
- Wrap list in NavigationStack
- Add NavigationLink to ExerciseCardView
**Test**: Tapping card navigates to detail view

---

## Phase 6: Workout Creation Backend

### Task 6.1: Create Workout Creation Endpoint
**Goal**: Implement POST /api/v1/workouts
**Deliverable**:
- Protected route
- Accept name, description, scheduled_date
- Insert workout with user_id from token
- Return created workout
**Test**: Creates workout in database

### Task 6.2: Add Workout Sets to Creation
**Goal**: Allow creating workout with sets
**Deliverable**:
- Accept sets array in request body
- Create workout_sets records after workout creation
- Use database transaction
**Test**: Creates workout and all sets atomically

### Task 6.3: Validate Workout Input
**Goal**: Add input validation
**Deliverable**:
- Validate name is present
- Validate sets array if provided
- Validate each set has required fields
**Test**: Invalid input returns 400

### Task 6.4: Create Get User Workouts Endpoint
**Goal**: Implement GET /api/v1/workouts
**Deliverable**:
- Protected route
- Return workouts for authenticated user
- Order by scheduled_date descending
**Test**: Returns only user's workouts

### Task 6.5: Add Date Range Filter to Workouts
**Goal**: Filter workouts by date range
**Deliverable**:
- Accept start_date and end_date query params
- Filter scheduled_date in query
**Test**: Date range correctly filters workouts

### Task 6.6: Add Completed Filter to Workouts
**Goal**: Filter by completion status
**Deliverable**:
- Accept completed query param (boolean)
- Filter on completed_at IS NULL/NOT NULL
**Test**: Filter returns correct workout subset

### Task 6.7: Add Pagination to Workouts Endpoint
**Goal**: Paginate workout results
**Deliverable**:
- Add page and limit parameters
- Return pagination metadata
**Test**: Pagination works correctly

### Task 6.8: Create Get Single Workout Endpoint
**Goal**: Implement GET /api/v1/workouts/:id
**Deliverable**:
- Protected route
- Return workout with sets array
- Verify user owns workout
**Test**: Returns workout with nested sets

### Task 6.9: Join Exercise Data in Workout Response
**Goal**: Include exercise details in sets
**Deliverable**:
- Join exercises table in query
- Include exercise object in each set
**Test**: Response includes full exercise data

### Task 6.10: Create Workout Update Endpoint
**Goal**: Implement PUT /api/v1/workouts/:id
**Deliverable**:
- Protected route
- Update name, description, notes
- Verify ownership
**Test**: Owner can update workout fields

---

## Phase 7: Workout Creation iOS

### Task 7.1: Create Workout Model
**Goal**: Define Workout Swift struct
**Deliverable**:
- `Workout.swift` matching backend schema
- Codable conformance
**Test**: Can decode Workout from JSON

### Task 7.2: Create WorkoutSet Model
**Goal**: Define WorkoutSet Swift struct
**Deliverable**:
- `WorkoutSet.swift` with all fields
- Include nested Exercise object
**Test**: Can decode WorkoutSet with Exercise

### Task 7.3: Create Workout Creation Request Model
**Goal**: Define request structure
**Deliverable**:
- `CreateWorkoutRequest.swift` Encodable struct
- Includes name, description, scheduled_date, sets array
**Test**: Can encode to JSON

### Task 7.4: Add Create Workout to Network Manager
**Goal**: Implement workout creation request
**Deliverable**:
- `createWorkout(_:)` async function
- POST to /api/v1/workouts with auth header
**Test**: Successfully creates workout via API

### Task 7.5: Add Fetch Workouts to Network Manager
**Goal**: Implement get workouts request
**Deliverable**:
- `fetchWorkouts(startDate:endDate:completed:page:)` async function
**Test**: Successfully fetches paginated workouts

### Task 7.6: Create Workout Service
**Goal**: Service layer for workouts
**Deliverable**:
- `WorkoutService.swift` wrapping network calls
**Test**: Service correctly calls API

### Task 7.7: Create Workout List View Model
**Goal**: View model for workout list
**Deliverable**:
- `WorkoutListViewModel.swift`
- Published workouts array
- Fetch and create methods
**Test**: View model manages workout list

### Task 7.8: Create Workout Card View Component
**Goal**: Reusable workout card UI
**Deliverable**:
- `WorkoutCardView.swift` showing name, date, completion status
**Test**: Card renders workout data

### Task 7.9: Create Workout List View
**Goal**: Build workouts list screen
**Deliverable**:
- `WorkoutListView.swift` with List of WorkoutCardViews
**Test**: List displays workouts

### Task 7.10: Create Create Workout View Model
**Goal**: View model for workout creation
**Deliverable**:
- `CreateWorkoutViewModel.swift`
- Properties for workout fields
- Create workout method
**Test**: View model creates workout

### Task 7.11: Create Workout Name Input View
**Goal**: Build first step of creation flow
**Deliverable**:
- `CreateWorkoutView.swift` with name and description fields
- No sets yet
**Test**: View accepts workout name input

### Task 7.12: Add Date Picker to Workout Creation
**Goal**: Allow scheduling workout
**Deliverable**:
- Add DatePicker for scheduled_date
- Bind to view model
**Test**: Date picker updates view model

### Task 7.13: Create Exercise Selection View for Workout
**Goal**: Allow choosing exercises for workout
**Deliverable**:
- `ExerciseSelectionView.swift` with searchable list
- Multi-select capability
- Selected exercises stored in view model
**Test**: Can select multiple exercises

### Task 7.14: Create Set Configuration View
**Goal**: Configure sets for each exercise
**Deliverable**:
- `SetConfigurationView.swift` for one exercise
- Input fields for reps, duration, rest, weight
**Test**: View configures set parameters

### Task 7.15: Build Complete Workout Creation Flow
**Goal**: Connect all creation steps
**Deliverable**:
- Navigation through name → exercises → sets
- Create button calls view model
**Test**: Full flow creates workout with sets

---

## Phase 8: Active Workout Tracking Backend

### Task 8.1: Create Complete Workout Endpoint
**Goal**: Implement POST /api/v1/workouts/:id/complete
**Deliverable**:
- Protected route
- Accept completed_at, duration_seconds, perceived_difficulty, notes
- Update workout record
**Test**: Marks workout as completed

### Task 8.2: Create Update Workout Set Endpoint
**Goal**: Implement PUT /api/v1/workout-sets/:id
**Deliverable**:
- Protected route
- Update set fields (reps, duration, weight, completed, notes)
- Verify user owns parent workout
**Test**: Updates set successfully

### Task 8.3: Create Complete Set Endpoint
**Goal**: Implement POST /api/v1/workout-sets/:id/complete
**Deliverable**:
- Protected route
- Mark set as completed
- Accept actual_duration
**Test**: Marks set as completed

### Task 8.4: Add Validation to Set Updates
**Goal**: Validate set update input
**Deliverable**:
- Validate numeric fields are positive
- Validate set exists
**Test**: Invalid updates return 400

---

## Phase 9: Active Workout Tracking iOS

### Task 9.1: Create Active Workout View Model
**Goal**: View model for live workout tracking
**Deliverable**:
- `ActiveWorkoutViewModel.swift`
- Loads workout and sets
- Published current set index
**Test**: View model loads workout data

### Task 9.2: Create Timer Service
**Goal**: Countdown timer service
**Deliverable**:
- `TimerService.swift` with start, pause, stop methods
- Published remaining seconds
- Uses Combine Timer
**Test**: Timer counts down correctly

### Task 9.3: Create Workout Timer View Component
**Goal**: Display countdown timer UI
**Deliverable**:
- `WorkoutTimerView.swift` showing minutes:seconds
- Large, readable display
**Test**: Timer view updates with countdown

### Task 9.4: Create Set Row View Component
**Goal**: Display single set information
**Deliverable**:
- `SetRowView.swift` showing exercise name, reps, duration
- Checkmark when completed
**Test**: Set row displays all information

### Task 9.5: Create Active Workout View UI
**Goal**: Build active workout screen layout
**Deliverable**:
- `ActiveWorkoutView.swift` with timer and set list
- Current set highlighted
- No controls yet
**Test**: View displays workout structure

### Task 9.6: Add Start Set Functionality
**Goal**: Begin countdown for current set
**Deliverable**:
- Start button triggers timer
- Timer counts down set duration
**Test**: Tapping start begins timer

### Task 9.7: Add Complete Set Functionality
**Goal**: Mark set as complete and advance
**Deliverable**:
- Complete button marks set done
- Moves to next set
- Updates backend via API
**Test**: Completing set advances to next

### Task 9.8: Add Rest Timer Between Sets
**Goal**: Automatic rest timer after set
**Deliverable**:
- After set completion, start rest timer
- Show rest duration countdown
**Test**: Rest timer starts automatically

### Task 9.9: Create Audio Service for Timer Cues
**Goal**: Play sounds at timer events
**Deliverable**:
- `AudioService.swift` with play sound method
- Sounds for: set start, set end, rest end
- Uses AVFoundation
**Test**: Sounds play at correct times

### Task 9.10: Add Haptic Feedback
**Goal**: Haptic feedback for timer events
**Deliverable**:
- `HapticManager.swift` utility
- Trigger haptics on set complete, rest end
**Test**: Device vibrates at events

### Task 9.11: Add Pause/Resume Functionality
**Goal**: Allow pausing active workout
**Deliverable**:
- Pause button stops timer
- Resume button continues
- State persists in view model
**Test**: Can pause and resume timer

### Task 9.12: Add Skip Set Functionality
**Goal**: Allow skipping current set
**Deliverable**:
- Skip button moves to next set without completing
- Mark set as skipped in backend
**Test**: Skip advances without marking complete

### Task 9.13: Add Complete Workout Functionality
**Goal**: Finish entire workout
**Deliverable**:
- Complete workout button
- Calculates total duration
- Calls complete workout API
**Test**: Workout marked complete in backend

### Task 9.14: Create Workout Summary View
**Goal**: Show completed workout summary
**Deliverable**:
- `WorkoutSummaryView.swift` with stats
- Display duration, sets completed, perceived difficulty input
**Test**: Summary shows correct data

---

## Phase 10: Progress Tracking Backend

### Task 10.1: Create User Progress Table Schema
**Goal**: Create user_progress table
**Deliverable**:
- Migration for table with fields: id, user_id, exercise_id, date, max_hang_time, max_weight, notes, created_at
**Test**: Table created with constraints

### Task 10.2: Create Record Progress Endpoint
**Goal**: Implement POST /api/v1/progress
**Deliverable**:
- Protected route
- Insert progress entry with user_id from token
**Test**: Creates progress record

### Task 10.3: Create Get Progress Endpoint
**Goal**: Implement GET /api/v1/progress
**Deliverable**:
- Protected route
- Return user's progress entries
- Filter by exercise_id, date range
**Test**: Returns filtered progress data

### Task 10.4: Add Progress Aggregation Query
**Goal**: Calculate progress statistics
**Deliverable**:
- Endpoint returns max values per exercise
- Calculate improvement percentages
**Test**: Returns correct aggregated data

### Task 10.5: Create Progress Chart Data Endpoint
**Goal**: Implement GET /api/v1/progress/charts
**Deliverable**:
- Return time-series data for charting
- Group by week/month based on period param
- Format for chart consumption
**Test**: Returns properly formatted chart data

---

## Phase 11: Progress Tracking iOS

### Task 11.1: Create UserProgress Model
**Goal**: Define Swift struct for progress
**Deliverable**:
- `UserProgress.swift` matching backend
**Test**: Can decode from JSON

### Task 11.2: Add Progress Endpoints to Network Manager
**Goal**: Implement progress API calls
**Deliverable**:
- `recordProgress(_:)` async function
- `fetchProgress(exerciseId:startDate:endDate:)` async function
**Test**: Successfully calls progress endpoints

### Task 11.3: Create Progress Service
**Goal**: Service layer for progress
**Deliverable**:
- `ProgressService.swift` wrapping network calls
**Test**: Service correctly calls API

### Task 11.4: Create Progress View Model
**Goal**: View model for progress tracking
**Deliverable**:
- `ProgressViewModel.swift`
- Published progress entries array
- Fetch and create methods
**Test**: View model manages progress data

### Task 11.5: Create Progress Entry Form View
**Goal**: Build UI for logging progress
**Deliverable**:
- `LogProgressView.swift` with exercise picker, date, hang time, weight inputs
**Test**: Form accepts all inputs

### Task 11.6: Connect Progress Form to View Model
**Goal**: Wire form to create progress
**Deliverable**:
- Submit button calls view model
- Saves to backend
**Test**: Form submission creates progress record

### Task 11.7: Create Progress List View
**Goal**: Display progress history
**Deliverable**:
- `ProgressListView.swift` showing all entries
- Group by exercise
**Test**: List displays progress entries

### Task 11.8: Create Line Chart View Component
**Goal**: Build reusable chart component
**Deliverable**:
- `LineChartView.swift` using Swift Charts
- Displays time-series data
**Test**: Chart renders with data

### Task 11.9: Create Progress Chart View
**Goal**: Display progress over time
**Deliverable**:
- `ProgressChartView.swift` using LineChartView
- Shows hang time or weight over time
**Test**: Chart displays progress trend

### Task 11.10: Add Exercise Filter to Progress View
**Goal**: Filter progress by exercise
**Deliverable**:
- Exercise picker to filter data
- Updates chart and list
**Test**: Filtering updates displayed data

### Task 11.11: Add Date Range Filter to Progress
**Goal**: Filter by time period
**Deliverable**:
- Segmented control for week/month/year
- Updates data fetch
**Test**: Date range filtering works

### Task 11.12: Create Progress Dashboard View
**Goal**: Overview of all progress
**Deliverable**:
- `ProgressDashboardView.swift` with multiple charts
- Summary statistics
**Test**: Dashboard displays multiple metrics

---

## Phase 12: Training Programs Backend

### Task 12.1: Create Training Programs Table Schema
**Goal**: Create training_programs table
**Deliverable**:
- Migration for table with fields: id, name, description, duration_weeks, difficulty_level, created_by_user_id, is_public, downloads_count, created_at
**Test**: Table created successfully

### Task 12.2: Create Program Workouts Table Schema
**Goal**: Create program_workouts table
**Deliverable**:
- Migration for table with fields: id, program_id, week_number, day_number, workout_template (JSON), order
**Test**: Table created with foreign key

### Task 12.3: Create Get Programs Endpoint
**Goal**: Implement GET /api/v1/programs
**Deliverable**:
- Return all public programs
- Filter by difficulty_level
- Add pagination
**Test**: Returns paginated programs

### Task 12.4: Create Get Single Program Endpoint
**Goal**: Implement GET /api/v1/programs/:id
**Deliverable**:
- Return program with nested workouts
- Group workouts by week
**Test**: Returns complete program structure

### Task 12.5: Create Program Creation Endpoint
**Goal**: Implement POST /api/v1/programs
**Deliverable**:
- Protected route
- Create program and program_workouts
- Use transaction
**Test**: Creates program with workouts

### Task 12.6: Create Start Program Endpoint
**Goal**: Implement POST /api/v1/programs/:id/start
**Deliverable**:
- Protected route
- Accept start_date
- Generate scheduled workouts from template
**Test**: Creates workout schedule from program

### Task 12.7: Add Program Search
**Goal**: Search programs by name
**Deliverable**:
- Accept search query param
- Search name and description
**Test**: Search returns matching programs

---

## Phase 13: Training Programs iOS

### Task 13.1: Create TrainingProgram Model
**Goal**: Define program Swift struct
**Deliverable**:
- `TrainingProgram.swift` with all fields
**Test**: Can decode from JSON

### Task 13.2: Create ProgramWorkout Model
**Goal**: Define program workout struct
**Deliverable**:
- `ProgramWorkout.swift` with template JSON
**Test**: Can decode program workouts

### Task 13.3: Add Program Endpoints to Network Manager
**Goal**: Implement program API calls
**Deliverable**:
- `fetchPrograms()` async function
- `fetchProgram(id:)` async function
- `startProgram(id:startDate:)` async function
**Test**: Successfully calls all endpoints

### Task 13.4: Create Program Service
**Goal**: Service layer for programs
**Deliverable**:
- `ProgramService.swift` wrapping network calls
**Test**: Service correctly calls API

### Task 13.5: Create Program Library View Model
**Goal**: View model for program list
**Deliverable**:
- `ProgramLibraryViewModel.swift`
- Published programs array
- Fetch programs method
**Test**: View model loads programs

### Task 13.6: Create Program Card View Component
**Goal**: Reusable program card UI
**Deliverable**:
- `ProgramCardView.swift` showing name, duration, difficulty
**Test**: Card renders program data

### Task 13.7: Create Program Library View
**Goal**: Build programs list screen
**Deliverable**:
- `ProgramLibraryView.swift` with List of ProgramCardViews
**Test**: List displays programs

### Task 13.8: Create Program Detail View Model
**Goal**: View model for single program
**Deliverable**:
- `ProgramDetailViewModel.swift`
- Fetches program with workouts
- Start program method
**Test**: View model loads program details

### Task 13.9: Create Program Week View Component
**Goal**: Display one week of program
**Deliverable**:
- `ProgramWeekView.swift` showing days and workouts
**Test**: Week view displays workout schedule

### Task 13.10: Create Program Detail View UI
**Goal**: Build program detail screen
**Deliverable**:
- `ProgramDetailView.swift` with description and weeks
- Start program button
**Test**: Detail view shows complete program

### Task 13.11: Add Start Program Functionality
**Goal**: Allow starting a program
**Deliverable**:
- Date picker for start date
- Start button calls view model
- Shows confirmation
**Test**: Starting program creates workout schedule

### Task 13.12: Add Difficulty Filter to Program List
**Goal**: Filter programs by difficulty
**Deliverable**:
- Picker for difficulty levels
- Filters program list
**Test**: Filtering updates displayed programs

---

## Phase 14: Home Dashboard Backend

### Task 14.1: Create User Stats Endpoint
**Goal**: Implement GET /api/v1/users/:id/stats
**Deliverable**:
- Protected route
- Calculate total workouts count
- Calculate total duration
- Return favorite exercises
**Test**: Returns correct statistics

### Task 14.2: Add Streak Calculation to Stats
**Goal**: Calculate workout streak
**Deliverable**:
- Query workouts by date
- Calculate consecutive days with workouts
**Test**: Returns correct streak count

### Task 14.3: Add Upcoming Workouts to Stats
**Goal**: Include scheduled workouts
**Deliverable**:
- Query workouts where scheduled_date >= today
- Limit to next 7 days
- Order by date
**Test**: Returns upcoming workouts

### Task 14.4: Add Recent Workouts to Stats
**Goal**: Include recently completed workouts
**Deliverable**:
- Query completed workouts
- Limit to last 5
- Order by completed_at desc
**Test**: Returns recent completed workouts

---

## Phase 15: Home Dashboard iOS

### Task 15.1: Create UserStats Model
**Goal**: Define stats response struct
**Deliverable**:
- `UserStats.swift` with all stat fields
**Test**: Can decode stats from JSON

### Task 15.2: Add Stats Endpoint to Network Manager
**Goal**: Implement stats API call
**Deliverable**:
- `fetchUserStats(userId:)` async function
**Test**: Successfully fetches stats

### Task 15.3: Create Home View Model
**Goal**: View model for dashboard
**Deliverable**:
- `HomeViewModel.swift`
- Published stats property
- Fetch stats method
**Test**: View model loads stats

### Task 15.4: Create Stats Card View Component
**Goal**: Reusable stat display
**Deliverable**:
- `StatsCardView.swift` with title, value, icon
**Test**: Card displays stat data

### Task 15.5: Create Streak Badge View Component
**Goal**: Display workout streak
**Deliverable**:
- `StreakBadgeView.swift` with flame icon and count
- Animated effect
**Test**: Badge shows streak number

### Task 15.6: Create Upcoming Workout Row Component
**Goal**: Display upcoming workout preview
**Deliverable**:
- `UpcomingWorkoutRow.swift` with name, date, exercise count
**Test**: Row displays workout info

### Task 15.7: Create Home View Layout
**Goal**: Build dashboard screen
**Deliverable**:
- `HomeView.swift` with stats cards, streak, upcoming workouts
- Scrollable layout
**Test**: Dashboard displays all components

### Task 15.8: Add Quick Start Button to Home
**Goal**: Quick workout creation from dashboard
**Deliverable**:
- Prominent button navigates to workout creation
**Test**: Button navigates correctly

### Task 15.9: Add Refresh to Home View
**Goal**: Pull to refresh dashboard
**Deliverable**:
- Refreshable modifier
- Reloads stats
**Test**: Pull down refreshes data

---

## Phase 16: Profile Management Backend

### Task 16.1: Create Update User Endpoint
**Goal**: Implement PUT /api/v1/users/:id
**Deliverable**:
- Protected route
- Update first_name, last_name, weight, climbing_grade
- Verify user is updating their own profile
**Test**: User can update own profile

### Task 16.2: Add Profile Image Upload Endpoint
**Goal**: Implement POST /api/v1/users/:id/profile-image
**Deliverable**:
- Accept multipart/form-data
- Upload to S3 or file storage
- Update profile_image_url in database
**Test**: Image uploads and URL saved

### Task 16.3: Add Image Validation
**Goal**: Validate uploaded images
**Deliverable**:
- Check file type (jpg, png)
- Check file size (max 5MB)
- Return 400 if invalid
**Test**: Invalid images rejected

---

## Phase 17: Profile Management iOS

### Task 17.1: Add Update User to Network Manager
**Goal**: Implement profile update request
**Deliverable**:
- `updateUser(id:firstName:lastName:weight:climbingGrade:)` async function
**Test**: Successfully updates user

### Task 17.2: Create Profile View Model
**Goal**: View model for profile management
**Deliverable**:
- `ProfileViewModel.swift`
- Published user property
- Update profile method
**Test**: View model updates profile

### Task 17.3: Create Profile Header View Component
**Goal**: Display profile photo and basic info
**Deliverable**:
- `ProfileHeaderView.swift` with circular image, name, grade
**Test**: Header displays user info

### Task 17.4: Create Profile View UI
**Goal**: Build profile screen
**Deliverable**:
- `ProfileView.swift` with header and stats
- Edit button
**Test**: Profile displays user data

### Task 17.5: Create Edit Profile View
**Goal**: Build profile editing form
**Deliverable**:
- `EditProfileView.swift` with editable fields
- Save button
**Test**: Form accepts input

### Task 17.6: Connect Edit Profile to View Model
**Goal**: Wire editing to updates
**Deliverable**:
- Save button calls update method
- Shows loading state
**Test**: Editing saves to backend

### Task 17.7: Add Photo Picker to Edit Profile
**Goal**: Allow changing profile photo
**Deliverable**:
- PhotosPicker integration
- Upload selected image
**Test**: Can select and upload photo

### Task 17.8: Add Logout Functionality
**Goal**: Allow user to logout
**Deliverable**:
- Logout button on profile
- Clears token from keychain
- Returns to login screen
**Test**: Logout clears auth state

---

## Phase 18: Workout Media Backend

### Task 18.1: Create Workout Media Table Schema
**Goal**: Create workout_media table
**Deliverable**:
- Migration for table with fields: id, workout_id, user_id, media_type, url, thumbnail_url, duration, uploaded_at
**Test**: Table created with foreign keys

### Task 18.2: Create Upload Media Endpoint
**Goal**: Implement POST /api/v1/workouts/:id/media
**Deliverable**:
- Protected route
- Accept multipart/form-data
- Upload video or image to storage
- Create media record
**Test**: Media uploads and record created

### Task 18.3: Add Video Validation
**Goal**: Validate uploaded videos
**Deliverable**:
- Check file type (mp4, mov)
- Check file size (max 50MB)
- Return 400 if invalid
**Test**: Invalid videos rejected

### Task 18.4: Create Delete Media Endpoint
**Goal**: Implement DELETE /api/v1/media/:id
**Deliverable**:
- Protected route
- Delete from storage and database
- Verify user owns media
**Test**: Media deleted successfully

### Task 18.5: Add Media to Workout Response
**Goal**: Include media in workout details
**Deliverable**:
- Join workout_media in GET /api/v1/workouts/:id
- Return media array
**Test**: Workout response includes media

---

## Phase 19: Workout Media iOS

### Task 19.1: Create WorkoutMedia Model
**Goal**: Define media Swift struct
**Deliverable**:
- `WorkoutMedia.swift` with all fields
**Test**: Can decode from JSON

### Task 19.2: Add Media Endpoints to Network Manager
**Goal**: Implement media API calls
**Deliverable**:
- `uploadMedia(workoutId:file:type:)` async function
- `deleteMedia(id:)` async function
**Test**: Successfully calls media endpoints

### Task 19.3: Create Camera View Model
**Goal**: View model for camera functionality
**Deliverable**:
- `CameraViewModel.swift`
- Camera session management
- Record video method
**Test**: View model starts camera

### Task 19.4: Create Camera View UI
**Goal**: Build camera interface
**Deliverable**:
- `CameraView.swift` with camera preview
- Record button
- Uses AVFoundation
**Test**: Camera preview displays

### Task 19.5: Add Recording Functionality
**Goal**: Record video during workout
**Deliverable**:
- Record button starts/stops recording
- Save video to temp location
**Test**: Video records successfully

### Task 19.6: Add Video Review View
**Goal**: Preview recorded video
**Deliverable**:
- `VideoReviewView.swift` with video player
- Save and retake buttons
**Test**: Video plays correctly

### Task 19.7: Connect Video Upload to Workout
**Goal**: Upload video after workout
**Deliverable**:
- Save button uploads video
- Associates with workout
**Test**: Video uploads to backend

### Task 19.8: Create Media Gallery View
**Goal**: Display workout media
**Deliverable**:
- `MediaGalleryView.swift` with grid of thumbnails
- Tap to play video
**Test**: Gallery displays media

### Task 19.9: Add Media to Workout Detail View
**Goal**: Show media on workout detail
**Deliverable**:
- Add media section to WorkoutDetailView
- Thumbnail grid
**Test**: Workout detail shows media

---

## Phase 20: Settings and Preferences Backend

### Task 20.1: Create User Preferences Table Schema
**Goal**: Create user_preferences table
**Deliverable**:
- Migration for table with fields: user_id, notification_enabled, sound_enabled, haptic_enabled, theme, updated_at
**Test**: Table created

### Task 20.2: Create Get Preferences Endpoint
**Goal**: Implement GET /api/v1/users/:id/preferences
**Deliverable**:
- Protected route
- Return user preferences
- Create default if not exists
**Test**: Returns preferences

### Task 20.3: Create Update Preferences Endpoint
**Goal**: Implement PUT /api/v1/users/:id/preferences
**Deliverable**:
- Protected route
- Update preference fields
**Test**: Updates preferences

---

## Phase 21: Settings and Preferences iOS

### Task 21.1: Create UserPreferences Model
**Goal**: Define preferences struct
**Deliverable**:
- `UserPreferences.swift` with all settings
**Test**: Can decode from JSON

### Task 21.2: Add Preferences Endpoints to Network Manager
**Goal**: Implement preferences API calls
**Deliverable**:
- `fetchPreferences(userId:)` async function
- `updatePreferences(userId:preferences:)` async function
**Test**: Successfully calls preferences endpoints

### Task 21.3: Create Settings View Model
**Goal**: View model for settings
**Deliverable**:
- `SettingsViewModel.swift`
- Published preferences property
- Update methods
**Test**: View model manages preferences

### Task 21.4: Create Settings View UI
**Goal**: Build settings screen
**Deliverable**:
- `SettingsView.swift` with toggle switches
- Sections for notifications, sounds, haptics
**Test**: Settings displays all options

### Task 21.5: Connect Settings to View Model
**Goal**: Wire settings changes to updates
**Deliverable**:
- Toggles update view model
- Changes persist to backend
**Test**: Setting changes save

### Task 21.6: Add App Version Info to Settings
**Goal**: Display app version
**Deliverable**:
- Show version and build number
- Non-editable info row
**Test**: Version displays correctly

### Task 21.7: Add About Section to Settings
**Goal**: Show app information
**Deliverable**:
- About section with links
- Terms of service, privacy policy
**Test**: About section displays

---

## Phase 22: Social Features Backend

### Task 22.1: Create Get Leaderboard Endpoint
**Goal**: Implement GET /api/v1/leaderboard
**Deliverable**:
- Query user_progress for rankings
- Filter by exercise_id and period
- Order by metric (hang_time or weight)
- Return top 100 users
**Test**: Returns ranked users

### Task 22.2: Add Period Filter to Leaderboard
**Goal**: Filter leaderboard by time period
**Deliverable**:
- Accept period param (week, month, all_time)
- Filter progress entries by date
**Test**: Period filtering works

### Task 22.3: Create Activity Feed Endpoint
**Goal**: Implement GET /api/v1/feed
**Deliverable**:
- Query recent completed workouts
- Include user info
- Limit to public profiles
- Order by completion time
**Test**: Returns activity feed

### Task 22.4: Add Pagination to Feed
**Goal**: Paginate activity feed
**Deliverable**:
- Add page and limit params
- Return pagination metadata
**Test**: Pagination works

---

## Phase 23: Social Features iOS

### Task 23.1: Create LeaderboardEntry Model
**Goal**: Define leaderboard entry struct
**Deliverable**:
- `LeaderboardEntry.swift` with rank, user, value
**Test**: Can decode from JSON

### Task 23.2: Create ActivityFeedItem Model
**Goal**: Define feed item struct
**Deliverable**:
- `ActivityFeedItem.swift` with user, workout, timestamp
**Test**: Can decode from JSON

### Task 23.3: Add Social Endpoints to Network Manager
**Goal**: Implement social API calls
**Deliverable**:
- `fetchLeaderboard(exerciseId:metric:period:)` async function
- `fetchActivityFeed(page:)` async function
**Test**: Successfully calls social endpoints

### Task 23.4: Create Leaderboard View Model
**Goal**: View model for leaderboard
**Deliverable**:
- `LeaderboardViewModel.swift`
- Published rankings array
- Filter properties
**Test**: View model loads rankings

### Task 23.5: Create Leaderboard Row View Component
**Goal**: Display single ranking
**Deliverable**:
- `LeaderboardRowView.swift` with rank, user, value
- Medal icons for top 3
**Test**: Row displays ranking

### Task 23.6: Create Leaderboard View UI
**Goal**: Build leaderboard screen
**Deliverable**:
- `LeaderboardView.swift` with List of rankings
- Filter controls for exercise, period
**Test**: Leaderboard displays rankings

### Task 23.7: Create Activity Feed View Model
**Goal**: View model for feed
**Deliverable**:
- `FeedViewModel.swift`
- Published activities array
- Pagination support
**Test**: View model loads feed

### Task 23.8: Create Activity Card View Component
**Goal**: Display feed item
**Deliverable**:
- `ActivityCardView.swift` with user, workout info, time
**Test**: Card displays activity

### Task 23.9: Create Activity Feed View UI
**Goal**: Build feed screen
**Deliverable**:
- `ActivityFeedView.swift` with List of activities
- Infinite scroll
**Test**: Feed displays activities

---

## Phase 24: Navigation and Tab Bar

### Task 24.1: Create Main Tab View
**Goal**: Build app tab navigation
**Deliverable**:
- `MainTabView.swift` with TabView
- Tabs: Home, Workouts, Programs, Progress, Profile
**Test**: Tab view displays all tabs

### Task 24.2: Add Tab Icons
**Goal**: Add SF Symbols icons to tabs
**Deliverable**:
- Icon for each tab
- Selected and unselected states
**Test**: Icons display correctly

### Task 24.3: Add Tab Selection State
**Goal**: Manage selected tab
**Deliverable**:
- Published selected tab property
- Persists selection
**Test**: Tab selection works

### Task 24.4: Connect All Views to Tab Bar
**Goal**: Wire all screens to navigation
**Deliverable**:
- Each tab shows correct root view
- Navigation works within tabs
**Test**: All screens accessible

---

## Phase 25: Data Persistence and Caching

### Task 25.1: Setup Core Data Stack
**Goal**: Initialize Core Data
**Deliverable**:
- Core Data model file
- Persistent container setup
- Context management
**Test**: Core Data initializes

### Task 25.2: Create Cached Workout Entity
**Goal**: Define Core Data workout entity
**Deliverable**:
- Workout entity with all fields
- Relationships to sets
**Test**: Entity created in model

### Task 25.3: Create Cached Exercise Entity
**Goal**: Define Core Data exercise entity
**Deliverable**:
- Exercise entity with all fields
**Test**: Entity created

### Task 25.4: Implement Cache Manager
**Goal**: Create caching utility
**Deliverable**:
- `CacheManager.swift` with save, fetch, delete methods
- Handles workouts and exercises
**Test**: Can save and retrieve from cache

### Task 25.5: Add Offline Support to Workout Service
**Goal**: Cache workouts locally
**Deliverable**:
- Save workouts to Core Data after fetch
- Return cached data when offline
**Test**: Works without network

### Task 25.6: Add Offline Support to Exercise Service
**Goal**: Cache exercises locally
**Deliverable**:
- Save exercises to Core Data
- Return cached data when offline
**Test**: Works without network

### Task 25.7: Implement Sync Manager
**Goal**: Sync local changes to backend
**Deliverable**:
- `SyncManager.swift` detects pending changes
- Uploads when network available
**Test**: Syncs local data

---

## Phase 26: Notifications

### Task 26.1: Setup Push Notification Backend
**Goal**: Configure APNs integration
**Deliverable**:
- APNs certificate/token setup
- Send notification endpoint
**Test**: Can send test notification

### Task 26.2: Create Device Token Table Schema
**Goal**: Store device tokens
**Deliverable**:
- Migration for device_tokens table
- Fields: user_id, token, device_type, created_at
**Test**: Table created

### Task 26.3: Create Register Device Endpoint
**Goal**: Implement POST /api/v1/notifications/register
**Deliverable**:
- Protected route
- Save device token for user
**Test**: Token saved

### Task 26.4: Create Workout Reminder Notification
**Goal**: Send notification before scheduled workout
**Deliverable**:
- Cron job or scheduled task
- Query upcoming workouts
- Send push notification 30 min before
**Test**: Notification sent at correct time

### Task 26.5: Setup iOS Notification Manager
**Goal**: Handle push notifications
**Deliverable**:
- `NotificationManager.swift` requests permission
- Registers device token
**Test**: Permission requested

### Task 26.6: Register Device Token with Backend
**Goal**: Send token to server
**Deliverable**:
- On token received, call register endpoint
**Test**: Token sent to backend

### Task 26.7: Handle Notification Tap
**Goal**: Navigate to workout on notification tap
**Deliverable**:
- Parse notification payload
- Navigate to correct screen
**Test**: Tap opens workout detail

---

## Phase 27: Error Handling and Validation

### Task 27.1: Create Global Error Handler Backend
**Goal**: Centralized error handling
**Deliverable**:
- Error middleware in Express
- Logs errors
- Returns consistent error format
**Test**: Errors return proper format

### Task 27.2: Add Request Validation Middleware
**Goal**: Validate all incoming requests
**Deliverable**:
- Validation middleware using library (Joi, express-validator)
- Apply to all endpoints
**Test**: Invalid requests return 400

### Task 27.3: Implement Rate Limiting
**Goal**: Prevent API abuse
**Deliverable**:
- Rate limiting middleware
- 100 requests per 15 minutes per user
**Test**: Exceeding limit returns 429

### Task 27.4: Add iOS Network Error Handling
**Goal**: Handle all network errors gracefully
**Deliverable**:
- Retry logic for failed requests
- User-friendly error messages
**Test**: Network failures handled

### Task 27.5: Add Form Validation iOS
**Goal**: Validate all user inputs
**Deliverable**:
- Input validators for email, password, numbers
- Show inline error messages
**Test**: Invalid inputs show errors

---

## Phase 28: Testing Backend

### Task 28.1: Setup Test Environment
**Goal**: Configure testing framework
**Deliverable**:
- Install Jest or Mocha
- Test database configuration
- Test scripts in package.json
**Test**: Test runner executes

### Task 28.2: Write Auth Endpoint Tests
**Goal**: Test authentication endpoints
**Deliverable**:
- Tests for register, login
- Valid and invalid cases
**Test**: All auth tests pass

### Task 28.3: Write Exercise Endpoint Tests
**Goal**: Test exercise CRUD
**Deliverable**:
- Tests for all exercise endpoints
- Authorization tests
**Test**: All exercise tests pass

### Task 28.4: Write Workout Endpoint Tests
**Goal**: Test workout endpoints
**Deliverable**:
- Tests for workout creation, completion
- Set management tests
**Test**: All workout tests pass

### Task 28.5: Write Integration Tests
**Goal**: Test complete workflows
**Deliverable**:
- Test full workout creation flow
- Test program start flow
**Test**: Integration tests pass

---

## Phase 29: Testing iOS

### Task 29.1: Setup iOS Testing
**Goal**: Configure XCTest
**Deliverable**:
- Test target in Xcode
- Test scheme configuration
**Test**: Tests run

### Task 29.2: Write Model Tests
**Goal**: Test data models
**Deliverable**:
- Tests for Codable conformance
- Encoding/decoding tests
**Test**: All model tests pass

### Task 29.3: Write View Model Tests
**Goal**: Test business logic
**Deliverable**:
- Tests for all view models
- Mock network calls
**Test**: All view model tests pass

### Task 29.4: Write UI Tests
**Goal**: Test user interface
**Deliverable**:
- UI tests for critical flows
- Login, workout creation, workout tracking
**Test**: UI tests pass

---

## Phase 30: Performance Optimization

### Task 30.1: Add Database Indexes Backend
**Goal**: Optimize database queries
**Deliverable**:
- Indexes on foreign keys
- Indexes on frequently queried fields
**Test**: Query performance improved

### Task 30.2: Implement Query Caching Backend
**Goal**: Cache frequent queries
**Deliverable**:
- Redis caching for exercises list
- Cache invalidation on updates
**Test**: Cached queries faster

### Task 30.3: Add Image Lazy Loading iOS
**Goal**: Load images on demand
**Deliverable**:
- AsyncImage for all remote images
- Placeholder images
**Test**: Images load progressively

### Task 30.4: Implement List Pagination iOS
**Goal**: Load items as user scrolls
**Deliverable**:
- Detect scroll position
- Load next page automatically
**Test**: Infinite scroll works

### Task 30.5: Optimize Video Compression iOS
**Goal**: Compress videos before upload
**Deliverable**:
- Compression utility
- Reduce file size to 720p
**Test**: Videos compress correctly

---

## Phase 31: Analytics and Monitoring

### Task 31.1: Setup Backend Logging
**Goal**: Implement logging system
**Deliverable**:
- Winston or Pino logger
- Log all requests and errors
- Write to file
**Test**: Logs generated

### Task 31.2: Add Performance Monitoring Backend
**Goal**: Track API performance
**Deliverable**:
- Monitor endpoint response times
- Log slow queries
**Test**: Performance data collected

### Task 31.3: Setup Crash Reporting iOS
**Goal**: Track app crashes
**Deliverable**:
- Integrate Firebase Crashlytics or Sentry
- Report crashes automatically
**Test**: Crashes reported

### Task 31.4: Add Analytics Events iOS
**Goal**: Track user behavior
**Deliverable**:
- Track screen views
- Track button taps on key features
**Test**: Events logged

---

## Phase 32: Security Hardening

### Task 32.1: Add SQL Injection Prevention Backend
**Goal**: Protect against SQL injection
**Deliverable**:
- Use parameterized queries everywhere
- Audit all database calls
**Test**: SQL injection attempts fail

### Task 32.2: Implement CORS Configuration Backend
**Goal**: Configure CORS properly
**Deliverable**:
- CORS middleware with whitelist
- Only allow iOS app origin
**Test**: CORS blocks unauthorized origins

### Task 32.3: Add API Key Validation iOS
**Goal**: Secure API communications
**Deliverable**:
- Add API key to all requests
- Validate on backend
**Test**: Requests without key rejected

### Task 32.4: Implement Certificate Pinning iOS
**Goal**: Prevent man-in-the-middle attacks
**Deliverable**:
- Pin backend SSL certificate
- Reject invalid certificates
**Test**: Certificate validation works

---

## Phase 33: Accessibility

### Task 33.1: Add VoiceOver Support iOS
**Goal**: Support screen readers
**Deliverable**:
- Accessibility labels on all interactive elements
- Accessibility hints where needed
**Test**: VoiceOver navigates app

### Task 33.2: Add Dynamic Type Support iOS
**Goal**: Support text size preferences
**Deliverable**:
- Use scalable fonts
- Test with large text sizes
**Test**: Text scales correctly

### Task 33.3: Add High Contrast Support iOS
**Goal**: Support high contrast mode
**Deliverable**:
- Check contrast ratios
- Provide high contrast colors
**Test**: Readable in high contrast

### Task 33.4: Add Keyboard Navigation iOS
**Goal**: Full keyboard support
**Deliverable**:
- Tab order for all forms
- Keyboard shortcuts for actions
**Test**: Can navigate with keyboard

---

## Phase 34: Internationalization

### Task 34.1: Setup Localization iOS
**Goal**: Prepare for multiple languages
**Deliverable**:
- Localizable.strings file
- All hardcoded strings extracted
**Test**: Strings load from file

### Task 34.2: Add Spanish Localization
**Goal**: Translate to Spanish
**Deliverable**:
- Spanish translations for all strings
**Test**: App displays in Spanish

### Task 34.3: Format Dates and Numbers for Locale iOS
**Goal**: Use locale-appropriate formats
**Deliverable**:
- Use locale-aware formatters
- Date, time, weight units respect locale
**Test**: Formats match locale

---

## Phase 35: App Store Preparation

### Task 35.1: Create App Icons
**Goal**: Design and export icons
**Deliverable**:
- Icon set for all sizes
- Add to asset catalog
**Test**: Icons display correctly

### Task 35.2: Create Launch Screen
**Goal**: Build launch screen
**Deliverable**:
- Launch screen storyboard or SwiftUI view
- Matches app branding
**Test**: Launch screen displays

### Task 35.3: Add Privacy Policy
**Goal**: Create privacy policy document
**Deliverable**:
- Privacy policy text
- Display in app and on website
**Test**: Policy accessible

### Task 35.4: Add Terms of Service
**Goal**: Create terms of service
**Deliverable**:
- Terms document
- Display in app
**Test**: Terms accessible

### Task 35.5: Create App Store Screenshots
**Goal**: Generate store screenshots
**Deliverable**:
- Screenshots for all required sizes
- Feature various app screens
**Test**: Screenshots exported

### Task 35.6: Write App Store Description
**Goal**: Create app description
**Deliverable**:
- Compelling app description
- Keywords for search
- What's new text
**Test**: Description written

### Task 35.7: Setup App Store Connect
**Goal**: Prepare app listing
**Deliverable**:
- App created in App Store Connect
- All metadata entered
**Test**: Listing ready

### Task 35.8: Create TestFlight Build
**Goal**: Upload beta build
**Deliverable**:
- Archive and upload app
- Enable TestFlight testing
**Test**: Build available in TestFlight

---

## Phase 36: Production Deployment

### Task 36.1: Setup Production Database
**Goal**: Configure production database
**Deliverable**:
- Managed PostgreSQL instance
- Backups enabled
- Connection pooling
**Test**: Production database accessible

### Task 36.2: Setup Production Server
**Goal**: Deploy backend to production
**Deliverable**:
- Server instance (EC2, Heroku, etc.)
- Environment variables configured
**Test**: Backend running in production

### Task 36.3: Configure CDN for Media
**Goal**: Setup CloudFront or similar
**Deliverable**:
- CDN configured
- Media URLs point to CDN
**Test**: Media loads from CDN

### Task 36.4: Setup SSL Certificate
**Goal**: Enable HTTPS
**Deliverable**:
- SSL certificate installed
- Force HTTPS redirect
**Test**: Site accessible via HTTPS

### Task 36.5: Configure Domain Name
**Goal**: Point domain to server
**Deliverable**:
- DNS records configured
- Domain points to production server
**Test**: API accessible via domain

### Task 36.6: Submit App to App Store
**Goal**: Submit for review
**Deliverable**:
- Final build uploaded
- Submitted for review
**Test**: App submitted

---

## Completion Checklist

Before marking the project complete, verify:
- [ ] All 36 phases completed
- [ ] All tests passing
- [ ] Backend deployed and running
- [ ] iOS app submitted to App Store
- [ ] Documentation updated
- [ ] No critical bugs remaining

**Total Tasks: 250+**

Each task is designed to be:
1. Small and focused on one problem
2. Independently testable
3. Completable by an LLM
4. In logical incremental order

Execute tasks sequentially. Do not skip or combine tasks.