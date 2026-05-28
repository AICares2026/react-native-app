## Stack
React Native (TypeScript), Node.js runtime, Ruby/Bundler for iOS tooling. TypeScript ~56% of codebase, JavaScript ~5%. Strict mode migration in progress.

## Constraints
Never modify:
- `package-lock.json`, `yarn.lock`, `Gemfile.lock`
- `ios/Podfile.lock`
- Any file under `android/gradle/`, `ios/Pods/`
- `.env`, `.env.*`, any file containing secrets or API keys
- Generated files: `ios/build/`, `android/build/`, `*.generated.ts`
- `tsconfig.json` base config — only extend or override per-directory configs

## Conventions
- Source files live under `src/`; test files colocated as `*.test.ts` or `*.spec.ts`
- Component files use PascalCase; utilities use camelCase
- Imports use path aliases defined in `tsconfig.json` — do not introduce relative `../../` imports beyond two levels
- TypeScript strict mode is being enabled incrementally — do not add `// @ts-ignore`; fix types properly
- Dead code removal must not delete exports that cross package boundaries without checking all consumers

## Dependency manifests
- `package.json` — JS/TS dependencies and scripts
- `Gemfile` — Ruby gems for iOS build tooling
- `ios/Podfile` — CocoaPods dependencies
- `android/build.gradle`, `android/app/build.gradle` — Android dependencies
