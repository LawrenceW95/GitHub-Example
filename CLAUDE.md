# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

This is a **SwiftUI application** targeting iOS 18.0, macOS 14.5, and visionOS 2.0. It was generated from an Xcode 16 template and is in its early stages with minimal functionality implemented. The project has zero external dependencies and relies solely on Apple frameworks.

## Repository Structure

```
GitHub-Example/
├── GitHub Example/                  # Main application source
│   ├── GitHub_ExampleApp.swift      # App entry point (@main)
│   ├── ContentView.swift            # Primary UI view
│   ├── GitHub_Example.entitlements  # App sandbox & permissions
│   ├── Assets.xcassets/             # Asset catalog (colors, app icon)
│   └── Preview Content/             # SwiftUI preview assets
├── GitHub Example.xcodeproj/        # Xcode project configuration
├── GitHub ExampleTests/             # Unit tests (Apple Testing framework)
│   └── GitHub_ExampleTests.swift
└── GitHub ExampleUITests/           # UI tests (XCTest)
    ├── GitHub_ExampleUITests.swift
    └── GitHub_ExampleUITestsLaunchTests.swift
```

## Build System

- **IDE**: Xcode 16.0+
- **Build system**: Xcode native (no external build tools, Makefiles, or scripts)
- **Package managers**: None (no CocoaPods, SPM, or Carthage)
- **Project format**: `project.pbxproj` (object version 77)

To build, open `GitHub Example.xcodeproj` in Xcode and use Product > Build (Cmd+B).

## Language and Frameworks

- **Swift 5.0** — all source code is Swift
- **SwiftUI** — declarative UI framework (primary)
- **Testing** — Apple's modern testing framework (unit tests, Xcode 16+)
- **XCTest** — traditional testing framework (UI tests)

## Code Conventions

### Swift Style

- **Types/structs**: PascalCase (`ContentView`, `GitHub_ExampleApp`)
- **Properties/methods**: camelCase (`var body`, `testExample()`)
- **Indentation**: 4 spaces (Xcode default)
- **Views**: Struct-based, conforming to `View` protocol
- **Modifiers**: Chained fluent-style (`.imageScale(.large).foregroundStyle(.tint)`)

### SwiftUI Patterns

- App entry point uses `@main` attribute on `App`-conforming struct
- Views follow the standard body pattern:
  ```swift
  struct ViewName: View {
      var body: some View {
          // View hierarchy
      }
  }
  ```
- Include `#Preview` macro for SwiftUI live previews in each view file

### File Headers

Xcode-generated headers with filename, project name, and creation date. No custom header template is enforced.

## Testing

### Unit Tests (`GitHub ExampleTests/`)

- Uses Apple's new `Testing` framework (struct-based, `@Test` macro)
- Test functions are `async throws`
- Run via Xcode: Product > Test (Cmd+U)

### UI Tests (`GitHub ExampleUITests/`)

- Uses `XCTest` framework (class-based, `XCTestCase`)
- `@MainActor` annotation for UI thread safety
- `continueAfterFailure = false` — tests stop at first failure
- Includes launch performance tests with screenshot attachments

## Platform Targets

| Platform  | Minimum Version | Device Families       |
|-----------|-----------------|-----------------------|
| iOS       | 18.0            | iPhone (1), iPad (2)  |
| macOS     | 14.5            | —                     |
| visionOS  | 2.0             | Vision Pro (7)        |

## Entitlements and Permissions

- App Sandbox: Enabled
- File access: User-selected read-only files

## Key Files for Common Tasks

| Task                        | File(s)                                    |
|-----------------------------|--------------------------------------------|
| Add new views               | `GitHub Example/` directory                |
| Modify app entry point      | `GitHub Example/GitHub_ExampleApp.swift`   |
| Edit main UI                | `GitHub Example/ContentView.swift`         |
| Add/edit assets             | `GitHub Example/Assets.xcassets/`          |
| Add unit tests              | `GitHub ExampleTests/`                     |
| Add UI tests                | `GitHub ExampleUITests/`                   |
| Change permissions          | `GitHub Example/GitHub_Example.entitlements` |
| Project settings            | `GitHub Example.xcodeproj/project.pbxproj` |

## Notes

- The project is in its very early stages — most code is Xcode template boilerplate.
- There is no `.gitignore` file; consider adding one for Xcode projects (to exclude `xcuserdata/`, `DerivedData/`, `.build/`, etc.).
- No CI/CD pipeline is configured.
- No linting (SwiftLint) or formatting (SwiftFormat) tools are set up.
- No README.md or CONTRIBUTING.md exists yet.
