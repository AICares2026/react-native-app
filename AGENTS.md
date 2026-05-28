## Stack
- TypeScript (primary, 56%), JavaScript (5%)
- React Native (mobile framework)
- Node.js runtime, Ruby/Bundler (iOS toolchain)

## Constraints
Never modify:
- `package-lock.json`, `yarn.lock`, `Gemfile.lock`
- `ios/Pods/`, `ios/Podfile.lock`
- `android/gradle/`, `android/gradlew`, `android/gradlew.bat`
- Any file under `__generated__/` or `*.generated.ts`
- `.env`, `.env.*`, any credential or secrets files
- `tsconfig.json` base compiler options unless the task is explicitly `ts_strict_migration`
- `node_modules/`

## Conventions
- Tests colocated with source or under `__tests__/` directories; files named `*.test.ts` or `*.spec.ts`
- Components in PascalCase filenames; utilities and hooks in camelCase
- TypeScript strict flags are being incrementally enabled — do not widen existing types or remove type annotations
- One component per file; no default + named export mixing unless already present in the file

## Dependency manifests
- `package.json` — npm dependencies and scripts
- `Gemfile` — Ruby/Bundler dependencies for iOS toolchain
- `ios/Podfile` — CocoaPods dependencies

## Agent notes
- When updating dependencies, change versions only in `package.json`; never hand-edit lock files
- CVE scan skill has historically 0 file changes — do not re-run without a confirmed new CVE trigger
- For `ts_strict_migration`: enable one flag at a time, fix all resulting errors before touching the next flag
- For `rn_deprecated_apis`: check React Native release notes for the target version before substituting APIs
