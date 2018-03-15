## Migration

Generating Migrations
```
$ php artisan make:migration create_users_table --create=users
```
Running Migrations
```
$ php artisan migrate
```
Rollback & Migrate In Single Command
```
$ php artisan migrate:refresh

// Refresh the database and run all database seeds...
$ php artisan migrate:refresh --seed
```
Reference
https://laravel.com/docs/5.6/migrations

## Seeding

Writing Seeders
```
$ php artisan make:seeder UsersTableSeeder
```
Running Seeders
```
$ php artisan db:seed
```
Reference
https://laravel.com/docs/5.6/seeding

## Passport

Install Passport Middleware
```
$ php artisan passport:install
```
```
Out put
Encryption keys generated successfully.
Personal access client created successfully.
Client ID: 1
Client Secret: OUA4IhQj1t3kDRuWZ6N7DQb9h1N3ccXpQw9HS2iz
Password grant client created successfully.
Client ID: 2
Client Secret: oGhkm0EPSjqxJBMkaWNZ6lIuuZoby4ev787yW6cO
```
Use the new "Password grant client"
```php
// Passport Contrller File
class PassportController extends Controller
{
    public function apiLogin(Request $request)
    {
      $host_name = env('APP_URL', 'http://localhost:8888');
      $api_auth_client_id = env('API_AUTH_CLIENT_ID', 1);
...
```
```
// .env file
API_AUTH_CLIENT_ID=2
API_AUTH_CLIENT_SECRET=oGhkm0EPSjqxJBMkaWNZ6lIuuZoby4ev787yW6cO
```
Reference
https://scotch.io/@neo/getting-started-with-laravel-passport
