# Solution - Intégration YouTube conforme RGPD

## 📋 Ce qui a été fait

### ✅ Étape 1 : Structure HTML de base
- Création du fichier `index.html` avec la structure HTML5
- Ajout d'un titre et d'une balise `<h1>`

### ✅ Étape 2 : Installation de tarteaucitron.js
- Téléchargement de tarteaucitron.js depuis GitHub (version 1.18.0)
- Extraction des fichiers dans le dossier `./tarteaucitron/`
- Intégration du script dans le `<head>` du document

### ✅ Étape 3 : Configuration de tarteaucitron
- Initialisation avec les paramètres :
  - `highPrivacy: true` → consentement explicite obligatoire
  - `privacyUrl` → lien vers la politique de confidentialité
  - `hashtag: "#tarteaucitron"` → permet d'ouvrir le panneau via l'URL

### ✅ Étape 4 : Intégration YouTube
- Utilisation de la classe `youtube_player` de tarteaucitron
- Activation du service YouTube via `tarteaucitron.job.push('youtube')`
- La vidéo ne se charge qu'après consentement de l'utilisateur

## 🧪 Tester la solution

1. **Ouvrir le fichier** : Ouvrez `index.html` dans votre navigateur
2. **Observer la bannière** : Une bannière de consentement s'affiche automatiquement
3. **Tester le refus** : Cliquez sur "Tout refuser" → la vidéo ne se charge pas
4. **Tester l'acceptation** : Rechargez la page, cliquez sur "Tout accepter" → la vidéo YouTube s'affiche

## 🔧 Personnaliser la vidéo

Pour changer la vidéo YouTube affichée :

1. Trouvez une vidéo YouTube
2. Regardez l'URL : `https://www.youtube.com/watch?v=ABC123XYZ`
3. L'ID est la partie après `v=` : `ABC123XYZ`
4. Dans `index.html`, remplacez :
   ```html
   <div class="youtube_player" videoID="VOTRE_ID_ICI" ...></div>
   ```
   et
   ```javascript
   tarteaucitron.user.youtubeEmbedId = 'VOTRE_ID_ICI';
   ```

## 🎯 Points clés du RGPD respectés

✅ **Consentement préalable** : L'utilisateur doit donner son accord AVANT le chargement de la vidéo  
✅ **Transparence** : L'utilisateur sait exactement ce qui sera chargé (YouTube)  
✅ **Contrôle** : L'utilisateur peut refuser ou révoquer son consentement  
✅ **Privacy by default** : Par défaut (`highPrivacy: true`), rien n'est chargé sans consentement  
✅ **Information** : Lien vers la politique de confidentialité disponible  

## 📚 Ressources utiles

- [Documentation tarteaucitron.js](https://tarteaucitron.io/)
- [Guide CNIL sur les cookies](https://www.cnil.fr/fr/cookies-et-autres-traceurs)
- [Liste des services supportés par tarteaucitron](https://tarteaucitron.io/installation-gratuite-open-source/)

## 🚀 Pour aller plus loin

- Ajouter d'autres services (Google Analytics, Google Maps, etc.)
- Personnaliser l'apparence de la bannière avec CSS
- Gérer des préférences granulaires par service
- Tester avec plusieurs vidéos sur la même page
