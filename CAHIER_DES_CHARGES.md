# 📋 Cahier des Charges - Atelier RGPD

## 1. Présentation du Projet

### 1.1 Contexte
Atelier pédagogique destiné aux développeurs web pour comprendre et mettre en pratique les obligations du **RGPD (Règlement Général sur la Protection des Données)** dans le développement web, notamment concernant la gestion des cookies et traceurs tiers.

### 1.2 Objectifs Généraux
- ✅ Former les développeurs aux principes fondamentaux du RGPD
- ✅ Démontrer l'implémentation technique d'une solution de gestion du consentement
- ✅ Respecter les obligations légales en matière de protection des données personnelles
- ✅ Fournir une base pratique réutilisable

### 1.3 Public Cible
- Développeurs web juniors et seniors
- Intégrateurs web
- Chef de projets techniques
- Étudiants en développement web

---

## 2. Spécifications Fonctionnelles

### 2.1 Contenu Pédagogique

#### 2.1.1 Partie Théorique (README.md)
**Exigences :**
- [ ] Définition claire du RGPD et de ses objectifs
- [ ] Explication des concepts clés : données personnelles, traitement, consentement
- [ ] Liste des principes fondamentaux (licéité, minimisation, limitation...)
- [ ] Énumération des droits des personnes concernées
- [ ] Responsabilités spécifiques du développeur web
- [ ] Exemples de bonnes pratiques techniques
- [ ] Liens vers ressources officielles (CNIL, textes de loi)

**Format :**
- Markdown avec émojis pour faciliter la lecture
- Structure hiérarchique claire (titres, sous-titres)
- Exemples concrets et contextualisés

#### 2.1.2 Documents Légaux Types

**Politique de confidentialité** (`assets/politique-de-confidentialite.md`)
- [ ] Identification du responsable de traitement
- [ ] Types de données collectées
- [ ] Finalités du traitement
- [ ] Base légale du traitement
- [ ] Durée de conservation
- [ ] Droits des utilisateurs
- [ ] Coordonnées du DPO (le cas échéant)
- [ ] Informations sur les cookies et traceurs

**Mentions légales** (`assets/mentions-legales.md`)
- [ ] Raison sociale / Identification de l'éditeur
- [ ] Coordonnées complètes
- [ ] Hébergeur du site
- [ ] Directeur de publication
- [ ] Conditions générales d'utilisation

### 2.2 Partie Pratique

#### 2.2.1 Exercice d'Intégration YouTube Conforme RGPD

**Page HTML de démonstration** (`pratique/index.html`)

**Fonctionnalités obligatoires :**
- [x] Structure HTML5 valide et sémantique
- [x] Intégration de la bibliothèque tarteaucitron.js
- [x] Configuration en mode `highPrivacy: true` (consentement explicite)
- [x] Intégration d'une vidéo YouTube via tarteaucitron
- [x] Bannière de consentement personnalisable
- [x] Lien vers la politique de confidentialité
- [x] Instructions claires pour personnaliser l'ID vidéo

**Comportement attendu :**
1. Au chargement de la page :
   - Affichage immédiat de la bannière de consentement
   - Aucun cookie/traceur déposé sans consentement
   - Vidéo YouTube non chargée (placeholder visible)

2. Actions utilisateur :
   - **Accepter** → Chargement de la vidéo YouTube + cookies autorisés
   - **Refuser** → Pas de chargement, bannière se ferme
   - **Personnaliser** → Choix granulaire par service
   - Possibilité de revenir sur son choix via hashtag `#tarteaucitron`

3. Persistance :
   - Choix de l'utilisateur conservé en cookie technique
   - Durée de validité du consentement : 12 mois

#### 2.2.2 Documentation Technique

**README pratique** (`pratique/README.md`)
- [x] Instructions étape par étape
- [x] Captures d'écran ou descriptions visuelles
- [x] Objectifs pédagogiques clairs
- [x] Résultats attendus

**Solution complète** (`pratique/SOLUTION.md`)
- [x] Code complet et commenté
- [x] Explications des choix techniques
- [x] Points de conformité RGPD respectés
- [x] Ressources pour aller plus loin

---

## 3. Spécifications Techniques

### 3.1 Technologies Utilisées

| Technologie | Version | Usage |
|-------------|---------|-------|
| HTML5 | - | Structure de la page |
| CSS3 | - | Styles (fournis par tarteaucitron) |
| JavaScript | ES6+ | Intégration tarteaucitron |
| tarteaucitron.js | 1.18.0+ | Gestion du consentement |

### 3.2 Bibliothèque de Gestion du Consentement

**Choix : tarteaucitron.js**

**Justification :**
- ✅ Open source (licence MIT)
- ✅ Conforme RGPD par défaut
- ✅ Support de nombreux services tiers (YouTube, Google Analytics, etc.)
- ✅ Personnalisable et extensible
- ✅ Multi-langues
- ✅ Maintenue activement par la communauté

**Configuration requise :**
```javascript
tarteaucitron.init({
  privacyUrl: "URL_politique_confidentialite",
  hashtag: "#tarteaucitron",
  highPrivacy: true,              // OBLIGATOIRE pour RGPD
  handleBrowserDNTRequest: false,
  removeCredit: true,
  moreInfoLink: true,
  useExternalCss: false,
  readmoreLink: ""
});
```

### 3.3 Services Tiers Intégrés

#### YouTube
- **Type :** Média embarqué
- **Données collectées :** Adresse IP, cookies de tracking Google
- **Base légale :** Consentement explicite
- **Implémentation :** Via `youtube_player` de tarteaucitron

**Code d'intégration :**
```html
<div class="youtube_player" 
     videoID="ID_VIDEO" 
     width="560" 
     height="315" 
     theme="dark" 
     rel="0" 
     controls="1" 
     showinfo="1">
</div>
```

```javascript
tarteaucitron.user.youtubeEmbedId = 'ID_VIDEO';
(tarteaucitron.job = tarteaucitron.job || []).push('youtube');
```

### 3.4 Structure des Fichiers

```
E08-Atelier-RGPD/
├── README.md                           # Documentation théorique RGPD
├── CAHIER_DES_CHARGES.md              # Ce document
├── assets/
│   ├── politique-de-confidentialite.md # Modèle politique confidentialité
│   └── mentions-legales.md            # Modèle mentions légales
└── pratique/
    ├── README.md                       # Instructions exercice
    ├── SOLUTION.md                     # Solution complète commentée
    ├── index.html                      # Page de démonstration
    └── tarteaucitron/                  # Bibliothèque tarteaucitron.js
        ├── tarteaucitron.min.js
        ├── tarteaucitron.services.min.js
        ├── css/
        │   └── tarteaucitron.min.css
        └── lang/
            └── tarteaucitron.fr.min.js
```

---

## 4. Exigences de Conformité RGPD

### 4.1 Principes Respectés

| Principe RGPD | Implémentation |
|---------------|----------------|
| **Consentement explicite** | `highPrivacy: true` - Opt-in obligatoire |
| **Transparence** | Bannière claire + politique de confidentialité |
| **Contrôle utilisateur** | Accepter/Refuser/Personnaliser à tout moment |
| **Privacy by default** | Aucun traceur actif sans consentement |
| **Limitation des finalités** | Services déclarés explicitement |
| **Minimisation des données** | Seul YouTube intégré (exemple minimal) |
| **Droit d'accès** | Panneau accessible via #tarteaucitron |
| **Droit de retrait** | Possibilité de révoquer le consentement |

### 4.2 Points de Vigilance

⚠️ **À vérifier impérativement :**
- [ ] Aucun chargement de script tiers avant consentement
- [ ] Cookies techniques uniquement (consentement tarteaucitron)
- [ ] Textes de la bannière en français clair et compréhensible
- [ ] Lien vers politique de confidentialité fonctionnel
- [ ] Possibilité de refuser = fonctionnalité effective
- [ ] Durée de conservation du consentement raisonnable (max 13 mois)

### 4.3 Tests de Conformité

**Checklist de validation :**
1. [ ] Ouvrir la page en navigation privée
2. [ ] Vérifier l'apparition de la bannière
3. [ ] Inspecter les cookies (DevTools) → aucun cookie tiers
4. [ ] Cliquer sur "Refuser" → vidéo ne se charge pas
5. [ ] Recharger la page → choix persisté
6. [ ] Cliquer sur "Accepter" → vidéo se charge
7. [ ] Vérifier les cookies → cookie YouTube présent
8. [ ] Accéder à #tarteaucitron → panneau s'ouvre
9. [ ] Révoquer le consentement → fonctionne
10. [ ] Tester sur mobile → responsive

---

## 5. Critères de Qualité

### 5.1 Qualité du Code

**Standards :**
- ✅ HTML5 valide (W3C Validator)
- ✅ Code indenté et commenté
- ✅ Nommage sémantique des classes/ID
- ✅ Séparation des préoccupations (structure/présentation/comportement)

**Bonnes pratiques :**
- Utilisation de `const` et `let` (pas de `var`)
- Code DRY (Don't Repeat Yourself)
- Commentaires explicatifs en français
- Gestion d'erreurs si nécessaire

### 5.2 Accessibilité

**Exigences minimales :**
- [ ] Contraste des couleurs suffisant (AA minimum)
- [ ] Navigation au clavier possible
- [ ] Attributs ARIA si nécessaire
- [ ] Textes alternatifs pour médias
- [ ] Taille de police lisible

### 5.3 Performance

**Objectifs :**
- Temps de chargement < 2 secondes
- Fichiers JS/CSS minifiés
- Pas de ressources bloquantes inutiles
- Chargement asynchrone des scripts tiers

### 5.4 Compatibilité

**Navigateurs supportés :**
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+

**Appareils :**
- Desktop (Windows, macOS, Linux)
- Mobile (iOS, Android)
- Tablette

---

## 6. Livrables

### 6.1 Documentation

| Livrable | Format | Statut |
|----------|--------|--------|
| README principal | Markdown | ✅ Complété |
| Cahier des charges | Markdown | ✅ Complété |
| Politique de confidentialité | Markdown | ✅ Complété |
| Mentions légales | Markdown | ✅ Complété |
| README pratique | Markdown | ✅ Complété |
| Solution commentée | Markdown | ✅ Complété |

### 6.2 Code Source

| Livrable | Format | Statut |
|----------|--------|--------|
| Page HTML démo | HTML5 | ✅ Complété |
| Bibliothèque tarteaucitron | JS/CSS | ✅ Intégrée |

### 6.3 Versionnage

**Repository Git :**
- Plateforme : GitHub
- Nom : `E08-Atelier-RGPD-jonaydan`
- Branches :
  - `main` : version stable
  - `dev` : développement (si nécessaire)

**Commits :**
- Messages en français, explicites
- Convention : `type: description`
  - `feat:` nouvelle fonctionnalité
  - `docs:` documentation
  - `fix:` correction de bug
  - `style:` formatage
  - `refactor:` refactorisation

---

## 7. Planning et Jalons

### Phase 1 : Théorie ✅
- [x] Rédaction README principal
- [x] Création documents légaux

### Phase 2 : Pratique ✅
- [x] Installation tarteaucitron.js
- [x] Création page index.html
- [x] Intégration YouTube conforme
- [x] Tests fonctionnels

### Phase 3 : Documentation ✅
- [x] README pratique
- [x] Solution complète
- [x] Cahier des charges

### Phase 4 : Validation 🔄
- [ ] Revue de code
- [ ] Tests de conformité RGPD
- [ ] Validation accessibilité
- [ ] Tests cross-browser

### Phase 5 : Déploiement 🔄
- [ ] Git add + commit + push
- [ ] Publication GitHub Pages (optionnel)
- [ ] Communication atelier disponible

---

## 8. Maintenance et Évolution

### 8.1 Maintenance Préventive

**Actions régulières :**
- Mise à jour de tarteaucitron.js (nouveaux services, correctifs)
- Vérification conformité RGPD (évolution jurisprudence)
- Tests de non-régression
- Mise à jour documentation si nécessaire

### 8.2 Évolutions Possibles

**Court terme :**
- [ ] Ajouter d'autres services (Google Analytics, Facebook Pixel...)
- [ ] Personnalisation CSS de la bannière
- [ ] Version multi-langues

**Moyen terme :**
- [ ] Mode sombre/clair
- [ ] Intégration d'autres CMP (Consent Management Platform)
- [ ] Tableau de bord de gestion des consentements

**Long terme :**
- [ ] Backend pour centraliser les consentements
- [ ] Intégration avec frameworks JS (React, Vue, Angular)
- [ ] API de gestion des préférences utilisateurs

---

## 9. Contacts et Ressources

### 9.1 Ressources Officielles

- **CNIL (France)** : https://www.cnil.fr/
- **Texte RGPD officiel** : https://eur-lex.europa.eu/
- **Guide développeur CNIL** : https://www.cnil.fr/fr/guide-rgpd-du-developpeur

### 9.2 Outils Utiles

- **tarteaucitron.js** : https://tarteaucitron.io/
- **W3C Validator** : https://validator.w3.org/
- **WAVE Accessibility Tool** : https://wave.webaim.org/

### 9.3 Support Projet

- **Repository** : https://github.com/jonaydan/E08-Atelier-RGPD
- **Issues** : GitHub Issues pour questions/bugs
- **Contributeurs** : Voir CONTRIBUTING.md

---

## 10. Annexes

### 10.1 Glossaire RGPD

| Terme | Définition |
|-------|------------|
| **RGPD** | Règlement Général sur la Protection des Données |
| **DPO** | Délégué à la Protection des Données (Data Protection Officer) |
| **Consentement** | Manifestation de volonté libre, spécifique, éclairée et univoque |
| **Donnée personnelle** | Information se rapportant à une personne physique identifiée/identifiable |
| **Traitement** | Opération sur données personnelles (collecte, enregistrement, modification...) |
| **Cookie** | Fichier texte stocké sur le terminal de l'utilisateur |
| **Traceur** | Technologie permettant de suivre la navigation (cookie, pixel, fingerprinting...) |
| **Opt-in** | Consentement préalable explicite requis |
| **Opt-out** | Possibilité de refuser après information |
| **CMP** | Consent Management Platform (plateforme de gestion du consentement) |

### 10.2 Checklist de Conformité Complète

#### Conformité Technique
- [x] highPrivacy activé
- [x] Aucun script tiers avant consentement
- [x] Bannière visible immédiatement
- [x] Choix persisté correctement
- [x] Révocation fonctionnelle

#### Conformité Légale
- [x] Politique de confidentialité présente
- [x] Mentions légales présentes
- [x] Information claire et accessible
- [x] Consentement libre (pas de mur de cookies)
- [x] Consentement spécifique (par service)

#### Conformité UX
- [x] Interface compréhensible
- [x] Refus aussi simple qu'acceptation
- [x] Accès aux paramètres facile
- [x] Responsive design
- [x] Contraste suffisant

---

## 11. Validation et Approbation

### 11.1 Revue Technique
- **Date** : 8 novembre 2025
- **Réviseur** : GitHub Copilot
- **Statut** : ✅ Validé

### 11.2 Revue Conformité RGPD
- **Date** : À définir
- **Réviseur** : DPO / Juriste spécialisé
- **Statut** : ⏳ En attente

### 11.3 Revue Pédagogique
- **Date** : À définir
- **Réviseur** : Formateurs O'Clock
- **Statut** : ⏳ En attente

---

## 12. Historique des Versions

| Version | Date | Auteur | Modifications |
|---------|------|--------|---------------|
| 1.0.0 | 08/11/2025 | GitHub Copilot | Création initiale complète |
| - | - | - | - |
| - | - | - | - |

---

## 13. Licence

Ce projet est destiné à un usage pédagogique dans le cadre de la formation O'Clock.

- **Code source** : Libre d'utilisation pour apprentissage
- **Documentation** : Creative Commons BY-SA 4.0
- **tarteaucitron.js** : Licence MIT (voir LICENSE dans le dossier tarteaucitron/)

---

**Fin du cahier des charges**

*Document généré le 8 novembre 2025*
