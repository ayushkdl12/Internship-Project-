# InternSync
### The Next-Generation Internship Marketplace for Nepal

InternSync is a modern internship marketplace designed to connect students, aspiring professionals, and organizations across Nepal.

The platform aims to simplify internship discovery, streamline recruitment, and create meaningful career opportunities by bridging the gap between emerging talent and organizations seeking skilled individuals.

Built with a modern technology stack, InternSync focuses on performance, scalability, maintainability, and user experience.

---

## Technology Stack

InternSync is built using modern technologies and tools to ensure a scalable, maintainable, and efficient development experience.

### Core Framework

- **Next.js 16** – React framework with App Router for building modern web applications.
- **TypeScript 5** – Static typing for improved code quality and developer experience.
- **Tailwind CSS 4** – Utility-first CSS framework for responsive and consistent styling.

### UI Components and Styling

- **shadcn/ui** – Accessible and reusable UI components built on Radix UI.
- **Lucide React** – Consistent and lightweight icon library.
- **Framer Motion** – Animation library for smooth transitions and interactions.
- **Next Themes** – Theme management with light and dark mode support.

### Forms and Validation

- **React Hook Form** – Performant and flexible form management.
- **Zod** – Type-safe schema validation and data parsing.

### State Management and Data Fetching

- **Zustand** – Lightweight global state management.
- **TanStack Query** – Server-state management and data synchronization.
- **Fetch API** – Native HTTP request handling.

### Database and Authentication

- **Prisma** – Type-safe ORM for database management and queries.
- **NextAuth.js** – Authentication and session management.

### Advanced UI and Data Features

- **TanStack Table** – Flexible and powerful data table management.
- **DND Kit** – Modern drag-and-drop functionality.
- **Recharts** – Composable charts and data visualization.
- **Sharp** – High-performance image processing.

### Internationalization and Utilities

- **Next Intl** – Internationalization and localization support.
- **Date-fns** – Modern date manipulation and formatting.
- **React Use** – Collection of reusable React hooks.

---

## Key Features

### Modern User Interface
- Reusable and accessible UI components.
- Responsive, mobile-first layouts.
- Smooth animations and interactive elements.
- Light and dark theme support.

### Form Management
- Type-safe form handling.
- Schema-based validation.
- Efficient form state management.

### Data Management
- Advanced tables with sorting, filtering, and pagination.
- Interactive charts and data visualization.
- Drag-and-drop interactions.
- Efficient server-state synchronization.

### Backend Integration
- Authentication infrastructure.
- Database integration with Prisma ORM.
- API communication using the Fetch API.
- Global state management with Zustand.

### Developer Experience
- Fully configured TypeScript environment.
- Modular and maintainable project structure.
- Reusable components and custom hooks.
- Internationalization support.
- Optimized image processing.

---

## Getting Started

Follow the instructions below to set up the project locally.

### Prerequisites

Make sure you have the following installed:

- [Bun](https://bun.sh/)
- [Git](https://git-scm.com/)

A compatible database is also required for database-related functionality.

### 1. Clone the Repository

```bash
git clone <repository-url>
```

Navigate to the project directory:

```bash
cd internsSync
```

### 2. Install Dependencies

Install all project dependencies:

```bash
bun install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory based on the provided environment configuration.

Make sure to configure the required environment variables, including your database connection:

```env
DATABASE_URL="your_database_connection_string"
```

Additional environment variables may be required depending on your authentication and application configuration.

### 4. Set Up the Database

Synchronize the Prisma schema with your database:

```bash
bun run db:push
```

To populate the database with initial data, run:

```bash
bun prisma db seed
```

### 5. Start the Development Server

Run the development server:

```bash
bun run dev
```

The application will be available at:

[http://localhost:3000](http://localhost:3000)

---

## Project Structure

The project follows a modular directory structure based on the Next.js App Router architecture.

```text
src/
├── app/                 # Application routes and pages
├── components/          # Reusable React components
│   └── ui/              # shadcn/ui components
├── hooks/               # Custom React hooks
└── lib/                 # Utility functions and configurations

prisma/                  # Database schema and seed scripts
public/                  # Static assets and public resources
```

---

## Available Components and Capabilities

### UI Components

The project includes a comprehensive collection of reusable components powered by shadcn/ui.

- **Layout:** Card, Separator, Aspect Ratio, Resizable Panels
- **Forms:** Input, Textarea, Select, Checkbox, Radio Group, Switch
- **Feedback:** Alert, Toast Notifications (Sonner), Progress, Skeleton
- **Navigation:** Breadcrumb, Menubar, Navigation Menu, Pagination
- **Overlays:** Dialog, Sheet, Popover, Tooltip, Hover Card
- **Data Display:** Badge, Avatar, Calendar

### Advanced Data Features

- Data tables with sorting, filtering, and pagination.
- Interactive charts and visualizations with Recharts.
- Form validation with React Hook Form and Zod.
- Server-state management with TanStack Query.

### Interactive Features

- Smooth animations and transitions with Framer Motion.
- Drag-and-drop functionality using DND Kit.
- Light and dark theme management.
- Responsive layouts for different screen sizes.

### Backend Integration

- Authentication infrastructure with NextAuth.js.
- Database operations using Prisma ORM.
- API communication using the Fetch API.
- Global state management with Zustand.

### Production and Development Features

- Internationalization with Next Intl.
- Image optimization with Sharp.
- Type-safe development with TypeScript.
- Reusable hooks with React Use.
- Modular and scalable application architecture.

---

## Why InternSync?

InternSync provides a modern foundation for building an internship marketplace tailored to the needs of students, job seekers, and organizations in Nepal.

- **Efficient Development:** Preconfigured tools and development workflows.
- **Modern Interface:** Accessible components and consistent design patterns.
- **Type Safety:** Improved reliability through TypeScript and Zod.
- **Responsive Design:** Mobile-first approach for a consistent experience across devices.
- **Database Integration:** Type-safe database management with Prisma.
- **Authentication:** Ready-to-configure authentication infrastructure.
- **Data Visualization:** Interactive charts and advanced data tables.
- **Internationalization:** Foundation for multilingual experiences.
- **Scalable Architecture:** Organized codebase designed for future expansion.

---

## Contributing

Contributions, suggestions, and feedback are welcome.

To contribute:

1. Fork the repository.
2. Create a focused feature or fix branch.
3. Implement and test your changes.
4. Write a clear commit message and push the branch.
5. Submit a Pull Request.

Please follow the existing project structure and coding conventions when contributing.

### Commit Message Convention

Use the [Conventional Commits](https://www.conventionalcommits.org/) format:

```text
<type>(<optional scope>): <short description>
```

Common types include:

- `feat`: Add a new feature
- `fix`: Resolve a bug
- `docs`: Update documentation
- `refactor`: Improve code without changing behavior
- `test`: Add or update tests
- `chore`: Update tooling or maintenance tasks

Examples:

```text
docs(readme): improve contribution guidelines
feat(internships): add location filters
fix(auth): handle expired sessions
```

---

## License

This project is currently under development.

The licensing terms will be defined as the project evolves.

---

## About InternSync

**InternSync — Connecting Talent with Opportunity.**

Built with the vision of making internship opportunities more accessible and helping connect Nepal's emerging talent with organizations.
````
