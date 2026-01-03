# 🚀 Déploiement sur GitHub Pages

Ce guide vous explique comment publier **Lecture Dirigée** gratuitement sur GitHub Pages.

## ✨ Avantages de GitHub Pages

- ✅ **Gratuit** : Hébergement illimité
- ✅ **HTTPS** : Sécurisé par défaut
- ✅ **URL simple** : `votre-nom.github.io/lecture-dirigee`
- ✅ **Mise à jour facile** : Un simple commit suffit
- ✅ **Partage facile** : URL stable pour partager avec vos collègues

## 📋 Prérequis

- Un compte GitHub (gratuit)
- Le dépôt forké ou cloné

## 🎯 Méthode 1 : Via l'interface GitHub (la plus simple)

### Étape 1 : Fork du projet
1. Allez sur le dépôt GitHub de Lecture Dirigée
2. Cliquez sur **"Fork"** en haut à droite
3. Le projet est maintenant dans votre compte !

### Étape 2 : Activer GitHub Pages
1. Dans votre fork, allez dans **Settings** (Paramètres)
2. Dans le menu de gauche, cliquez sur **Pages**
3. Dans **Source**, sélectionnez :
   - Branch : `main` (ou `master`)
   - Folder : `/ (root)`
4. Cliquez sur **Save**

### Étape 3 : Attendre le déploiement
⏱️ Attendez 1-2 minutes. GitHub construit votre site.

### Étape 4 : Accéder à votre application
Votre app est disponible à :
```
https://VOTRE-USERNAME.github.io/lecture-dirigee/
```

🎉 **C'est fait !** Vous pouvez maintenant partager ce lien.

## 🛠️ Méthode 2 : Via Git (pour utilisateurs avancés)

### Étape 1 : Cloner le dépôt
```bash
git clone https://github.com/VOTRE-USERNAME/lecture-dirigee.git
cd lecture-dirigee
```

### Étape 2 : Créer la branche gh-pages
```bash
git checkout -b gh-pages
git push origin gh-pages
```

### Étape 3 : Activer GitHub Pages
Suivez les étapes 2-4 de la Méthode 1, mais sélectionnez la branche `gh-pages`.

## 🔄 Mettre à jour votre déploiement

Après avoir modifié `index.html` :

### Via l'interface GitHub
1. Allez dans votre dépôt
2. Cliquez sur `index.html`
3. Cliquez sur l'icône crayon ✏️ (Edit)
4. Faites vos modifications
5. Cliquez sur **Commit changes**
6. ⏱️ Attendez 1-2 minutes : votre site est mis à jour !

### Via Git
```bash
git add index.html
git commit -m "Mise à jour de l'application"
git push origin main
```

GitHub Pages se met à jour automatiquement.

## 🌐 Personnaliser l'URL (optionnel)

### Utiliser un nom de domaine personnalisé

Si vous possédez un nom de domaine (ex: `monecole.fr`) :

1. Dans **Settings > Pages**
2. Ajoutez votre domaine dans **Custom domain**
3. Configurez un enregistrement CNAME chez votre registrar :
   ```
   CNAME: www
   Valeur: VOTRE-USERNAME.github.io
   ```

Consultez [la doc GitHub](https://docs.github.com/fr/pages/configuring-a-custom-domain-for-your-github-pages-site) pour plus de détails.

## 🔒 Sécurité et confidentialité

### Les textes sont-ils publics ?
- Les textes dans `index.html` sont **publics** (visibles par tous)
- Les textes créés via l'application sont **privés** (localStorage local)
- Les textes partagés via lien sont **encodés dans l'URL**

### Protéger les contenus sensibles
Si vous partagez des textes sensibles :
- ❌ Ne les mettez PAS dans `index.html`
- ✅ Utilisez la fonction "Générer un lien" et partagez en privé
- ✅ Ou hébergez sur le serveur de votre établissement

## 📊 Statistiques (optionnel)

Pour suivre l'usage de votre application, vous pouvez ajouter :
- Google Analytics (gratuit)
- Plausible Analytics (privacy-friendly)

⚠️ **Attention** : Dans un contexte scolaire, vérifiez la conformité RGPD.

## 🚨 Dépannage

### Mon site affiche "404 Not Found"
- Vérifiez que GitHub Pages est activé dans Settings > Pages
- Vérifiez que le fichier `index.html` est bien à la racine
- Attendez 5 minutes (cache GitHub)

### Les modifications ne s'affichent pas
- Videz le cache du navigateur (Ctrl+Shift+R ou Cmd+Shift+R)
- Attendez 2-3 minutes (délai de déploiement)
- Vérifiez que le commit est bien sur la bonne branche

### "Build failed"
- Vérifiez qu'il n'y a pas d'erreur de syntaxe dans index.html
- Consultez l'onglet "Actions" pour voir les erreurs

## 📚 Ressources

- [Documentation GitHub Pages](https://docs.github.com/fr/pages)
- [Tutoriel vidéo GitHub Pages](https://www.youtube.com/results?search_query=github+pages+tutorial)

## 💡 Conseils

### Pour une école/établissement
1. Créez un compte GitHub pour l'école (ex: `ecole-exemple`)
2. Hébergez l'app sur `ecole-exemple.github.io/lecture-dirigee`
3. Tous les enseignants peuvent l'utiliser
4. Partagez l'URL dans votre ENT

### Pour un usage personnel
1. Forkez dans votre compte perso
2. Personnalisez selon vos besoins
3. Partagez avec vos collègues

## 🎓 Alternative : Hébergement sur serveur d'établissement

Si votre établissement a un serveur web :
1. Téléchargez `index.html`
2. Uploadez sur le serveur (via FTP ou interface web)
3. Accessible via `http://serveur-ecole.fr/lecture-dirigee.html`

**Avantages** :
- Contrôle total
- Pas de dépendance externe
- Peut être accessible uniquement en intranet

---

**Besoin d'aide ?** Ouvrez une [issue](../../issues) ou consultez les [discussions](../../discussions).
