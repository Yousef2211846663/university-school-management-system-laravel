# University Management System (Laravel)

A full-featured University Management System built with Laravel, designed for Admins, Teachers, and Students.  
Features include CRUD operations, academic management, and secure authentication.

## Features
- **Admin Dashboard** – Manage users, subjects, semesters, and academic records.
- **Teacher Dashboard** – Grade submissions, class management, and student performance tracking.
- **Student Dashboard** – View grades, request subjects, and access academic info.
- Role-based authentication (Admin / Teacher / Student)
- Clean MVC structure & Eloquent ORM relationships

## Tech Stack
- Laravel 10
- MySQL Database
- Blade Templates
- Bootstrap / TailwindCSS

## Installation
```bash
git clone https://github.com/yourusername/university-school-management-system-laravel.git
cd university-school-management-system-laravel
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
