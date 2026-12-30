<a href="https://php2rust.io"><img src="https://raw.githubusercontent.com/php2rust/.github/main/php2rust.svg" alt="php2rust — PHP to Rust" width="360" height="88"></a>

[Website](https://php2rust.io) · [All projects](https://github.com/php2rust)

_php2rust is an independent project. It is not affiliated with, or endorsed by, the authors of the original PHP software._

# Symfony applications, migrated to Rust

The main purpose of php2rust is to support the migration of applications built on PHP's Symfony framework to Rust. The long-term goal is to replace all non-Rust code in those applications while preserving application behavior.

Dependencies are ported as separate projects to maintain modularity, reduce complexity, and make each component easier to develop and maintain.

**These ports support Rust migrations. They are not drop-in replacements for PHP packages.** They provide building blocks for converting applications to Rust, rather than package substitutes that can be installed in an existing PHP application. Each project documents its supported scope and limits.

**[Visit php2rust.io](https://www.php2rust.io/)** · [Browse the public projects](https://github.com/orgs/php2rust/repositories?type=public)

## Projects

| Project | Role in a migration |
| --- | --- |
| [Symfony components](https://github.com/php2rust/symfony--symfony-rs) | Rust components for migrated Symfony applications. |
| [PHP compatibility libraries](https://github.com/php2rust/compatibility-tools) | Shared PHP behavior required by migrated code. |
| [Twig](https://github.com/php2rust/twigphp--Twig-rs) | Template compilation and runtime support. |
| [Doctrine ORM](https://github.com/php2rust/doctrine--orm-rs) | Object-relational mapping support. |
| [Doctrine DBAL](https://github.com/php2rust/doctrine--dbal-rs) | Database abstraction support. |
| Doctrine dependencies | Separate ports of [Collections](https://github.com/php2rust/doctrine--collections-rs), [Event Manager](https://github.com/php2rust/doctrine--event-manager-rs), [Inflector](https://github.com/php2rust/doctrine--inflector-rs), [Instantiator](https://github.com/php2rust/doctrine--instantiator-rs), [Lexer](https://github.com/php2rust/doctrine--lexer-rs), and [Persistence](https://github.com/php2rust/doctrine--persistence-rs). |
| PHP-FIG interfaces | Separate ports of the [container](https://github.com/php2rust/php-fig--container-rs) and [logging](https://github.com/php2rust/php-fig--log-rs) interfaces. |
| [Laravel Bootcamp case study](https://github.com/php2rust/laravel--bootcamp-rs) | An additional PHP-to-Rust application migration example. |

## Development status

The ports are under development and are currently maintained by the project owner. Supported behavior, tests, and known limits are documented in each repository. The goal of preserving behavior is not a claim of complete upstream compatibility.

## Repository rules

**Never add or commit binary files. No exceptions.** Icons use text SVG source. Generate binary test data during tests and keep generated output out of Git.

These are unofficial ports. They are not affiliated with or endorsed by the PHP Group, Symfony, the Doctrine Project, the Twig Team, PHP-FIG, or Laravel. Each repository preserves the applicable upstream license notices.
