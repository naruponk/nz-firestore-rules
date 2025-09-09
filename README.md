# NZ-Chat Firestore Rules

This repository contains Firestore security rules for the NZ-Chat application, focusing on secure feed management with comprehensive validation and legacy collection support.

## 📁 Project Structure

```
nz-firestore-rules/
├── rules/                    # Firestore security rules
│   ├── production/          # Production environment rules
│   ├── staging/             # Staging environment rules
│   └── development/         # Development environment rules
├── docs/                    # Documentation
├── scripts/                 # Deployment and utility scripts
├── tests/                   # Rule testing files
├── examples/                # Example rules and configurations
└── README.md               # This file
```

## 🚀 Quick Start

### Prerequisites

- Firebase CLI installed (`npm install -g firebase-tools`)
- Firebase project access
- Node.js (for testing scripts)

### Installation

1. Clone this repository
2. Install dependencies:

   ```bash
   npm install
   ```

3. Login to Firebase:

   ```bash
   firebase login
   ```

4. Select your Firebase project:
   ```bash
   firebase use <project-id>
   ```

## 📋 Environment Management

### Development

- Rules for local development and testing
- More permissive for easier development
- Located in `rules/development/`

### Staging

- Rules for staging environment
- Closer to production but with some flexibility
- Located in `rules/staging/`

### Production

- **feeds_v2 Collection**: Secure feed management with public read access
- **Subcollections**: likes/{uid} and comments/{commentId} with strict validation
- **Legacy Support**: Catch-all rule for other collections (expires 2026-11-09)
- **Admin Controls**: Role-based access for stats and audit fields
- Located in `rules/production/`

## 🔧 Usage

### Deploy Rules

Deploy rules to a specific environment:

```bash
# Deploy to development
firebase deploy --only firestore:rules --project <dev-project-id>

# Deploy to staging
firebase deploy --only firestore:rules --project <staging-project-id>

# Deploy to production
firebase deploy --only firestore:rules --project <prod-project-id>
```

### Test Rules

Run rule tests:

```bash
npm test
```

### Validate Rules

Validate rules syntax:

```bash
firebase firestore:rules:validate rules/production/firestore.rules
```

## 📝 Rule Structure

### Core Collections

#### feeds_v2/{feedId}

- **Public Read Access**: Anyone can read feeds
- **Create**: Authenticated users create feeds with their own authorId
- **Update**: Owner or admin only, with immutable field protection
- **Delete**: Owner or admin only

#### Subcollections

- **likes/{uid}**: User-specific like documents (only UID owner can manage)
- **comments/{commentId}**: Nested comment support with text validation (1-5000 chars)

#### Legacy Collections

- **Catch-all Rule**: All other collections have read/write access until 2026-11-09
- **Migration Strategy**: Gradual transition from legacy to secure structure

### Environment Files

Each environment contains:

- `firestore.rules` - Main security rules file
- `README.md` - Environment-specific documentation
- `firebase.json` - Firebase configuration (production only)

## 🔒 Security Guidelines

1. **Principle of Least Privilege**: Grant only necessary permissions
2. **Input Validation**: Strict validation for all user input (text length, data types)
3. **Authentication**: Ensure users are authenticated for create/update operations
4. **Authorization**: Verify user ownership and admin privileges
5. **Data Integrity**: Immutable fields prevent tampering (authorId, createDate)
6. **Admin Controls**: Role-based access for sensitive fields (stats, audit)
7. **Legacy Migration**: Plan migration before expiration date (2026-11-09)

## 🧪 Testing

### Local Testing

Test rules locally using the Firebase emulator:

```bash
firebase emulators:start --only firestore
```

### Automated Testing

Run automated tests:

```bash
npm run test:rules
```

## 📚 Documentation

- [Firestore Security Rules Guide](https://firebase.google.com/docs/firestore/security/get-started)
- [Rules Language Reference](https://firebase.google.com/docs/firestore/security/rules-language)
- [Testing Security Rules](https://firebase.google.com/docs/firestore/security/test-rules-emulator)

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Test thoroughly
4. Submit a pull request

### Code Style

- Use consistent indentation (2 spaces)
- Comment complex rules
- Follow Firebase naming conventions
- Include test cases for new rules

## 📞 Support

For questions or issues:

1. Check the documentation in `/docs`
2. Review existing issues
3. Create a new issue with detailed description

## 🔄 Version Control

- Use semantic versioning for releases
- Tag releases appropriately
- Maintain changelog for rule changes

## 📋 Checklist

Before deploying rules:

- [ ] Rules syntax is valid (no compilation warnings)
- [ ] Tests pass for feeds_v2 collection and subcollections
- [ ] Security review completed (immutable fields, admin controls)
- [ ] Documentation updated (environment-specific READMEs)
- [ ] Backup of current rules created
- [ ] Legacy migration timeline reviewed (before 2026-11-09)

## 🚨 Important Notes

- **Legacy Collections**: All non-feeds_v2 collections will lose access on November 9, 2026
- **Admin Token**: Users need `admin: true` in auth token for elevated permissions
- **Data Validation**: Comment text limited to 1-5000 characters
- **Immutable Fields**: authorId and createDate cannot be modified after creation

---

**Note**: Always test rules in development environment before deploying to production.
