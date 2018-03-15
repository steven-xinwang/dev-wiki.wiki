## Migration

Generating Migrations
```
php artisan make:migration create_users_table --create=users
```
Running Migrations
```
php artisan migrate
```
Rollback & Migrate In Single Command
```
php artisan migrate:refresh

// Refresh the database and run all database seeds...
php artisan migrate:refresh --seed
```
Reference
https://laravel.com/docs/5.6/migrations

## Seeding

Writing Seeders
```
php artisan make:seeder UsersTableSeeder
```
Running Seeders
```
php artisan db:seed
```

