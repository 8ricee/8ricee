# Changelog

All notable changes to this GitHub Profile repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-03

### Changed
- Replaced all 12 heading emoji icons in `README.md` with custom minimalist engineering stroke SVG icons in `assets/icons/`.

## [1.1.1] - 2026-12-03

### Fixed
- Replaced broken `github-readme-stats.vercel.app` Overview & Top Languages cards (`503 DEPLOYMENT_PAUSED`) with `github-profile-summary-cards.vercel.app` (`stats` and `most-commit-language` cards supporting `github_dark` / `github` themes).

## [1.1.0] - 2026-12-03

### Added
- Upgraded `README.md` with DenverCoder1-inspired interactive sections while preserving the Minimalist Engineering dark/light theme:
  - Adaptive Typing SVG tagline (`readme-typing-svg`).
  - Live GitHub Stars, Followers, Profile Views, and Email badges.
  - Collapsible `<details>` sections for Focus Areas & Projects, categorized Tech Stack & Favorite Tools (with clickable language search badges), Stats & Activity, and Engineering Principles.
  - Adaptive dark/light GitHub Streak, Overview Stats, and Top Languages cards.
- Added `.github/workflows/activity.yml` (`Update Recent GitHub Activity`) to auto-update the `Recent GitHub Activity` section every 6 hours and via `workflow_dispatch`.

## [1.0.1] - 2026-12-03

### Added
- Added **Rust** to `README.md` (Focus Areas & Tech Stack badge) and the dark/light SVG header banners (`assets/banner-dark.svg`, `assets/banner-light.svg`).

## [1.0.0] - 2026-12-03

### Added
- Minimalist Engineering `README.md` highlighting Industrial Automation / PLC & CAD (Siemens TIA Portal, ACADE, ACAD, Autodesk Inventor) and Full-Stack Software Development (Next.js, TypeScript, Python).
- Adaptive dark and light SVG header banners (`assets/banner-dark.svg`, `assets/banner-light.svg`) with CAD-inspired grid and registration marks.
- Daily GitHub Actions Contribution Snake workflow (`.github/workflows/snake.yml`) outputting dark/light SVGs to the `output` branch.
- Repository hygiene and continuity files (`.gitignore`, `docs/work-status.md`).
