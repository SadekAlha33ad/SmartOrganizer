# Smart Organizer

## Overview
Smart Organizer is a mobile application designed for students to organize their courses, lessons, and study materials. The app features user authentication, document management, and YouTube video search functionality for finding relevant educational content.

**Designed by Sadek Mohammed Al-Haddad**

## Current State
- **Version**: 1.0.0
- **Stack**: Expo React Native with React Navigation
- **Status**: MVP Complete

## Key Features
1. **User Authentication**: Email/username and password-based registration and login
2. **Course Management**: Create, view, and delete courses with custom colors
3. **Lesson Organization**: Add lessons to courses with document attachments
4. **Document Upload**: Upload and organize lecture notes/materials per lesson
5. **YouTube Search**: Search for lesson-related video tutorials
6. **Profile Management**: View account stats and sign out

## Project Architecture

### Directory Structure
```
├── App.tsx                    # Root component with providers
├── assets/images/             # App icons and images
├── components/                # Reusable UI components
│   ├── Button.tsx
│   ├── Card.tsx
│   ├── ErrorBoundary.tsx
│   ├── ErrorFallback.tsx
│   ├── HeaderTitle.tsx
│   ├── ScreenFlatList.tsx
│   ├── ScreenKeyboardAwareScrollView.tsx
│   ├── ScreenScrollView.tsx
│   ├── Spacer.tsx
│   ├── ThemedText.tsx
│   └── ThemedView.tsx
├── constants/
│   └── theme.ts               # Design tokens (colors, spacing, typography)
├── contexts/
│   └── AuthContext.tsx        # Authentication state management
├── hooks/
│   ├── useColorScheme.ts
│   ├── useScreenInsets.ts
│   └── useTheme.ts
├── navigation/
│   ├── CoursesStackNavigator.tsx
│   ├── MainTabNavigator.tsx
│   ├── ProfileStackNavigator.tsx
│   ├── SearchStackNavigator.tsx
│   └── screenOptions.ts
├── screens/
│   ├── AddCourseScreen.tsx
│   ├── AddLessonScreen.tsx
│   ├── AuthScreen.tsx
│   ├── CourseDetailScreen.tsx
│   ├── CoursesScreen.tsx
│   ├── LessonDetailScreen.tsx
│   ├── ProfileScreen.tsx
│   └── SearchScreen.tsx
├── types/
│   └── index.ts               # TypeScript type definitions
└── utils/
    ├── storage.ts             # AsyncStorage data operations
    └── youtube.ts             # YouTube API utilities
```

### Data Storage
- Uses AsyncStorage for local data persistence
- Data is stored with user ID scoping for multi-user support
- Storage keys:
  - `@smart_organizer_auth`: Current authenticated user
  - `@smart_organizer_users`: Registered users
  - `@smart_organizer_courses`: All courses
  - `@smart_organizer_lessons`: All lessons
  - `@smart_organizer_documents`: All documents

### Navigation Structure
- Bottom tab navigation with 3 tabs:
  1. **My Courses**: Course list → Course detail → Lesson detail
  2. **Search**: YouTube video search
  3. **Profile**: User settings and logout

## Design System
- **Primary Color**: #2563EB (Deep Blue)
- **Secondary Color**: #14B8A6 (Teal)
- **Accent Colors**: Purple, Orange, Green, Pink
- **Typography**: System fonts with defined scale
- **Spacing**: 4, 8, 12, 16, 20, 24, 32, 40, 48
- **Border Radius**: 8, 12, 18, 24, 30, 40, 50

## Recent Changes
- Initial MVP implementation (December 2025)
- User authentication with local storage
- Course and lesson management
- Document upload functionality
- YouTube search integration
- Profile screen with stats

## User Preferences
- App should display "Design by Sadek Mohammed Al-Haddad" on main screen and profile
- iOS-style liquid glass design aesthetic
- Clean, student-friendly interface

## Environment Variables
- `EXPO_PUBLIC_YOUTUBE_API_KEY`: YouTube Data API key for video search (optional, falls back to mock data)

## Development Notes
- Run with `npm run dev` to start Expo development server
- Test on physical device using Expo Go app
- Web version available but native features may differ
