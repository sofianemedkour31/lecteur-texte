# Guide de Contribution

Merci de votre intérêt pour contribuer à **Lecture Dirigée** ! 🎉

## Comment contribuer

### 🐛 Signaler un bug

Si vous trouvez un bug :

1. Vérifiez que le bug n'a pas déjà été signalé dans les [Issues](../../issues)
2. Ouvrez une nouvelle issue avec :
   - Un titre clair et descriptif
   - Les étapes pour reproduire le bug
   - Le comportement attendu vs le comportement actuel
   - Des captures d'écran si pertinent
   - Votre navigateur et système d'exploitation

### 💡 Proposer une fonctionnalité

Pour proposer une nouvelle fonctionnalité :

1. Ouvrez une issue avec le tag `enhancement`
2. Décrivez clairement :
   - Le problème pédagogique que cela résoudrait
   - Comment vous imaginez la fonctionnalité
   - Des exemples d'usage en classe si possible

### 🔧 Soumettre du code

1. **Fork** le projet
2. Créez une branche depuis `main` :
   ```bash
   git checkout -b feature/ma-fonctionnalite
   ```
3. Faites vos modifications dans `index.html`
4. Testez dans plusieurs navigateurs (Chrome, Firefox, Safari si possible)
5. Committez avec un message clair :
   ```bash
   git commit -m "Ajout de [fonctionnalité]"
   ```
6. Push vers votre fork :
   ```bash
   git push origin feature/ma-fonctionnalite
   ```
7. Ouvrez une Pull Request

## 📋 Checklist avant Pull Request

- [ ] Le code fonctionne dans Chrome, Firefox et Safari
- [ ] Le fichier reste un fichier HTML unique autonome
- [ ] Les fonctionnalités d'accessibilité ne sont pas impactées
- [ ] Le mode hors-ligne fonctionne toujours
- [ ] Le code est commenté si nécessaire
- [ ] La Pull Request décrit clairement les changements

## 🎨 Standards de code

- **HTML/JSX** : Indentation de 2 espaces
- **Tailwind CSS** : Utiliser les classes utilitaires natives uniquement
- **React** : Hooks fonctionnels (pas de classes)
- **Commentaires** : En français pour la cohérence pédagogique
- **Accessibilité** : Toujours tester avec les options d'accessibilité activées

## 🧪 Tests

Testez votre code avec :
- ✅ Différents navigateurs
- ✅ Mode sombre/clair
- ✅ Police OpenDyslexic activée
- ✅ Différentes tailles de texte (80% - 200%)
- ✅ Textes courts et longs
- ✅ Mode segmenté ET prompter
- ✅ Fonctionnalité hors-ligne (déconnectez le WiFi)

## 🎓 Contexte pédagogique

Gardez à l'esprit que cet outil est utilisé :
- Sur TBI/VPI en classe
- Avec des élèves de 7-11 ans
- Souvent avec des élèves ayant des besoins spécifiques (dyslexie, TDAH, etc.)
- Dans des contextes où la connexion internet peut être limitée

Les fonctionnalités doivent être :
- **Simples** : Interface intuitive pour les enseignants
- **Visuelles** : Boutons larges, retours visuels clairs
- **Robustes** : Pas de dépendance réseau
- **Accessibles** : Respect des normes WCAG

## 💬 Questions ?

N'hésitez pas à :
- Ouvrir une [Discussion](../../discussions)
- Commenter une issue existante
- Demander des clarifications dans votre Pull Request

## 🙏 Merci !

Chaque contribution améliore l'expérience de lecture pour des milliers d'élèves.

Merci de faire partie de ce projet ! ❤️
