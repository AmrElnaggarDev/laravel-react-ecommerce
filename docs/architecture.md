# Architecture Overview

This document outlines the current high-level architecture of the application based on implemented features.

## Application Stack & Integration

- **Single Laravel Repository:** Frontend pages and components are integrated directly within the Laravel application using **Inertia.js** and **React (TypeScript)** rather than maintaining a separate frontend repository or standalone public REST API.
- **Styling Layer:** **Tailwind CSS** configured with **DaisyUI (v4)** and **Vite** (including client and SSR build scripts).
- **Admin Panel:** **Filament** admin panel registered via AdminPanelProvider, with authentication routing and redirects configured in AuthenticatedSessionController and outes/web.php. (Note: verify panel access authorization rules for Admin, Vendor, and User roles as admin resources are added.)
- **Database & Authorization:** **SQLite** database with spatie/laravel-permission tables, RolesEnum, PermissionsEnum, User model (HasRoles), and seeders.

## Future Architecture Additions

- Domain models, policies, admin resources, storefront commerce workflows, and any additional documentation will be added progressively as features are built.
