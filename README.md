# laravel-multitenant-saas

Multi-tenant SaaS boilerplate built with Laravel 11 and Vue 3. One codebase, isolated data per tenant, custom branding support per organisation.

## What's included

- Tenant identification by subdomain
- Scoped database queries per tenant using a global Eloquent scope
- Custom branding (logo, primary color) stored per tenant and passed to the frontend
- Auth with Laravel Sanctum
- Background jobs with Laravel Horizon
- Real-time notifications via Pusher
- Role-based access using Laratrust (super admin, tenant admin, manager, user)
- Frontend built in Vue 3 with Tailwind CSS and Vite

## Setup

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run dev
```

For queues and real-time:
```bash
php artisan horizon
php artisan reverb:start
```

## Tenant resolution

Tenants are resolved from the subdomain on each request. The `TenantMiddleware` looks up the tenant by subdomain, sets it on the app container, and boots the scoped query filter.

```
acme.yourapp.com    -> Tenant: Acme Corp
globex.yourapp.com  -> Tenant: Globex Ltd
```

## Stack

- PHP 8.2 / Laravel 11
- Vue 3 / Vite / Tailwind CSS
- MySQL
- Redis (sessions, cache, queues)
- Laravel Horizon
- Laravel Reverb
- Pusher
- Laratrust
