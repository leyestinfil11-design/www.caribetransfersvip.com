# Caribe Transfers VIP — Guide de déploiement

Projet 100% statique (HTML/CSS/JS), aucun build requis. Compatible Vercel et Netlify.

Fichiers inclus :
- `index.html` — site public
- `admin.html` — espace admin (à configurer avec Firebase, voir conversation précédente)
- `robots.txt`, `sitemap.xml` — SEO
- `vercel.json` — configuration Vercel (redirections + headers)
- `netlify.toml` — configuration Netlify (redirections + headers)

---

## OPTION A — Déploiement sur Vercel (recommandé)

### Méthode 1 : en ligne de commande (la plus rapide, ~2 minutes)

```bash
npm install -g vercel
cd caribe-transfers-vip-deploy      # dossier contenant ces fichiers
vercel login                        # ouvre votre navigateur pour vous connecter/créer un compte
vercel --prod                       # déploie directement en production
```

Vercel détecte automatiquement un projet statique (aucune configuration à choisir). Il vous donne une URL du type :
`https://caribe-transfers-vip.vercel.app`

### Méthode 2 : via GitHub (si vous préférez l'interface web, sans CLI)

1. Créez un dépôt sur [github.com](https://github.com) et déposez-y les fichiers de ce dossier.
2. Allez sur [vercel.com/new](https://vercel.com/new), connectez votre compte GitHub.
3. Sélectionnez le dépôt → Vercel détecte "Other" (site statique) → cliquez **Deploy**.
4. Vous obtenez une URL publique en moins d'une minute.

---

## OPTION B — Déploiement sur Netlify (le plus simple, sans compte préalable requis pour tester)

1. Allez sur **[app.netlify.com/drop](https://app.netlify.com/drop)**
2. Glissez-déposez ce dossier complet dans la zone indiquée
3. Netlify génère immédiatement une URL publique du type `https://nom-aleatoire.netlify.app`
4. Créez un compte gratuit pour rendre le site permanent (sinon il expire après un certain temps)

---

## Connecter votre domaine personnalisé

Vous possédez déjà `caribetransfersvip.com`. Objectif : faire pointer `www.caribetransfersvip.com` (et rediriger la version sans www) vers votre déploiement.

### Sur Vercel

1. Dashboard du projet → **Settings → Domains**
2. Ajoutez `www.caribetransfersvip.com` puis `caribetransfersvip.com`
3. Vercel affiche les enregistrements DNS exacts à créer chez votre registrar (GoDaddy, Namecheap, OVH, etc.) — généralement :

| Type  | Nom / Hôte | Valeur                  |
|-------|-----------|--------------------------|
| A     | @         | `76.76.21.21`            |
| CNAME | www       | `cname.vercel-dns.com`   |

> ⚠️ Vérifiez toujours les valeurs affichées directement dans votre dashboard Vercel au moment de l'ajout : elles sont générées pour votre compte précis et peuvent différer légèrement.

4. Une fois les enregistrements ajoutés, Vercel émet automatiquement un certificat SSL gratuit (HTTPS) — propagation DNS : quelques minutes à 48h.
5. Le fichier `vercel.json` fourni redirige déjà automatiquement `caribetransfersvip.com` → `www.caribetransfersvip.com`.

### Sur Netlify

1. Dashboard du site → **Domain settings → Add custom domain**
2. Ajoutez `www.caribetransfersvip.com`
3. Chez votre registrar, créez :

| Type  | Nom / Hôte | Valeur                        |
|-------|-----------|--------------------------------|
| A     | @         | `75.2.60.5`                    |
| CNAME | www       | `[nom-de-votre-site].netlify.app` |

> ⚠️ Là aussi, Netlify affiche les valeurs exactes à utiliser dans son propre tableau de bord — confirmez-les avant de les copier.

4. Netlify propose aussi de déléguer entièrement la gestion DNS (Netlify DNS) — plus simple si vous ne voulez plus toucher au registrar ensuite.

---

## Important : le formulaire de devis et l'espace admin restent fonctionnels sans configuration supplémentaire

- Le site public fonctionne immédiatement après déploiement, avec son contenu par défaut (tarifs, FAQ, avis).
- Le formulaire de devis envoie déjà les demandes vers WhatsApp, quel que soit l'état de la configuration Firebase.
- L'espace admin (`/admin.html`) affichera un message de configuration tant que Firebase n'est pas branché (voir le guide fourni précédemment) — cela n'empêche pas le déploiement ni le fonctionnement du site public.
