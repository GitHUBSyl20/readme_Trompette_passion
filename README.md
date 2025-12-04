# Trumpet Trove Explorer

## 📖 Introduction

### Context and Objective

**Trumpet Trove Explorer** is a comprehensive digital platform designed for trumpet music enthusiasts, professionals, students, and educators. The application serves as a centralized database and exploration tool for trumpet recordings across all musical styles and formats.

The platform addresses a critical need in the trumpet community: the lack of a unified, searchable repository of trumpet albums, tracks, artists, and recordings. Traditional music databases often lack the specialized metadata and filtering capabilities needed by trumpet players to discover recordings by specific composers, styles, periods, or performers.

### Interest and Value Proposition

- **For Musicians**: Discover new repertoire, explore different interpretations, and access detailed metadata about recordings
- **For Students**: Educational resource with historical context, composer information, and style classifications
- **For Educators**: Teaching tool to recommend recordings and explore the trumpet repertoire
- **For Collectors**: Comprehensive cataloging system with support for multiple formats (CD, vinyl, digital)
- **For Researchers**: Rich metadata including recording dates, labels, conductors, orchestras, and detailed track information

The application combines the power of modern web technologies with mobile-first design, enabling users to access this rich database from any device, whether during practice sessions, lessons, or research.

---

## 🏗️ Global Architecture

### Architecture Overview

The application follows a **modern full-stack architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Layer (React)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Web App    │  │  Mobile App  │  │  PWA Support │      │
│  │  (Vite/React)│  │ (Capacitor)  │  │              │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              API Layer (Express.js Proxy)                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  CloudConvert Integration (Audio Processing)          │   │
│  │  Deezer API Proxy                                    │   │
│  │  Supabase Server Client                              │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│           Backend Services (Supabase)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  PostgreSQL  │  │   Auth/RLS    │  │   Storage    │      │
│  │   Database   │  │   Security    │  │   (Files)    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

#### Frontend
- **Framework**: React 18.3+ with TypeScript
- **Build Tool**: Vite 5.4+
- **UI Library**: Radix UI components with custom styling
- **Styling**: Tailwind CSS 3.4+ with custom design system
- **State Management**: React Query (TanStack Query) for server state
- **Routing**: React Router DOM 6.30+
- **Internationalization**: Lingui (i18n) with support for French and English
- **Animations**: Framer Motion 12.23+
- **Form Management**: React Hook Form with Zod validation

#### Mobile
- **Framework**: Capacitor 7.4+ (iOS & Android)
- **Native Plugins**: 
  - App lifecycle management
  - Haptics feedback
  - Keyboard handling
  - Status bar control
  - Splash screen

#### Backend
- **Database**: PostgreSQL (via Supabase)
- **Backend-as-a-Service**: Supabase
  - Authentication (email/password)
  - Row Level Security (RLS)
  - Real-time subscriptions
  - File storage
- **API Proxy**: Express.js (Node.js)
  - CloudConvert integration for audio processing
  - Deezer API proxy
  - Webhook handling

#### External Services
- **Audio Processing**: CloudConvert API
- **Music Metadata**: Deezer API
- **File Storage**: Supabase Storage buckets
  - `cover-images`: Album cover images
  - `track-audio`: Audio files for tracks

#### Development Tools
- **Testing**: 
  - Vitest (unit/integration tests)
  - React Testing Library (component tests)
  - Playwright (E2E tests)
  - Maestro (mobile E2E tests)
- **Linting**: ESLint 9.24+
- **Type Safety**: TypeScript 5.8+

---

## 📊 Data Schema

### Core Tables

#### `Disques` (Albums)
Primary table storing album information.

**Key Fields:**
- `ID` (UUID, Primary Key)
- `title` (TEXT) - Album title
- `composer` (TEXT) - Primary composer name
- `composer_display` (TEXT) - Formatted composer name (Lastname, Firstname)
- `soloist` (TEXT) - Lead trumpet player
- `soloist_display` (TEXT) - Formatted soloist name
- `other_interpreters` (TEXT[]) - Array of additional performers
- `orchestra_name` (TEXT) - Orchestra name
- `orchestra_name_display` (TEXT) - Formatted orchestra name
- `conductor` (TEXT) - Conductor name
- `conductor_display` (TEXT) - Formatted conductor name
- `release_date` (TEXT) - Full release date (YYYY-MM-DD)
- `release_year`, `release_month`, `release_day` (INTEGER) - Partial date components
- `recording_date` (TEXT) - Recording date (YYYY-MM-DD)
- `recording_year`, `recording_month`, `recording_day` (INTEGER) - Partial recording date
- `duration` (INTEGER) - Total duration in seconds
- `recordings_text` (TEXT) - Description of the recording
- `comments` (TEXT) - Additional notes
- `cover_image_url` (TEXT) - Primary cover image URL
- `cover_image_urls` (TEXT[]) - Array of cover image URLs (carousel)
- `identification_code` (TEXT) - UPC/EAN/ISRC code
- `support` (TEXT) - Media format (CD, Vinyl, Digital, etc.)
- `editor` (TEXT) - Sheet music editor
- `publisher` (TEXT) - Album publisher/distributor
- `productor` (TEXT) - Producer information
- `instruments` (TEXT) - Primary instrument
- `style` (TEXT) - Musical style/genre
- `label` (TEXT) - Record label
- `collections` (TEXT[]) - Collection references
- `reedition` (BOOLEAN) - Whether this is a re-edition
- `copyright` (TEXT) - Copyright information
- `created_at`, `updated_at` (TIMESTAMP) - Audit fields

**Indexes:**
- Primary key on `ID`
- Indexes on `release_date`, `recording_date`, `style`, `label`, `support`
- Full-text search indexes on `title`, `composer`, `soloist`

#### `Tracks`
Individual tracks on albums.

**Key Fields:**
- `id` (UUID, Primary Key)
- `disque_id` (UUID, Foreign Key → `Disques.ID`, nullable) - Parent album
- `title` (TEXT) - Track title
- `duration` (INTEGER) - Track duration in seconds
- `track_number` (INTEGER) - Position on album
- `audio_url` (TEXT) - URL to full audio file
- `audio_snippet_url` (TEXT) - URL to audio preview/snippet
- `composer` (TEXT) - Track-specific composer
- `artiste_1`, `artiste_2` (TEXT) - Track-specific artists (supports 2 artists)
- `instrument_1`, `instrument_2` (TEXT) - Track-specific instruments (supports 2 instruments)
- `side` (TEXT) - Vinyl/cassette side (Face A/B/C/D)
- `comments` (TEXT) - Additional notes (e.g., cadence author)
- `created_at`, `updated_at` (TIMESTAMP) - Audit fields

**Indexes:**
- Primary key on `id`
- Foreign key index on `disque_id`
- Indexes on `artiste_1`, `artiste_2`, `instrument_1`, `instrument_2` for filtering

**Relationships:**
- Many-to-One with `Disques` (CASCADE delete)

#### `Composers`
Composer information and metadata.

**Key Fields:**
- `id` (UUID, Primary Key)
- `name` (TEXT) - Composer name (standardized format)
- `birth_year`, `death_year` (INTEGER) - Life dates
- `period` (TEXT) - Historical period
- `primary_style` (TEXT) - Main musical style
- `secondary_styles` (TEXT[]) - Additional styles
- `description` (TEXT) - Biography/description
- `created_at`, `updated_at` (TIMESTAMP) - Audit fields

#### `profiles`
User profile information (extends Supabase Auth).

**Key Fields:**
- `id` (UUID, Primary Key, Foreign Key → `auth.users`)
- `email` (TEXT) - User email
- `name`, `surname` (TEXT) - User name
- `role` (TEXT) - User role: `admin` or `user`
- `created_at`, `updated_at` (TIMESTAMP) - Audit fields

#### `favorites`
User favorite albums (junction table).

**Key Fields:**
- `id` (UUID, Primary Key)
- `user_id` (UUID, Foreign Key → `profiles.id`)
- `album_id` (UUID, Foreign Key → `Disques.ID`)
- `created_at` (TIMESTAMP)

**Indexes:**
- Composite index on `(user_id, album_id)` for uniqueness
- Index on `user_id` for user favorites queries
- Index on `album_id` for album popularity queries

#### `comments`
User comments on albums.

**Key Fields:**
- `id` (SERIAL, Primary Key)
- `user_id` (UUID, Foreign Key → `profiles.id`)
- `content` (TEXT) - Comment text
- `created_at` (TIMESTAMP)

#### Reference Tables

- `classical_labels`: Record labels with country and description
- `classical_music_styles`: Musical styles with period and trumpet use information
- `music_publishers`: Music publishers with country and description

### Database Functions

#### `create_album_with_tracks(album_data JSONB, tracks_data JSONB)`
Creates an album and its tracks in a single transaction. Returns JSON with `album_id` and `success` status.

#### `delete_orphaned_tracks(p_album_id UUID, p_keep_track_ids UUID[])`
Deletes tracks that are no longer associated with an album after an update operation.

#### `standardize_person_name(name_input TEXT)`
Standardizes person names to "Lastname, Firstname" format.

#### `convert_composer_name_to_lastname_firstname(name_input TEXT)`
Converts composer names to standardized format.

#### `update_field_value_globally(field_name TEXT, new_value TEXT, old_value TEXT)`
Updates a field value across all records (admin utility function).

### Row Level Security (RLS)

All tables have RLS enabled with the following policies:

**Public Read Access:**
- `Disques`: All users can read
- `Tracks`: All users can read
- `Composers`: All users can read
- Reference tables: All users can read

**Authenticated Write Access:**
- `Tracks`: Authenticated users can create/update/delete
- `favorites`: Authenticated users can manage their own favorites
- `comments`: Authenticated users can create comments

**Admin-Only Access:**
- `Disques`: Only admins can create/update/delete albums
- `profiles`: Only admins can update user roles

---

## 💻 Technical Implementation

### Frontend Architecture

#### Component Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/             # Base UI components (Radix UI wrappers)
│   ├── album/          # Album-related components
│   ├── album-detail/   # Album detail page components
│   ├── admin-album/    # Admin album management components
│   ├── search-filters/ # Search and filter components
│   └── mobile/         # Mobile-specific components
├── pages/              # Route-level page components
├── hooks/              # Custom React hooks
├── services/           # API service layers
├── contexts/           # React contexts (Auth, Audio, I18n)
├── utils/              # Utility functions
├── types/              # TypeScript type definitions
└── integrations/       # Third-party integrations
    └── supabase/       # Supabase client and types
```

#### State Management

- **Server State**: React Query for all Supabase data fetching
  - Automatic caching and refetching
  - Optimistic updates for mutations
  - Error handling and retry logic
- **Client State**: React Context API
  - `AuthContext`: User authentication state
  - `AudioContext`: Global audio player state
  - `I18nProvider`: Internationalization state
- **Form State**: React Hook Form with Zod validation
  - Type-safe form validation
  - Field-level error handling
  - Optimized re-renders

#### Routing

React Router DOM with protected routes:
- Public routes: `/`, `/browse`, `/about`, `/login`, `/register`
- User routes: `/profile` (requires authentication)
- Admin routes: `/admin/album` (requires admin role)
- Dynamic routes: `/player/:id`, `/player/:playerId/album/:albumId`

#### Internationalization

Lingui (i18n) implementation:
- Supported languages: French (default), English
- Message extraction and compilation
- Dynamic locale switching
- Browser locale detection
- Persistent locale preference (localStorage)

### Backend Architecture

#### Supabase Integration

**Client Configuration:**
- Type-safe Supabase client with generated TypeScript types
- Automatic type inference from database schema
- Row Level Security (RLS) enforcement
- Real-time subscriptions support

**Service Layer:**
- `supabaseService.ts`: Main data access layer
  - Album CRUD operations
  - Track management
  - Search and filtering
  - Pagination support
  - Rate limiting
- `serverSupabaseService.ts`: Server-side operations
  - Signed URL generation for private files
  - Admin operations
- `deezerService.ts`: Deezer API integration
  - Album search
  - Track metadata
  - Audio preview URLs

#### Express.js API Server

**Endpoints:**
- `POST /api/track-audio-trim`: Create CloudConvert job for audio trimming
- `POST /api/cloudconvert/webhook`: Handle CloudConvert webhook notifications
- `GET /api/check-job-status`: Check CloudConvert job status

**Features:**
- CORS enabled for cross-origin requests
- Environment variable validation
- Error handling with detailed messages
- File upload to Supabase Storage
- Automatic track metadata updates

#### CloudConvert Integration

Audio processing workflow:
1. User uploads audio file to Supabase Storage
2. Frontend requests audio trim via Express API
3. API creates CloudConvert job with trim parameters
4. CloudConvert processes audio asynchronously
5. Webhook notifies API when processing completes
6. API downloads trimmed audio and uploads to Storage
7. Track metadata updated with new audio URL

### Mobile Implementation (Capacitor)

#### Platform Support

- **iOS**: Native iOS app with Xcode project
- **Android**: Native Android app with Gradle build

#### Capacitor Plugins

- **App**: Lifecycle management, URL handling
- **Haptics**: Tactile feedback for user interactions
- **Keyboard**: Keyboard behavior and resize handling
- **Status Bar**: Status bar styling and visibility
- **Splash Screen**: Custom splash screen configuration

#### Mobile-Specific Features

- **Bottom Navigation**: Thumb-friendly navigation bar (mobile only)
- **Mini Player**: Persistent audio player at bottom of screen
- **Filter Sheet**: Mobile-optimized filter interface (bottom sheet)
- **Safe Areas**: iOS safe area support for notched devices
- **Responsive Layout**: Mobile-first design with desktop enhancements

#### Build Process

1. Web build: `npm run build` (creates `dist/` directory)
2. Capacitor sync: `npx cap sync` (copies web assets to native projects)
3. Native build: Open in Xcode/Android Studio or use CLI

---

## 🧪 Test Coverage

### Testing Strategy

The application employs a **multi-layered testing approach**:

1. **Unit Tests** (Vitest): Fast, isolated tests for utilities and hooks
2. **Component Tests** (React Testing Library): Component rendering and interactions
3. **Integration Tests** (Vitest): Service layer and data flow
4. **E2E Tests** (Playwright): Full user workflows in real browsers
5. **Mobile E2E Tests** (Maestro): Native mobile app testing

### Test Organization

Tests are organized into logical groups for efficient execution:

#### Test Groups

1. **Utils & Services** (`test:group:utils`)
   - Utility functions (validation, formatting, dates)
   - Service layer tests (Supabase, Deezer)
   - Type definitions

2. **UI Components** (`test:group:ui`)
   - Base UI components (Button, Input, Select)
   - Layout components
   - Skeleton loaders

3. **Hooks** (`test:group:hooks`)
   - Custom React hooks
   - Admin album hooks
   - Album detail hooks

4. **Search & Filters** (`test:group:phase2`)
   - Search functionality
   - Filter components
   - Browse page

5. **Admin Forms** (`test:group:admin:forms`)
   - Album creation/editing forms
   - Form validation
   - Preview components

6. **Admin Uploads** (`test:group:admin:uploads`)
   - Cover image upload
   - Track audio upload
   - Track list management

7. **Album Detail** (`test:group:album-detail`)
   - Desktop and mobile layouts
   - Component rendering
   - User interactions

8. **Pages** (`test:group:pages`)
   - Main pages (Browse, Index, About)
   - Detail pages (Album, Player, Profile)
   - Auth pages (Login, Register)

9. **Auth & Security** (`test:group:pages:auth`)
   - Authentication context
   - Protected routes
   - Error boundaries
   - Favorite functionality

10. **Mobile Components** (`test:group:mobile`)
    - Mobile-specific components
    - Bottom navigation
    - Filter sheet

### E2E Testing (Playwright)

**Configuration:**
- Multiple browser support: Chromium, Chrome, Firefox, WebKit, Edge
- Parallel execution
- Automatic dev server startup
- Screenshot on failure
- Trace on retry

**Test Coverage:**
- User authentication flows
- Album browsing and search
- Album detail page interactions
- Admin album creation/editing
- Mobile responsive behavior
- Audio player functionality

**Execution:**
```bash
npm run test:e2e          # Run all E2E tests
npm run test:e2e:ui       # Run with Playwright UI
npm run test:e2e:headed   # Run in headed mode
npm run test:e2e:debug    # Debug mode
```

### Mobile Testing (Maestro)

**Configuration:**
- YAML-based test definitions
- iOS and Android support
- Native app interactions

**Test Coverage:**
- Mobile navigation flows
- Touch interactions
- Native component behavior

**Execution:**
```bash
npm run test:maestro:ios       # Run iOS tests
npm run test:maestro:studio    # Open Maestro Studio
```

### Test Coverage Metrics

- **Unit Tests**: ~100+ tests covering utilities, hooks, and services
- **Component Tests**: ~60+ tests for UI components
- **E2E Tests**: ~26+ tests for critical user flows
- **Mobile Tests**: Coverage for mobile-specific features

### Continuous Integration

GitHub Actions workflow:
- Runs all test groups on push/PR
- E2E tests in CI environment
- Test result reporting
- Coverage reporting (optional)

---

## 🎯 Functionalities

### Public Features

#### Album Browsing
- **Grid/List View**: Toggle between grid and list display modes
- **Advanced Search**: Full-text search across albums, composers, artists
- **Multi-Filter System**:
  - Record label filtering
  - Musical style filtering
  - Media format (CD, Vinyl, Digital)
  - Instrument filtering
  - Date range (release year, recording year)
- **Pagination**: Efficient loading of large result sets
- **Sorting**: Sort by title, release date, recording date

#### Album Detail Page
- **Comprehensive Metadata**:
  - Album title, composer, soloist
  - Orchestra and conductor information
  - Release and recording dates
  - Label, publisher, producer
  - Media format and identification codes
- **Cover Image Carousel**: Multiple cover images with navigation
- **Track Listing**:
  - Track titles with durations
  - Track-specific composers
  - Track-specific artists (up to 2 per track)
  - Track-specific instruments (up to 2 per track)
  - Audio playback for tracks (when available)
- **Tabbed Interface** (mobile):
  - "Infos": Album metadata
  - "Pistes": Track listing
  - "Détails": Additional information
- **Deezer Integration**: Audio previews via Deezer API
- **Comments Section**: User comments and discussions

#### Artist/Player Detail Page
- Artist biography and information
- Associated albums list
- Discography navigation

#### Search and Discovery
- **Autocomplete**: Real-time suggestions for composers, artists, labels
- **Debounced Search**: Optimized search performance
- **URL Sharing**: Shareable search URLs with filter parameters
- **Search History**: (Future) User search history

### Authenticated User Features

#### User Profile
- Profile information management
- Favorite albums collection
- Personal comments and contributions
- Account settings

#### Favorites System
- Add/remove albums from favorites
- Favorites list with quick access
- Favorites counter on album cards

#### Comments
- Add comments on albums
- Edit own comments
- Community discussions

### Admin Features

#### Album Management
- **Create Album**: Comprehensive album creation form
  - All metadata fields
  - Multiple cover image upload
  - Track creation and management
  - Audio file upload per track
- **Edit Album**: Full editing capabilities
  - In-place editing mode
  - Track reordering
  - Track deletion
  - Metadata updates
- **Cover Image Management**:
  - Multiple image upload
  - Image cropping and preview
  - Image reordering
  - Primary image selection
- **Track Management**:
  - Add/remove tracks
  - Track metadata editing
  - Audio file upload
  - Audio trimming via CloudConvert
  - Track-specific artist/instrument assignment
- **Bulk Operations**:
  - Global field updates
  - Name standardization
  - Data migration utilities

#### Audio Processing
- **Audio Upload**: Upload audio files to Supabase Storage
- **Audio Trimming**: Create audio snippets using CloudConvert
  - Specify start time and duration
  - Automatic processing via webhook
  - Progress tracking
- **Audio Preview**: Preview audio before publishing

#### Data Quality
- **Name Standardization**: Automatic composer/artist name formatting
- **Duplicate Detection**: (Future) Identify duplicate albums
- **Data Validation**: Comprehensive validation rules

### Mobile-Specific Features

#### Bottom Navigation
- Quick access to main sections
- Thumb-friendly placement
- Active state indicators
- iOS safe area support

#### Mini Audio Player
- Persistent player at bottom of screen
- Collapsed/expanded states
- Play/pause controls
- Track navigation (next/previous)
- Progress bar
- Album cover display
- Navigation to album detail

#### Mobile-Optimized UI
- Touch-friendly tap targets
- Swipe gestures
- Bottom sheet modals
- Responsive grid layouts
- Mobile-specific filter interface

### Internationalization

- **Languages**: French (default), English
- **Dynamic Switching**: Change language without page reload
- **Persistent Preference**: Language saved in localStorage
- **Browser Detection**: Automatic locale detection
- **Complete Coverage**: All UI text translated

### Performance Optimizations

- **Code Splitting**: Route-based code splitting
- **Image Optimization**: Lazy loading, responsive images
- **Query Caching**: React Query caching strategy
- **Debounced Search**: Reduced API calls
- **Pagination**: Efficient data loading
- **Indexed Queries**: Database indexes for fast searches

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm
- Supabase account and project
- (Optional) CloudConvert API key for audio processing
- (Optional) Deezer API key for music metadata

### Installation

1. Clone the repository
2. Install dependencies: `npm install`
3. Set up environment variables (see `.env.example`)
4. Run database migrations in Supabase SQL Editor
5. Start development server: `npm run dev`

### Development

- **Web**: `npm run dev` (runs on http://localhost:8080)
- **API Server**: `npm run api` (runs on http://localhost:4000)
- **Tests**: `npm run test` (watch mode) or `npm run test:run` (single run)
- **E2E Tests**: `npm run test:e2e`

### Building

- **Web Build**: `npm run build` (outputs to `dist/`)
- **Mobile Sync**: `npm run cap:sync` (syncs web build to native projects)
- **iOS**: `npm run cap:ios` (opens in Xcode)
- **Android**: `npm run cap:android` (opens in Android Studio)

---

## 📝 License

[Specify your license here]

---

## 🤝 Contributing

[Contributing guidelines if applicable]

---

## 📧 Contact

[Contact information]
