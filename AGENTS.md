## Stack
React Native (TypeScript), Node.js runtime, Ruby/Bundler for iOS tooling. TypeScript ~56% of codebase, JavaScript ~5%.

## Constraints
Never modify:
- `package-lock.json`, `yarn.lock`, `Gemfile.lock`
- `ios/Podfile.lock`
- `android/gradle/wrapper/gradle-wrapper.properties`
- Any file under `android/build/` or `ios/build/`
- `*.generated.ts`, `*.generated.tsx`, any file with `// @generated` header
- `.env`, `.env.*`, any credential or secrets files
- `ios/Pods/` directory

## Conventions
- TypeScript files use `.ts` (logic) and `.tsx` (components)
- Tests live alongside source files or in `__tests__/` subdirectories, named `*.test.ts` / `*.test.tsx`
- Components are PascalCase; utilities and hooks are camelCase
- Do not convert `.js` files to `.ts` unless that is the explicit task — they may be intentional config files
- When adding imports, preserve existing import ordering (React first, then libraries, then local)

## Dependency manifests
- `package.json` — JS/TS dependencies and scripts
- `Gemfile` — Ruby gems (CocoaPods, Fastlane)
- `ios/Podfile` — iOS native dependencies
- `android/build.gradle`, `android/app/build.gradle` — Android dependencies
- `tsconfig.json` — TypeScript compiler configuration
