# locationefoilcorse-social

Robot de publication automatique Instagram et Facebook pour **LocationeFoilCorse**.

Il tourne sur GitHub Actions toutes les 15 minutes, lit le calendrier
`.github/social/plan.json` et publie chaque entrée à l'heure prévue (Europe/Paris)
via l'API Graph de Meta.

## Comment ça marche

| Fichier | Rôle |
| --- | --- |
| `.github/workflows/social.yml` | déclenche le robot toutes les 15 minutes |
| `.github/scripts/social.py` | lit le plan et publie |
| `.github/social/plan.json` | le calendrier des publications |
| `.github/social/publie.json` | ce qui est déjà parti |
| `.github/social/etat.json` | test de connexion et date d'expiration de l'accès Meta |
| `.github/social/img/` | les visuels |
| `.github/social/videos/` | les vidéos des Reels |

Meta lit les visuels par leur adresse publique `raw.githubusercontent.com` :
**le dépôt doit rester public.**

## Secrets à renseigner

Dans *Settings → Secrets and variables → Actions* :

- `META_PAGE_TOKEN` — jeton de la page Facebook LocationeFoilCorse (n'expire jamais)
- `FB_PAGE_ID` — identifiant de la page

Le robot retrouve seul le compte Instagram relié à la page.

## Une entrée du plan

```json
{
  "id": "p01-la-mer-se-survole",
  "type": "publication",
  "date": "2026-11-28T11:00",
  "theme": "Lancement",
  "reseaux": ["instagram", "facebook"],
  "images": ["p01-la-mer-se-survole.jpg"],
  "texte_instagram": "…",
  "texte_facebook": "…"
}
```

Types acceptés : `publication`, `carrousel`, `story`, `reel`.
Un `reel` prend `"video": "nom.mp4"` à la place de `images`.

## Sécurité

Aucun jeton dans le code ni dans l'historique : uniquement dans les secrets GitHub.
En cas d'échec de publication, le robot ouvre une alerte GitHub assignée au
propriétaire du dépôt, qui déclenche un e-mail.
