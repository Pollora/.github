# ADR 0001: a standalone library, and a Pollora integration on top of it

- Status: accepted
- Date: 2026-12-28

## Context

Pollora packages are extracted from plugins and from the framework. Their users are not only Pollora projects: a package such as `pollora/abilities` is also bundled by WordPress plugins that run on classic WordPress or on Bedrock, with no Laravel application around them. A package that only works inside Pollora would force every such plugin to keep its own copy of the same code.

Two things follow when one library serves three contexts (classic WordPress, Bedrock, Pollora):

1. what the library may assume about its host;
2. what happens when several copies of it are present on one site, for example two plugins that each bundle their own.

## Decision

**A package is a standalone library first.**

- It requires PHP and WordPress only. It does not require `laravel/framework`, `illuminate/*` or `pollora/framework` for its core.
- It carries its own WordPress adapter (an outbound adapter in the hexagonal layout), so it runs with a plain Composer autoloader.
- Its public API is written once, in the library, and is the same in the three contexts.

**The Pollora integration is a thin layer on top, and lives in the framework, not in the library.** It adds what only a Laravel application can: attributes and discovery (`#[Ability]`), facades, configuration files, console commands, service providers. The library never imports it.

**Exceptions are named, not implied.** A package that is Pollora-only says so in its README (`pollora/nectar` and `pollora/ai` are in that case). It does not pretend to be standalone.

**One copy serves the site when several are present.** A library that plugins may bundle offers its version at load time, and the newest copy is loaded in full when `plugins_loaded` starts, so nothing can swap it afterwards. Rules that go with it:

- The arbitration assumes backward compatibility inside a major version. A breaking change is a new major, with a new arbitration scope.
- On a project that installs the library with Composer, including Pollora (the framework loads it before plugins), the project's copy stays in charge. `WP_DEBUG` logs when a plugin bundles a newer one; the project updates it with its own dependencies.
- The classes are **not prefixed or scoped** per plugin. Prefixing would give each plugin its own copy and would break the public extension API of the packages built on top of the library (their extension points are the library's classes and hooks). The cost, accepted, is that a library must stay compatible inside its major version.
- A consumer does not use the library's classes before `plugins_loaded`, because the first class loaded settles which copy the whole request uses.

## Consequences

- A fix or a feature in a library reaches Pollora projects, classic WordPress and Bedrock at once.
- Each library is tested in the three contexts, not only inside Pollora. A change that works in Pollora alone is not done.
- The framework owns the integration code and its tests; a library release does not need a framework release, except when the integration must follow a new public API.
- Compatibility inside a major version is a hard rule for these libraries: it is what makes arbitration safe. A widening of what a library exposes by default (for example the types of content it makes available) is a change of default behaviour and is treated as a break, with a policy the site can choose instead.
- Choosing not to prefix is revisited only if a library must break its API inside a major version.

## Not decided here

- How the packages are listed and found (Package Finder).
- The licence of each package (MIT for all of them).
