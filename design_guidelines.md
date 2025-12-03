# Smart Organizer - Design Guidelines

## Authentication & User Flow

**Authentication Required**: Yes - Email/username and password authentication with backend database persistence.

### Authentication Screens
- **Welcome/Splash Screen**: Display "Smart Organizer" as primary title with "Design by Sadek Mohammed Al-Haddad" as subtitle directly underneath in lighter, smaller typography
- **Sign Up Screen**: Email/username field, password field, confirm password field, terms checkbox, and prominent "Create Account" button
- **Login Screen**: Email/username field, password field, "Forgot Password?" link, and "Sign In" button
- **Password Reset Flow**: Email entry screen with verification code input for password recovery

## Navigation Architecture

**Root Navigation**: Tab Bar (4 tabs)
- **Tab 1 - My Courses**: Home view showing all courses
- **Tab 2 - Search**: YouTube video search for lessons
- **Tab 3 - Upload**: Floating action button for quick document upload
- **Tab 4 - Profile**: User settings and account management

Each tab uses stack navigation for detail views and nested screens.

## Screen Specifications

### 1. My Courses Screen (Home)
- **Header**: 
  - Transparent background
  - Title: "Smart Organizer" with subtitle "Design by Sadek Mohammed Al-Haddad" (only on this main screen)
  - Right button: "+" icon to add new course
- **Layout**: 
  - Scrollable vertical list of course cards
  - Empty state with illustration and "Add your first course" message
  - Safe area insets: top = headerHeight + Spacing.xl, bottom = tabBarHeight + Spacing.xl
- **Components**: Course cards showing course name, lesson count, and quick action icons

### 2. Course Detail Screen
- **Header**: 
  - Default navigation with back button
  - Course name as title
  - Right button: "+" icon to add lesson
- **Layout**: 
  - Scrollable list of lessons organized in a clean hierarchy
  - Empty state: "No lessons yet. Add your first lesson."
  - Safe area insets: top = Spacing.xl, bottom = tabBarHeight + Spacing.xl
- **Components**: Lesson cards with lesson name, attached document count, and chevron for navigation

### 3. Lesson Detail Screen
- **Header**: 
  - Default navigation with back button
  - Lesson name as title
  - Right button: Upload icon to add documents
- **Layout**: 
  - Scrollable form/list showing uploaded documents and materials
  - Document items are tappable to open preview
  - Safe area insets: top = Spacing.xl, bottom = tabBarHeight + Spacing.xl
- **Components**: 
  - Document cards with file icon, filename, file size, and upload date
  - Google Drive sync status indicator
  - Tap-to-open interaction with visual feedback

### 4. Search Screen
- **Header**: 
  - Transparent background
  - Search bar integrated into header (always visible)
  - No title, search is the primary function
- **Layout**: 
  - Search bar at top
  - Scrollable list of YouTube video results below
  - Safe area insets: top = headerHeight + Spacing.xl, bottom = tabBarHeight + Spacing.xl
- **Components**: 
  - Search input with lesson name entry
  - YouTube video cards showing thumbnail, title, channel name, duration
  - Tappable cards that open video in browser or YouTube app

### 5. Profile Screen
- **Header**: 
  - Transparent background
  - Title: "Profile"
  - Right button: Settings gear icon
- **Layout**: 
  - Scrollable content
  - Profile section at top with user info
  - Settings and preferences below
  - Logout button at bottom
  - Safe area insets: top = headerHeight + Spacing.xl, bottom = tabBarHeight + Spacing.xl
- **Components**:
  - User avatar (customizable, generate 3 preset student-themed avatars)
  - Display name field (editable)
  - Google Drive connection status
  - Theme toggle (light/dark mode)
  - Logout button (with confirmation alert)
  - Delete account (nested under Settings > Account > Delete with double confirmation)

### 6. Add Course Modal
- **Type**: Native modal screen
- **Header**: 
  - Title: "New Course"
  - Left button: "Cancel"
  - Right button: "Save"
- **Layout**: 
  - Form with course name input field
  - Optional course code field
  - Color picker for course categorization
  - Safe area insets: top = insets.top + Spacing.xl, bottom = insets.bottom + Spacing.xl

### 7. Add Lesson Modal
- **Type**: Native modal screen
- **Header**: 
  - Title: "New Lesson"
  - Left button: "Cancel"
  - Right button: "Save"
- **Layout**: 
  - Form with lesson name input
  - Optional lesson date picker
  - Safe area insets: top = insets.top + Spacing.xl, bottom = insets.bottom + Spacing.xl

### 8. Document Preview Screen
- **Header**: 
  - Default navigation with back button
  - Document name as title
  - Right button: Share icon
- **Layout**: 
  - Full-screen document viewer
  - Scrollable/zoomable depending on document type
  - Safe area insets: top = Spacing.xl, bottom = Spacing.xl

## Design System

### Color Palette
- **Primary**: Deep blue (#2563EB) - academic, trustworthy
- **Secondary**: Teal (#14B8A6) - energetic, organized
- **Background**: 
  - Light mode: #F8FAFC
  - Dark mode: #0F172A
- **Surface**: 
  - Light mode: #FFFFFF
  - Dark mode: #1E293B
- **Text Primary**: 
  - Light mode: #0F172A
  - Dark mode: #F8FAFC
- **Text Secondary**: 
  - Light mode: #64748B
  - Dark mode: #94A3B8
- **Accent Colors**: For course categorization (purple, orange, green, pink)
- **Error**: #EF4444
- **Success**: #10B981

### Typography
- **App Title**: 24pt, Bold
- **Subtitle (Designer Credit)**: 12pt, Regular, Secondary color
- **Screen Headers**: 20pt, Semibold
- **Body Text**: 16pt, Regular
- **Card Titles**: 18pt, Semibold
- **Metadata**: 14pt, Regular, Secondary color
- **Button Text**: 16pt, Semibold

### Visual Design
- **Cards**: 
  - 12pt corner radius
  - Light background with subtle 1pt border
  - NO drop shadow for standard cards
  - Pressed state: slight scale (0.98) and opacity (0.8)
- **Floating Upload Button (Tab 3)**:
  - Large circular FAB in tab center
  - Primary color background
  - Upload icon in white
  - Drop shadow specs: shadowOffset {width: 0, height: 2}, shadowOpacity: 0.10, shadowRadius: 2
- **Icons**: Use Feather icons from @expo/vector-icons
  - Course: BookOpen
  - Lesson: FileText
  - Upload: Upload
  - Search: Search
  - Profile: User
  - Settings: Settings
  - Add: Plus
  - Document: File
- **Document Type Icons**: Different icons for PDF, DOCX, images, etc.

### Interactive Elements
- All touchable elements have visual feedback
- Cards: Press scale animation (0.98)
- Buttons: Press opacity (0.7)
- Tab bar icons: Scale slightly on press
- Search bar: Focus state with primary color border
- Form inputs: Border color change on focus

### Spacing
- **xl**: 24pt
- **lg**: 20pt
- **md**: 16pt
- **sm**: 12pt
- **xs**: 8pt

## Critical Assets

Generate the following assets:
1. **Student Avatar Set** (3 variants):
   - Academic-themed avatar 1: Graduate cap style
   - Academic-themed avatar 2: Books/learning style
   - Academic-themed avatar 3: Modern student style
   - Style: Flat illustration, friendly, professional
2. **Empty State Illustrations**:
   - No courses: Open book with stars
   - No lessons: Notepad with pencil
   - No search results: Magnifying glass
   - Style: Simple line art with primary color accents
3. **App Icon**: 
   - Organized folders/books motif
   - Primary color gradient background
   - Modern, clean design

## Accessibility
- All interactive elements minimum 44x44pt touch target
- High contrast ratios (WCAG AA compliant)
- VoiceOver labels for all UI elements
- Screen reader announces document upload success
- Dynamic type support for text scaling
- Haptic feedback on important actions (document upload complete, course created)