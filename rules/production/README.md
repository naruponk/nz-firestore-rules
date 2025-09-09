# Production Environment Rules

This directory contains Firestore security rules for the production environment.

## Characteristics

- **Maximum security** and strict validation
- **Comprehensive data validation** for feeds_v2 collection
- **Role-based access control** for admin functions
- **Legacy collection support** with expiration date
- **Immutable field protection** for critical data

## Usage

Deploy to production environment:

```bash
firebase deploy --only firestore:rules --project nzchat
```

## Rules Overview

### feeds_v2 Collection (Primary Focus)

- **Read Access**: Public - anyone can read feeds
- **Create**: Only authenticated users can create feeds with their own authorId
- **Update**: Only feed owner or admin can update, with strict field validation
- **Delete**: Only feed owner or admin can delete

### Subcollections

#### likes/{uid}

- **Read Access**: Public
- **Create/Update/Delete**: Only the user whose UID matches the document ID
- **Validation**: Only allows `createdAt` timestamp field

#### comments/{commentId}

- **Read Access**: Public
- **Create**: Only authenticated users can create comments with their own authorId
- **Update/Delete**: Only comment author or admin
- **Validation**: Text length 1-5000 characters, supports nested comments

### Legacy Collections

- **Catch-all rule**: All other collections (excluding feeds_v2) have read/write access
- **Expiration**: Legacy access expires on November 9, 2026
- **Purpose**: Allows gradual migration from old collections to new secure structure

## Data Validation

### Feed Creation (`validFeedCreate`)

Required fields:

- `authorId` (string)
- `description` (string)
- `media` (map)
- `visibility` (one of: 'public', 'friends', 'private')
- `createDate` (timestamp)
- `processed` (boolean)
- `stats` (map)
- `audit` (map)

### Feed Updates (`validFeedUpdate`)

- Immutable fields: `authorId`, `createDate`
- Updatable fields: `description`, `visibility`, `media`, `processed`, `stats`, `audit`
- Admin-only fields: `stats`, `audit` (non-admins cannot modify these)

### Comment Creation (`validCommentCreate`)

Required fields:

- `authorId` (string)
- `text` (string, 1-5000 characters)
- `createDate` (timestamp)
- `parentCommentId` (string or null for nested comments)

### Comment Updates (`validCommentUpdate`)

- Immutable fields: `authorId`, `createDate`
- Only `text` field can be updated
- Text validation: 1-5000 characters

## Helper Functions

- `signedIn()`: Checks if user is authenticated
- `isAdmin()`: Checks if user has admin token
- `isOwner(uid)`: Checks if user owns the resource
- `isVisibility(v)`: Validates visibility setting

## Security Considerations

- **Admin Privileges**: Users with `admin: true` in auth token get elevated permissions
- **Data Integrity**: Immutable fields prevent tampering with critical data
- **Input Validation**: All user input is strictly validated
- **Legacy Migration**: Plan to migrate all collections to secure structure before 2026-11-09
- Always test rules in staging before production deployment
- Monitor system logs for security violations
- Regularly review and update rules as needed
- Maintain backup of current rules before changes
