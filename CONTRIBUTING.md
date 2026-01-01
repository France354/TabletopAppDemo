# Contributing to Restaurant Promo App

Thank you for your interest in contributing! 🎉

## How to Contribute

### Reporting Bugs
1. Check if the bug has already been reported in [Issues](../../issues)
2. If not, create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable
   - Environment details (OS, Node version, etc.)

### Suggesting Features
1. Open an issue with the `enhancement` label
2. Describe the feature and why it would be useful
3. Provide examples or mockups if possible

### Submitting Code

#### Setup
```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/YOUR_USERNAME/restaurant-promo-app.git
cd restaurant-promo-app

# Add upstream remote
git remote add upstream https://github.com/ORIGINAL_OWNER/restaurant-promo-app.git

# Install dependencies
cd backend
npm install
```

#### Making Changes
```bash
# Create a branch
git checkout -b feature/your-feature-name

# Make your changes
# Test thoroughly

# Commit with clear message
git commit -m "Add feature: description"

# Push to your fork
git push origin feature/your-feature-name
```

#### Pull Request
1. Go to your fork on GitHub
2. Click "New Pull Request"
3. Provide clear description of changes
4. Link related issues
5. Wait for review

### Code Style
- Use ESLint configuration provided
- Follow existing code patterns
- Add comments for complex logic
- Write descriptive variable names

### Testing
- Test all new features locally
- Include test cases if adding new functionality
- Verify no breaking changes to existing features

## Development Guidelines

### Database Changes
- Always create migration scripts
- Update DATABASE_SCHEMA.sql
- Document schema changes in PR

### API Changes
- Update API_DOCUMENTATION.md
- Maintain backward compatibility when possible
- Version breaking changes (v2, v3, etc.)

### Documentation
- Update relevant docs for any changes
- Add JSDoc comments to functions
- Update README if adding features

## Questions?

Feel free to open an issue with the `question` label or reach out to maintainers.

Thank you for contributing! 🙏
