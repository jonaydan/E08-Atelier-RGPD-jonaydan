# Intégrer une vidéo YouTube de manière conforme au RGPD

## Étape 1 : Créer une page avec une vidéo YouTube

### ✅ Objectif

Afficher une vidéo YouTube dans une page HTML simple.

### 🔧 Instructions

1. Créer une page index.html dans un dossier vide.

2. Écrire la structure HTML de base :

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vidéo RGPD</title>
  </head>
  <body>
    <h1>Intégration d'une vidéo YouTube</h1>
  </body>
</html>
```

3. Chercher une vidéo YouTube, par exemple sur la [chaîne O'Clock](https://www.youtube.com/channel/UCVdtXmsbmewiS6N9QjO8LKA)

4. Sous la vidéo choisie, cliquer sur "Partager", puis sur "Intégrer".

5. Copier le code HTML proposé.

6. Coller ce code dans le <body> de votre fichier index.html.

7. Ouvrir index.html dans un navigateur pour vérifier que la vidéo s'affiche.

## 🛡️ Étape 2 : Ajouter une gestion de consentement avec tarteaucitron.js

### ✅ Objectif

Afficher une bannière de cookies et ne charger la vidéo YouTube qu’après consentement explicite.

### 🔧 Instructions

1. Rendez-vous sur le site officiel : https://tarteaucitron.io/installation-gratuite-open-source/

2. Récupérer le script sur Github : https://github.com/AmauriC/tarteaucitron.js/releases

3. Ajoutez le script dans la page HTML

```html
<script src="/tarteaucitron/tarteaucitron.min.js"></script>
```

4. Initialisez le script :

```html
<script>
  tarteaucitron.init({
    privacyUrl: "" /* URL de la politique de confidentialité */,
    hashtag: "#tarteaucitron" /* Permet d'ouvrir le panneau via l’URL */,
    highPrivacy: true /* Mode de consentement explicite */,
    handleBrowserDNTRequest: false,
    removeCredit: true,
    moreInfoLink: true,
    useExternalCss: false,
    readmoreLink: "",
  });
</script>
```

5. Retourner sur la page d'instructions : https://tarteaucitron.io/installation-gratuite-open-source/

6. Tout en bas de la page, chercher le service YouTube et afficher les instructions.

7. Suivre les intructions pour intégrer le service YouTube dans votre page.

8. Rechargez votre page dans le navigateur.

## ✅ Résultat attendu

- Une bannière de consentement s'affiche.
- La vidéo YouTube ne se charge que si l'utilisateur donne son accord.
