# InternSync

### The Next-Generation Internship Marketplace for Nepal

InternSync is an internship marketplace for Nepal that connects students, colleges, and organizations. Students can discover opportunities and manage applications, organizations can publish internships and review candidates, and colleges can support student verification.

## Features

- **Students:** create a profile, browse and save internships, apply, track application status, and view suggested opportunities.
- **Organizations:** publish internship openings, review applications, manage interviews, and track active interns.
- **Colleges:** manage student verification and view application and placement metrics.
- **Platform:** role-based dashboards, notifications, interview scheduling, and certificate verification.

## Technology

- Next.js 16 with the App Router, React 19, and TypeScript
- Tailwind CSS 4 and shadcn/ui (Radix UI)
- Prisma ORM with SQLite
- NextAuth.js for authentication
- React Hook Form and Zod for forms and validation

## Getting started

### Prerequisites

- [Bun](https://bun.sh/)
- Node.js compatible with Next.js 16

### Install and configure

```bash
bun install
```

Create a `.env` file in the project root:

```dotenv
DATABASE_URL="file:./dev.db"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="replace-with-a-long-random-secret"
```

The SQLite database file will be created at `prisma/dev.db`. Keep `.env` out of version control.

### Prepare the database and run the app

```bash
bun run db:generate
bun run db:push
bun run dev
```

Open [http://localhost:3000](http://localhost:3000).

To load the sample users and internship data after preparing the database:

```bash
bun --env-file=.env prisma/seed.ts
```

The seed script creates demo accounts with passwords in `prisma/seed.ts`. Use those credentials only for local development.

## Available scripts

| Command | Description |
| --- | --- |
| `bun run dev` | Start the development server on port 3000 |
| `bun run build` | Create a production build |
| `bun run lint` | Run ESLint |
| `bun run db:generate` | Generate the Prisma client |
| `bun run db:push` | Apply the Prisma schema to the configured database |
| `bun run db:migrate` | Create and apply a development migration |
| `bun run db:reset` | Reset the database and apply migrations |

## Project structure

```text
prisma/      Database schema, migrations, and seed data
public/      Static assets
scripts/     Additional data seeding scripts
src/app/     Next.js pages, layouts, and API routes
src/components/  Shared UI and provider components
src/hooks/   Reusable React hooks
src/lib/     Authentication, database, and application utilities
```

## Contributing

1. Create a branch for your change.
2. Install dependencies with `bun install`.
3. Run `bun run lint` and, for application changes, `bun run build`.
4. Open a pull request describing the change.
