# FreelanceFlow

# Enterprise-Level Portfolio SaaS Application

---

# Project Introduction

FreelanceFlow is a modern enterprise-style SaaS dashboard application designed for freelancers, developers, designers, consultants, agencies, and small business owners.

This application helps users manage:

* Clients
* Projects
* Tasks
* Invoices
* Payments
* Expenses
* Revenue analytics
* Dashboard statistics
* Financial tracking
* Productivity workflows

This project is NOT a simple practice application.

The project is being developed as a professional portfolio-level SaaS product to demonstrate real-world frontend engineering, scalable architecture, clean code principles, reusable systems, modern dashboard design, and production-style development workflows.

---

# Main Project Vision

The main purpose of this project is to create a portfolio application that looks and feels like a real startup product.

The application must demonstrate:

* Professional frontend engineering
* Scalable architecture
* Clean folder organization
* Real business logic
* Professional SaaS UI/UX
* Modern dashboard systems
* Responsive layouts
* Reusable component architecture
* Type-safe frontend development
* Advanced frontend structure
* State management
* Performance optimization
* Production-ready coding standards

---

# Main Project Goals

This project must help demonstrate the following skills:

## Frontend Engineering

* React architecture
* Next.js App Router
* TypeScript architecture
* Component composition
* Reusable UI systems
* State management
* API integration
* Form systems
* Dashboard systems
* Responsive layouts
* Modern SaaS UI patterns

---

## System Design Understanding

The project should also demonstrate understanding of:

* Feature-based architecture
* Scalable frontend structure
* Data organization
* API layer separation
* Cache planning
* Database planning
* Authentication structure
* Performance optimization
* UI scalability

---

# Detailed Project Folder Structure

src/
│
├── app/
│   │
│   ├── (public)/
│   │   ├── page.tsx
│   │   ├── pricing/
│   │   ├── features/
│   │   └── about/
│   │
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   │
│   │   ├── register/
│   │   │   └── page.tsx
│   │   │
│   │   └── forgot-password/
│   │       └── page.tsx
│   │
│   ├── (dashboard)/
│   │   │
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   │
│   │   ├── clients/
│   │   │   ├── page.tsx
│   │   │   ├── create/
│   │   │   └── [id]/
│   │   │
│   │   ├── projects/
│   │   │   ├── page.tsx
│   │   │   ├── create/
│   │   │   └── [id]/
│   │   │
│   │   ├── tasks/
│   │   │   ├── page.tsx
│   │   │   └── [id]/
│   │   │
│   │   ├── invoices/
│   │   │   ├── page.tsx
│   │   │   ├── create/
│   │   │   └── [id]/
│   │   │
│   │   ├── payments/
│   │   │   └── page.tsx
│   │   │
│   │   ├── settings/
│   │   │   └── page.tsx
│   │   │
│   │   └── profile/
│   │       └── page.tsx
│   │
│   ├── api/
│   │   ├── auth/
│   │   ├── clients/
│   │   ├── projects/
│   │   ├── tasks/
│   │   ├── invoices/
│   │   └── payments/
│   │
│   ├── globals.css
│   ├── layout.tsx
│   └── not-found.tsx
│
│
├── features/
│   │
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── validations/
│   │   ├── types/
│   │   └── utils/
│   │
│   ├── dashboard/
│   │   ├── components/
│   │   ├── charts/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── types/
│   │   └── utils/
│   │
│   ├── clients/
│   │   ├── components/
│   │   ├── tables/
│   │   ├── forms/
│   │   ├── modals/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── validations/
│   │   ├── types/
│   │   ├── constants/
│   │   ├── utils/
│   │   └── data/
│   │
│   ├── projects/
│   │   ├── components/
│   │   ├── tables/
│   │   ├── forms/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── validations/
│   │   ├── types/
│   │   ├── constants/
│   │   └── utils/
│   │
│   ├── tasks/
│   │   ├── board/
│   │   ├── components/
│   │   ├── forms/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── validations/
│   │   ├── types/
│   │   └── utils/
│   │
│   ├── invoices/
│   │   ├── components/
│   │   ├── tables/
│   │   ├── forms/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── validations/
│   │   ├── types/
│   │   ├── constants/
│   │   └── utils/
│   │
│   ├── payments/
│   │   ├── components/
│   │   ├── tables/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── utils/
│   │
│   └── settings/
│       ├── components/
│       ├── forms/
│       ├── hooks/
│       ├── services/
│       ├── types/
│       └── utils/
│
│
├── components/
│   │
│   ├── ui/
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── dialog.tsx
│   │   ├── modal.tsx
│   │   ├── table.tsx
│   │   ├── card.tsx
│   │   ├── badge.tsx
│   │   ├── dropdown.tsx
│   │   ├── tabs.tsx
│   │   ├── skeleton.tsx
│   │   ├── spinner.tsx
│   │   └── tooltip.tsx
│   │
│   ├── shared/
│   │   ├── logo/
│   │   ├── language-switcher/
│   │   ├── dark-mode-toggle/
│   │   ├── search/
│   │   ├── empty-state/
│   │   ├── loading/
│   │   ├── error-state/
│   │   └── pagination/
│   │
│   └── layout/
│       ├── sidebar/
│       ├── header/
│       ├── mobile-menu/
│       ├── dashboard-layout/
│       ├── auth-layout/
│       └── footer/
│
│
├── lib/
│   │
│   ├── utils/
│   │   ├── cn.ts
│   │   ├── format-date.ts
│   │   ├── format-currency.ts
│   │   └── generate-id.ts
│   │
│   ├── validations/
│   │   ├── auth.schema.ts
│   │   ├── client.schema.ts
│   │   ├── project.schema.ts
│   │   └── invoice.schema.ts
│   │
│   ├── constants/
│   │   ├── routes.ts
│   │   ├── sidebar-links.ts
│   │   ├── invoice-status.ts
│   │   └── languages.ts
│   │
│   ├── db/
│   │   ├── prisma.ts
│   │   └── queries/
│   │
│   ├── redis/
│   │   └── redis.ts
│   │
│   └── config/
│       ├── site.ts
│       └── env.ts
│
│
├── hooks/
│   ├── use-mobile.ts
│   ├── use-theme.ts
│   ├── use-debounce.ts
│   ├── use-pagination.ts
│   └── use-toggle.ts
│
│
├── store/
│   │
│   ├── slices/
│   │   ├── auth-slice.ts
│   │   ├── theme-slice.ts
│   │   ├── language-slice.ts
│   │   └── sidebar-slice.ts
│   │
│   ├── providers/
│   │   └── store-provider.tsx
│   │
│   └── store.ts
│
│
├── services/
│   ├── api/
│   ├── auth/
│   ├── clients/
│   ├── projects/
│   ├── invoices/
│   └── payments/
│
│
├── types/
│   ├── auth.types.ts
│   ├── client.types.ts
│   ├── project.types.ts
│   ├── invoice.types.ts
│   ├── payment.types.ts
│   └── common.types.ts
│
│
├── data/
│   ├── mock-clients.ts
│   ├── mock-projects.ts
│   ├── mock-invoices.ts
│   └── mock-payments.ts
│
│
├── i18n/
│   ├── locales/
│   │   ├── en.json
│   │   └── az.json
│   │
│   ├── config.ts
│   └── translations.ts
│
│
├── styles/
│   ├── globals.css
│   ├── variables.css
│   └── animations.css
│
│
├── providers/
│   ├── theme-provider.tsx
│   ├── query-provider.tsx
│   └── app-provider.tsx
│
│
└── middleware.ts

```


## Real Business Logic

The application must contain realistic business scenarios such as:

* Client management
* Invoice management
* Revenue tracking
* Payment tracking
* Task workflows
* Project workflows
* Dashboard analytics
* Status systems
* Filtering systems
* Search systems
* Pagination systems

---

# Project Type

Freelancer Client & Finance Management SaaS

---

# Target Audience

This application is designed for:

* Freelancers
* Frontend developers
* Backend developers
* UI/UX designers
* Consultants
* Agencies
* Small business owners
* Service providers

---

# Core Features

# 1. Landing Page

The landing page must look modern, premium, and professional.

The landing page should explain the product clearly.

Sections must include:

* Hero section
* Product introduction
* Features overview
* Dashboard preview
* Statistics section
* Testimonials carousel
* Pricing preview
* FAQ section
* CTA sections
* Footer

---

# 2. Authentication System

Authentication module must include:

* Login page
* Register page
* Forgot password UI
* Password visibility toggle
* Validation
* Error handling
* Loading states
* Responsive design

Future planning:

* JWT authentication
* OAuth providers
* Session management

---

# 3. Dashboard System

Dashboard is one of the most important parts of the project.

Dashboard must include:

* Revenue overview
* Active projects
* Pending invoices
* Paid invoices
* Overdue invoices
* Statistics cards
* Charts
* Analytics widgets
* Recent activities
* Upcoming deadlines

The dashboard should feel like a real SaaS admin panel.

---

# 4. Clients Module

Clients module must include:

* Clients table
* Client cards
* Client details page
* Search functionality
* Filtering system
* Pagination
* Create client
* Edit client
* Delete client
* Client statistics

Client data examples:

* Name
* Email
* Company
* Phone
* Country
* Status
* Revenue
* Active projects

---

# 5. Projects Module

Projects module must include:

* Project list
* Project details
* Project status
* Project progress
* Related client
* Budget
* Deadline
* Search
* Filtering
* Pagination

Project statuses:

* planning
* active
* completed
* cancelled

---

# 6. Tasks Module

Tasks module must include:

* Task board
* Task list
* Task filtering
* Task priorities
* Status management
* Deadlines
* Related project
* Search system

Task statuses:

* todo
* in progress
* review
* completed

Priority system:

* low
* medium
* high
* urgent

---

# 7. Invoice Module

Invoice module must include:

* Invoice list
* Invoice details
* Invoice filtering
* Invoice status system
* Payment tracking
* Due dates
* Amount calculation

Invoice statuses:

* draft
* sent
* paid
* overdue
* cancelled

---

# 8. Payments Module

Payments module must include:

* Payment history
* Revenue summaries
* Pending payments
* Completed payments
* Monthly income overview
* Financial analytics

---

# 9. Settings Module

Settings module must include:

* Dark mode
* Language switcher
* Profile settings
* Password settings
* Preferences
* Notification settings

---

# Technology Stack

---

# Core Stack

* Next.js
* React
* TypeScript
* Tailwind CSS

---

# UI Libraries

Planned libraries:

* shadcn/ui
* Framer Motion
* Recharts
* Lucide React

---

# State Management

* Redux Toolkit

Redux should only be used for global state.

Examples:

* Theme
* Language
* Sidebar
* User state
* Filters

---

# Forms & Validation

* React Hook Form
* Zod

All forms must include:

* Validation
* Error states
* Disabled states
* Loading states
* Accessible inputs

---

# Backend Planning

Later phases may include:

* API Routes
* Server Actions
* Prisma ORM
* PostgreSQL
* Redis Cache

---

# Cache Planning

Redis may later be used for:

* Dashboard caching
* Analytics caching
* Frequently accessed data

LRU cache concepts may also be demonstrated.

---

# Internationalization

The project must support:

* English
* Azerbaijani

Future planning:

* Multi-language scalability

---

# Architecture Philosophy

This project must use scalable feature-based architecture.

The structure must remain:

* modular
* scalable
* readable
* maintainable
* production-ready

---

# Main Architecture Rules

* Do not create giant files.
* Do not mix business logic with UI.
* Keep components reusable.
* Keep features isolated.
* Keep folder naming consistent.
* Keep logic separated.
* Avoid duplicated code.
* Avoid chaotic imports.
* Avoid deeply nested components.

---

# Detailed Folder Structure Philosophy

The project architecture must separate:

* UI layer
* Business logic
* Shared utilities
* Validations
* Services
* State management
* API logic
* Feature logic
* Shared reusable systems

The project must follow enterprise frontend architecture standards.

---

# UI / UX Philosophy

The application must look:

* clean
* modern
* minimal
* premium
* scalable
* professional

UI inspiration:

* Stripe
* Linear
* Vercel
* Notion
* Modern SaaS dashboards

---

# UI Rules

* Use proper spacing
* Use modern typography
* Use responsive layouts
* Use professional tables
* Use reusable modals
* Use reusable forms
* Use loading states
* Use empty states
* Use error states
* Use skeleton loading
* Use smooth transitions

---

# Dark Mode Rules

Dark mode support must be planned from the beginning.

Rules:

* Avoid hardcoded colors
* Use semantic color system
* Components must work in both themes
* Ensure proper contrast

---

# Responsive Design Rules

The application must support:

* Mobile
* Tablet
* Laptop
* Desktop

Responsive design is NOT optional.

All layouts must be responsive from the beginning.

---

# Accessibility Rules

The project should support:

* Semantic HTML
* Keyboard accessibility
* Proper labels
* Proper contrast
* Accessible forms

---

# Performance Rules

The project must avoid:

* Unnecessary rerenders
* Heavy components
* Large uncontrolled states
* Unoptimized lists

The project should include:

* Pagination
* Lazy loading
* Optimized rendering
* Proper memoization when necessary

---

# Cursor AI Development Rules

Cursor AI must be used carefully.

Critical rules:

* Never generate the whole project at once.
* Work feature by feature.
* Work step by step.
* Always review generated code.
* Never allow uncontrolled refactors.
* Never allow Cursor to change unrelated files.
* Keep prompts focused.
* Keep commits small.
* Commit after each completed feature.
* Ask Cursor to explain generated files.

---

# Git Workflow

Main branches:

* main
* develop

Feature branches:

* feature/project-setup
* feature/app-layout
* feature/landing-page
* feature/auth-ui
* feature/dashboard-ui
* feature/clients-module
* feature/projects-module
* feature/tasks-module
* feature/invoices-module
* feature/payments-module
* feature/settings-module
* feature/i18n
* feature/dark-mode
* feature/final-polish

---

# Commit Message Rules

Examples:

* feat: create dashboard sidebar
* feat: implement clients table
* feat: add invoice status system
* fix: resolve dark mode issue
* refactor: improve dashboard structure
* docs: update project readme
* style: improve dashboard spacing

---

# Development Phases

# Phase 1 — Foundation

* Project cleanup
* Folder structure
* Base architecture
* Global styles
* Layout preparation

---

# Phase 2 — UI System

* shadcn setup
* Reusable UI components
* Sidebar
* Header
* Layout system

---

# Phase 3 — Landing Page

* Hero
* Features
* Testimonials
* Pricing preview
* CTA sections

---

# Phase 4 — Authentication

* Login
* Register
* Validation
* Error states

---

# Phase 5 — Dashboard

* Statistics cards
* Charts
* Revenue overview
* Widgets

---

# Phase 6 — Clients Module

* CRUD UI
* Tables
* Search
* Pagination

---

# Phase 7 — Projects Module

* Project management
* Progress system
* Status system

---

# Phase 8 — Tasks Module

* Task board
* Priorities
* Workflow management

---

# Phase 9 — Invoices & Payments

* Invoice system
* Payment tracking
* Revenue analytics

---

# Phase 10 — Polish

* Dark mode
* i18n
* Animations
* Loading states
* Error states
* Responsive improvements

---

# Phase 11 — Deployment

* Final cleanup
* Final README
* Screenshots
* Case study
* Vercel deployment

---

# Final Philosophy

This project must feel like a real startup SaaS application.

The main priorities are:

1. Professional architecture
2. Clean frontend engineering
3. Real business logic
4. Reusable systems
5. Modern UI/UX
6. Production-ready structure
7. Strong portfolio presentation
8. Scalable architecture
9. Maintainable codebase
10. Enterprise-level frontend quality
