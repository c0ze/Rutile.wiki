# Rutile

Rutile compiles Rails apps into Rust. The app stays ordinary Ruby: it boots on MRI, its tests run as usual, `rails console` works. `rutile build` turns its models, controllers, routes, sessions, jobs and views into a Rust crate that runs on [RustOnRails](https://github.com/c0ze/RustOnRails), a Rust implementation of the parts of the Rails API that apps use. The app's own integration tests then run against the Rust binary to show it behaves the same.

The Ruby has to stay inside a subset: no `eval`, no `method_missing`, no reopening core classes, and the other things [The Ruby Subset](The-Ruby-Subset) lists. Rails' own metaprogramming (`has_many`, `validates`, `before_action`, ...) is fine, because Rutile boots the app and reads what Rails built instead of guessing. Whatever Rutile can't compile to the same behavior, it refuses with a file, a line and a reason.

## Start here

- [Getting Started](Getting-Started): install, and take an app from `rutile check` to a running binary.
- [Commands](Commands): `check`, `introspect`, `build`, `verify`, `package`.
- [Examples](Examples): the blog, the tracker and the store, and what each exercises.

## What compiles

| Area | Page |
|---|---|
| Models: columns, validations, callbacks, enums, associations, dirty tracking, model methods | [Models](Models) |
| Queries: `where`, joins, scopes, aggregates, `pluck`, `find_each` | [Queries](Queries) |
| Controllers and routes: filters, `rescue_from`, strong parameters, rendering, constraints | [Controllers and Routes](Controllers-and-Routes) |
| Everyday Ruby: blocks, arrays, strings, numbers, dates, transactions | [Ruby Features](Ruby-Features) |
| Methods with parameters, typed by rbs-inline comments | [Types and Signatures](Types-and-Signatures) |
| Values whose class is known only at run time | [Value Fallback](Value-Fallback) |
| Rails' cookie sessions and plain cookies | [Sessions and Cookies](Sessions-and-Cookies) |
| Active Job on Sidekiq, and the Rust worker | [Jobs](Jobs) |
| ERB templates and layouts | [Views](Views) |
| Error pages, SSL, default headers | [Middleware and Errors](Middleware-and-Errors) |

## Running it

- [Deployment](Deployment): a deployable directory and container image with `rutile package`.
- [Configuration](Configuration): the environment variables the binary reads.
- [Runtime](Runtime): how RustOnRails runs a request, holds records, and talks to Postgres.
- [Benchmarks](Benchmarks): the example apps on Rails and on Rust.

## Reference

- [The Ruby Subset](The-Ruby-Subset): what `rutile check` rejects on sight, and the usual fix.
- [Limitations](Limitations): what's refused today, and what compiles with a known difference.
- [Manifest](Manifest): what `rutile introspect` records about the app.
- [RuboCop Plugin](RuboCop-Plugin): the subset rules in the editor.

The design behind all of this is in [design.md](https://github.com/c0ze/Rutile/blob/main/docs/design.md), what comes next in [roadmap.md](https://github.com/c0ze/Rutile/blob/main/docs/roadmap.md), and each version's changes in the [changelog](https://github.com/c0ze/Rutile/blob/main/CHANGELOG.md).
