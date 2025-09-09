# Staging Environment Rules

This directory contains Firestore security rules for the staging environment.

## Characteristics

- **Balanced security** between development and production
- **Strict authentication** requirements
- **Basic data validation** for testing
- **Admin access** restricted to users with admin role

## Usage

Deploy to staging environment:

```bash
firebase deploy --only firestore:rules --project <staging-project-id>
```

## Rules Overview

- **Users**: Authenticated users can manage their own data
- **Chat Rooms**: All authenticated users can create and join
- **Messages**: All authenticated users can read/write
- **Profiles**: Users can manage their own profiles
- **Settings**: Users can manage their own settings
- **Notifications**: Users can manage their own notifications
- **Admin**: Only users with admin role can access

## Testing

Test rules in staging environment:

```bash
firebase firestore:rules:validate rules/staging/firestore.rules
```
