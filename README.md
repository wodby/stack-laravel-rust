# Laravel Rust application stack for Kubernetes on Wodby

Deploy [Laravel Rust](https://laravel.com/rust/docs) applications on Kubernetes with Wodby.

This repository defines the Wodby stack manifest and default service composition for Laravel Rust. It is a variant
of the [Laravel stack](https://github.com/wodby/stack-laravel), together with Laravel
Go ([stack](https://github.com/wodby/stack-laravel-go)).

<!-- wodby:generated:start -->

## Stack contract

- [Laravel Rust stack on Wodby](https://wodby.com/stacks/laravel-rust)
- [Browse Wodby application stacks](https://wodby.com/stacks)
- [Laravel Rust stack guide](https://wodby.com/docs/2.0/stacks/catalog/laravel-rust/)
- [Wodby stack documentation](https://wodby.com/docs/2.0/stacks/)
- [Stack manifest reference](https://wodby.com/docs/2.0/stacks/template/)

## Start from a boilerplate

Use one of the compatible boilerplates exposed by this stack's services to
start with Wodby CI build configuration:

- [Laravel Rust boilerplate](https://github.com/wodby/laravel-rust-boilerplate)

## Service definitions

- [Laravel Rust service](https://github.com/wodby/service-laravel-rust)
- [PostgreSQL service](https://github.com/wodby/service-postgres)
- [Valkey service](https://github.com/wodby/service-valkey)
- [Cloud PostgreSQL service](https://github.com/wodby/service-cloud-postgres)
- [Gotenberg service](https://github.com/wodby/service-gotenberg)
- [OpenTelemetry Collector service](https://github.com/wodby/service-opentelemetry-collector)

## What's included

| Component / service | Default configuration |
| --- | --- |
| Laravel Rust<br>`rust` | required; enabled by default; derivatives: `queue`, `scheduler`; links: `db` → `postgres`, `redis` → `valkey`, `otel` → `otel-collector` |
| PostgreSQL<br>`postgres` | optional; enabled by default; volumes: `data` 10 GB |
| Valkey<br>`valkey` | optional; disabled by default |
| Cloud PostgreSQL<br>`cloud-postgres` | optional; disabled by default |
| Gotenberg<br>`gotenberg` | optional; disabled by default |
| OpenTelemetry Collector<br>`otel-collector` | optional; disabled by default |

Enabled optional services are selected by default but can be excluded when an
app is created. Disabled optional services are available but not selected by
default. Required services cannot be excluded.

## Validate the stack manifest

```bash
wodby stack validate-manifest stack.yml --org <org-id>
```

<!-- wodby:generated:end -->

## Deploy this stack

Start from the [Laravel Rust boilerplate](https://github.com/wodby/laravel-rust-boilerplate), or connect your own
Laravel Rust application. An application that isn't based on the boilerplate must trust Wodby's hosts and ingress
the way the boilerplate does; see its README.

## Maintain a custom version

1. Fork this repository.
2. Edit the stack manifest.
3. Import the repository as a [Git-backed stack](https://wodby.com/docs/2.0/stacks/create/#create-a-git-backed-stack).

When replacing or renaming a stack service, update every related link target
and derivative reference. Stack-local names and referenced service names are
distinct identifiers.
