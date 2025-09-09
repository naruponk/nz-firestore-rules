# Deployment Scripts

This directory contains scripts for deploying Firestore rules to different environments.

## Scripts

### deploy-dev.sh
Deploy rules to development environment

### deploy-staging.sh
Deploy rules to staging environment

### deploy-prod.sh
Deploy rules to production environment

### validate-rules.sh
Validate all rule files for syntax errors

## Usage

Make scripts executable:
```bash
chmod +x scripts/*.sh
```

Run deployment:
```bash
./scripts/deploy-dev.sh
./scripts/deploy-staging.sh
./scripts/deploy-prod.sh
```

## Prerequisites

- Firebase CLI installed
- Project access configured
- Environment variables set
