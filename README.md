# CodePulse

Desktop application for evaluating programmer candidates through automated GitHub repository analysis using the Claude API.

## Features

- **GitHub Integration**: Clone and analyze public repositories
- **AI-Powered Analysis**: Leverage Claude API to evaluate code quality
- **Detailed Reports**: Generate markdown reports with ratings, issues, and strengths
- **Cross-Platform**: Built with Avalonia UI for Windows, macOS, and Linux

## How It Works

1. Add a candidate with their name and GitHub repository URL
2. CodePulse clones the repository and extracts relevant code
3. Code is analyzed by Claude API using predefined evaluation criteria
4. A detailed report is generated with:
   - Overall rating (1-10)
   - Summary of findings
   - Identified issues (architecture, security, code quality)
   - Code strengths

## Evaluation Criteria

The analysis looks for common red flags:
- Business logic in controllers
- Missing dependency injection
- Hardcoded configuration values
- Missing service/repository layers
- Security vulnerabilities
- Code duplication

And positive indicators:
- Clean architecture patterns
- SOLID principles
- Unit test coverage
- Clear naming conventions

## Requirements

- .NET 9.0 SDK
- Claude API key

## Getting Started

```bash
# Clone the repository
git clone https://github.com/yourusername/CodePulse.git
cd CodePulse

# Build and run
dotnet run
```

## Tech Stack

- **UI Framework**: Avalonia 11.3
- **MVVM**: CommunityToolkit.Mvvm
- **Target Framework**: .NET 9.0

## License

MIT
