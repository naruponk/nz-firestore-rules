# Development Environment Rules

This directory contains Firestore security rules for the development environment.

## Characteristics

- **More permissive** rules for easier development and testing
- **Simplified authentication** requirements
- **Relaxed data validation** to speed up development
- **Admin access** granted to all authenticated users

## Usage

Deploy to development environment:

```bash
firebase deploy --only firestore:rules --project <dev-project-id>
```

## Rules Overview

- **Users**: Authenticated users can manage their own data
- **Chat Rooms**: All authenticated users can create and join
- **Messages**: All authenticated users can read/write
- **Profiles**: Users can manage their own profiles
- **Settings**: Users can manage their own settings
- **Notifications**: Users can manage their own notifications
- **Admin**: All authenticated users have admin access

## Testing

Use the Firebase emulator for local testing:

```bash
firebase emulators:start --only firestore
```
