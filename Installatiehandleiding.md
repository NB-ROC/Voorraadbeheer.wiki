Volg deze stappen om het voorraadbeheersysteem lokaal te installeren

## 1. Vereisten
* PHP (versie 8.1 of hoger)
* Composer
* MySQL
* Nodejs + npm
* Laravel

## 2. Project clonen
`git clone https://github.com/NB-ROC/Voorraadbeheer.git`

`cd Voorraadbeheer`

## 3. Dependencies installeren
`composer install`

`npm install`

`npm run dev`

## 4. .env bestand aanmaken
`cp .env.example .env`

Pas eventueel de databasegegevens aan in .env.

## 5. Application key genereren
`php artisan key:generate`

## 6. Database migreren
`php artisan migrate`

## 7. Project starten
`php artisan serve`



