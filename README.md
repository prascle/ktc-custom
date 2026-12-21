# ktc-custom — code spécifique du site Ker Tad-Coz (Joomla)

Modèle « spécifique sous git » (acté le 21/12/2026) : le cœur Joomla du site vit sur le serveur et se met à jour depuis l'administration Joomla (mise à jour automatique ou en un clic). Ce dépôt ne versionne QUE les développements spécifiques, dans des répertoires sans chevauchement avec le produit de base. L'archive complète de la phase prototype (arbre Joomla entier, historique M01/M02, main = cb52b5f) est conservée dans le dépôt prascle/KTC, en lecture seule.

## Contenu

- `templates/ktc/` — child template de Cassiopeia : tout le code spécifique du site. `index.php` (sept écarts documentés par rapport à Cassiopeia), `css/template.css` (14 sections numérotées), overrides de vues com_content (`article/default.php`, `category/blog_item.php`, `featured/default_item.php`, `layouts/joomla/content/info_block/modify_date.php`), manifeste `templateDetails.xml`.
- `images/logo/` — logos SVG Ker Tad-Coz, référencés par les réglages du style dans la base de données.
- `docs/guides/` — guides pas-à-pas d'administration Joomla (installation OVH, configuration, accueil et listes, articles et chantiers, accueil public).

## Déploiement sur le serveur (SSH)

Le dépôt vit à la racine www du site : il ne suit que ses propres chemins, les fichiers du noyau Joomla ne le gênent pas.

Installation initiale (une seule fois) :

```bash
cd www                                        # racine du site Joomla
cp configuration.php ~/configuration.php.bak  # sécurité
rm -rf templates/ktc images/logo              # remplacés par le checkout
git init
git remote add origin https://github.com/prascle/ktc-custom.git
git fetch origin
git checkout -b main --track origin/main
```

Déploiement d'une évolution du template :

```bash
cd www && git pull
```

## Après chaque mise à jour du cœur Joomla

Relire les écarts documentés (en-tête de `templates/ktc/index.php` et overrides de `html/`) : le noyau peut changer son balisage d'une version à l'autre. Vérifier le site (PC + smartphone).

## Règles

- Jamais de push forcé ; évolutions par branches et PR, fusionnées par le propriétaire.
- Aucun secret dans le dépôt : `configuration.php`, base de données, caches et logs restent hors git.
- Sauvegardes (base + fichiers) AVANT chaque mise à jour du cœur : le retour arrière global se fait par restauration, plus par revert git.
