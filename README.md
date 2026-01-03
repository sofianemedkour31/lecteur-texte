# 📖 Lecture Dirigée

Application web interactive pour la lecture dirigée sur **TBI/VPI** (Tableau Blanc Interactif / Vidéoprojecteur Interactif).

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

## 🎯 Objectif pédagogique

Cet outil permet aux enseignants de **projeter un texte** et de contrôler finement sa progression pour :
- Travailler la **compréhension explicite**
- Marquer des **pauses réflexives**
- Revenir aux **indices textuels**
- Valider les réponses des élèves en **surlignant** les passages pertinents
- Gérer le rythme de lecture collectif

## ✨ Fonctionnalités

### 📝 Interface de Configuration (Mode Édition)
- **Zone de texte** pour coller/saisir le récit
- **Deux modes de lecture** au choix :
  - 🔹 **Mode Segmenté** : Affichage bloc par bloc (par paragraphe)
  - 🔹 **Mode Prompter** : Défilement vertical automatique
- **Système de signets** : Insérez `[P]` pour créer des points d'arrêt
- **Génération de lien partageable** : Partagez votre texte configuré via URL

### 📺 Interface de Projection (Mode Lecture)

#### Mode Segmenté
- Affichage **un bloc à la fois** pour une progression maîtrisée
- Boutons **"Précédent" / "Suivant"** très larges (adaptés au TBI)
- Compteur de progression visuel

#### Mode Prompter
- Défilement automatique avec **contrôle de vitesse** (10-100%)
- Boutons **Lecture/Pause** intuitifs
- Réinitialisation rapide

### 🛠️ Outils d'Étayage Pédagogique
- **Surligneur intelligent** : 
  - Activez le mode surlignage
  - Sélectionnez un mot, une phrase ou un passage
  - Le texte est surligné en jaune pour valider une réponse d'élève
  - Effacement global en un clic
  
- **Masquer/Révéler** : 
  - Cache la suite du texte (effet rideau)
  - Idéal pour les questions de prédiction

- **Signets de navigation** :
  - Retour rapide aux points clés du texte
  - Création automatique via `[P]` dans le texte

### ♿ Accessibilité
- **Taille du texte** : Curseur 80-200% (zoom)
- **Interligne** : Ajustable de 1.2 à 2.5
- **Police OpenDyslexic** : Bascule en un clic pour les élèves dyslexiques
- **Mode sombre/clair** : Adaptation à la luminosité de la classe
- **Interface épurée** : Zéro distraction pour les élèves

## 🚀 Utilisation

### Installation
Aucune installation nécessaire ! Il suffit de :

1. **Télécharger** `index.html`
2. **Ouvrir** le fichier dans votre navigateur
3. C'est prêt ! ✅

### En ligne
Vous pouvez également héberger le fichier sur :
- GitHub Pages
- Votre serveur d'établissement
- Tout hébergeur web statique

### Utilisation en classe

#### 1️⃣ Préparation (Mode Édition)
```
1. Collez votre texte dans la zone prévue
2. Ajoutez [P] aux endroits stratégiques pour créer des signets
   Exemple : "Il était une fois [P] un petit garçon..."
3. Choisissez votre mode de lecture (Segmenté ou Prompter)
4. Cliquez sur "Démarrer la lecture"
```

#### 2️⃣ Projection (Mode Lecture)

**Mode Segmenté :**
- Naviguez avec les flèches géantes "Précédent/Suivant"
- Activez le surlignage pour marquer les réponses des élèves
- Utilisez "Masquer suite" pour travailler les hypothèses

**Mode Prompter :**
- Lancez la lecture automatique
- Ajustez la vitesse selon le rythme de la classe
- Mettez en pause pour discuter

#### 3️⃣ Outils pendant la séance
- **Surligner** : Validez une réponse en sélectionnant le passage
- **Signets** : Revenez rapidement à un passage clé
- **Accessibilité** : Adaptez la taille/police selon les besoins

### 🔗 Partage de texte
Générez un lien contenant votre texte configuré :
1. Préparez votre texte en mode édition
2. Cliquez sur "📎 Générer un lien partageable"
3. Copiez et partagez le lien avec vos collègues !

Le texte et la configuration sont encodés dans l'URL.

## 💾 Sauvegarde automatique

L'application sauvegarde automatiquement dans le navigateur :
- Le dernier texte utilisé
- Le mode de lecture sélectionné
- Les préférences d'affichage

Vos données restent **locales** (pas de serveur, pas de connexion requise).

## 🖥️ Compatibilité

- ✅ Tous les navigateurs modernes (Chrome, Firefox, Safari, Edge)
- ✅ Ordinateurs (Windows, Mac, Linux)
- ✅ Tablettes et smartphones
- ✅ Fonctionne **100% hors ligne** après le premier chargement

## 📖 Exemples d'usage pédagogique

### Compréhension de lecture (CE2-CM2)
1. Projeter le texte en mode segmenté
2. Poser une question de compréhension
3. Activer le surligneur
4. Demander à un élève de venir montrer la réponse dans le texte
5. Surligner le passage pour validation collective

### Lecture à voix haute
1. Utiliser le mode prompter
2. Ajuster la vitesse selon le niveau des élèves
3. Pauses sur les signets pour la compréhension

### Étude de texte littéraire
1. Mode segmenté pour une analyse fine
2. Retour aux signets pour comparer des passages
3. Masquer/révéler pour travailler les indices

### ULIS / Besoins particuliers
1. Activer OpenDyslexic
2. Augmenter taille du texte et interligne
3. Mode sombre si sensibilité visuelle
4. Rythme personnalisé avec le mode prompter

## 🏗️ Fonctionnement technique

### Architecture
- **Single Page Application** (SPA)
- **Fichier unique** HTML autonome
- **React** via CDN (pas de build nécessaire)
- **Tailwind CSS** via CDN
- **localStorage** pour la persistance

### Structure du code
```
index.html
├── React (CDN)
├── Tailwind CSS (CDN)
├── Babel Standalone (transpilation JSX)
└── Application React (inline)
    ├── Mode Édition
    ├── Mode Lecture
    │   ├── Mode Segmenté
    │   └── Mode Prompter
    └── Outils pédagogiques
```

### Pas de dépendances externes
Tout est inclus dans le fichier HTML. Aucun `npm install`, aucun serveur requis.

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. **Fork** le projet
2. Créez une **branche** pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. **Committez** vos changements (`git commit -m 'Add AmazingFeature'`)
4. **Push** vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une **Pull Request**

### Idées d'améliorations
- [ ] Export du texte en PDF avec surlignages
- [ ] Annotations audio pour les non-lecteurs
- [ ] Mode "Questions intégrées" avec quiz
- [ ] Support des images dans les segments
- [ ] Historique des sessions de lecture
- [ ] Mode "Lecture chorale" avec synchronisation multi-écrans

## 📄 Licence

Ce projet est sous licence **MIT** - voir le fichier [LICENSE](LICENSE) pour plus de détails.

Vous êtes libre de :
- ✅ Utiliser ce logiciel à des fins personnelles ou professionnelles
- ✅ Modifier le code selon vos besoins
- ✅ Distribuer le logiciel modifié ou non
- ✅ Utiliser commercialement

**Condition** : Conserver la notice de copyright et de licence.

## 👨‍🏫 Contexte pédagogique

Application développée pour les enseignants de cycle 2 et 3, particulièrement adaptée aux :
- Classes de CE2
- Dispositifs ULIS (Unités Localisées pour l'Inclusion Scolaire)
- Classes multi-niveaux
- Ateliers de lecture

Testé en classe avec des élèves présentant :
- Dyslexie
- Troubles de l'attention
- Difficultés de compréhension
- Besoins d'adaptation visuelle

## 📧 Contact et support

Pour toute question, suggestion ou bug :
- **Issues GitHub** : [Ouvrir une issue](../../issues)
- **Discussions** : [Forum du projet](../../discussions)

## 🌟 Remerciements

Merci aux enseignants qui ont testé et fait évoluer cet outil !

---

**Fait avec ❤️ pour l'éducation inclusive**

*Dernière mise à jour : Janvier 2026*
