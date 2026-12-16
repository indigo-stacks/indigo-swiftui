# 🪻 Indigo Stack CE — Apple Platforms

A modular SwiftUI template using [Tuist](https://tuist.dev/) and [The Composable Architecture](https://github.com/pointfreeco/swift-composable-architecture) for building iOS and macOS applications.

## Getting Started

### Setup

1. **Configure project settings** in `Tuist/ProjectDescriptionHelpers/Config.swift`:

   ```swift
   public let teamReverseDomain = "com.yourcompany"
   public let appTarget: TargetReference = "YourApp"
   ```

2. **Install Tuist**:

   ```sh
   curl https://mise.jdx.dev/install.sh | sh
   mise install
   ```

3. **Install dependencies and generate project**:

   ```sh
   mise exec -- tuist install
   mise exec -- tuist generate
   ```

4. **Open and build**:

   ```sh
   open Indigo.xcworkspace
   ```

5. **Extend the privacy manifest** in `App/Resources/PrivacyInfo.xcprivacy` as you adopt more required-reason APIs.

## Skills (Optional)

Install xbridge for Xcode integration:

```sh
npx skills add https://github.com/4rays/xbridge
```

## Project Architecture

This project is organized into multiple modules:

- **App**: The main iOS/macOS application target that depends on Core, Components, and RootFeature
- **Core**: Business logic, data models, database, and shared clients
- **Components**: Reusable SwiftUI components with no external dependencies for maximum portability
- **RootFeature**: Session shell that shows the notes list (usable without a backend), presents the sign-in or account sheet from the account button, and owns sign-out
- **AuthFeature**: Sign-in, sign-up, and forgot-password forms
- **AccountFeature**: Signed-in profile screen
- **NotesListFeature** and **NoteEditorFeature**: Example TCA-based feature modules with their respective reducers and views

### Dependency Graph

```
App
├── Core (business logic)
├── Components (reusable UI components, no dependencies)
├── RootFeature (session shell)
└── External packages (via .indigoFoundation helper)

RootFeature
├── AccountFeature (signed-in profile)
├── AuthFeature (sign-in / sign-up forms)
├── Core
├── NotesListFeature (notes flow)
└── External packages (via .indigoFoundation helper)

NotesListFeature
├── Core
├── NoteEditorFeature
└── External packages (via .indigoFoundation helper)

NoteEditorFeature
├── Core
└── External packages (via .indigoFoundation helper)

AccountFeature / AuthFeature
├── Core
├── Components
└── External packages (via .indigoFoundation helper)

Core → External packages (via .indigoFoundation helper)
Components → (no dependencies)
```

**Key architectural benefits:**

- Clean separation of concerns with clear module boundaries
- Reusable UI components with no external dependencies
- Centralized dependency management preventing double-linking issues
- Consistent naming conventions (XFeature reducers, XView views)

## Working with Dependencies

### The `.indigoFoundation` Helper

External dependencies are managed through a centralized helper in `Tuist/ProjectDescriptionHelpers/Project+Templates.swift`. This prevents double-linking and makes dependency management easier.

**Usage:**

```swift
// Single target
let project = Project.framework(
  name: "Core",
  dependencies: .indigoFoundation
)

// Combined with local dependencies
dependencies: [
  .project(target: "Core", path: .relativeToRoot("Core"))
] + .indigoFoundation
```

### Adding New Dependencies

1. Add package to `Package.swift` dependencies
2. Mark as `.framework` in `productTypes` if shared across targets
3. Add to `.indigoFoundation` helper in `Project+Templates.swift`
4. Install and validate:

   ```sh
   mise exec -- tuist install
   mise exec -- tuist generate
   mise exec -- tuist inspect dependencies
   ```

### Making Project Changes

After modifying Tuist project files (e.g., adding targets):

```sh
mise exec -- tuist generate
```

To update Tuist itself:

```sh
mise up --bump
```

## Included Modules

All targets support iOS 26.0+ and macOS 26.0+.

- **App** - Main application with an example notes screen
- **Core** - Business logic, database, models, and shared clients
- **Components** - Dependency-free reusable UI components
- **RootFeature** - Session shell with the notes list, the auth and account sheets, and sign-out
- **AuthFeature** - Sign-in, sign-up, and forgot-password forms
- **AccountFeature** - Signed-in profile screen
- **NotesListFeature/NoteEditorFeature** - Example TCA feature modules (a note-taking flow)

Schemes: **Indigo** (Debug) and **Indigo Release** run the app; **AllTests** runs every module's test suite.

## License

Copyright (c) 2025–2026 Four Rays AB.

This project is dual-licensed:

- **Open Source (`AGPL-3.0-only`):** Licensed under the [GNU Affero General Public License v3.0](LICENSE). Any software built with or derived from this repository must also be released under the AGPL-3.0 license.
- **Commercial License:** To build and distribute proprietary/closed-source software (free or paid) without releasing its source code under AGPL-3.0, contact [contact@4rays.net](mailto:contact@4rays.net) for a commercial license.
