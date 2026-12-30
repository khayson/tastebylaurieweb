# Taste By Laurie

The website for Taste By Laurie, a catering business in Accra, Ghana. It presents the services, shows past events and lets visitors ask about a booking.

## What it does

- **Services:** detail pages for weddings, corporate events and private events
- **Menu downloads:** as a PDF or an Excel file
- **Past events:** a gallery with a page for each event
- **Testimonials** from clients
- **Enquiries** sent through WhatsApp
- **Admin area:** staff sign in to manage past events and testimonials

## Stack

Laravel 11, PHP 8.2 or later, Livewire 3, Alpine.js, Tailwind CSS, Vite and MySQL.

## Run it locally

Create a MySQL database called `tastebylaurieweb`, then:

```bash
git clone https://github.com/khayson/tastebylaurieweb.git
cd tastebylaurieweb
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan storage:link
npm run build
php artisan serve
```

Set the `DB_*` values in `.env` before migrating if yours differ from the defaults. The site opens at http://127.0.0.1:8000.

## Tests

```bash
php artisan test
```
