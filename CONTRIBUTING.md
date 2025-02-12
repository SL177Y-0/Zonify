# 🤝 Contributing to Zonify

Thank you for your interest in contributing to Zonify! This document provides guidelines and standards for contributing to the project.

## 🚀 Getting Started

### Prerequisites
- Java 17+ (for backend development)
- Node.js 18+ (for frontend development)
- PostgreSQL 13+ with PostGIS extension
- Git

### Development Setup
1. Fork the repository
2. Clone your fork: `git clone https://github.com/your-username/zonify.git`
3. Set up the development environment following the [README.md](README.md)

## 📝 Code Standards

### Backend (Java/Spring Boot)
- **Java Version**: 17+
- **Framework**: Spring Boot 3.4.5
- **Code Style**: Follow Google Java Style Guide
- **Testing**: JUnit 5 with Mockito
- **Documentation**: JavaDoc for public methods

### Frontend (React)
- **Framework**: React 19.1.0
- **Styling**: Tailwind CSS
- **Code Style**: ESLint + Prettier
- **Testing**: Jest + React Testing Library
- **Components**: Functional components with hooks

### General Guidelines
- **Commit Messages**: Use conventional commits format
- **Branch Naming**: `feature/description` or `fix/description`
- **Pull Requests**: Include description, screenshots for UI changes
- **Testing**: Ensure all tests pass before submitting

## 🔧 Development Workflow

### 1. Create Feature Branch
```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes
- Write clean, readable code
- Add tests for new functionality
- Update documentation if needed

### 3. Test Your Changes
```bash
# Backend
mvn clean test

# Frontend
npm test
npm run build
```

### 4. Commit Changes
```bash
git add .
git commit -m "feat: add new zoning update feature"
```

### 5. Push and Create PR
```bash
git push origin feature/your-feature-name
```

## 🐛 Bug Reports

When reporting bugs, please include:
- **Description**: Clear explanation of the issue
- **Steps to Reproduce**: Detailed reproduction steps
- **Expected vs Actual**: What you expected vs what happened
- **Environment**: OS, browser, versions
- **Screenshots**: If applicable

## 💡 Feature Requests

For feature requests:
- **Use Case**: Explain why this feature is needed
- **Proposed Solution**: Your suggested implementation
- **Alternatives**: Other approaches you considered
- **Mockups**: UI/UX mockups if applicable

## 📋 Pull Request Checklist

Before submitting a PR, ensure:
- [ ] Code follows project standards
- [ ] Tests are written and passing
- [ ] Documentation is updated
- [ ] No console errors or warnings
- [ ] Responsive design works on all devices
- [ ] Accessibility standards are met

## 🏗️ Architecture Guidelines

### Backend
- Follow layered architecture (Controller → Service → Repository)
- Use DTOs for data transfer
- Implement proper exception handling
- Add comprehensive logging

### Frontend
- Use functional components with hooks
- Implement proper error boundaries
- Follow component composition patterns
- Optimize for performance

## 🔒 Security

- Never commit sensitive data (API keys, passwords)
- Validate all user inputs
- Follow OWASP security guidelines
- Report security vulnerabilities privately

## 📞 Getting Help

- **Issues**: Use GitHub issues for bugs and feature requests
- **Discussions**: Use GitHub discussions for questions
- **Documentation**: Check the README.md first

## 🎉 Recognition

Contributors will be recognized in:
- Project README.md
- Release notes
- Contributor hall of fame

---

**Thank you for contributing to Zonify! 🗺️** 