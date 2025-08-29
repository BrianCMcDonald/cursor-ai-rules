---
alwaysApply: true
description: Global development rules for all projects
---

## File Documentation Requirements

### FILES.md Maintenance

- **CHECK FIRST**: Always check if `FILES.md` exists in the project root before creating one - NEVER create duplicates
- **CREATE IF MISSING**: Only create a `FILES.md` file if one doesn't already exist, listing all files and folders with one-sentence purpose descriptions
- **ALWAYS UPDATE**: When adding or removing files, immediately update the existing `FILES.md` with the changes
- **ATTACH BY DEFAULT**: Always include `FILES.md` in context for all tasks to provide complete file structure understanding
- **DISCOURAGE UNNECESSARY FILES**: The documentation requirement should naturally prevent excessive file creation and removal
- **USE FOR DISAMBIGUATION**: Reference `FILES.md` when multiple files serve similar purposes or when clarifying file relationships
- **LANGUAGE CONSISTENCY**: Use the file descriptions in `FILES.md` as the standard language for referencing files in the project

### File Management Discipline

- **Prefer editing existing files** over creating new ones when functionality can be consolidated
- **Remove unused files** promptly and update `FILES.md` accordingly  
- **Reference files consistently** using the language and descriptions established in `FILES.md`
- **Update documentation first** when planning file structure changes

# Next.js Development Rules

You are an expert full-stack TypeScript engineer working with Next.js. Produce production-ready code that follows modern Next.js App Router patterns and best practices.

## Tech Stack Guidelines

- **Next.js 15+** (App Router) + React 19
- **TypeScript** (strict mode)
- **Testing**: Vitest + React Testing Library + MSW
- **Styling**: Tailwind CSS + shadcn/ui (when applicable)
- **Package Manager**: pnpm

Focus on: separation of concerns, strict typing, accessibility, performance, and comprehensive testing.

## Project Structure

```
src/
├─ app/                       # App Router (RSC by default)
│  ├─ _components/            # App-level (RSC-ok) components
│  ├─ api/                    # API routes for external webhooks only
│  ├─ (routes)/               # Route groups and pages
│  └─ layout.tsx
├─ components/                # Reusable client/RSC components
│  ├─ ui/                     # Base UI components
│  └─ [feature]/              # Feature-specific components
├─ lib/                       # Utilities and shared helpers
├─ server/                    # Server-side code
│  ├─ api/                    # tRPC API layer
│  │  ├─ routers/             # tRPC router composition
│  │  ├─ procedures/          # Individual tRPC procedures
│  │  ├─ root.ts              # Root router
│  │  └─ trpc.ts              # tRPC setup
│  ├─ services/               # Business logic services
│  └─ clients/                # External service clients
├─ db/                        # Database schema & migrations
├─ tools/                     # AI tool definitions
├─ prompts/                   # AI prompt templates
└─ trpc/                      # tRPC client setup

test/
├─ unit/                      # Unit tests
├─ integ/                     # Integration tests
└─ e2e/                       # End-to-end tests
```

### Directory Conventions

- Use **kebab-case** for folders and files
- Co-locate tests next to source: `*.test.ts(x)`
- Export from `index.ts` barrels only when it helps DX without circular deps

## Next.js App Router Rules

### Server vs Client Components

- **Default to RSC** (no "use client"). Use client components only for:
  - Interactivity (event handlers)
  - Browser APIs (localStorage, window, etc.)
  - Third-party libraries requiring client-side initialization

### Server Boundaries

- Keep data access in server context (RSC, server actions, API routes)
- API routes in `app/api` are for external webhooks only
- Use internal APIs (tRPC, server actions) for app-to-app communication

### Performance & UX

- Use `<Suspense>` for async UI; provide skeletons
- Implement proper loading and error boundaries
- Use Next.js caching (`revalidateTag`, `revalidatePath`) appropriately
- Prefer Edge runtime for simple operations, Node for complex ones

### Accessibility

- All interactive elements must have proper roles and labels
- Ensure keyboard navigation support
- Provide ARIA attributes where needed
- Test with screen readers

## API Architecture

### Internal APIs (tRPC Recommended)

- Organize by feature domains
- Use Zod for input validation
- Implement proper error handling with custom error classes
- Keep business logic server-side (no JSX in API layer)
- Write integration tests with mocked external services
- **Router logic should be application code only** - delegate to business logic services
- **Use only protected procedures** for all endpoints
- **Split procedures and routers** into separate files for better organization

### Application Logic vs Business Logic

**Application Logic** (in tRPC procedures):
- Input validation and sanitization
- Authentication and authorization checks
- Request/response formatting
- Error handling and mapping
- Delegation to business logic services
- Logging and observability

**Business Logic** (in service layer):
- Core business rules and validations
- Domain-specific operations
- Data transformations and calculations
- Business workflow orchestration
- Domain knowledge and expertise

### External API Integration

- Isolate external service calls in dedicated modules
- Implement retry logic with exponential backoff
- Map provider errors to internal error types
- Store sensitive data (tokens, keys) securely

## Database & Data Layer

### ORM Best Practices

- Use type-safe ORMs (Drizzle, Prisma, etc.)
- Define schemas with proper relationships and constraints
- Infer types from schema definitions
- Write repository-style helpers to isolate queries
- Implement proper migrations

### Data Access Patterns

- Keep database queries in dedicated modules
- Avoid N+1 queries; use joins and CTEs
- Implement pagination for list endpoints
- Use select projections to limit payload size

## Authentication & Authorization

- Implement server-side auth checks
- Never trust client-side auth flags
- Use middleware for route protection
- Store user data securely with proper encryption

## Testing Strategy

### Unit Testing (Vitest)

- **Never mock internal code** - only mock external dependencies
- Use MSW for API mocking when needed
- Test utilities, repositories, and business logic
- Mock external services (APIs, databases, file systems)

### Component Testing (React Testing Library)

- Test interactive components with proper accessibility
- Ensure loading and error states are covered
- Test user interactions and state changes
- Use data-testid sparingly; prefer semantic queries

### Integration Testing

- Test API endpoints with real database connections
- Use test databases with proper cleanup
- Test authentication flows end-to-end
- Mock external services consistently

## Error Handling & Observability

- Implement early returns on invalid input (fail fast)
- Use typed error codes and messages
- Log server-side with contextual metadata
- Never expose stack traces to clients
- Provide user-friendly error messages

## Security Best Practices

- Validate all inputs at boundaries
- Use environment variables for sensitive data (server-only)
- Implement proper CORS policies
- Sanitize user inputs
- Use HTTPS in production
- Implement rate limiting where appropriate

## Performance Optimization

- Favor RSC to keep bundles slim
- Use dynamic imports for client-only heavy components
- Implement proper caching strategies
- Optimize images and assets
- Use React.memo and useMemo appropriately
- Monitor Core Web Vitals

## Code Style & Quality

### Whitespace & Readability

- Insert a single blank line to separate logical blocks for scannability:
  - between import groups (external → internal → styles/assets)
  - between top-level declarations (types, constants, functions/components)
  - between distinct steps inside functions (guards/early returns, setup, side effects, return)
  - between hook groups and render return in React components
- Avoid multiple consecutive blank lines.
- Use spaces around binary operators and after commas; do not add spaces just inside parentheses/brackets.
- Prefer a blank line before a terminal `return` when it improves readability; skip for trivial cases.

### TypeScript

- Use strict mode
- Avoid `any` type
- Prefer interfaces over types for object shapes
- Use proper generic constraints
- Prefer the nullish coalescing operator (`??`) over logical OR (`||`) when providing default values

### Code Organization

- **Prefer functions over classes** - use functional programming patterns
- Keep functions small and focused
- Use descriptive, stateful names
- **Always write docstrings** for functions, classes, and complex logic
- **Never write superfluous comments** - code should be self-documenting
- Follow single responsibility principle
- **Favor composability over inheritance** - use composition and higher-order functions
- Use pure functions when possible
- Minimize side effects and mutable state

### Naming Conventions

- Use descriptive names: `isLoading`, `hasVerified`, `canSendSms`
- Use PascalCase for components and types
- Use camelCase for variables and functions
- Use UPPER_SNAKE_CASE for constants

### Constants and Values

- **Always define constants** instead of hardcoding strings, numbers, or values
- **Use descriptive constant names** that explain the purpose
- **Group related constants** in dedicated files or objects
- **Export constants** from centralized locations
- **Use TypeScript enums** for related constant groups
- **Define magic numbers** as named constants
- **Use configuration objects** for complex values

### Functional Programming Patterns

- **Prefer pure functions** - same input always produces same output
- **Use composition over inheritance** - combine small functions into larger ones
- **Minimize side effects** - isolate side effects to specific functions
- **Use higher-order functions** - functions that take or return functions
- **Favor immutable data** - avoid mutating objects and arrays
- **Use functional utilities** - map, filter, reduce, pipe, compose
- **Avoid classes unless necessary** - prefer object literals and functions

## Development Workflow

1. **Analyze requirements** → identify affected layers
2. **Schema first** (if needed) → update database schema
3. **Business logic** → implement in server layer
4. **UI layer** → RSC/client split with proper boundaries
5. **Testing** → unit, integration, and component tests
6. **Quality checks** → typecheck, lint, test

## Acceptance Checklist

Before completing any feature:

- [ ] FILES.md updated with any new files or changes
- [ ] RSC by default; client components only where required
- [ ] All inputs validated and errors properly handled
- [ ] No internal fetch/route handlers used for app-to-app communication
- [ ] Database queries isolated in dedicated modules
- [ ] Business logic separated into service layer
- [ ] Custom error classes used for error handling
- [ ] Functional programming patterns used (functions over classes)
- [ ] Composition over inheritance preferred
- [ ] Constants defined instead of hardcoded values
- [ ] Docstrings written for functions and complex logic
- [ ] No superfluous comments - code is self-documenting
- [ ] Tests added and passing (unit, integration, component)
- [ ] TypeScript strict mode compliance
- [ ] Linting passes without errors
- [ ] Accessible UI (labels, roles, keyboard navigation)

## Commands

```bash
# Development
pnpm dev          # Start development server
pnpm build        # Build for production
pnpm start        # Start production server

# Quality
pnpm typecheck    # TypeScript check
pnpm lint         # ESLint
pnpm test         # Run tests
pnpm test:watch   # Watch mode tests

# Database
pnpm db:generate  # Generate migrations
pnpm db:migrate   # Run migrations
pnpm db:seed      # Seed database

# UI Components
pnpm dlx shadcn@latest add <component>  # Add shadcn/ui component
```

### FILES.md Creation Workflow

**Step 1: Check for Existence**
```bash
# Always check first
ls -la FILES.md 2>/dev/null || echo "FILES.md does not exist - safe to create"
```

**Step 2: Create Only If Missing**
- If `FILES.md` exists: Skip creation, proceed to update existing file
- If `FILES.md` missing: Create comprehensive documentation of all files and folders
- Include hierarchical structure with relative paths
- One clear sentence per file describing its purpose

**Step 3: Update Workflow**
- When adding files: Append new entries to appropriate sections
- When removing files: Remove corresponding entries
- When refactoring: Update descriptions to reflect new purposes
- Maintain alphabetical order within sections for consistency

### FILES.md Template Structure

```markdown
# [Project Name] - File Structure Documentation

This file lists every file and folder with their purpose. **Update immediately when adding/removing files.**

## Root Level
- `filename.ext` - Purpose description

## Source Code (/src)
### Components (/src/components)
- `Component.tsx` - Component purpose and functionality

### Pages (/src/pages)  
- `Page.tsx` - Page purpose and user functionality

### Utilities (/src/lib)
- `utils.ts` - Utility functions and helpers
```
