# Code Wiki - Next.js Dashboard Application

## Table of Contents
- [Project Overview](#project-overview)
- [Project Architecture](#project-architecture)
- [Directory Structure](#directory-structure)
- [Major Modules](#major-modules)
  - [App Module (Routing & Pages)](#app-module-routing--pages)
  - [UI Components Module](#ui-components-module)
  - [Library Module (Data & Utilities)](#library-module-data--utilities)
  - [API Routes Module](#api-routes-module)
- [Key Classes and Functions](#key-classes-and-functions)
- [Type Definitions](#type-definitions)
- [Dependency Relationships](#dependency-relationships)
- [Running the Project](#running-the-project)

---

## Project Overview

This is a **Next.js Dashboard Application** built as part of the Next.js App Router Course. It's a full-stack web application demonstrating modern Next.js patterns including:

- **App Router** architecture with file-based routing
- **Server Components** for optimized performance
- **PostgreSQL** database integration
- **Tailwind CSS** for styling
- **TypeScript** for type safety

The application manages invoices, customers, and revenue data for a fictional company called "Acme".

---

## Project Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Browser                         │
└─────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────┐
│                    Next.js App Router                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Pages     │  │   Layouts   │  │  API Routes │          │
│  │  (app/*)    │  │ (layout.tsx)│  │ (route.ts)  │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────┐
│                    UI Components Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  Dashboard   │  │   Invoices   │  │  Customers   │       │
│  │  Components  │  │  Components  │  │  Components  │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────┐
│                    Data Access Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   lib/data   │  │lib/definitions│  │  lib/utils  │       │
│  │   (queries)  │  │   (types)    │  │  (helpers)  │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────┐
│                    PostgreSQL Database                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  users   │  │customers │  │ invoices │  │ revenue  │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js (latest) with App Router |
| Language | TypeScript 5.7.3 |
| UI Library | React (latest) |
| Styling | Tailwind CSS 3.4.17 |
| Database | PostgreSQL (via `postgres` library) |
| Authentication | NextAuth.js 5.0.0-beta.25 |
| Icons | Heroicons React 2.2.0 |
| Validation | Zod 3.25.17 |
| Password Hashing | bcrypt 5.1.1 |

---

## Directory Structure

```
/workspace
├── app/                          # Next.js App Router directory
│   ├── dashboard/                # Dashboard route group
│   │   ├── customers/            # Customers page
│   │   │   └── page.tsx
│   │   ├── invoices/             # Invoices page
│   │   │   └── page.tsx
│   │   ├── layout.tsx            # Dashboard layout with sidebar
│   │   └── page.tsx              # Dashboard home page
│   ├── lib/                      # Core library functions
│   │   ├── data.ts               # Database query functions
│   │   ├── definitions.ts        # TypeScript type definitions
│   │   ├── placeholder-data.ts   # Seed data for database
│   │   └── utils.ts              # Utility helper functions
│   ├── query/                    # API route for queries
│   │   └── route.ts
│   ├── seed/                     # Database seeding API route
│   │   └── route.ts
│   ├── ui/                       # Reusable UI components
│   │   ├── customers/            # Customer-related components
│   │   ├── dashboard/            # Dashboard-specific components
│   │   ├── invoices/             # Invoice-related components
│   │   ├── acme-logo.tsx
│   │   ├── button.tsx
│   │   ├── fonts.ts
│   │   ├── global.css
│   │   ├── home.module.css
│   │   ├── login-form.tsx
│   │   ├── search.tsx
│   │   └── skeletons.tsx
│   ├── layout.tsx                # Root layout
│   └── page.tsx                  # Home page
├── public/                       # Static assets
│   ├── customers/                # Customer profile images
│   ├── favicon.ico
│   └── hero-*.png                # Hero images
├── .env.example                  # Environment variables template
├── next.config.ts                # Next.js configuration
├── package.json                  # Dependencies and scripts
├── postcss.config.js             # PostCSS configuration
├── tailwind.config.ts            # Tailwind CSS configuration
└── tsconfig.json                 # TypeScript configuration
```

---

## Major Modules

### App Module (Routing & Pages)

The App Module handles all routing and page rendering using Next.js App Router conventions.

#### Root Layout ([app/layout.tsx](app/layout.tsx))
- **Purpose**: Defines the root HTML structure for all pages
- **Key Features**:
  - Imports global CSS styles
  - Configures Inter font family
  - Sets up antialiasing for text rendering

#### Home Page ([app/page.tsx](app/page.tsx))
- **Purpose**: Landing page for unauthenticated users
- **Components Used**:
  - `AcmeLogo` - Company branding
  - `ArrowRightIcon` - Navigation indicator
  - Hero images for desktop/mobile
- **Features**:
  - Responsive layout with flexbox
  - Link to login page
  - Dynamic image rendering based on screen size

#### Dashboard Layout ([app/dashboard/layout.tsx](app/dashboard/layout.tsx))
- **Purpose**: Provides consistent layout for all dashboard pages
- **Structure**:
  - Side navigation (fixed width on desktop)
  - Main content area (scrollable)
- **Responsive Design**:
  - Mobile: Full-width sidebar
  - Desktop: 64px fixed sidebar with scrollable content

#### Dashboard Pages

| Page | Path | Description |
|------|------|-------------|
| Home | `/dashboard` | Main dashboard overview |
| Invoices | `/dashboard/invoices` | Invoice management |
| Customers | `/dashboard/customers` | Customer management |

---

### UI Components Module

The UI Module contains all reusable React components organized by feature domain.

#### Dashboard Components ([app/ui/dashboard/](app/ui/dashboard/))

##### SideNav ([sidenav.tsx](app/ui/dashboard/sidenav.tsx))
```typescript
export default function SideNav()
```
- **Purpose**: Main navigation sidebar for dashboard
- **Features**:
  - Logo link to home
  - Navigation links via `NavLinks` component
  - Sign out button
  - Responsive design (hidden on mobile)

##### NavLinks ([nav-links.tsx](app/ui/dashboard/nav-links.tsx))
```typescript
export default function NavLinks()
```
- **Purpose**: Renders navigation menu items
- **Features**:
  - Uses `'use client'` directive for client-side interactivity
  - Active state highlighting via `usePathname` hook
  - Icon + text navigation items
- **Navigation Items**:
  - Home (`/dashboard`)
  - Invoices (`/dashboard/invoices`)
  - Customers (`/dashboard/customers`)

##### CardWrapper & Card ([cards.tsx](app/ui/dashboard/cards.tsx))
```typescript
export default async function CardWrapper()
export function Card({ title, value, type }: CardProps)
```
- **Purpose**: Display summary statistics cards
- **Card Types**:
  - `collected` - Total paid invoices
  - `pending` - Total pending invoices
  - `invoices` - Total invoice count
  - `customers` - Total customer count

##### RevenueChart ([revenue-chart.tsx](app/ui/dashboard/revenue-chart.tsx))
```typescript
export default async function RevenueChart({ revenue }: { revenue: Revenue[] })
```
- **Purpose**: Visualize monthly revenue data
- **Features**:
  - Bar chart visualization
  - Y-axis labels generated dynamically
  - Responsive grid layout

##### LatestInvoices ([latest-invoices.tsx](app/ui/dashboard/latest-invoices.tsx))
```typescript
export default async function LatestInvoices({ latestInvoices }: Props)
```
- **Purpose**: Display the 5 most recent invoices
- **Features**:
  - Customer avatar display
  - Formatted currency amounts
  - Email display

#### Invoice Components ([app/ui/invoices/](app/ui/invoices/))

##### CreateForm ([create-form.tsx](app/ui/invoices/create-form.tsx))
```typescript
export default function Form({ customers }: { customers: CustomerField[] })
```
- **Purpose**: Form for creating new invoices
- **Form Fields**:
  - Customer selection (dropdown)
  - Invoice amount (number input)
  - Status (radio buttons: pending/paid)

##### EditInvoiceForm ([edit-form.tsx](app/ui/invoices/edit-form.tsx))
```typescript
export default function EditInvoiceForm({ invoice, customers }: Props)
```
- **Purpose**: Form for editing existing invoices
- **Features**:
  - Pre-populated form fields
  - Uses `'use client'` directive
  - Default values from invoice prop

##### InvoicesTable ([table.tsx](app/ui/invoices/table.tsx))
```typescript
export default async function InvoicesTable({ query, currentPage }: Props)
```
- **Purpose**: Display paginated, filterable invoice list
- **Features**:
  - Responsive design (table on desktop, cards on mobile)
  - Search functionality
  - Pagination support
  - Update/Delete action buttons

##### Pagination ([pagination.tsx](app/ui/invoices/pagination.tsx))
```typescript
export default function Pagination({ totalPages }: { totalPages: number })
```
- **Purpose**: Navigate through paginated results
- **Features**:
  - Smart ellipsis display for large page counts
  - Previous/Next navigation arrows
  - Active page highlighting

##### Action Buttons ([buttons.tsx](app/ui/invoices/buttons.tsx))
```typescript
export function CreateInvoice()
export function UpdateInvoice({ id }: { id: string })
export function DeleteInvoice({ id }: { id: string })
```
- **Purpose**: Invoice CRUD action buttons
- **Features**:
  - Create: Links to create page
  - Update: Links to edit page
  - Delete: Submit button for deletion

##### InvoiceStatus ([status.tsx](app/ui/invoices/status.tsx))
```typescript
export default function InvoiceStatus({ status }: { status: string })
```
- **Purpose**: Visual status badge for invoices
- **States**:
  - `pending`: Gray badge with clock icon
  - `paid`: Green badge with checkmark icon

##### Breadcrumbs ([breadcrumbs.tsx](app/ui/invoices/breadcrumbs.tsx))
```typescript
export default function Breadcrumbs({ breadcrumbs }: Props)
```
- **Purpose**: Navigation breadcrumb trail
- **Features**:
  - Active state styling
  - Link navigation
  - Separator display

#### Customer Components ([app/ui/customers/](app/ui/customers/))

##### CustomersTable ([table.tsx](app/ui/customers/table.tsx))
```typescript
export default async function CustomersTable({ customers }: Props)
```
- **Purpose**: Display customer list with invoice summaries
- **Features**:
  - Responsive table/card layout
  - Customer avatar display
  - Total invoices, pending, and paid amounts

#### Shared Components ([app/ui/](app/ui/))

##### Button ([button.tsx](app/ui/button.tsx))
```typescript
export function Button({ children, className, ...rest }: ButtonProps)
```
- **Purpose**: Reusable styled button component
- **Features**:
  - Extends native button HTML attributes
  - Customizable via className prop
  - Hover, focus, and active states

##### Search ([search.tsx](app/ui/search.tsx))
```typescript
export default function Search({ placeholder }: { placeholder: string })
```
- **Purpose**: Search input component
- **Features**:
  - Client-side component (`'use client'`)
  - Magnifying glass icon
  - Accessible label

##### Fonts ([fonts.ts](app/ui/fonts.ts))
```typescript
export const inter = Inter({ subsets: ['latin'] })
export const lusitana = Lusitana({ weight: ['400', '700'], subsets: ['latin'] })
```
- **Purpose**: Configure Google Fonts
- **Fonts**:
  - `inter`: Body text
  - `lusitana`: Headings and emphasis

##### AcmeLogo ([acme-logo.tsx](app/ui/acme-logo.tsx))
```typescript
export default function AcmeLogo()
```
- **Purpose**: Company logo component
- **Features**:
  - Globe icon with rotation
  - "Acme" text in Lusitana font

##### Skeletons ([skeletons.tsx](app/ui/skeletons.tsx))
- **Purpose**: Loading state placeholders
- **Components**:
  - `CardSkeleton` - Card loading state
  - `RevenueChartSkeleton` - Chart loading state
  - `LatestInvoicesSkeleton` - Invoice list loading state
  - `TableRowSkeleton` - Table row loading state
  - `DashboardSkeleton` - Full dashboard loading state

##### LoginForm ([login-form.tsx](app/ui/login-form.tsx))
```typescript
export default function LoginForm()
```
- **Purpose**: User authentication form
- **Fields**:
  - Email input
  - Password input (min 6 characters)

---

### Library Module (Data & Utilities)

The Library Module provides core functionality for data access and utility functions.

#### Data Access ([app/lib/data.ts](app/lib/data.ts))

##### Database Connection
```typescript
const sql = postgres(process.env.POSTGRES_URL!, { ssl: 'require' })
```

##### Query Functions

| Function | Parameters | Returns | Description |
|----------|------------|---------|-------------|
| `fetchRevenue()` | - | `Promise<Revenue[]>` | Fetches all revenue records |
| `fetchLatestInvoices()` | - | `Promise<LatestInvoice[]>` | Gets 5 most recent invoices with customer data |
| `fetchCardData()` | - | `Promise<CardData>` | Retrieves dashboard summary statistics |
| `fetchFilteredInvoices(query, currentPage)` | `string, number` | `Promise<InvoicesTable[]>` | Paginated invoice search |
| `fetchInvoicesPages(query)` | `string` | `Promise<number>` | Calculates total pages for pagination |
| `fetchInvoiceById(id)` | `string` | `Promise<InvoiceForm>` | Retrieves single invoice for editing |
| `fetchCustomers()` | - | `Promise<CustomerField[]>` | Gets all customers sorted by name |
| `fetchFilteredCustomers(query)` | `string` | `Promise<CustomersTableType[]>` | Customer search with invoice totals |

##### Key Features:
- **Parallel Queries**: `fetchCardData` uses `Promise.all` for concurrent queries
- **Pagination**: `ITEMS_PER_PAGE = 6` constant
- **Error Handling**: All functions include try-catch blocks
- **Data Transformation**: Amounts converted from cents to dollars

#### Type Definitions ([app/lib/definitions.ts](app/lib/definitions.ts))

##### Entity Types

```typescript
type User = {
  id: string;
  name: string;
  email: string;
  password: string;
}

type Customer = {
  id: string;
  name: string;
  email: string;
  image_url: string;
}

type Invoice = {
  id: string;
  customer_id: string;
  amount: number;
  date: string;
  status: 'pending' | 'paid';  // String union type
}

type Revenue = {
  month: string;
  revenue: number;
}
```

##### View Model Types

```typescript
type LatestInvoice = {
  id: string;
  name: string;
  image_url: string;
  email: string;
  amount: string;  // Formatted currency string
}

type InvoicesTable = {
  id: string;
  customer_id: string;
  name: string;
  email: string;
  image_url: string;
  date: string;
  amount: number;
  status: 'pending' | 'paid';
}

type CustomersTableType = {
  id: string;
  name: string;
  email: string;
  image_url: string;
  total_invoices: number;
  total_pending: number;
  total_paid: number;
}
```

#### Utility Functions ([app/lib/utils.ts](app/lib/utils.ts))

| Function | Parameters | Returns | Description |
|----------|------------|---------|-------------|
| `formatCurrency(amount)` | `number` | `string` | Converts cents to USD currency string |
| `formatDateToLocal(dateStr, locale?)` | `string, string` | `string` | Formats date to locale-specific string |
| `generateYAxis(revenue)` | `Revenue[]` | `{ yAxisLabels, topLabel }` | Generates chart Y-axis labels |
| `generatePagination(currentPage, totalPages)` | `number, number` | `(number \| '...')[]` | Creates pagination array with ellipsis |

##### Example Usage:
```typescript
formatCurrency(15795)  // "$157.95"
formatDateToLocal('2023-06-09')  // "Jun 9, 2023"
generatePagination(5, 10)  // [1, '...', 4, 5, 6, '...', 10]
```

#### Placeholder Data ([app/lib/placeholder-data.ts](app/lib/placeholder-data.ts))

Seed data for database initialization:
- **Users**: 1 admin user
- **Customers**: 6 sample customers
- **Invoices**: 13 sample invoices
- **Revenue**: 12 months of revenue data

---

### API Routes Module

#### Seed Route ([app/seed/route.ts](app/seed/route.ts))

```typescript
export async function GET()
```

- **Purpose**: Initialize database with seed data
- **Endpoint**: `GET /seed`
- **Operations**:
  1. Creates `users` table with UUID primary key
  2. Creates `customers` table
  3. Creates `invoices` table with foreign key to customers
  4. Creates `revenue` table
  5. Inserts seed data with hashed passwords

##### Database Schema:

```sql
-- Users Table
CREATE TABLE users (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email TEXT NOT NULL UNIQUE,
  password TEXT NOT NULL
);

-- Customers Table
CREATE TABLE customers (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  image_url VARCHAR(255) NOT NULL
);

-- Invoices Table
CREATE TABLE invoices (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  customer_id UUID NOT NULL,
  amount INT NOT NULL,
  status VARCHAR(255) NOT NULL,
  date DATE NOT NULL
);

-- Revenue Table
CREATE TABLE revenue (
  month VARCHAR(4) NOT NULL UNIQUE,
  revenue INT NOT NULL
);
```

#### Query Route ([app/query/route.ts](app/query/route.ts))

- **Purpose**: Placeholder for custom SQL queries
- **Status**: Currently commented out, returns placeholder message

---

## Key Classes and Functions

### Component Hierarchy

```
RootLayout
├── AcmeLogo
├── Page (Home)
│   ├── AcmeLogo
│   └── Image (Hero)
│
└── DashboardLayout
    ├── SideNav
    │   ├── AcmeLogo
    │   ├── NavLinks
    │   │   └── Link (×3)
    │   └── SignOutButton
    │
    ├── DashboardPage
    │   ├── CardWrapper
    │   │   └── Card (×4)
    │   ├── RevenueChart
    │   └── LatestInvoices
    │
    ├── InvoicesPage
    │   ├── Search
    │   ├── CreateInvoice
    │   ├── InvoicesTable
    │   │   ├── InvoiceStatus
    │   │   ├── UpdateInvoice
    │   │   └── DeleteInvoice
    │   └── Pagination
    │
    └── CustomersPage
        ├── Search
        └── CustomersTable
```

### Data Flow

```
User Action
    │
    ▼
Page Component (Server Component)
    │
    ▼
Data Function (lib/data.ts)
    │
    ▼
PostgreSQL Query
    │
    ▼
Type Casting (definitions.ts)
    │
    ▼
Utility Transformation (utils.ts)
    │
    ▼
UI Component Rendering
```

---

## Type Definitions

### Type Hierarchy Diagram

```
Base Types (Database Models)
├── User
├── Customer
├── Invoice
└── Revenue

View Types (UI Models)
├── LatestInvoice (extends Invoice with formatted amount)
├── LatestInvoiceRaw (raw database version)
├── InvoicesTable (joined invoice + customer data)
├── CustomersTableType (customer with invoice aggregates)
├── FormattedCustomersTable (formatted currency strings)
├── CustomerField (simple id + name)
└── InvoiceForm (edit form data)
```

---

## Dependency Relationships

### Package Dependencies

```
package.json
├── Production Dependencies
│   ├── next (Framework)
│   ├── react (UI Library)
│   ├── react-dom (React DOM)
│   ├── typescript (Type System)
│   ├── postgres (Database Client)
│   ├── next-auth (Authentication)
│   ├── bcrypt (Password Hashing)
│   ├── zod (Validation)
│   ├── clsx (Class Name Utility)
│   ├── use-debounce (Debounce Hook)
│   ├── @heroicons/react (Icons)
│   ├── @tailwindcss/forms (Form Styles)
│   ├── tailwindcss (CSS Framework)
│   ├── postcss (CSS Processing)
│   └── autoprefixer (CSS Vendor Prefixes)
│
└── Development Dependencies
    ├── @types/bcrypt
    ├── @types/node
    ├── @types/react
    └── @types/react-dom
```

### Module Dependencies

```
app/page.tsx
├── app/ui/acme-logo.tsx
│   └── app/ui/fonts.ts (lusitana)
├── app/ui/fonts.ts (lusitana)
└── app/ui/home.module.css

app/dashboard/layout.tsx
└── app/ui/dashboard/sidenav.tsx
    ├── app/ui/dashboard/nav-links.tsx
    │   └── app/ui/fonts.ts (clsx)
    └── app/ui/acme-logo.tsx

app/ui/dashboard/cards.tsx
├── app/ui/fonts.ts (lusitana)
└── @heroicons/react

app/ui/invoices/table.tsx
├── app/ui/invoices/buttons.tsx
├── app/ui/invoices/status.tsx
├── app/lib/utils.ts
└── app/lib/data.ts

app/lib/data.ts
├── postgres
├── app/lib/definitions.ts
└── app/lib/utils.ts
```

### Configuration Dependencies

```
tsconfig.json
├── baseUrl: "."
├── paths: { "@/*": ["./*"] }  → Enables @/ imports
└── plugins: [{ "name": "next" }]

tailwind.config.ts
├── content: ['./app/**/*.{js,ts,jsx,tsx,mdx}']
├── theme.extend
│   ├── gridTemplateColumns: { '13': '...' }
│   └── colors: { blue: { 400, 500, 600 } }
└── plugins: ['@tailwindcss/forms']

postcss.config.js
└── plugins: { tailwindcss, autoprefixer }
```

---

## Running the Project

### Prerequisites

1. **Node.js** (v18 or higher)
2. **pnpm** (recommended) or npm/yarn
3. **PostgreSQL database** (Vercel Postgres or local)

### Installation

```bash
# Install dependencies
pnpm install
```

### Environment Setup

1. Copy the environment template:
```bash
cp .env.example .env.local
```

2. Configure the following variables:
```env
POSTGRES_URL=your_postgres_connection_url
POSTGRES_PRISMA_URL=your_prisma_url
POSTGRES_URL_NON_POOLING=your_non_pooling_url
POSTGRES_USER=your_username
POSTGRES_HOST=your_host
POSTGRES_PASSWORD=your_password
POSTGRES_DATABASE=your_database

# Generate with: openssl rand -base64 32
AUTH_SECRET=your_auth_secret
AUTH_URL=http://localhost:3000/api/auth
```

### Database Seeding

```bash
# Seed the database (run once)
# Visit: http://localhost:3000/seed
# Or use curl:
curl http://localhost:3000/seed
```

### Development Commands

```bash
# Start development server with Turbopack
pnpm dev

# Build for production
pnpm build

# Start production server
pnpm start
```

### Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `dev` | `next dev --turbopack` | Start development server with Turbopack |
| `build` | `next build` | Build production bundle |
| `start` | `next start` | Start production server |

### Development Server

After running `pnpm dev`, the application will be available at:
- **Local**: http://localhost:3000
- **Network**: http://[your-ip]:3000

### Project Structure for Development

```
Development Workflow:
1. Modify components in app/ui/
2. Update data functions in app/lib/data.ts
3. Add types in app/lib/definitions.ts
4. Create new pages in app/ directory
5. Test at localhost:3000
```

### Build and Deploy

```bash
# Create production build
pnpm build

# Test production build locally
pnpm start

# Deploy to Vercel (recommended)
# Connect GitHub repo to Vercel for automatic deployments
```

---

## Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js Learn Course](https://nextjs.org/learn)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [NextAuth.js Documentation](https://next-auth.js.org/)

---

*This Code Wiki was generated for the Next.js Dashboard Application - a learning project from the Next.js App Router Course.*
