# 📦 Structure du dossier Lecture Dirigée - Prêt pour GitHub

Ce dossier contient **TOUS** les fichiers nécessaires pour publier votre application sur GitHub.

## 📁 Structure du projet

```
lecture-dirigee/
│
├── index.html                  ⭐ FICHIER PRINCIPAL - Application complète
│
├── README.md                   📖 Documentation principale (page d'accueil GitHub)
├── LICENSE                     📄 Licence MIT du projet
├── CHANGELOG.md                📝 Historique des versions
├── CONTRIBUTING.md             🤝 Guide de contribution
├── CODE_OF_CONDUCT.md          📜 Code de conduite
├── FAQ.md                      ❓ Foire aux questions
├── QUICKSTART.md               🚀 Guide de démarrage rapide
├── EXEMPLES.md                 📚 Exemples de textes pédagogiques
│
├── .gitignore                  🚫 Fichiers à ignorer par Git
├── package.json                📦 Configuration npm (optionnel)
│
├── docs/                       📚 Documentation complémentaire
│   └── DEPLOIEMENT.md          🌐 Guide de déploiement GitHub Pages
│
└── .github/                    ⚙️ Configuration GitHub
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md       🐛 Template rapport de bug
    │   └── feature_request.md  💡 Template demande de fonctionnalité
    └── PULL_REQUEST_TEMPLATE.md 🔧 Template pull request
```

## 🚀 Comment publier sur GitHub

### Option 1 : Nouveau dépôt (recommandé)

1. **Créer un nouveau dépôt sur GitHub**
   - Allez sur github.com
   - Cliquez sur "New repository"
   - Nom : `lecture-dirigee`
   - Description : "Application de lecture dirigée pour TBI/VPI"
   - ✅ Public (pour GitHub Pages gratuit)
   - ❌ Ne créez PAS de README (vous en avez déjà un)

2. **Initialiser Git localement**
   ```bash
   cd lecture-dirigee
   git init
   git add .
   git commit -m "🎉 Premier commit - Application Lecture Dirigée v1.0.0"
   ```

3. **Connecter au dépôt GitHub**
   ```bash
   git remote add origin https://github.com/VOTRE-USERNAME/lecture-dirigee.git
   git branch -M main
   git push -u origin main
   ```

4. **Activer GitHub Pages**
   - Allez dans Settings > Pages
   - Source : Deploy from branch `main` / `(root)`
   - Save

5. **Votre app est en ligne !**
   ```
   https://VOTRE-USERNAME.github.io/lecture-dirigee/
   ```

### Option 2 : Via l'interface GitHub (sans ligne de commande)

1. **Créer le dépôt** (comme ci-dessus)

2. **Upload des fichiers**
   - Sur GitHub, cliquez "Add file" > "Upload files"
   - Glissez-déposez TOUS les fichiers de ce dossier
   - Commit : "Initial commit"

3. **Activer GitHub Pages** (même étape que ci-dessus)

## 📋 Checklist avant publication

- [ ] Vérifier que `index.html` fonctionne en local
- [ ] Personnaliser le README avec votre nom/établissement (optionnel)
- [ ] Remplacer `VOTRE-USERNAME` dans `package.json`
- [ ] Tester l'application sur plusieurs navigateurs
- [ ] Vérifier que tous les fichiers sont présents

## 🎨 Personnalisation (optionnel)

### Modifier le README.md
Vous pouvez personnaliser :
- Ajouter votre nom/établissement
- Ajouter des captures d'écran
- Ajouter des exemples spécifiques à votre usage

### Ajouter des captures d'écran
1. Créez un dossier `images/` ou `screenshots/`
2. Ajoutez vos captures
3. Intégrez-les dans README.md :
   ```markdown
   ![Mode Segmenté](images/mode-segmente.png)
   ```

## 📝 Fichiers à NE PAS modifier (sauf si vous savez ce que vous faites)

- ✋ `index.html` - Application principale
- ✋ `LICENSE` - Licence MIT (obligatoire)
- ✋ `.gitignore` - Configuration Git

## 🔄 Mettre à jour après publication

```bash
# Après modification de fichiers
git add .
git commit -m "Description de vos modifications"
git push
```

Le site GitHub Pages se met à jour automatiquement (délai : 1-2 minutes).

## 🆘 Problèmes courants

### "Repository not found"
→ Vérifiez l'URL : `https://github.com/VOTRE-USERNAME/lecture-dirigee.git`

### "Permission denied"
→ Configurez votre authentification GitHub (SSH ou Token)

### Le site ne s'affiche pas
→ Vérifiez Settings > Pages et attendez 5 minutes

## 📚 Ressources utiles

- [Guide Git pour débutants](https://docs.github.com/fr/get-started/quickstart/hello-world)
- [Documentation GitHub Pages](https://docs.github.com/fr/pages)
- [Markdown Guide](https://www.markdownguide.org/basic-syntax/)

## 💬 Besoin d'aide ?

Si vous rencontrez des difficultés :
1. Consultez le fichier `docs/DEPLOIEMENT.md` (guide détaillé)
2. Cherchez votre erreur sur Google
3. Demandez de l'aide sur les forums de votre établissement

## 🎉 Prochaines étapes

Une fois publié :
- ✅ Partagez l'URL avec vos collègues
- ✅ Ajoutez-la aux favoris de votre navigateur
- ✅ Intégrez-la dans votre ENT
- ✅ Testez en classe avec vos élèves !

---

**Bon courage et bonne publication ! 🚀**

*Si ce projet vous est utile, n'hésitez pas à lui mettre une ⭐ sur GitHub !*
