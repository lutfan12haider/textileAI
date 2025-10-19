# Textile Ops (Frontend)

A production-minded React + TypeScript app scaffold for a textile operations system featuring YMS (Yarn Management System) and ORTS (Order Receiving & Tracking System). It includes MSW mock API, RBAC, forms with Zod, tables, charts, and PDF generation.

## Stack
- Vite + React + TypeScript
- Tailwind CSS (basic components) + lucide-react icons
- React Router v6+
- Redux Toolkit (auth & RBAC)
- TanStack Query (server state) + TanStack Table (extensible table base)
- React Hook Form + Zod
- Axios
- Recharts
- MSW (Mock Service Worker)
- Vitest + React Testing Library
- ESLint + Prettier + Husky

> Note: shadcn/ui is not generated via CLI in this scaffold but you can add it later. Tailwind-based components are used for now.

## Quick Start
```bash
npm install
npm run dev
```
The app auto-starts MSW in development. Default base URL: `/api`.

### Demo Users
- admin@demo.com / Admin#123
- knitting@demo.com / Knitting#123
- dyeing@demo.com / Dyeing#123
- trims@demo.com / Trims#123
- merchant@demo.com / Merchant#123
- viewer@demo.com / #123

## Features Implemented
- Auth + role guard
- Vendors CRUD (client) with server-generated ID prefix `P`
- Yarn Contracts list + detail + receipts; stock auto calc; status pending/completed
- Orders list + create/edit with multi-sizes and up to 4 trims; JSON extra fields
- PO preview & PDF download
- Assign PO to departments (Knitting/Dyeing/Trims)
- Department pages to add Receiving/Delivery
- PO Summary with cumulative data and chart
- MSW mock backend with realistic seed data and endpoints

## Swap to Real Backend
- Set `VITE_API_BASE_URL` to your server (e.g., `https://api.example.com`).
- Remove `enableMocking()` call in `src/main.tsx` and delete `src/mocks` usage.
- Wire Axios instance headers for auth as needed.

## Scripts
- `npm run dev` – start dev server with MSW
- `npm run build` – production build
- `npm run preview` – preview prod build
- `npm run test` – Vitest
- `npm run lint` – ESLint

## Assumptions
- Minimal UI kit; shadcn/ui can be added later.
- Some flows are simplified to keep the footprint reasonable (e.g., contracts creation).

## Folder Structure
See `src/` directories in the codebase for modules (auth, yms, orts, departments, admin, mocks, services).

## License
MIT


## Themes & 3D Background
- Multi-theme color system: Theme A (Default, #2563EB/#06B6D4), Theme B (#7C3AED/#06B6D4), Theme C (High-contrast, #0EA5E9/#22C55E).
- Toggle dark/light and Theme A/B/C from the header. Choices are persisted to localStorage and applied on `<html>` (e.g., `theme-a`, `theme-b`, `theme-c`, and `dark`).
- Subtle animated textile 3D background (React Three Fiber + drei) is rendered once at the root and respects `prefers-reduced-motion`.
