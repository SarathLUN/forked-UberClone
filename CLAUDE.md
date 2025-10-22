# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a React Native Uber clone with two separate mobile applications that communicate through AWS Amplify backend services:

- **UserApp**: Rider-facing application for requesting and tracking rides
- **DriverApp**: Driver-facing application for accepting and completing ride requests

Both apps share the same AWS Amplify backend (AppSync GraphQL API, Cognito authentication).

## Development Commands

### UserApp
```bash
cd UserApp
npm install              # Install dependencies
npm start                # Start Metro bundler
npm run android          # Run on Android
npm run ios             # Run on iOS
npm test                # Run Jest tests
npm run lint            # Run ESLint
```

### DriverApp
```bash
cd DriverApp
npm install              # Install dependencies
npm start                # Start Metro bundler
npm run android          # Run on Android
npm run ios             # Run on iOS
npm test                # Run Jest tests
npm run lint            # Run ESLint
```

## Technology Stack

- **Frontend**: React Native 0.63.4
- **Navigation**: React Navigation v5 (Stack + Drawer navigators)
- **Maps**: React Native Maps with directions support
- **Backend**: AWS Amplify
  - Authentication: AWS Cognito
  - API: AWS AppSync (GraphQL)
  - Real-time: GraphQL Subscriptions
- **State Management**: React hooks + Amplify DataStore pattern
- **Location**: @react-native-community/geolocation

## Architecture

### Data Model (GraphQL Schema)

The backend uses three main models defined in `UserApp/amplify/backend/api/uberclone/schema.graphql`:

1. **User**: Represents both riders and drivers
   - Links to Orders (as customer)
   - Links to Car (if they're a driver)

2. **Car**: Represents driver vehicles
   - Has real-time location tracking (latitude, longitude, heading)
   - Has `isActive` status for availability
   - Links to Orders being fulfilled

3. **Order**: Represents ride requests
   - Contains origin and destination coordinates
   - Has status field for tracking lifecycle
   - Links to both User (customer) and Car (driver)

Key subscriptions:
- `onOrderUpdated`: Real-time order status updates
- `onCarUpdated`: Real-time driver location updates

### UserApp Architecture

**Navigation Flow**:
- Root: Drawer Navigator (Root.js)
  - Home Stack Navigator (Home.js):
    - HomeScreen: Main map view with current location
    - DestinationSearch: Search for destination using Google Places
    - SearchResults: Choose ride type and confirm
    - OrderScreen: Active ride tracking with real-time updates

**Key Components**:
- `HomeMap`: Displays user's current location
- `RouteMap`: Shows route from origin to destination
- `OrderMap`: Real-time tracking during active ride
- `UberTypes`: Lists available ride types (UberX, Comfort, XL, etc.)
- `HomeSearch`: Search input for destination

**Authentication**: Wrapped with `withAuthenticator` HOC from aws-amplify-react-native

### DriverApp Architecture

**Simpler Structure**:
- Single screen app (HomeScreen)
- Automatically creates Car record on first login using authenticated user's ID
- Displays map with driver's current location
- Shows incoming ride requests via `NewOrderPopup` component

**Auto-initialization**: On app launch, checks if driver has a Car record; if not, creates one with type 'UberX'

### GraphQL Operations

Both apps organize GraphQL operations in `src/graphql/`:
- `queries.js`: Data fetching (getUser, getCar, getOrder, etc.)
- `mutations.js`: Data modifications (createOrder, updateOrder, updateCar, etc.)
- `subscriptions.js`: Real-time listeners (onOrderUpdated, onCarUpdated)

Use `API.graphql(graphqlOperation(query, variables))` pattern for all GraphQL calls.

### Real-time Updates

Critical for ride tracking:
- UserApp subscribes to `onOrderUpdated` to track ride status changes
- UserApp subscribes to `onCarUpdated` to track driver location in real-time
- DriverApp subscribes to `onOrderUpdated` to receive new ride requests

Example subscription pattern in `UserApp/src/screens/OrderScreen/subscriptions.js`.

## AWS Amplify Setup

Both apps have `aws-exports.js` configuration files (auto-generated, do not edit manually).

To modify backend:
```bash
cd UserApp
amplify status          # Check backend status
amplify push            # Deploy backend changes
amplify console         # Open AWS console
```

The GraphQL schema is the source of truth. After modifying `schema.graphql`, run `amplify push` to update the API and regenerate queries/mutations/subscriptions.

## Location Permissions

Both apps require location permissions:
- **Android**: Automatically requests ACCESS_FINE_LOCATION on startup (UserApp/App.js)
- **iOS**: Calls `Geolocation.requestAuthorization()` on startup

## Common Patterns

### Component Structure
Components follow this pattern:
```
ComponentName/
  ├── index.js    # Component logic
  └── styles.js   # StyleSheet definitions
```

### Authentication Flow
Both apps use Amplify's `withAuthenticator` HOC which handles:
- Sign in/sign up UI
- Session management
- Token refresh

Access current user: `Auth.currentAuthenticatedUser({ bypassCache: true })`

### Map Integration
Uses `react-native-maps` with MapView component. Driver location and routes use `react-native-maps-directions` for turn-by-turn directions from Google Directions API.

## Key Files to Know

- `UserApp/amplify/backend/api/uberclone/schema.graphql`: GraphQL schema (single source of truth)
- `UserApp/aws-exports.js`: AWS configuration (auto-generated)
- `UserApp/src/navigation/Root.js`: Main navigation structure
- `UserApp/App.js`: Entry point with auth wrapper and location permissions
- `DriverApp/App.js`: Driver app entry with auto-car creation logic
