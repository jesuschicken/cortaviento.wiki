## Instalar Laravel
`sudo composer create-project laravel/laravel Paraventuras --prefer-dist`  

##Instalar Scaffolding Lib
###1. Instalar con composer  

`sudo composer create-project laravel/laravel Paraventuras --prefer-dist`

### 2.Abrir config/app.php y, agregar al array providers:  

"Laralib\L5scaffold\GeneratorsServiceProvider::class"

### 3.En archivo "/vendor/laralib/l5scaffold/src/Commands/ScaffoldMakeCommand.php" cambiar  
`use Illuminate\Foundation\Composer` por `use Illuminate\Support\Composer`  

##Config .env file
`DB_HOST=localhost`  
`DB_DATABASE=paraventuras_db`  
`DB_USERNAME=root`  
`DB_PASSWORD=ppackkck`  

##Migrations  
`php artisan make:migration create_people_table --create=people`  
`php artisan make:migration create_pilots_table --create=pilots`  
`php artisan make:migration create_types_table --create=pilots_types`  
`php artisan make:migration create_pilots_types_table --create=pilots_pilots_types`  
`php artisan make:migration create_sites_table --create=sites`  
`php artisan make:migration create_tariffs_table --create=tariffs`  
`php artisan make:migration create_sites_tariffs_table --create=sites_tariffs`   
`php artisan make:migration create_pilots_sites_table --create=sites_pilots`  
`php artisan make:migration create_agendas_table --create=agendas`  
`php artisan make:migration create_reservations_table --create=reservations`  
`php artisan make:migration create_reservations_states_table --create=reservations_states`  
`php artisan make:migration create_visits_table --create=visits`  
`php artisan make:migration create_session_logs_table --create=session_logs`  
`php artisan make:migration create_cities_table --create=cities`  
`php artisan make:migration create_states_table --create=states`  
`php artisan make:migration create_countries_table --create=countries`  
`php artisan make:migration create_agendas_states_state_table --create=agendas_states`  
`php artisan make:migration create_images_sites_table --create=images_sites`  
`php artisan make:migration create_images_pilots_table --create=images_pilots`  
`php artisan make:migration create_images_agendas_table --create=images_reservations`  
`php artisan make:migration add_foreign_keys`  

##Models  
`php artisan make:model Role`  
`php artisan make:model Person`  
`php artisan make:model Pilot`  
`php artisan make:model Type`  
`php artisan make:model Site`  
`php artisan make:model Site_Tariff`  
`php artisan make:model Tariff`  
`php artisan make:model Agenda`  
`php artisan make:model Agendas_States`  
`php artisan make:model Reservation`  
`php artisan make:model Reservation_State`   
`php artisan make:model Visit`  
`php artisan make:model Session_Log`  
`php artisan make:model City`  
`php artisan make:model State`  
`php artisan make:model Country`  
`php artisan make:model Image_Site`  
`php artisan make:model Image_Pilot`  
`php artisan make:model Image_Agenda`    