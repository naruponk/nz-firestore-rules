# Test Files

This directory contains test files for validating Firestore rules.

## Test Structure

- **unit-tests/**: Unit tests for individual rule functions
- **integration-tests/**: Integration tests for collection interactions
- **security-tests/**: Security tests for access control
- **data-validation-tests/**: Tests for data validation rules

## Running Tests

```bash
# Run all tests
npm test

# Run specific test suite
npm run test:unit
npm run test:integration
npm run test:security
npm run test:validation
```

## Test Data

Test data files are located in the `test-data/` subdirectory and contain sample documents for testing various scenarios.
