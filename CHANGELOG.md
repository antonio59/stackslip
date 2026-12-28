# Changelog

All notable changes to this project will be documented in this file.
## [Unreleased]

### Bug Fixes

- **deps**: Patch transitive cross-spawn, minimatch, and semver (#101)
- **deps**: Clear Dependabot and OSV security alerts (#89)
- Use crypto.getRandomValues for receipt codes
- Update ko-fi link to antoniojasmith
- Adapt receipt styles to Tailwind v4, repair pnpm-workspace.yaml
- Remove --frozen-lockfile for pnpm v11 compatibility
- Correct pnpm-workspace.yaml format for v11
- Align react/react-dom versions and resolve all security vulnerabilities

### CI/CD

- Allow manual CodeQL runs via workflow_dispatch
- Make SARIF upload non-blocking when Code Scanning is disabled
- Add OSV Scanner workflow for dependency vulnerability scanning
- Add automatic changelog workflow
- Add automatic changelog workflow
- Add automatic changelog workflow

### Changes

- Redesign as thermal receipt, harden for Cloudflare Pages deploy

Restyle the UI around the receipt concept: JetBrains Mono, dark
countertop theme, torn paper edges (drawn inside the paper box so
html-to-image export keeps them), and a top-to-bottom print reveal
that respects prefers-reduced-motion. Move the username form to a
real submit handler with a label and input limits.

Add Pages _headers with a strict CSP and security headers, fix all
eslint errors, and run npm audit fix (0 vulnerabilities).

Generated with [Devin](https://devin.ai)

Co-Authored-By: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
- Migrate to pnpm, fix vite path traversal vuln
- Merge pull request #59 from antonio59/dependabot/npm_and_yarn/glob-10.5.0

Bump glob from 10.4.5 to 10.5.0
- Bump glob from 10.4.5 to 10.5.0

Bumps [glob](https://github.com/isaacs/node-glob) from 10.4.5 to 10.5.0.
- [Changelog](https://github.com/isaacs/node-glob/blob/main/changelog.md)
- [Commits](https://github.com/isaacs/node-glob/compare/v10.4.5...v10.5.0)

---
updated-dependencies:
- dependency-name: glob
  dependency-version: 10.5.0
  dependency-type: indirect
...

Signed-off-by: dependabot[bot] <support@github.com>
- Merge pull request #58 from antonio59/dependabot/npm_and_yarn/js-yaml-4.1.1

Bump js-yaml from 4.1.0 to 4.1.1
- Bump js-yaml from 4.1.0 to 4.1.1

Bumps [js-yaml](https://github.com/nodeca/js-yaml) from 4.1.0 to 4.1.1.
- [Changelog](https://github.com/nodeca/js-yaml/blob/master/CHANGELOG.md)
- [Commits](https://github.com/nodeca/js-yaml/compare/4.1.0...4.1.1)

---
updated-dependencies:
- dependency-name: js-yaml
  dependency-version: 4.1.1
  dependency-type: indirect
...

Signed-off-by: dependabot[bot] <support@github.com>
- Merge pull request #14 from antonio59/dependabot/npm_and_yarn/vite-6.2.6

Bump vite from 6.2.5 to 6.2.6
- Bump vite from 6.2.5 to 6.2.6

Bumps [vite](https://github.com/vitejs/vite/tree/HEAD/packages/vite) from 6.2.5 to 6.2.6.
- [Release notes](https://github.com/vitejs/vite/releases)
- [Changelog](https://github.com/vitejs/vite/blob/v6.2.6/packages/vite/CHANGELOG.md)
- [Commits](https://github.com/vitejs/vite/commits/v6.2.6/packages/vite)

---
updated-dependencies:
- dependency-name: vite
  dependency-version: 6.2.6
  dependency-type: direct:development
...

Signed-off-by: dependabot[bot] <support@github.com>
- Merge pull request #8 from antonio59/dependabot/npm_and_yarn/multi-64be452ea9

Bump react-dom and @types/react-dom
- Bump react-dom and @types/react-dom

Bumps [react-dom](https://github.com/facebook/react/tree/HEAD/packages/react-dom) and [@types/react-dom](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/HEAD/types/react-dom). These dependencies needed to be updated together.

Updates `react-dom` from 18.3.1 to 19.1.0
- [Release notes](https://github.com/facebook/react/releases)
- [Changelog](https://github.com/facebook/react/blob/main/CHANGELOG.md)
- [Commits](https://github.com/facebook/react/commits/v19.1.0/packages/react-dom)

Updates `@types/react-dom` from 18.3.0 to 19.1.1
- [Release notes](https://github.com/DefinitelyTyped/DefinitelyTyped/releases)
- [Commits](https://github.com/DefinitelyTyped/DefinitelyTyped/commits/HEAD/types/react-dom)

---
updated-dependencies:
- dependency-name: react-dom
  dependency-version: 19.1.0
  dependency-type: direct:production
  update-type: version-update:semver-major
- dependency-name: "@types/react-dom"
  dependency-version: 19.1.1
  dependency-type: direct:development
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com>
- Merge pull request #2 from antonio59/dependabot/npm_and_yarn/cross-spawn-7.0.6

Bump cross-spawn from 7.0.3 to 7.0.6
- Bump cross-spawn from 7.0.3 to 7.0.6

Bumps [cross-spawn](https://github.com/moxystudio/node-cross-spawn) from 7.0.3 to 7.0.6.
- [Changelog](https://github.com/moxystudio/node-cross-spawn/blob/master/CHANGELOG.md)
- [Commits](https://github.com/moxystudio/node-cross-spawn/compare/v7.0.3...v7.0.6)

---
updated-dependencies:
- dependency-name: cross-spawn
  dependency-version: 7.0.6
  dependency-type: indirect
...

Signed-off-by: dependabot[bot] <support@github.com>
- Merge pull request #1 from antonio59/dependabot/npm_and_yarn/nanoid-3.3.11

Bump nanoid from 3.3.7 to 3.3.11
- Bump nanoid from 3.3.7 to 3.3.11

Bumps [nanoid](https://github.com/ai/nanoid) from 3.3.7 to 3.3.11.
- [Release notes](https://github.com/ai/nanoid/releases)
- [Changelog](https://github.com/ai/nanoid/blob/main/CHANGELOG.md)
- [Commits](https://github.com/ai/nanoid/compare/3.3.7...3.3.11)

---
updated-dependencies:
- dependency-name: nanoid
  dependency-version: 3.3.11
  dependency-type: indirect
...

Signed-off-by: dependabot[bot] <support@github.com>
- Add initial README with project overview and setup instructions
- Move barcode generation logic from Receipt to ReceiptFooter component
- Remove unused @rollup/rollup-darwin-arm64 dependency
- Add Receipt components and StackOverflow data hook with barcode generation
- Update dependencies and remove .bolt configuration files
- Add GitHub workflows and configuration files for security and dependency management
- Initial commit: Add project files downloaded from Netlify

### Chores

- **deps**: Bump @radix-ui/react-dropdown-menu from 2.1.24 to 2.3.1 (#100)
- **deps-dev**: Bump postcss from 8.5.33 to 8.5.35 (#99)
- **deps-dev**: Bump typescript-eslint from 8.74.0 to 8.76.0 (#95)
- **deps**: Bump @radix-ui/react-slot from 1.3.3 to 1.5.3 (#96)
- **deps-dev**: Bump vite from 7.3.7 to 7.3.8 (#98)
- **deps-dev**: Bump globals from 17.13.0 to 17.15.0 (#93)
- **deps**: Bump @radix-ui/react-label from 2.1.15 to 2.1.18 (#94)
- **deps**: Bump react and @types/react (#90)
- **deps-dev**: Bump eslint from 10.15.0 to 10.16.0 (#91)
- **deps-dev**: Bump @vitejs/plugin-react from 4.7.0 to 5.2.0 (#87)
- **deps-dev**: Bump globals from 16.5.0 to 17.13.0 (#85)
- **deps-dev**: Bump @eslint/js from 9.39.5 to 10.0.1 (#78)
- **deps-dev**: Bump typescript from 5.9.3 to 6.0.3 (#76)
- **deps-dev**: Bump vite from 7.3.6 to 7.3.7 (#88)
- **deps-dev**: Bump eslint from 10.10.0 to 10.11.0 (#84)
- **deps-dev**: Bump eslint-plugin-react-refresh from 0.5.6 to 0.5.7 (#81)
- **deps-dev**: Bump eslint-plugin-react-refresh from 0.4.26 to 0.5.6 (#79)
- Commit pnpm-lock.yaml for reproducible installs
- Migrate to pnpm v11
- **deps-dev**: Bump flatted from 3.3.3 to 3.4.2 (#63)
- **deps-dev**: Bump eslint from 9.39.4 to 10.1.0 (#69)
- **deps-dev**: Bump eslint-plugin-react-hooks from 5.2.0 to 7.0.1 (#67)
- **deps-dev**: Bump @types/node from 22.19.15 to 25.5.0 (#66)
- Upgrade all dependencies to latest versions
- Add git-cliff config for changelog generation
- Add git-cliff config for changelog generation
- Add git-cliff config for changelog generation
- Update dependencies in package-lock.json

### Documentation

- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update README to use pnpm instead of npm/yarn
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]
- Update changelog [skip ci]


