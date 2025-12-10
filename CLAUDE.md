# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CodePulse is an Avalonia UI desktop application (.NET 9) for evaluating programmer candidates through automated GitHub repository analysis using the Claude API. The application clones GitHub repositories, extracts code, sends it to Claude for analysis, and generates markdown reports with ratings.

## Build and Run Commands

```bash
# Build the project
dotnet build

# Run the application
dotnet run

# Build for release
dotnet build -c Release

# Clean build artifacts
dotnet clean
```

## Architecture

### MVVM Pattern
- **Views** (`Views/`): Avalonia AXAML UI files
- **ViewModels** (`ViewModels/`): Presentation logic, inherits from `ViewModelBase` (which extends `ObservableObject` from CommunityToolkit.Mvvm)
- **Models** (`Models/`): Data models (Candidate, AnalysisResult, AnalysisStatus)

### ViewLocator Convention
The `ViewLocator.cs` automatically resolves Views from ViewModels by replacing "ViewModel" with "View" in the class name (e.g., `MainWindowViewModel` → `MainView`).

### Planned Services Layer
Per `plan.md`, the following services are planned:
- **IGitService**: Repository cloning via LibGit2Sharp
- **IClaudeService**: Claude API integration for code analysis
- **IReportService**: Markdown report generation
- **ICodeAnalyzer**: Code extraction and filtering
- **IConfigService**: API key management with secure storage

### Data Flow
1. User adds candidate (name + GitHub URL)
2. GitService clones repository to temp folder
3. CodeAnalyzer extracts relevant code files
4. ClaudeService sends code to Claude API
5. ReportService generates markdown report
6. Temp repository is cleaned up

## Key Dependencies

- **Avalonia 11.3.9**: Cross-platform UI framework
- **CommunityToolkit.Mvvm 8.2.1**: MVVM utilities with source generators
- **Avalonia.Themes.Fluent**: Fluent design theme

## Project Conventions

- Use `partial` classes with CommunityToolkit.Mvvm source generators for ViewModels
- Compiled bindings enabled by default (`AvaloniaUseCompiledBindingsByDefault`)
- Data annotations validation disabled in favor of CommunityToolkit validation
