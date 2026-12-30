# featslice

CLI for scaffolding, refactoring, and enforcing feature-sliced folder structures in React and Next.js projects.

[![npm](https://img.shields.io/npm/v/featslice)](https://www.npmjs.com/package/featslice)
[![CI](https://github.com/amir-valizadeh/featslice/actions/workflows/ci.yml/badge.svg)](https://github.com/amir-valizadeh/featslice/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/npm/l/featslice)](https://github.com/amir-valizadeh/featslice/blob/main/LICENSE)

## Quick start

```bash
npx featslice auth login,register,reset-password
npx featslice                                                      # interactive prompts
npx featslice users list,create --from prisma/schema.prisma --model User --query --zod
npx featslice orders list,detail --from src/db/schema.ts --model orders --query
npx featslice check --ci                                           # enforce boundaries in CI
```

Or install globally with `npm install -g featslice`.

`featslice` detects Next.js vs. React from `package.json` / `next.config.*` and automatically targets an existing `src/features`, `src/modules`, `features`, or `modules` directory unless overridden with `-o <dir>`.

## Generated structure

Running `featslice auth login,register` in a Next.js project creates:

```text
src/features/auth/
├── api/services/        # auth.service.ts + index.ts (plus queries/ or actions/ with presets)
├── components/          # shared feature components
├── constants/           # AUTH_ROUTES, AUTH_CONFIG
├── hooks/               # useAuth hook
├── types/               # TypeScript interfaces / schema-derived types
├── utils/               # authUtils
├── login/               # slice: page.tsx + slice-scoped components/
├── register/            # slice: page.tsx + slice-scoped components/
├── layout.tsx           # feature layout
└── index.ts             # Public API barrel
```

React (non-Next.js) projects generate `<slice>/index.tsx` instead of `<slice>/page.tsx`.

## Commands

```bash
# Scaffold a feature (omit args for interactive mode)
featslice [feature] [slices]

# Add slices to an existing or new feature (accepts space- or comma-separated slices + all flags)
featslice add users profile settings
featslice add posts editor,view --server-actions

# Remove a single slice or an entire feature (-d/--dry-run, -y/--yes, -f/--force, -o)
featslice remove auth logout          # alias: featslice rm
featslice rm billing --yes

# List features, slices, shared folders, and active presets (--json, -o)
featslice list                        # alias: featslice ls

# Rename or move features/slices and rewrite relative + tsconfig alias imports (-d, -o)
featslice rename auth identity --dry-run
featslice rename auth/login sign-in
featslice move auth/profile users

# Retrofit stack presets onto an existing feature without modifying slices
featslice preset add billing --query --zod --with-tests

# Audit boundaries, deep cross-feature imports, barrels, and circular deps
featslice check                       # flags: --fix, --ci, --json, -o <dir>

# Output feature dependency graph
featslice graph                       # flags: --format ascii|mermaid|json, --out <file>, -o

# Initialize .featslicerc.json and starter templates
featslice init                        # flags: -y/--yes, -o <dir>, -t/--template-dir <dir>, --no-templates
```

## Scaffolding options

Supported by `featslice [feature] [slices]`, `featslice add`, and (where applicable) `featslice preset add`:

| Flag | Description |
| :--- | :--- |
| `-o, --output <dir>` | Target features directory (overrides config and auto-detection) |
| `-d, --dry-run` | Preview planned changes without writing files |
| `-q, --query` | Generate TanStack Query hooks and query keys factory (`api/queries/`) |
| `-a, --server-actions` | Generate Next.js `'use server'` actions (`api/actions/index.ts`) |
| `-z, --zustand` | Generate typed Zustand store (`store/use<Feature>Store.ts`) |
| `--zod` | Generate Zod validation schemas and DTO types |
| `--from <schemaFile>` | Derive types/Zod schemas from Prisma (`.prisma`), Drizzle/TS (`.ts`), or OpenAPI (`.json`) |
| `--model <name>` | Model or interface name to extract when using `--from` |
| `-t, --with-tests` | Generate React Testing Library component and service/action unit tests |
| `--minimal` | Scaffold only `components/`, `types/`, and slice pages |
| `--no-layout` | Skip generating `layout.tsx` |
| `--no-services` | Skip generating `api/services/` |
| `--no-barrel` | Skip generating root Public API `index.ts` barrel |
| `-f, --force` | Overwrite existing files instead of skipping them |

## Configuration & custom templates

Configure defaults and boundary rules in `.featslicerc.json` (also supports `.featslicerc.js` and `featslice.config.json`):

```json
{
  "outputDir": "src/features",
  "templateDir": ".featslice/templates",
  "publicApi": true,
  "defaultPresets": { "query": true, "zod": true },
  "boundaries": {
    "sharedFeatures": ["auth"],
    "allow": {},
    "deny": { "billing": ["cart"] }
  }
}
```

Files placed in `.featslice/templates` (`slice.tsx`, `service.ts`, `query.ts`, `types.ts`, `layout.tsx`) override built-in templates and support `{{featureName}}`, `{{PascalFeature}}`, `{{sliceName}}`, and `{{PascalSlice}}` placeholders.

## License

[MIT](https://github.com/amir-valizadeh/featslice/blob/main/LICENSE)
