# Community & Contributing to IPv7

## Welcome!

We're excited to have you interested in IPv7. Whether you want to contribute code, report issues, provide feedback, or just stay informed, there's a place for you here.

## Getting Involved

### 1. Ask Questions

Have questions about IPv7? Use [GitHub Discussions](https://github.com/46y9qkpkjc-ui/ipv7-stack/discussions):
- **Q&A**: Ask technical questions about the protocol or implementation
- **Proposals & Ideas**: Suggest new features or protocol enhancements
- **Implementation Feedback**: Share observations about the Rust code

### 2. Report Issues

Found a bug? Use [GitHub Issues](https://github.com/46y9qkpkjc-ui/ipv7-stack/issues):
- Click "New Issue"
- Select "Bug Report" template
- Provide: steps to reproduce, expected behavior, actual behavior
- Include: OS, Rust version (`rustc --version`)

### 3. Request Features

Have an idea for improvement? Create an issue:
- Click "New Issue"
- Select "Feature Request" template
- Describe: the problem, proposed solution, alternatives
- Explain: why this feature matters

### 4. Contribute Code

## Code Contribution Workflow

### Setup

```bash
# 1. Fork the repository
# (Click "Fork" on https://github.com/46y9qkpkjc-ui/ipv7-stack)

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/ipv7-stack.git
cd ipv7-stack

# 3. Add upstream remote
git remote add upstream https://github.com/46y9qkpkjc-ui/ipv7-stack.git

# 4. Create feature branch
git checkout -b feature/your-feature-name
```

### Development

```bash
# Install dependencies
cargo build

# Run tests (should all pass)
cargo test --release

# Run with specific test output
cargo test test_name -- --nocapture

# Check formatting
cargo fmt -- --check

# Run linter
cargo clippy -- -D warnings
```

### Commit & Push

```bash
# Make your changes
# ...

# Stage changes
git add .

# Commit with clear message
git commit -m "feat: add feature X"
# or
git commit -m "fix: resolve issue Y"
# or
git commit -m "docs: improve module Z documentation"

# Push to your fork
git push origin feature/your-feature-name
```

### Create Pull Request

1. Go to your fork on GitHub
2. Click "New Pull Request"
3. Select your feature branch
4. Fill in the PR template:
   - **Title**: Clear, concise description
   - **Description**: What does this change? Why?
   - **Relates to**: Link any related issues
   - **Testing**: How did you test this?
   - **Checklist**: Confirm tests pass, no warnings, etc.
5. Submit PR

## Code Style Guidelines

### Naming

- Functions: `snake_case`
- Structs/Enums: `PascalCase`
- Constants: `SCREAMING_SNAKE_CASE`
- Private fields: prefix with `_` if unused

### Documentation

All public items must have documentation:

```rust
/// Brief description of what this does.
///
/// More detailed explanation if needed.
///
/// # Examples
///
/// ```
/// let packet = Ipv7Packet::new();
/// ```
///
/// # Errors
///
/// Returns `Err` if ...
pub fn function_name() -> Result<()> {
    // ...
}
```

### Testing

Add tests for new functionality:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_new_functionality() {
        // Arrange
        let input = setup();
        
        // Act
        let result = function(input);
        
        // Assert
        assert_eq!(result, expected);
    }
}
```

## What We're Looking For

### High-Priority Contributions

- **Bug fixes**: Any issue marked with "bug" label
- **Performance**: Optimizations (especially for hot paths)
- **Documentation**: Clarifications, examples, better explanations
- **Testing**: Additional test coverage, edge cases
- **Cryptography**: Security review of crypto implementation

### Medium-Priority

- **Refactoring**: Code clarity improvements
- **Error handling**: Better error messages
- **Examples**: New usage examples

### Future Roadmap Items

- **v0.2.0** (Q3 2026): Performance optimization, Redis backend
- **v0.3.0** (Q4 2026): Kernel module skeleton
- **v1.0.0** (Q2 2027): Production kernel support

See the [Project Board](https://github.com/46y9qkpkjc-ui/ipv7-stack/projects) for detailed roadmap.

## Community Standards

### Be Respectful

- Treat all community members with respect
- Disagree constructively
- No harassment, discrimination, or abuse

### Be Helpful

- Help answer others' questions
- Provide thoughtful feedback on proposals
- Share your expertise

### Be Honest

- Give genuine feedback
- Admit mistakes
- Give credit appropriately

## Communication Channels

- **GitHub Issues**: Bug reports and features
- **GitHub Discussions**: Questions and ideas
- **GitHub Projects**: Roadmap and milestones
- **Email**: ak.nadar@apexadversary.com (for direct contact)

## Recognition

All contributors are recognized in:
- `CONTRIBUTORS.md` (coming soon)
- GitHub contribution graph
- Release notes (for significant contributions)

## License

IPv7 Stack is licensed under the MIT License. All contributions are assumed to be under this license.

## Questions?

- Read [GitHub CONTRIBUTING.md](https://github.com/46y9qkpkjc-ui/ipv7-stack/blob/main/CONTRIBUTING.md)
- Ask in [GitHub Discussions](https://github.com/46y9qkpkjc-ui/ipv7-stack/discussions/new)
- Email: ak.nadar@apexadversary.com

---

**Thank you for being part of the IPv7 community!** 🙋