+++
title = '.NET Tools'
categories = ['dotnet']
tags = ['development','tools','code']
date = 2026-12-08T11:41:44Z
draft = false
+++

This is a list of tools, libraries, and services that can make .NET
development easier. I haven't used them all myself but I leave it here
for future me or others to discover. The descriptions are intentionally brief;
check each project's documentation and licence before adopting it. Be careful as
Licencing might change in the future - (e.g. AutoMapper).

## Development productivity

-   [LINQPad](https://www.linqpad.net/) --- Quickly write, run, and
    experiment with C#, LINQ, SQL, and other .NET code.
-   [JetBrains dotMemory](https://www.jetbrains.com/dotmemory/) ---
    Profile .NET applications to find memory usage issues and memory
    leaks.
-   [JetBrains Rider](https://www.jetbrains.com/rider/) ---
    Cross-platform .NET IDE with code analysis, refactoring, debugging,
    and test-running tools.
-   [Roslynator](https://github.com/dotnet/roslynator) --- C# analyzers,
    refactorings, and code fixes that help improve code quality.
-   [dotnet
    format](https://learn.microsoft.com/dotnet/core/tools/dotnet-format)
    --- Format code and apply style rules from `.editorconfig` across a
    solution.
-   [Meziantou.Analyzer](https://github.com/meziantou/Meziantou.Analyzer)
    --- Roslyn analyzer package with additional C# and .NET code-quality
    rules.

## Background jobs and scheduling

-   [Hangfire](https://www.hangfire.io/) --- Run and manage background
    jobs in .NET with persistent storage, retries, and a monitoring
    dashboard.
-   [Quartz.NET](https://www.quartz-scheduler.net/) --- Schedule and run
    jobs using cron expressions and flexible triggers.

## Identity and security

-   [Keycloak](https://www.keycloak.org/) --- Open-source identity and
    access management supporting OAuth 2.0, OpenID Connect, and SAML.
-   [Duende IdentityServer](https://duendesoftware.com/) --- Identity
    and access management framework for adding OAuth 2.0 and OpenID
    Connect to .NET applications.
-   [OWASP ZAP](https://www.zaproxy.org/) --- Open-source web
    application security scanner useful for testing APIs and web
    applications.

## Testing and quality

-   [Playwright](https://playwright.dev/) --- Automate browser testing
    for web applications across Chromium, Firefox, and WebKit.
-   [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) ---
    Benchmark .NET code and compare performance with reliable,
    repeatable measurements.
-   [AutoFixture](https://github.com/AutoFixture/AutoFixture) ---
    Generate anonymous test data and reduce the setup needed for unit
    tests.
-   [xUnit.net](https://xunit.net/) --- Popular unit-testing framework
    for .NET.
-   [NUnit](https://nunit.org/) --- Extensible unit-testing framework
    for .NET applications.
-   [NSubstitute](https://nsubstitute.github.io/) --- Friendly mocking
    and substitution library for .NET unit tests.
-   [Testcontainers for .NET](https://dotnet.testcontainers.org/) ---
    Run disposable dependencies such as databases and message brokers in
    Docker containers for integration tests.
-   [Verify](https://github.com/VerifyTests/Verify) --- Snapshot testing
    library that verifies outputs such as objects, files, and API
    responses.
-   [Coverlet](https://github.com/coverlet-coverage/coverlet) ---
    Collect code coverage data from .NET tests.

## Performance and diagnostics

-   [MiniProfiler](https://miniprofiler.com/) --- Lightweight profiler
    for inspecting the timing of requests, database queries, and other
    operations.
-   [JetBrains dotTrace](https://www.jetbrains.com/profiler/) ---
    Profile CPU performance and investigate slow-running .NET
    applications.
-   [dotnet-counters](https://learn.microsoft.com/dotnet/core/diagnostics/dotnet-counters)
    --- Monitor live .NET runtime and application performance counters.
-   [dotnet-dump](https://learn.microsoft.com/dotnet/core/diagnostics/dotnet-dump)
    --- Collect and analyze memory dumps from .NET processes.
-   [dotnet-monitor](https://learn.microsoft.com/dotnet/core/diagnostics/dotnet-monitor)
    --- Collect diagnostics such as dumps, traces, and metrics from
    running .NET applications.

## Logging and observability

-   [Serilog](https://serilog.net/) --- Structured logging library for
    .NET with a large ecosystem of sinks and integrations.
-   [Seq](https://datalust.co/seq) --- Centralized log server for
    searching, filtering, and analyzing structured application logs.
-   [OpenTelemetry](https://opentelemetry.io/docs/languages/net/) ---
    Instrument .NET applications to produce traces, metrics, and logs
    for observability platforms.
-   [Grafana](https://grafana.com/) --- Visualize metrics, logs, and
    traces through configurable dashboards.

## Resilience and HTTP

-   [Polly](https://github.com/App-vNext/Polly) --- Add resilience
    strategies such as retries, timeouts, and circuit breakers to .NET
    applications.
-   [Flurl](https://flurl.dev/) --- Fluent, testable URL building and
    HTTP client library for .NET.
-   [Refit](https://github.com/reactiveui/refit) --- Define REST API
    clients using C# interfaces and generated implementations.
-   [WireMock.Net](https://wiremock.org/dotnet/) --- Create configurable
    HTTP API mocks for automated tests.

## Data access and mapping

-   [Entity Framework Core](https://learn.microsoft.com/ef/core/) ---
    Microsoft's object-relational mapper for working with databases
    using .NET objects and LINQ.
-   [Dapper](https://github.com/DapperLib/Dapper) --- Lightweight
    micro-ORM for executing SQL and mapping results to C# objects.
-   [Mapperly](https://mapperly.riok.app/) --- Generate object-mapping
    code at compile time using a Roslyn source generator.
-   [CsvHelper](https://joshclose.github.io/CsvHelper/) --- Read and
    write CSV files with a flexible .NET API.
-   [Bogus](https://github.com/bchavez/Bogus) --- Generate realistic
    fake data for tests, demos, and development environments.

## APIs, validation, and application architecture

-   [Scalar](https://scalar.com/) --- Interactive API reference and
    testing UI for OpenAPI specifications.
-   [NSwag](https://github.com/RicoSuter/NSwag) --- Generate OpenAPI
    documents and typed API clients for .NET and other platforms.
-   [FluentValidation](https://docs.fluentvalidation.net/) --- Define
    strongly typed validation rules using a fluent C# API.
-   [YARP](https://github.com/dotnet/yarp) --- Microsoft's extensible
    reverse-proxy toolkit built on .NET.
-   [SignalR](https://learn.microsoft.com/aspnet/core/signalr/introduction)
    --- Build real-time applications with server-to-client
    communication.
-   [Humanizer](https://github.com/Humanizr/Humanizer) --- Convert
    dates, numbers, enums, and strings into more human-friendly
    representations.

## Cloud, containers, and local development

-   [.NET Aspire](https://learn.microsoft.com/dotnet/aspire/) --- Build,
    orchestrate, and observe distributed .NET applications during local
    development.
-   [Docker](https://www.docker.com/) --- Package applications and their
    dependencies into portable containers.
-   [Dev Containers](https://containers.dev/) --- Define consistent,
    container-based development environments for teams.
-   [Azure Storage
    Explorer](https://azure.microsoft.com/products/storage/storage-explorer/)
    --- Browse and manage Azure Storage accounts and data.
-   [LocalStack](https://www.localstack.cloud/) --- Run local emulations
    of many AWS services for development and testing.

## Code weaving and cross-cutting concerns

-   [PostSharp](https://postsharp.net/) --- Add cross-cutting behaviours
    such as logging, caching, and notifications through compile-time
    code transformation.

------------------------------------------------------------------------

## Notes

-   You should prefer built-in .NET and ASP.NET Core capabilities when they already
    meet the requirement; avoid adding dependencies without a clear
    benefit.
-   Review maintenance activity, compatibility with your target .NET
    version, security posture, and licensing before adopting a tool.
-   Some products offer both free and paid editions, and licensing terms
    can change between major versions.
