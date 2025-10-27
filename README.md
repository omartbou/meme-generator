# Générateur de Mèmes - Application Web Symfony

Un générateur de mèmes moderne et complet construit avec Symfony qui permet aux utilisateurs de créer, personnaliser et partager des mèmes facilement.

## Fonctionnalités

### Fonctionnalités Principales
- **Upload d'images** : Téléchargez des images depuis votre ordinateur dans différents formats (JPG, PNG, GIF, WebP)
- **Édition de texte en temps réel** : Ajoutez du texte personnalisable avec aperçu en direct
- **Positionnement par glisser-déposer** : Positionnement intuitif du texte avec la souris
- **Personnalisation du texte** :
  - Sélection de couleur
  - Ajustement de la taille de police
  - Positionnement en temps réel

### Fonctionnalités Avancées
- **Style de texte** : Effets de contour noir pour une meilleure lisibilité
- **Éléments de texte multiples** : Ajoutez autant de zones de texte que nécessaire
- **Aperçu en direct** : Visualisation instantanée des modifications
- **Design responsive** : Fonctionne sur les appareils desktop et mobiles

### Partage & Exportation
- **Téléchargement des mèmes** : Sauvegardez les mèmes générés en qualité originale
- **Partage sur les réseaux sociaux** :
  - Partage Facebook
  - Copie de lien Instagram
  - API Web Share native
  - Copie dans le presse-papiers
- **Galerie de mèmes** : Parcourez tous les mèmes créés

## Démarrage Rapide

### Prérequis
- PHP 8.2+
- PostgreSQL
- Composer
- Symfony CLI

### Installation

1. **Cloner le repository**
   ```bash
   git clone <url-du-repository>
   cd meme-generator
   ```

2. **Installer les dépendances**
   ```bash
   composer install
   ```

3. **Configurer la base de données**
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```

4. **Configurer l'environnement**
   ```bash
   cp .env .env.local
   # Éditer .env.local avec vos identifiants de base de données
   ```

5. **Créer le répertoire d'upload**
   ```bash
   mkdir -p public/uploads
   ```

6. **Ajouter la police de caractères**
   - Téléchargez la police `impact.ttf`
   - Placez-la dans `public/assets/fonts/impact.ttf`

7. **Démarrer le serveur**
   ```bash
   symfony server:start
   ```

## Détails Techniques

### Technologies Utilisées
- **Backend** : Symfony 7.3, PHP 8.2+
- **Base de données** : Mysql avec Doctrine ORM
- **Traitement d'image** : GD Library
- **Frontend** : Bootstrap 5, JavaScript, templates Twig
- **Police** : Impact (police standard pour les mèmes)

### Composants Clés

#### Service de Génération de Mèmes
```php
class MemeGeneratorService implements MemeGeneratorInterface
{
    public function generateMeme(Meme $meme): void
    {
        // Gère le traitement d'image, l'overlay de texte et la génération du mème
    }
}
```

#### Fonctionnalités Inclues :
- Support de multiples formats d'image (JPEG, PNG, GIF, WebP)
- Positionnement du texte avec coordonnées en pourcentage
- Rendu de texte anti-aliasé avec effets de contour
- Préservation de la transparence pour les images PNG

### Schéma de Base de Données
- **Meme** : Stocke les chemins des images originales/générées et les métadonnées
- **MemeText** : Stocke le contenu texte, la position, la couleur et le style

## Utilisation

### Création d'un Mème
1. Naviguez vers la page du générateur de mèmes
2. Uploader une image depuis votre appareil
3. Cliquez sur l'image pour ajouter du texte aux positions souhaitées
4. Personnalisez la couleur et la taille du texte avec les contrôles
5. Glissez les éléments de texte pour affiner le positionnement
6. Soumettez pour générer votre mème
7. Téléchargez ou partagez votre création

### Gestion des Mèmes
- **Galerie** : Voir tous les mèmes créés dans l'ordre chronologique
- **Téléchargement** : Obtenez des versions haute qualité de vos mèmes
- **Partage** : Utilisez l'intégration des réseaux sociaux pour partager les mèmes

## Points de Terminaison API

| Méthode | Route | Description |
|--------|-------|-------------|
| GET | `/` | Formulaire de création de mème |
| POST | `/` | Traitement de la génération de mème |
| GET | `/meme/{id}` | Affichage du mème généré |
| GET | `/gallery/` | Navigation dans la galerie de mèmes |

## Développement

### Migrations de Base de Données
```bash
# Créer une nouvelle base de donées
php bin/console doctrine:database:create

# Créer une nouvelle migration
php bin/console make:migration

# Appliquer les migrations
php bin/console doctrine:migrations:migrate
```

## Déploiement

### Configuration Production
1. Définir `APP_ENV=prod` dans les variables d'environnement
2. Configurer une connexion de base de données appropriée
3. Définir les permissions de fichiers appropriées pour le répertoire d'upload
4. Configurer le serveur web (Apache/Nginx) pour le répertoire public
5. Installer et configurer la police Impact

### Variables d'Environnement
```env
# In all environments, the following files are loaded if they exist,
# the latter taking precedence over the former:
#
#  * .env                contains default values for the environment variables needed by the app
#  * .env.local          uncommitted file with local overrides
#  * .env.$APP_ENV       committed environment-specific defaults
#  * .env.$APP_ENV.local uncommitted environment-specific overrides
#
# Real environment variables win over .env files.
#
# DO NOT DEFINE PRODUCTION SECRETS IN THIS FILE NOR IN ANY OTHER COMMITTED FILES.
# https://symfony.com/doc/current/configuration/secrets.html
#
# Run "composer dump-env prod" to compile .env files for production use (requires symfony/flex >=1.2).
# https://symfony.com/doc/current/best_practices.html#use-environment-variables-for-infrastructure-configuration

###> symfony/framework-bundle ###
APP_ENV=dev
APP_SECRET=
###< symfony/framework-bundle ###

###> symfony/routing ###
# Configure how to generate URLs in non-HTTP contexts, such as CLI commands.
# See https://symfony.com/doc/current/routing.html#generating-urls-in-commands
DEFAULT_URI=http://localhost
###< symfony/routing ###

###> doctrine/doctrine-bundle ###
# Format described at https://www.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/configuration.html#connecting-using-a-url
# IMPORTANT: You MUST configure your server version, either here or in config/packages/doctrine.yaml
#
# DATABASE_URL="sqlite:///%kernel.project_dir%/var/data_%kernel.environment%.db"
 DATABASE_URL="mysql://root:@127.0.0.1:3306/meme_generator_db?serverVersion=mariadb-10.4.11&charset=utf8mb4"
# DATABASE_URL="mysql://root:@127.0.0.1:3306/meme_generator_db?serverVersion=10.11.2-MariaDB&charset=utf8mb4"
# DATABASE_URL="postgresql://app:!ChangeMe!@127.0.0.1:5432/app?serverVersion=16&charset=utf8"
###< doctrine/doctrine-bundle ###

###> symfony/messenger ###
# Choose one of the transports below
# MESSENGER_TRANSPORT_DSN=amqp://guest:guest@localhost:5672/%2f/messages
# MESSENGER_TRANSPORT_DSN=redis://localhost:6379/messages
MESSENGER_TRANSPORT_DSN=doctrine://default?auto_setup=0
###< symfony/messenger ###

###> symfony/mailer ###
MAILER_DSN=null://null
###< symfony/mailer ###

```
