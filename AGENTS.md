This is an Expo/React Native mobile application. Prioritize mobile-first patterns, performance, and cross-platform compatibility.

## Expo has changed — do not trust your training data

Expo ships breaking changes every SDK release. APIs you remember are likely renamed, moved, or removed. Before writing any code that touches an Expo, EAS, or React Native API:

1. Read the major version of the `expo` package in `package.json`.
2. Fetch the matching versioned docs: `https://docs.expo.dev/versions/v<major>.0.0/`
3. For anything else, fetch https://docs.expo.dev/llms.txt — an index of all Expo docs with corrections to common LLM misconceptions. Follow its links to the specific page you need; never answer from memory.

## Commands

Use `bunx` instead of `npx` if the project uses bun (`bun.lock` present).

```bash
npx expo install <package>  # ALWAYS use instead of npm/yarn/pnpm/bun add — resolves SDK-compatible versions
npx expo start              # start the dev server
npx expo lint               # lint
npx tsc --noEmit            # typecheck
npx expo-doctor             # diagnose dependency and config issues
npx expo install --fix      # fix incompatible package versions
```

Run lint and typecheck before declaring any task done.

## Navigation & Routing

- Use **Expo Router** for all navigation. Routes live in `src/app/` — every file there is a screen, `_layout.tsx` files define navigators. Keep non-route code (components, hooks, utils) outside `src/app/`.
- Import `Link`, `router`, and `useLocalSearchParams` from `expo-router`.
- Docs: https://docs.expo.dev/router/introduction.md

## Building with EAS

Use EAS to build, sign, and submit the app in the cloud (`eas build`, `eas submit`) and to ship over-the-air updates (`eas update`) — no local Xcode or Android Studio required. Run EAS CLI as `bunx eas-cli <command>` in Bun projects, or `npx eas-cli@latest <command>` otherwise; substitute that for bare `eas` in docs examples.
Docs: https://docs.expo.dev/eas/index.md

## Rules

- If `ios/` and `android/` directories do not exist, they are generated (Continuous Native Generation). Never create or edit them by hand — configure native behavior in `app.json` and config plugins.
- Expo Go only includes its bundled native modules. After adding a library with native code, the app needs a development build: `npx expo run:ios|android` locally, or `eas build --profile development`.
- Prefer recommended Expo modules over third-party libraries, and check your available skills before adding dependencies. Docs: https://docs.expo.dev/versions/latest/index.md

----------------------------------------

## Project overview
bukukas mobile is a mobile app built with React Native and Expo (managed workflow, TypeScript, Expo Router).
Targets: iOS and Android. Web is <supported / not supported>.
Check `package.json` for exact versions of Expo SDK, React Native, and key libraries before suggesting APIs.

## Commands
- Install: `<npm install | pnpm install | yarn>`
- Start dev server: `npx expo start`
- Run on device/simulator: `npx expo run:ios` / `npx expo run:android` (only if using dev builds)
- Type check: `npx tsc --noEmit`
- Lint: `npm run lint`
- Test: `npm test`
- Fix dependency versions: `npx expo install <pkg>` (never plain `npm install` for Expo-managed packages)
- Check project health: `npx expo-doctor`

Run type check, lint, and tests before declaring a task done.

## Project structure
```
app/            # Expo Router routes (file-based). Keep route files thin.
src/
  components/   # Reusable UI components
  features/     # Feature modules (screens, hooks, api, types per feature)
  hooks/        # Shared hooks
  services/     # API clients, storage, analytics
  store/        # Global state
  theme/        # Colors, spacing, typography tokens
  utils/        # Pure helpers
assets/         # Images, fonts
```
Route files in `app/` only compose screens from `src/features`; no business logic there.

## Code conventions
- TypeScript strict mode. No `any`; use `unknown` and narrow. No `@ts-ignore` without a comment explaining why.
- Function components and hooks only. No class components.
- Named exports, except route files (Expo Router requires default exports).
- Styling: `StyleSheet.create` with tokens from `src/theme`. No hardcoded colors, spacing, or font sizes.
- Use path alias `@/` for `src/`. No deep relative imports (`../../../`).
- One component per file; file name matches component name (PascalCase). Hooks start with `use`.
- Keep components under ~200 lines; extract hooks or subcomponents when larger.

## React Native / Expo rules
- Prefer Expo SDK modules (`expo-*`) over bare community libraries when an equivalent exists.
- Do not edit `ios/` or `android/` directly. If native config is needed, use `app.json`/`app.config.ts` or a config plugin. If those folders are generated (CNG), never commit manual changes.
- Do not add a library with native code without stating that it requires a new dev build (not available in Expo Go).
- Lists: use `FlatList`/`FlashList` with stable `keyExtractor`; never `.map()` inside `ScrollView` for long lists.
- Images: use `expo-image`, not `Image` from `react-native`.
- Handle safe areas (`react-native-safe-area-context`), keyboard avoidance, and both platforms' behavior differences. Use `Platform.select` only when necessary.
- Avoid inline functions and object literals in hot render paths (list items); memoize with `useCallback`/`useMemo` only where it matters, not by default.
- Animations: `react-native-reanimated`; run on the UI thread, no JS-thread-driven animation loops.

## State and data
- Server state: <TanStack Query>. Local/UI state: `useState`/`useReducer`. Global client state: <Zustand/Redux>.
- All network calls go through `src/services/api`. No `fetch` calls inside components.
- Validate external data at the boundary (<zod>). Never trust API response shapes.
- Secrets: never hardcode. Use `EXPO_PUBLIC_*` env vars only for non-secret values; anything prefixed `EXPO_PUBLIC_` ships in the app bundle and is readable by users.
- Sensitive local data (tokens): `expo-secure-store`, not `AsyncStorage`.

## Testing
- Unit/component tests: Jest + React Native Testing Library. Test behavior, not implementation details.
- New logic in `utils/`, `hooks/`, and `services/` requires tests. Bug fixes require a regression test.
- Do not mock what you can render. Mock only network and native modules.
- E2E: <Maestro/Detox, or "none">.

## Git and PRs
- Branch naming: `feat/...`, `fix/...`, `chore/...`.
- Commits: Conventional Commits (`feat: add login screen`).
- Keep PRs focused; one concern per PR. Do not mix refactors with feature changes.
- Do not commit: `.env*`, build artifacts, `node_modules`, generated native folders (if CNG).

## Boundaries
Always:
- Read existing code in the same feature before writing new code; follow its patterns.
- Run type check and lint after changes.

Ask first:
- Adding or upgrading dependencies, especially anything with native code.
- Changing `app.json`/`app.config.ts`, EAS config, bundle identifiers, or permissions.
- Changing navigation structure or global state shape.

Never:
- Disable lint/type rules to make errors go away.
- Delete or skip failing tests without explanation.
- Commit secrets or modify lockfiles by hand.
- Run `eas build`/`eas submit` or anything that publishes or costs money.

## instruksi khusus
- gunakan icons dari Heroicons

