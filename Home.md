##Config .env file
`DB_HOST=localhost`  
`DB_DATABASE=cortaviento_db`  
`DB_USERNAME=root`  
`DB_PASSWORD=ppackkck`  

##Migrations
`php artisan make:migration create_persons_table --create=persons`      
`php artisan make:migration create_pilots_table --create=pilots`   
`php artisan make:migration create_sites_table --create=sites`  
`php artisan make:migration create_pilots_sites_table --create=sites_pilots`  
`php artisan make:migration create_reservations_table --create=reservations`  
`php artisan make:migration create_visits_table --create=visits`  
`php artisan make:migration create_session_logs_table --create=session_logs`  
`php artisan make:migration create_cities_table --create=cities`  
`php artisan make:migration create_states_table --create=states`  
`php artisan make:migration create_countries_table --create=countries`  
`php artisan make:migration create_genders_table --create=genders`  
`php artisan make:migration create_reservation_state_table --create=reservation_states`  
`php artisan make:migration create_images_table --create=images`  
`php artisan make:migration create_equipment_revisions_table --create=equipment_revisions`  
`php artisan make:migration create_backup_revisions_table --create=backup_revisions`  
`php artisan make:migration add_foreign_keys`  

##Models  
`php artisan make:model Person`  
`php artisan make:model Pilot`  
`php artisan make:model Site`  
`php artisan make:model Pilot_Site`  
`php artisan make:model Reservation`  
`php artisan make:model Visit`  
`php artisan make:model Session_Log`  
`php artisan make:model City`  
`php artisan make:model State`  
`php artisan make:model Country`  
`php artisan make:model Gender`  
`php artisan make:model Reservation_State`  
`php artisan make:model Image`  
`php artisan make:model Equipment_Revision`  
`php artisan make:model Backup_Revision`   