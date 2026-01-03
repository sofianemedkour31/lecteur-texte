# ❓ Foire Aux Questions (FAQ)

## 📥 Installation et Configuration

### Comment installer l'application ?
Il suffit de télécharger le fichier `index.html` et de l'ouvrir dans un navigateur. Aucune installation complexe n'est nécessaire !

### L'application fonctionne-t-elle hors-ligne ?
Oui ! Après le premier chargement, l'application fonctionne complètement hors-ligne. Parfait pour les classes sans Wi-Fi fiable.

### Sur quels navigateurs ça fonctionne ?
Tous les navigateurs modernes :
- ✅ Google Chrome
- ✅ Mozilla Firefox  
- ✅ Safari (Mac/iOS)
- ✅ Microsoft Edge
- ⚠️ Internet Explorer : **Non supporté** (navigateur obsolète)

### Puis-je utiliser l'application sur tablette ?
Oui, l'application est responsive. Cependant, l'expérience est optimale sur grand écran (TBI, ordinateur, vidéoprojecteur).

### Comment héberger l'application en ligne ?
Vous pouvez :
1. L'héberger sur GitHub Pages (gratuit)
2. L'uploader sur votre serveur d'établissement
3. Utiliser n'importe quel hébergeur web statique (Netlify, Vercel...)

---

## 🎯 Utilisation Pédagogique

### Quel niveau scolaire ?
L'application est conçue pour le **Cycle 2 et Cycle 3** (CP à CM2), avec une attention particulière pour :
- CE2 (compréhension de lecture)
- Classes ULIS
- Élèves avec troubles DYS

### Comment créer des signets ?
Insérez simplement `[P]` dans votre texte aux endroits où vous voulez créer un point d'arrêt :
```
Il était une fois [P] un petit garçon qui adorait lire.
                  ↑
             Signet créé
```

### À quoi servent les deux modes de lecture ?

**Mode Segmenté** :
- Navigation manuelle (boutons Précédent/Suivant)
- Contrôle total sur la progression
- Idéal pour : compréhension fine, questions/réponses, travail sur les indices

**Mode Prompter** :
- Défilement automatique
- Vitesse réglable
- Idéal pour : lecture fluide, lecture chorale, textes longs

### Comment fonctionne le surlignage ?
1. Cliquez sur "Activer surlignage"
2. Sélectionnez le texte avec votre souris (comme pour copier)
3. Le texte est automatiquement surligné en jaune
4. Parfait pour valider les réponses des élèves au tableau !

### Puis-je supprimer les surlignages ?
Oui ! Cliquez sur "Effacer surlignages" pour tout nettoyer et recommencer.

### À quoi sert "Masquer suite" ?
Cette fonction cache le texte suivant, créant un effet "rideau". Utilisez-la pour :
- Poser des questions de prédiction
- Éviter que les élèves lisent en avance
- Travailler l'anticipation de l'histoire

---

## 🔗 Partage et Collaboration

### Comment partager un texte préparé avec mes collègues ?
1. Préparez votre texte en mode édition
2. Cliquez sur "📎 Générer un lien partageable"
3. Copiez et envoyez le lien

Le lien contient tout : texte, signets, configuration !

### Le lien partagé expire-t-il ?
Non, le lien reste valable indéfiniment. Attention cependant, si le texte est très long, l'URL peut être très longue aussi.

### Puis-je modifier un texte partagé ?
Oui, il suffit d'ouvrir le lien, modifier le texte en mode édition, et générer un nouveau lien.

---

## 💾 Sauvegarde et Données

### Mes données sont-elles sauvegardées ?
Oui, automatiquement dans le navigateur (localStorage) :
- Dernier texte utilisé
- Mode de lecture sélectionné
- Préférences d'affichage (taille, mode sombre...)

### Mes données sont-elles envoyées sur un serveur ?
**Non !** Toutes vos données restent **locales** sur votre ordinateur. Aucun serveur, aucun tracking, aucune connexion Internet nécessaire.

### Que se passe-t-il si je vide le cache du navigateur ?
Les textes sauvegardés localement seront perdus. C'est pourquoi la fonctionnalité "Générer un lien" est utile pour sauvegarder vos textes importants.

### Puis-je exporter mon texte ?
Pour l'instant, utilisez la fonction "Générer un lien" pour sauvegarder. L'export PDF est prévu dans une future version.

---

## ♿ Accessibilité

### L'application est-elle accessible aux élèves dyslexiques ?
Oui ! Plusieurs fonctionnalités dédiées :
- Police **OpenDyslexic** (spécialement conçue pour la dyslexie)
- Ajustement de la taille du texte
- Contrôle de l'interligne
- Mode sombre pour réduire la fatigue visuelle

### Comment activer la police OpenDyslexic ?
Un simple clic sur le bouton "OpenDyslexic" dans la barre d'outils en mode lecture.

### Puis-je agrandir le texte ?
Oui, utilisez le curseur de taille (80% à 200%). Parfait pour la projection sur TBI !

### Le mode sombre est-il disponible ?
Oui, cliquez sur l'icône 🌙 pour basculer entre mode clair et sombre.

---

## 🐛 Problèmes Techniques

### Le texte ne s'affiche pas correctement
Vérifiez que :
- Vous utilisez un navigateur moderne
- JavaScript est activé
- Le fichier HTML n'est pas corrompu

### Les surlignages ne fonctionnent pas
Assurez-vous d'avoir cliqué sur "Activer surlignage" avant de sélectionner le texte.

### Le mode prompter ne défile pas
Vérifiez que vous avez bien cliqué sur "Lecture" (▶️) et que la vitesse n'est pas à 0%.

### Mon texte n'est pas sauvegardé
Si vous utilisez le mode navigation privée, les données ne sont pas persistantes. Utilisez un navigateur normal ou générez un lien pour sauvegarder.

### L'application est lente
Cela peut arriver avec des textes très longs (>10 000 mots). Essayez de :
- Diviser le texte en plusieurs parties
- Fermer les autres onglets du navigateur
- Rafraîchir la page

---

## 🔧 Technique

### Puis-je modifier le code ?
Oui ! Le projet est **open source** sous licence MIT. Vous êtes libre de :
- Modifier le code
- L'adapter à vos besoins
- Le redistribuer

Consultez le fichier [CONTRIBUTING.md](CONTRIBUTING.md) pour plus d'infos.

### L'application collecte-t-elle des données ?
**Non, absolument aucune donnée n'est collectée.** Pas de cookies, pas de tracking, pas de serveur. Tout reste sur votre machine.

### Puis-je contribuer au projet ?
Bien sûr ! Les contributions sont les bienvenues :
- 🐛 Signaler des bugs
- 💡 Proposer des fonctionnalités
- 🔧 Soumettre du code
- 📖 Améliorer la documentation

---

## 📚 Cas d'Usage Spécifiques

### Puis-je utiliser l'application pour une évaluation ?
Oui, le mode segmenté est parfait pour une évaluation guidée. Vous contrôlez exactement ce que les élèves lisent et quand.

### Comment l'utiliser avec un TBI/VPI ?
1. Ouvrez l'application en plein écran (F11)
2. Utilisez le doigt ou le stylet pour :
   - Naviguer (boutons larges)
   - Surligner (sélection tactile)
   - Ajuster les paramètres

### Puis-je projeter sur deux écrans ?
Oui, utilisez le mode "Dupliquer l'écran" de votre ordinateur. Attention : les surlignages apparaîtront sur les deux écrans.

### Comment faire une lecture chorale ?
Mode Prompter à vitesse lente (30-40%), avec pauses régulières. Ajustez la vitesse selon le niveau du groupe.

---

## 🚀 Fonctionnalités Futures

### Quelles fonctionnalités sont prévues ?
Consultez le [CHANGELOG.md](CHANGELOG.md) pour la roadmap complète. Parmi les idées :
- Export PDF avec surlignages
- Questions intégrées interactives
- Support des images
- Annotations audio

### Comment proposer une nouvelle fonctionnalité ?
Ouvrez une [issue](../../issues) avec le tag `enhancement` et décrivez votre idée !

---

## 📧 Support

### J'ai une question qui n'est pas dans cette FAQ
- 💬 [Ouvrez une discussion](../../discussions)
- 🐛 [Créez une issue](../../issues)
- 📖 Consultez la [documentation complète](README.md)

### Comment signaler un bug ?
Créez une issue sur GitHub avec :
- Description du problème
- Étapes pour le reproduire
- Navigateur et système d'exploitation
- Captures d'écran si possible

---

**Dernière mise à jour : Janvier 2026**

*Cette FAQ est vivante ! N'hésitez pas à proposer de nouvelles questions.*
