# NZ-Chat Firestore Rules Documentation

## Overview

This documentation provides comprehensive information about the Firestore security rules for the NZ-Chat application.

## Table of Contents

1. [Architecture](#architecture)
2. [Security Model](#security-model)
3. [Collection Structure](#collection-structure)
4. [Rule Patterns](#rule-patterns)
5. [Deployment Guide](#deployment-guide)
6. [Testing Strategy](#testing-strategy)
7. [Troubleshooting](#troubleshooting)

## Architecture

The NZ-Chat application uses Firestore as its primary database with the following key collections:

- **users**: User account information
- **chatRooms**: Chat room metadata
- **messages**: Chat messages within rooms
- **profiles**: User profile information
- **settings**: User preferences and settings
- **notifications**: User notifications
- **admin**: Administrative data
- **systemLogs**: System audit logs

## Security Model

### Authentication
- All operations require user authentication
- User identity is verified through Firebase Auth
- User ownership is enforced through UID matching

### Authorization
- Users can only access their own data
- Admin operations require admin role verification
- Chat rooms allow authenticated user participation

### Data Validation
- Required fields are enforced
- Data types are validated
- Timestamps are verified
- User ownership is confirmed

## Collection Structure

### Users Collection
```
/users/{userId}
- email: string
- displayName: string
- createdAt: timestamp
- role: string (optional)
```

### Chat Rooms Collection
```
/chatRooms/{roomId}
- name: string
- description: string
- createdAt: timestamp
- createdBy: string (userId)
```

### Messages Subcollection
```
/chatRooms/{roomId}/messages/{messageId}
- text: string
- userId: string
- timestamp: timestamp
- type: string (optional)
```

### Profiles Collection
```
/profiles/{userId}
- displayName: string
- avatar: string
- bio: string
- updatedAt: timestamp
```

## Rule Patterns

### User Ownership Pattern
```javascript
allow read, write: if request.auth != null && request.auth.uid == userId;
```

### Admin Access Pattern
```javascript
allow read, write: if request.auth != null && 
  exists(/databases/$(database)/documents/users/$(request.auth.uid)) &&
  get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
```

### Data Validation Pattern
```javascript
allow create: if request.auth != null &&
  request.resource.data.keys().hasAll(['field1', 'field2']) &&
  request.resource.data.field1 is string &&
  request.resource.data.field2 is timestamp;
```

## Deployment Guide

### Prerequisites
1. Firebase CLI installed
2. Project access configured
3. Rules tested locally

### Deployment Steps
1. Validate rules syntax
2. Test in development environment
3. Deploy to staging
4. Test staging deployment
5. Deploy to production

### Commands
```bash
# Validate rules
firebase firestore:rules:validate rules/production/firestore.rules

# Deploy to specific environment
firebase deploy --only firestore:rules --project <project-id>

# Test with emulator
firebase emulators:start --only firestore
```

## Testing Strategy

### Local Testing
- Use Firebase emulator
- Test all rule scenarios
- Verify data validation
- Check error handling

### Environment Testing
- Test in development first
- Validate in staging
- Monitor production deployment

### Automated Testing
- Unit tests for rule logic
- Integration tests for collections
- Security tests for access control

## Troubleshooting

### Common Issues

1. **Permission Denied**
   - Check user authentication
   - Verify user ownership
   - Confirm required fields

2. **Data Validation Errors**
   - Check field names and types
   - Verify required fields
   - Confirm data structure

3. **Admin Access Issues**
   - Verify user role in database
   - Check admin rule syntax
   - Confirm user document exists

### Debugging Tips

1. Use Firebase console to test rules
2. Check Firebase logs for errors
3. Verify user authentication status
4. Test with different user roles

## Best Practices

1. **Security First**: Always start with restrictive rules
2. **Test Thoroughly**: Test all scenarios before deployment
3. **Monitor Logs**: Watch for security violations
4. **Document Changes**: Keep track of rule modifications
5. **Backup Rules**: Maintain backups before changes
6. **Version Control**: Use Git for rule versioning
7. **Review Regularly**: Periodically review and update rules
