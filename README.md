<div align="center">
  <img src="logo.svg" width="150" alt="Awesome Changelogs logo">
</div>

# Awesome Changelogs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of outstanding changelogs and tools that make release communication better.

Great changelogs help users understand what changed, why it matters, and what to do next. This list celebrates projects that do it well and tools that make it easier.

## Contents

- [Exemplary Changelogs](#exemplary-changelogs)
- [Changelog Tools](#changelog-tools)
- [Hosted Changelog Services](#hosted-changelog-services)
- [GitHub Actions](#github-actions)
- [Changelog Standards](#changelog-standards)
- [Articles & Guides](#articles--guides)

## Exemplary Changelogs

Changelogs worth studying -- clear writing, consistent format, user-focused.

- [Tailwind CSS](https://tailwindcss.com/blog) - Every release is a mini blog post explaining the "why" behind changes.
- [Laravel](https://laravel.com/docs/releases) - Versioned release notes with upgrade guides and migration steps.
- [Stripe API](https://stripe.com/docs/changelog) - Developer-focused changelog with breaking change warnings and code examples.
- [Linear](https://linear.app/changelog) - Beautiful visual changelog with screenshots and categorized updates.
- [Raycast](https://www.raycast.com/changelog) - Clean, scannable updates with clear feature descriptions.
- [Supabase](https://supabase.com/changelog) - Weekly shipping updates with demos, architecture deep-dives, and Launch Week recaps.
- [Clerk](https://clerk.com/changelog) - SDK-level changelog with migration guides for breaking changes.
- [Resend](https://resend.com/changelog) - Minimal, focused changelog that highlights what matters.
- [Vercel](https://vercel.com/changelog) - Frequent updates with visual previews and clear categorization.
- [PostHog](https://posthog.com/changelog) - Detailed feature announcements with context on user requests.
- [Astro](https://astro.build/blog/) - Detailed release posts with before/after comparisons, benchmarks, and migration guides.
- [Notion](https://www.notion.so/releases) - Comprehensive release notes with feature spotlights, platform-specific details, and interactive demos.
- [Figma](https://www.figma.com/whats-new/) - Visual-first changelog with GIFs, side-by-side comparisons, and organized by feature area.
- [Cal.com](https://cal.com/changelog) - Open-source project with public, well-structured release notes.
- [Neon](https://neon.tech/changelog) - Serverless Postgres changelog with detailed technical context, SQL examples, and performance benchmarks.
- [Deno](https://deno.com/blog) - In-depth release posts covering new APIs, performance improvements, and Node.js compatibility progress.
- [Fly.io](https://community.fly.io/c/changelog/) - Infrastructure changelog with transparent incident notes, region expansions, and runtime updates.

## Changelog Tools

### Generators

- [conventional-changelog](https://github.com/conventional-changelog/conventional-changelog) - Generate changelogs from conventional commit messages.
- [auto-changelog](https://github.com/cookpete/auto-changelog) - Command-line tool for generating changelogs from Git tags and commit history.
- [git-cliff](https://github.com/orhun/git-cliff) - Highly customizable changelog generator written in Rust.
- [github-changelog-generator](https://github.com/github-changelog-generator/github-changelog-generator) - Generate changelogs from GitHub issues and pull requests.
- [changesets](https://github.com/changesets/changesets) - Manage versioning and changelogs for multi-package repos.
- [release-please](https://github.com/googleapis/release-please) - Automates releases based on conventional commits with changelog generation.
- [lerna-changelog](https://github.com/lerna/lerna-changelog) - Generate changelogs for Lerna monorepos from merged PRs.
- [semantic-release](https://github.com/semantic-release/semantic-release) - Fully automated version management and changelog generation based on commit messages.

### CLI Tools

- [changelogdev-cli](https://www.npmjs.com/package/changelogdev-cli) - Push changelog entries from your terminal or CI pipeline.
- [changie](https://github.com/miniscruff/changie) - Automated changelog tool for preparing releases with fragments.
- [towncrier](https://github.com/twisted/towncrier) - Build changelogs from news fragment files (Python ecosystem).
- [cocogitto](https://github.com/cocogitto/cocogitto) - Conventional commits toolbox with changelog generation, version bumping, and monorepo support.

### Widgets & Embeds

- [changelogdev-widget](https://www.npmjs.com/package/changelogdev-widget) - Embeddable changelog widget for any website. Show updates in-app.
- [headway](https://headwayapp.co/widget) - Changelog widget with notification badges.
- [PatchBeam](https://patchbeam.nvkhang96.workers.dev) - Lightweight <8KB Shadow DOM embeddable changelog widget with unread badge and emoji reactions.

## Hosted Changelog Services

- [Changelog.dev](https://www.changelogdev.com) - Beautiful hosted changelogs with API, CLI, widget, and GitHub Action. Free tier available.
- [Headway](https://headwayapp.co) - Changelog as a service with widget and public page.
- [Beamer](https://www.getbeamer.com) - In-app changelog and notification center.
- [AnnounceKit](https://announcekit.app) - Changelog pages with in-app widgets and analytics.
- [Released](https://released.so) - AI-powered release notes from your project management tool.
- [Canny](https://canny.io) - Feature request tracking with built-in changelog.
- [LaunchNotes](https://www.launchnotes.com) - Release communication platform for product teams.
- [LogSnag](https://logsnag.com) - Event tracking with public changelog feature.
- [PatchBeam](https://patchbeam.nvkhang96.workers.dev) - Lightweight hosted changelog widget, SSR release page, RSS 2.0/JSON Feed, and API on Cloudflare Workers. Free tier available.

## GitHub Actions

- [changelog-action](https://github.com/NikitaDmitrieff/changelog-action) - Automatically create changelog entries from GitHub releases.
- [release-drafter](https://github.com/release-drafter/release-drafter) - Draft release notes as PRs are merged.
- [changelog-ci](https://github.com/saadmk11/changelog-ci) - Automatically generate changelogs on pull requests.
- [patchbeam-action](https://github.com/nvkhang96/patchbeam-action) - Zero-dependency action to automatically publish GitHub Releases to a PatchBeam changelog widget.

## Changelog Standards

- [Keep a Changelog](https://keepachangelog.com) - The definitive guide to writing good changelogs.
- [Conventional Commits](https://www.conventionalcommits.org) - A specification for structured commit messages that feed changelog generation.
- [Semantic Versioning](https://semver.org) - The versioning scheme that underpins meaningful changelogs.

## Articles & Guides

- [How to Write a Good Changelog](https://keepachangelog.com/en/1.1.0/) - The original manifesto for better changelogs.
- [Why You Should Keep a Changelog](https://olivierlacan.com/posts/keeping-a-changelog/) - The motivation behind Keep a Changelog by its creator.
- [The Art of the Changelog](https://depfu.com/blog/the-art-of-the-changelog) - Practical tips for writing changelogs that users actually read.

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

Know a project with an exceptional changelog? Open a PR!
