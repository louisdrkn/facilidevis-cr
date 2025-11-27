# 📋 Commandes pour pousser vers le nouveau compte GitHub

## 🔐 Authentification requise

Vous devez créer un **Personal Access Token** sur GitHub pour vous authentifier.

---

## 🚀 Étapes rapides

### 1. Créer un token GitHub

1. Allez sur : **https://github.com/settings/tokens**
2. Cliquez sur **"Generate new token"** > **"Generate new token (classic)"**
3. Nom : `FaciliDevis`
4. Permissions : ✅ `repo` (toutes)
5. Cliquez sur **"Generate token"**
6. **Copiez le token** (commence par `ghp_`)

### 2. Pousser le code

**Remplacez `VOTRE_TOKEN` par votre token** dans cette commande :

```bash
cd /Users/lb/facilidevis-cr
git remote set-url origin https://louisdrkn:VOTRE_TOKEN@github.com/louisdrkn/facilidevis-cr.git
git push -u origin main
```

### 3. Nettoyer l'URL (sécurité)

Après le push réussi :

```bash
git remote set-url origin https://github.com/louisdrkn/facilidevis-cr.git
```

---

## ✅ Vérifier

```bash
git remote -v
```

Vous devriez voir :
```
origin  https://github.com/louisdrkn/facilidevis-cr.git (fetch)
origin  https://github.com/louisdrkn/facilidevis-cr.git (push)
```

---

**📚 Guide complet** : Voir `PUSH_NOUVEAU_COMPTE.md`

