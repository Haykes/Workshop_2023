# Organisation de tournées

Cet atelier Symfony explore la planification de tournées par date, la saisie des rendez-vous et les échanges par messagerie.

## Ce que j’ai appris

J’ai appris à répartir le travail entre une requête Doctrine qui sélectionne les tournées d’un jour et un formulaire Symfony qui permet de les modifier.

## Parcours dans le code

[TourController](Symfony/src/Controller/TourController.php) demande les tournées d’une date avec `findByDate`. L’action de modification utilise [TourType](Symfony/src/Form/TourType.php). La messagerie a son propre [contrôleur](Symfony/src/Controller/ChatController.php).

## Essai local

Avec PHP 8.2 ou plus récent, depuis `Symfony/`, copier `.env.example` dans `.env`. Renseigner un `APP_SECRET` aléatoire et un `DATABASE_URL` pointant vers une base de développement vide. Utiliser exclusivement des patients et rendez-vous fictifs.

```sh
composer install
php bin/console doctrine:migrations:migrate
symfony server:start --port=8000
```

La consultation des tournées et des fiches nécessite une connexion. Utiliser un compte de test local. La suppression d’une fiche passe par le formulaire et son jeton CSRF.
