# Diagnostic de Pratique — Le Protocole Cellulaire

Mini-app web statique de diagnostic pour praticiens de santé. Conçue pour être utilisée pendant le webinaire "Le Protocole Cellulaire".

## Déploiement GitHub Pages en 3 étapes

### Étape 1 — Créer un repo public sur GitHub

1. Aller sur [github.com/new](https://github.com/new)
2. Nommer le repo : `diagnostic-protocole-cellulaire` (ou au choix)
3. Choisir **Public**
4. Ne pas cocher "Add a README file" (on en a déjà un)
5. Cliquer **Create repository**

### Étape 2 — Pousser les fichiers

Dans le terminal, depuis le dossier `diagnostic-app/` :

```bash
git init
git add index.html README.md
git commit -m "Initial commit — Diagnostic Protocole Cellulaire"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/diagnostic-protocole-cellulaire.git
git push -u origin main
```

Remplacer `VOTRE_USERNAME` par votre identifiant GitHub.

### Étape 3 — Activer GitHub Pages

1. Dans le repo GitHub, aller dans **Settings → Pages** (colonne de gauche)
2. Sous "Build and deployment", source : **Deploy from a branch**
3. Branch : `main` — dossier : `/ (root)`
4. Cliquer **Save**

L'app sera disponible dans 1 à 2 minutes à :
```
https://VOTRE_USERNAME.github.io/diagnostic-protocole-cellulaire
```

---

**Aucune dépendance. Aucune configuration. Aucun build step.**
