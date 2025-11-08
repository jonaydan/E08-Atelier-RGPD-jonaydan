# Atelier RGPD

## C'est quoi ?... 😅

Le RGPD, ou **Règlement Général sur la Protection des Données**, est un texte de loi européen entré en vigueur le 25 mai 2018. Il a pour objectif de **renforcer et unifier la protection des données personnelles** des citoyens de l’Union Européenne.

### Quelques définitions essentielles :

- **Règlement européen** : contrairement à une directive, un règlement est directement applicable dans l’ensemble des pays membres de l’UE, sans besoin de transposition.
- **Données personnelles** : toute information se rapportant à une personne physique identifiée ou identifiable. Cela inclut, par exemple : nom, prénom, adresse e-mail, numéro de téléphone, adresse IP, données de localisation, etc.
- **Traitement des données** : toute opération portant sur des données personnelles, automatisée ou non : collecte, enregistrement, modification, consultation, transmission, suppression...

---

## Et pour quoi faire ? 🤔

Le RGPD poursuit trois objectifs principaux :

- ✅ **Renforcer les droits des individus** : chaque personne dispose d’un contrôle accru sur ses données personnelles. Elle peut décider ce qu’on en fait, à quelles fins, pendant combien de temps, etc.
- 🌍 **Harmoniser les règles au sein de l’UE** : les entreprises opérant dans plusieurs pays européens doivent se conformer à un seul cadre réglementaire, ce qui facilite leur gestion de la conformité.
- 💡 **S’adapter aux nouvelles technologies** : à l’ère du Big Data, du cloud, des réseaux sociaux et de l’intelligence artificielle, le RGPD propose un cadre juridique moderne adapté à ces évolutions.

---

## Principes fondamentaux du RGPD 🥵

Le RGPD repose sur plusieurs grands principes que toute organisation doit respecter :

- **Licéité, loyauté et transparence** : le traitement des données doit reposer sur une base légale (comme le consentement ou une obligation contractuelle). Les utilisateurs doivent être informés de manière claire et accessible de l’usage de leurs données.
- **Limitation des finalités** : on ne peut pas collecter des données « au cas où ». Chaque collecte doit avoir un objectif précis, explicité et légitime.
- **Minimisation des données** : seules les données strictement nécessaires doivent être collectées. Par exemple, ne demande pas la date de naissance si elle n’est pas pertinente pour le service rendu.
- **Exactitude** : les données doivent être à jour et exactes. Il faut permettre à l’utilisateur de les corriger.
- **Limitation de la conservation** : les données ne doivent pas être conservées indéfiniment. Il faut définir une durée de conservation et s’assurer de la suppression ou anonymisation à son terme.
- **Intégrité et confidentialité** : les données doivent être protégées contre les accès non autorisés, les fuites ou les altérations. Cela implique l’utilisation de techniques comme le chiffrement, la pseudonymisation, ou des politiques d’accès strictes.
- **Responsabilité (accountability)** : l’entreprise doit pouvoir démontrer sa conformité au RGPD à tout moment (registre des traitements, preuves de consentement, documentation...).

---

## Droits des personnes concernées 👥

Le RGPD accorde à chaque citoyen européen un ensemble de droits spécifiques sur ses données :

- **Droit à l'information** : les utilisateurs doivent savoir quelles données sont collectées, par qui, pour quelles raisons, et pendant combien de temps.
- **Droit d'accès** : chacun peut demander à consulter les données personnelles détenues par une organisation à son sujet.
- **Droit de rectification** : en cas d’erreur ou de données incomplètes, l’utilisateur peut demander une correction.
- **Droit à l’effacement** (ou droit à l’oubli) : il est possible de demander la suppression des données, notamment si celles-ci ne sont plus nécessaires ou si le consentement est retiré.
- **Droit à la limitation du traitement** : cela permet de « geler » temporairement l’utilisation des données dans certaines situations (ex. : contestation de leur exactitude).
- **Droit à la portabilité** : les données doivent pouvoir être restituées à l’utilisateur ou transmises à un autre prestataire sous un format lisible et structuré.
- **Droit d'opposition** : un utilisateur peut s'opposer à l’utilisation de ses données, notamment à des fins de prospection commerciale.
- **Droit lié à la prise de décision automatisée** : cela inclut le droit de ne pas faire l’objet d’une décision fondée uniquement sur un traitement automatisé (ex : scoring algorithmique), et d’exiger une intervention humaine.

---

## Responsabilités du développeur web 🧑‍💻

Le RGPD concerne aussi directement les développeurs, qui jouent un rôle clé dans la mise en œuvre technique de la conformité.

### Dès la conception :

- **Privacy by design** : intégrer les principes de protection des données dès les premières étapes du développement.
- **Privacy by default** : les options les plus protectrices pour l’utilisateur doivent être activées par défaut (ex : cookies désactivés sauf consentement).

### Au moment du développement :

- Mettre en place des **fonctionnalités de contrôle des données** (accès, rectification, suppression, etc.).
- Intégrer des **mécanismes de journalisation** pour suivre les traitements.
- Tester la robustesse des fonctionnalités de sécurité et d’anonymisation.

### Bonnes pratiques de sécurité :

- **Chiffrement des données sensibles**, stockage des mots de passe avec des algorithmes de hachage sécurisés.
- Utilisation systématique du protocole **HTTPS**.
- Mise en place d’un **système de gestion des rôles et des permissions** pour restreindre l’accès aux données.
- Protection contre les attaques (ex : injections SQL, XSS, CSRF).
- **Audit régulier** et surveillance pour identifier rapidement tout incident.

### Gestion des consentements :

- Proposer des formulaires de consentement clairs et spécifiques.
- Permettre à l’utilisateur de **modifier ou retirer son consentement** à tout moment.
- **Conserver une trace horodatée** de chaque consentement donné.

---

## C'est une spécialité !

Tout comme l’**accessibilité** ou le **référencement (SEO)**, la conformité RGPD est une **compétence à part entière**.

- Les entreprises ont souvent un référent dédié : le **DPO** (Délégué à la Protection des Données). [En savoir plus](https://www.cnil.fr/fr/passer-laction/le-delegue-la-protection-des-donnees-dpo)
- En tant que développeur :
  - Tu n’as pas à tout gérer, mais tu dois **connaître les fondamentaux** du RGPD.
  - Tu dois être **capable d’appliquer les bonnes pratiques** dans ton code.
  - Tu dois **travailler en lien avec le DPO ou l’équipe conformité** pour t’assurer que le produit reste aligné avec la réglementation.

---

## Quelques compléments

Un site ou application web doivent comporter des documents légaux obligatoirement :

- **Politique de confidentialité** : précise quelles données personnelles sont collectées auprès des utilisateurs. Ce document comprend généralement des sections sur les types de données collectées et la manière dont elles sont utilisées

[Exemple de politique de confidentialité](./assets/politique-de-confidentialite.md)

- **Mentions légales** : elles incluent des informations sur la raison sociale de l'entreprise ou l'individu responsable du site

[Exemple de mentions légales](./assets/mentions-legales.md)

---

## Un peu de pratique !

Pour ça, rendez-vous dans le dossier [pratique](./pratique) !
