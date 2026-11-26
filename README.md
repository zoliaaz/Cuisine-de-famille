# Carnet de recettes de famille

Petite appli pour tablette : on y écrit les recettes (ingrédients, cuisson, étapes, photo) et on en tire un livret PDF au format A5.
Les recettes restent **sur la tablette**. Il n'y a ni compte ni serveur.

## Mettre en ligne sur GitHub Pages (une seule fois)

1. Sur github.com, créez un nouveau dépôt, par exemple `recettes`. Il peut être public : il ne contient que l'appli, jamais les recettes.
2. Envoyez-y les 6 fichiers de ce dossier : `index.html`, `pdf-lib.min.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Passez par « Add file » puis « Upload files ».
3. Ouvrez Settings → Pages. Dans « Source », choisissez « Deploy from a branch », puis la branche `main` et le dossier `/ (root)`, et cliquez sur Save.
4. Une à deux minutes plus tard, l'appli est disponible à l'adresse `https://VOTRE-PSEUDO.github.io/recettes/`.

## Installer sur la tablette Android

1. Ouvrez cette adresse dans **Chrome**.
2. Touchez le menu ⋮, puis « Installer l'application » (ou « Ajouter à l'écran d'accueil »).
3. Lancez l'appli depuis son icône. Touchez **« Choisir le dossier »** et choisissez un dossier, par exemple `Documents`, ou un nouveau dossier `Recettes`. Autorisez l'accès quand Chrome le demande.

## La sauvegarde

- **Automatique :** à chaque recette enregistrée, l'appli met à jour `carnet-recettes-sauvegarde.json` dans le dossier choisi. Elle garde aussi une copie par mois (`carnet-recettes-2026-11.json`, etc.).
- **Si un bandeau « sauvegarde en pause » s'affiche :** touchez « Réactiver ». Chrome redemande parfois l'autorisation.
- **Si la tablette ne permet pas de choisir un dossier :** l'appli affiche un rappel et le bouton « Sauvegarder » enregistre le fichier dans `Téléchargements`.
- **Restaurer :** sur l'écran d'accueil, touchez « ↺ Restaurer » puis choisissez un fichier de sauvegarde. Les recettes de la tablette sont alors remplacées par celles du fichier.
- ⚠️ Pensez à copier ce fichier ailleurs de temps en temps (ordinateur, clé USB). Si la tablette est perdue ou cassée, c'est lui qui permet de tout récupérer.
- ⚠️ Ne videz pas les données de Chrome et ne désinstallez pas l'appli sans avoir une sauvegarde récente.

## Le livret

Touchez « 📖 Faire le livret ». Vous pouvez choisir le titre, le sous-titre, la dédicace et les recettes à inclure.
- La couverture porte la date d'édition, et le fichier est daté lui aussi (ex. `les-recettes-de-famille-2026-11-12.pdf`).
- Chaque recette commence sur une nouvelle page. Une longue recette continue sur les pages suivantes, avec « (suite) » en haut.
- Touchez « Créer le livret », puis « ⬇ Télécharger le livret ». Sur la tablette, « ↗ Partager / imprimer » est aussi proposé.
- Il se crée sans connexion internet.
- Pour l'impression : format A5, ou A4 avec « 2 pages par feuille ».

## Mettre à jour l'appli

1. Dans `index.html`, changez les deux lignes du haut du code : `APP_VERSION` (ex. `"1.6"`) et `APP_DATE`.
2. Remplacez les fichiers modifiés dans le dépôt.
3. Fermez et rouvrez l'appli, deux fois si besoin. Le numéro affiché tout en bas de l'accueil doit être le nouveau.

Les recettes déjà enregistrées sur la tablette ne sont pas touchées.
