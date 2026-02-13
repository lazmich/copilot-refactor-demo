# Express to NestJS Migration Workshop

A hands-on workshop demonstrating how to use GitHub Copilot's Planning Agent to systematically refactor an Express.js REST API to NestJS with TypeORM.

## Table of Contents

- [Overview](#overview)
- [About NestJS and TypeORM](#about-nestjs-and-typeorm)
- [Prerequisites](#prerequisites)
- [Running the Application](#running-the-application)
- [Workshop: Phase 1 - Foundation Migration](#workshop-phase-1---foundation-migration)
- [Workshop: Phase 2 - Parallel Feature Migration](#workshop-phase-2---parallel-feature-migration)
- [Resources](#resources)

## Overview

This workshop guides you through refactoring the **OctoCAT Supply Chain Management Application** from Express.js to NestJS using GitHub Copilot's Planning Agent. You'll learn how to:

1. Create a comprehensive migration plan for foundational changes
2. Migrate from SQLite3 to TypeORM entities
3. Convert Express routes to NestJS modules and controllers
4. Parallelize migration tasks using GitHub Code Agent with remote MCP (or with local subagents)
5. Leverage Copilot Planning Mode to orchestrate complex refactoring workflows (Alternatively you can try parallel subagents in VS Code)

### Migration Plan

![migration.png](migration.png)
### Current Stack

- **Backend:** Express.js 4.x with TypeScript
- **Database:** SQLite3 with custom repository pattern
- **API Docs:** Swagger/OpenAPI
- **Testing:** Vitest + Supertest

### Target Stack

- **Backend:** NestJS 10.x with TypeScript
- **Database:** TypeORM with SQLite
- **API Docs:** NestJS Swagger module
- **Testing:** Jest (NestJS default)

## About NestJS and TypeORM

### NestJS
Enterprise-grade Node.js framework with dependency injection and modular architecture.

**Think of it as:**
- **C# / .NET:** ASP.NET Core MVC
- **Java:** Spring Boot
- **Python:** FastAPI (with more structure)
- **Ruby:** Rails (for Node.js)

### TypeORM
ORM for TypeScript with decorator-based entity definitions and migrations.

**Think of it as:**
- **C# / .NET:** Entity Framework Core
- **Java:** Hibernate / JPA
- **Python:** SQLAlchemy / Django ORM
- **Ruby:** ActiveRecord

**Why migrate?** Replace custom repository boilerplate with type-safe, declarative data access.

## Prerequisites

- **Node.js:** v18 or higher
- **npm:** v9 or higher
- **Git:** Latest version
- **GitHub Account:** With Copilot access
- **VS Code or JetBrains IDE:** With GitHub Copilot extension installed
- **Basic Knowledge:** REST APIs
- **Github Coding Agent** or **subagents in VS Code** (for Phase 2)

> [!IMPORTANT]
> **Git Setup Recommendation**
>
> Download the code as a ZIP rather than cloning it so you can start fresh with a new Git repository. When extracting, enable Git to maintain a local history.
>
> **Note:** A remote GitHub repository is not required for Phase 1, but will be needed for step 2 if not using subagents in VS Code.

## Running the Application

### Quick Start

```powershell
# Navigate to API folder
cd api

# Install dependencies
npm install

# Initialize database (create + migrate + seed)
npm run db:init

# Build
npm run build

# Start dev server with hot-reload
npm run dev
```

**Swagger Docs:** http://localhost:3000/api-docs

### Available Endpoints
- `/api/suppliers` - Supplier management
- `/api/headquarters` - Headquarters management
- `/api/branches` - Branch management
- `/api/products` - Product catalog
- `/api/orders` - Order management
- `/api/order-details` - Order line items
- `/api/deliveries` - Delivery tracking
- `/api/order-detail-deliveries` - Delivery-detail associations

## Workshop: Phase 1 - Foundation Migration

### Goal
Use Copilot Planning Agent to:
1. Install and configure NestJS + TypeORM
2. Convert all data models to TypeORM entities
3. Migrate **ONE** complete feature as a reference implementation
4. Document patterns for Phase 2

### Approach


**Open Copilot Planning Agent:**

**Prompt Template:**

This is the prompt I used, but feel free to modify and try out different prompting strategies:
```
I would like to convert this api project to use NestJS.

For this plan please:
• Add NestJS support
 • Add TypeORM support
  • Use SQLite as the database
  • Use TypeORM migrations for DB schema changes
  • Use TypeORM seeding for seed data
  • Assume greenfield app with no existing data
  • Keep DB-related code isolated in a database module
  • Implement all entities, migrations, and seeders
• Add NestJS testing support using Jest

Additionally:
• Update the API agent and instructions file to include NestJS, TypeORM, and Jest best practices
• Use one module per feature; migrate one simple feature as the example
• Keep (but disable) the existing code for reference
• Use api-refactor as the root branch for all work
• Update the API agent and instructions to reflect the new NestJS architecture

```

### Verification

```powershell
# Build and start
npm run build
npm run start:dev

# Test Suppliers endpoint
curl http://localhost:3000/api/suppliers
```

### Expected Output
- ✅ NestJS app with TypeORM configured
- ✅ All TypeORM entities created
- ✅ Single migrated module (controller, service, DTOs, tests)
- ✅ Working Swagger docs

## Workshop: Phase 2 - Parallel Feature Migration

In order to follow along here you will need
- A GitHub account with Copilot access
- GitHub Copilot Code Agent enabled*
- A remote repository for the project*
- \*Alternatively, you can use subagents in VS Code to achieve a similar parallel workflow without needing a remote repository or MCP setup.
### Goal
Use Planning Agent + GitHub Code Agent with MCP to migrate remaining 7 routes **in parallel**.

### Strategy

```
Planning Agent (Orchestrator)
    ↓
    ├─→ Code Agent: Branches Module
    ├─→ Code Agent: Products Module
    ├─→ Code Agent: Orders Module
    ├─→ Code Agent: Order Details Module
    ├─→ Code Agent: Headquarters Module
    ├─→ Code Agent: Deliveries Module
    └─→ Code Agent: Order Detail Deliveries Module
```

Each follows the pattern from Phase 1's Suppliers module.

### Setup GitHub Remote MCP (Skip if using subagents in VS Code)

[Info](https://github.com/github/github-mcp-server?tab=readme-ov-file#remote-github-mcp-server)

### Prompt Template
Again, feel free to modify this prompt as needed:

USE WITH CODING AGENT

```
I have finished the initial foundational work to setup NestJS and TypeORM in this project.

It contains the basic architecture and one feature migration as a pattern for future work.

Please help create a plan to migrate the remaining features from the /src-express-reference folder. The suppliers feature is complete.

I would like the features divided into multiple PRs assigned to Copilot Coding Agent for parallel work.

Each feature should be a separate PR. I do not believe there are dependencies, but please confirm.

Use the existing api-refactor branch as the root branch for all work.

Make use of the newly edited API specialist agent.

```

USE WITH SUBAGENTS IN VS CODE

```
I have finished the initial foundational work to setup NestJS and TypeORM in this project.

It contains the basic architecture and one feature migration as a pattern for future work.

Please help create a plan to migrate the remaining features from the /src-express-reference folder. The suppliers feature is complete.

I would like the features divided and assinged to multiple subagents for parallel work.

I do not believe there are dependencies, but please confirm.

Use the existing api-refactor branch as the root branch for all work.

Make use of the newly edited API specialist agent.

```

As a note, subagents do not work in git worktrees so all work will be done in the same branch

### Monitor Progress

You can either monitor progress via GitHub PRs in your repository or via GitHub web [Mission Control](https://github.com/copilot/agents) (not applicable to subagent approach).

### Expected Output
- ✅ All 8 modules migrated to NestJS
- ✅ TypeORM managing all data access
- ✅ Complete test coverage
- ✅ Production-ready application



## Resources

### Documentation

#### Copilot in IDE
- [Planning Agent](https://code.visualstudio.com/docs/copilot/agents/planning)
- [Subagents in VS Code](https://code.visualstudio.com/docs/copilot/agents/subagents)


#### Custom Agents
- [Agent file configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration#yaml-frontmatter-properties)
- [Repo level](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents)
- [Organization level](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents)
- [Enterprise level](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents)

#### Custom Instructions
- [IDE and platform support](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [Configuration across IDEs](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions?tool=vscode)

#### Skills
- [Overview](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills)

#### GraphQL API
- [Start Copilot via API](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-a-pr#assigning-an-issue-to-copilot-via-the-github-api)

### Some Guidance
- [Context Engineering](https://github.blog/ai-and-ml/generative-ai/want-better-ai-outputs-try-context-engineering/)
- [Instruction Strategies](https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/)
- [Writing Agent Files](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/)