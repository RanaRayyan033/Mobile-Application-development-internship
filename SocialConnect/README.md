# Social Connect

A minimal social media app built with React Native as part of the DevelopersHub Corporation Mobile App Development internship. Users can sign up, build a profile, post text/image updates, like and comment on posts, and get notified when someone interacts with their content — all with live UI updates and no manual refreshing.

This README covers what the app does, the tech stack decisions behind it, and how to run it locally.

## Features

**Week 1 — Core Setup**
- Sign Up, Login, and Forgot Password screens with Formik + Yup validation
- Stack and Tab navigation (Home, Profile, Settings)
- Profile creation/edit with name, bio, and profile picture (via `react-native-image-picker`)

**Week 2 — Main App Features**
- Post feed with text + optional image posts, rendered in a scrollable `FlatList` with timestamps
- Like / unlike posts, with a slide-up modal for comments
- Tap a poster's name to view their profile
- Global app state (auth, posts, likes, comments) via React Context

**Week 3 — Advanced Features & Polish**
- Local push notifications when someone likes or comments on your post
- Real-time UI updates across screens when a like/comment/post happens — no pull-to-refresh needed
- Animated like button (spring scale) and animated feed entries via Reanimated
- Responsive sizing helpers for different device/screen sizes
- App-wide error boundary and tidied-up navigation/performance

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | React Native (bare CLI, not Expo) |
| Navigation | React Navigation (native-stack + bottom-tabs) |
| Forms/Validation | Formik + Yup |
| State Management | React Context API |
| Local Data | AsyncStorage (mock backend) |
| Notifications | Notifee |
| Real-time Updates | Custom in-app event bus |
| Animations | react-native-reanimated |
| Responsive UI | react-native-responsive-dimensions |

### Why Context API instead of Redux Toolkit

The task allowed either Redux Toolkit or Context API, and Context API was the better fit here. The app's shared state — current user, posts, likes, comments — all lives in one place and is read/written by a fairly small set of screens. Redux Toolkit earns its overhead on apps with many independent slices of state, middleware needs (e.g. complex async pipelines, undo/redo, caching layers), or large teams that need strict, enforced patterns. None of that applies at this scale. A single `AuthContext` provider with `useCallback`-wrapped actions gives the same predictable, centralized state with far less boilerplate, and it's easier to follow end-to-end for anyone reviewing the code.

### Why Notifee instead of expo-notifications / Firebase Cloud Messaging

The task suggested `expo-notifications` or Firebase Cloud Messaging (FCM). This project uses the bare React Native CLI (not Expo), so `expo-notifications` isn't a natural fit without pulling in Expo modules. FCM, meanwhile, is built for *push* notifications sent from a real backend server — but this app's backend is a local mock running on AsyncStorage, with no server to send a push from.

Notifee was used instead because it covers exactly what's needed here: rich local notifications (custom channels, sounds, press actions) fired directly from the device when a like or comment happens. The trigger point is intentionally isolated in `src/utils/notificationService.js`, so if this app were connected to a real backend later, swapping in an FCM background handler would only mean changing what *calls* that function — not the screens themselves.

### Why a custom event bus instead of Socket.io / Firebase Realtime Database

Socket.io and Firebase Realtime Database both require a live server to maintain an open connection to. Since this app's data layer is a local AsyncStorage mock rather than a deployed backend, there's no server for either tool to connect to.

`src/utils/realtimeBus.js` is a small publish/subscribe event bus that reproduces the *behavior* those tools provide — the instant one screen changes data (a like, a new comment, a new post), every other mounted screen is notified and re-renders with fresh data, with no polling or manual refresh. It's scoped to a single running app instance, so it won't sync two separate devices the way a real backend would. The subscribe/emit interface was deliberately kept close to what a Socket.io listener or Firebase `onValue` callback looks like, so migrating to either later would mean changing the internals of this one file, not every screen that consumes it.

## Project Structure

```
src/
├── components/       # PostCard, LikeButton, ErrorBoundary
├── context/          # AuthContext — auth, posts, likes, comments state
├── navigation/        # RootNavigator (stack + tab navigators)
├── screens/           # Login, SignUp, ForgotPassword, Home, Profile,
│                       # Settings, UserProfileView
└── utils/             # notificationService, realtimeBus, responsive helpers
```

## Setup Instructions

### Prerequisites
- Node.js >= 22.11.0
- A configured React Native environment ([official setup guide](https://reactnative.dev/docs/set-up-your-environment))
- Android Studio (for Android) and/or Xcode + CocoaPods (for iOS)

### 1. Install dependencies
```sh
npm install
```

### 2. iOS only — install CocoaPods
```sh
bundle install
bundle exec pod install --project-directory=ios
```

### 3. Start Metro
```sh
npm start
```

### 4. Run the app
In a separate terminal, with Metro still running:
```sh
# Android
npm run android

# iOS
npm run ios
```

### Running tests
```sh
npm test
```

## Screenshots

> Add screenshots of the running app here before submission — at minimum: Login, Home feed, Like/comment interaction, Profile, and a notification firing.

| Login | Home Feed | Profile |
|---|---|---|
| _add screenshot_ | _add screenshot_ | _add screenshot_ |

## Known Limitations

- The backend is a local AsyncStorage mock, not a real server — data doesn't sync across devices.
- Real-time updates work within a single running app instance only (see "Why a custom event bus" above).
- Notifications are local (device-triggered), not server-pushed.