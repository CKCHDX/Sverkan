# Contributing to Sverkan

Thank you for your interest in contributing to Sverkan, Sweden's digital nation platform!

## Development Branches

The Sverkan project is organized into component-specific development branches:

- `sverkan-id` - Identity and authentication system
- `sverkan-edu` - Education platform
- `sverkan-social` - Social networking platform
- `sverkan-city` - Marketplace and local services
- `sverkan-secure` - Encrypted storage and collaboration
- `sverkan-gov` - Government services integration

Each branch contains the full implementation of that specific component.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/CKCHDX/Sverkan.git
   cd Sverkan
   ```

2. **Choose your component**
   ```bash
   git checkout sverkan-id    # or any other component branch
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Start development**
   ```bash
   npm run dev
   ```

## Code Standards

### Style Guide
- Follow the existing code style in each component
- Use meaningful variable and function names
- Write self-documenting code with comments where necessary
- Keep functions small and focused

### Commit Messages
Follow the conventional commits format:
```
type(scope): description

[optional body]
[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
- `feat(auth): add BankID integration`
- `fix(edu): resolve assignment submission bug`
- `docs(readme): update installation instructions`

### Testing
- Write unit tests for new features
- Ensure all tests pass before submitting PR
- Aim for 80%+ code coverage

## Submitting Changes

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Write clean, well-documented code
   - Add tests for new functionality
   - Update documentation as needed

3. **Test thoroughly**
   ```bash
   npm test
   npm run lint
   ```

4. **Commit your changes**
   ```bash
   git commit -m "feat(component): description"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**
   - Provide a clear description of changes
   - Reference any related issues
   - Ensure CI checks pass

## Code Review Process

1. All PRs require review from at least one maintainer
2. Address review comments promptly
3. Maintain a constructive and respectful dialogue
4. Once approved, a maintainer will merge your PR

## Security

If you discover a security vulnerability, please email security@sverkan.se instead of opening a public issue.

## Questions?

- Check the component-specific README files
- Review the [ARCHITECTURE.md](ARCHITECTURE.md) document
- Open an issue for clarification

## License

By contributing to Sverkan, you agree that your contributions will be licensed under the project's license.

---

**Together, we're building Sweden's digital future.**
