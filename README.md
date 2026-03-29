
# Project Hydra

A decoupled monorepo architecture utilizing a central backend "Body" and interchangeable frontend "Heads."

## Architectural Concept

The project is structured to enforce a strict separation between business logic and presentation.

* The Body: A centralized .NET 10 Web API containing the core domain, data persistence, and business logic.
* The Heads: Multiple, independent frontend implementations (React, Mobile, CLI) that consume the Body via a standardized REST API.

## Repository Structure

The repository is organized by technology stack to allow for independent scaling and deployment of each component.

* `dotnet`: The Core API (The Body)
  * Hydra.slnx: Modern .NET Solution configuration.
  * Hydra.Api/: ASP.NET Core Web API implementation.
* `react`: Web Frontend (Planned Head)
* `docs`: Architecture Decision Records (ADR) and specifications.

## Requirements

* .NET 10 SDK
* JetBrains Rider (Recommended IDE)
* Obsidian (For documentation and architecture mapping)

## Development Principles

1. API-First: All features must be fully implemented and documented in the Body before a Head implementation begins.
2. Statelessness: The Body maintains no session state specific to any individual Head.
3. Interchangeability: Heads should be replaceable without requiring modifications to the core API logic.