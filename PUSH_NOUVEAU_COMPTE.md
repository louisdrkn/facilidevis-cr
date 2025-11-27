# 🔄 Pousser le code vers le nouveau compte GitHub

## 🔐 Problème d'authentification

Git utilise encore les credentials de l'ancien compte (`drknnn`). Il faut s'authentifier avec le nouveau compte (`louisdrkn`).

---

## 🚀 Solution : Utiliser un Personal Access Token

### Étape 1 : Créer un Personal Access Token

1. **Allez sur** : [github.com/settings/tokens](https://github.com/settings/tokens)
2. **Connectez-vous** avec votre compte `louisdrkn`
3. Cliquez sur **"Generate new token"** > **"Generate new token (classic)"**
4. **Donnez un nom** : `FaciliDevis Push`
5. **Sélectionnez les permissions** :
   - ✅ `repo` (toutes les permissions repo)
6. Cliquez sur **"Generate token"**
7. **⚠️ IMPORTANT** : Copiez le token immédiatement (il commence par `ghp_`)
   - Vous ne pourrez le voir qu'une seule fois !

### Étape 2 : Pousser avec le token

Une fois que vous avez le token, exécutez cette commande (remplacez `VOTRE_TOKEN` par votre token) :

```bash
cd /Users/lb/facilidevis-cr
git remote set-url origin https://louisdrkn:VOTRE_TOKEN@github.com/louisdrkn/facilidevis-cr.git
git push -u origin main
```

**Exemple** (si votre token est `ghp_abc123xyz`) :
```bash
git remote set-url origin https://louisdrkn:ghp_abc123xyz@github.com/louisdrkn/facilidevis-cr.git
git push -u origin main
```

### Étape 3 : Retirer le token de l'URL (sécurité)

Après le push réussi, retirez le token de l'URL :

```bash
git remote set-url origin https://github.com/louisdrkn/facilidevis-cr.git
```

---

## 🔒 Alternative : Configurer Git Credential Helper

### Option A : Utiliser GitHub CLI (Recommandé)

```bash
# Installer GitHub CLI (si pas déjà installé)
brew install gh

# Se connecter
gh auth login

# Pousser
git push -u origin main
```

### Option B : Configurer Git Credential Helper

```bash
# Configurer le credential helper
git config --global credential.helper osxkeychain

# Pousser (Git vous demandera vos identifiants)
git push -u origin main
# Username: louisdrkn
# Password: VOTRE_TOKEN (pas votre mot de passe GitHub)
```

---

## ✅ Vérification

Après le push réussi :

```bash
git remote -v
```

Vous devriez voir :
```
origin  https://github.com/louisdrkn/facilidevis-cr.git (fetch)
origin  https://github.com/louisdrkn/facilidevis-cr.git (push)
```

---

## 🆘 En cas de problème

### Erreur "Permission denied"
→ Vérifiez que vous utilisez bien le token du compte `louisdrkn`

### Erreur "Repository not found"
→ Vérifiez que le repository `louisdrkn/facilidevis-cr` existe bien sur GitHub

### Erreur "Authentication failed"
→ Créez un nouveau token et réessayez

---

**✅ Une fois le push réussi, votre code sera sur le nouveau compte GitHub !**

