# Reprendre le projet Entre 2 sentiers

Ce document permet de tout reprendre depuis un autre compte (Claude, ordinateur, navigateur) sans rien perdre.
Il ne contient aucun secret : les clés restent dans les réglages Vercel.

## Où est quoi

| Élément | Où c'est stocké | Lié à mon compte Claude ? |
| --- | --- | --- |
| Code du site, articles publiés, photos, Camp de base | GitHub : `corentingriffon-code/entre-2-sentiers` (branche `main`) | Non |
| Mise en ligne | Vercel : chaque commit sur `main` est déployé sur entre2sentiers.com | Non |
| Données du Camp de base (contenus, brouillons, planning, podcast, XP, photos) | Upstash Redis (base reliée au projet Vercel) + copie dans chaque navigateur utilisé | Non |
| Sauvegardes automatiques | Upstash : une copie par jour gardée 60 jours, et les 20 dernières versions | Non |
| Conversations Claude | claude.ai | **Oui** : elles disparaissent avec le compte |

Le site et le Camp de base ne dépendent pas du compte Claude.
Seules les conversations sont perdues. Tout ce qui y a été construit est déjà dans GitHub.

## À faire avant de supprimer un compte

1. **Exporter les données du Camp de base** : ouvrir https://entre2sentiers.com/camp-de-base/, menu **⋯ → Exporter mes données (.json)**, et garder le fichier dans un endroit personnel (Drive perso, disque).
   Ne pas le mettre dans le dépôt GitHub : il est public, et le fichier contient les brouillons et les contacts des invités du podcast.
2. **Vérifier l'adresse mail des comptes** GitHub, Vercel et Upstash. Si elle va disparaître, ajouter une adresse personnelle et la mettre en adresse principale, sinon la récupération du compte devient impossible.
3. **Noter le code de publication** (`PUBLISH_CODE`) dans un gestionnaire de mots de passe. Il se retrouve aussi dans Vercel → projet → Settings → Environment Variables.

## Variables d'environnement Vercel

| Variable | Rôle |
| --- | --- |
| `PUBLISH_CODE` | Code demandé pour publier, synchroniser et générer |
| `GITHUB_TOKEN`, `GITHUB_REPO`, `GITHUB_BRANCH` | Publication des articles depuis le Camp de base (commit sur GitHub) |
| `KV_REST_API_URL`, `KV_REST_API_TOKEN` (ou `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`) | Synchronisation et sauvegardes du Camp de base |
| `GA_PROPERTY_ID`, `GA_CLIENT_EMAIL`, `GA_PRIVATE_KEY` (ou `GA_SERVICE_ACCOUNT`) | Statistiques Google Analytics |
| `IG_ACCESS_TOKEN` | Statistiques Instagram (voir `CONNEXIONS.md`) |
| `ANTHROPIC_API_KEY` | Facultatif : génération en un clic (payante). Sans elle, mode gratuit via claude.ai |

Le `GITHUB_TOKEN` est un jeton personnel GitHub : s'il expire, la publication échoue. On le régénère dans GitHub → Settings → Developer settings, puis on le remplace dans Vercel.

## Rédiger avec Claude (mode gratuit)

« Générer un article » ou « Générer un post LinkedIn » copie une demande complète (ton du blog, article et post Decathlon de référence, brouillon) et ouvre claude.ai dans un nouvel onglet.
Il suffit de coller (Ctrl+V), d'envoyer, puis de recoller la réponse dans « Texte de l'article » : elle se range toute seule (titre, adresse, chapô, texte, question, sources, post LinkedIn).

Cela marche avec n'importe quel compte Claude. Pour que toutes les demandes aillent dans une même conversation, mettre son adresse dans `REDAC_URL` (`camp-de-base/js/app.js`).

## Retrouver ses données sur un nouvel appareil

Ouvrir le Camp de base et saisir le code de publication : les données se téléchargent depuis Upstash.
Si quelque chose manque : **⋯ → Restaurer une sauvegarde…** (copies quotidiennes), ou **⋯ → Importer** avec le fichier `.json` exporté.

## Reprendre le travail avec Claude Code

Ouvrir une session Claude Code sur le dépôt `corentingriffon-code/entre-2-sentiers`. Lui indiquer de lire :

- `README.md` : structure du site et du Camp de base ;
- `EDITORIAL.md` : ligne éditoriale, piliers, backlog ;
- ce fichier.

Les fichiers clés du Camp de base :

- `camp-de-base/js/app.js` : interface, éditeur, publication, sauvegardes ;
- `camp-de-base/js/article.js` : gabarit HTML des articles, recadrage photo, sources ;
- `camp-de-base/js/prompts.js` et `reference.js` : demandes envoyées à Claude, article et post Decathlon de référence ;
- `camp-de-base/js/podcast.js` : onglet Podcast ;
- `camp-de-base/js/cloud.js` et `api/camp/data.js` : synchronisation et sauvegardes ;
- `api/camp/publish.js` : publication d'un article (commit GitHub, actualités, sitemap).

Règles suivies jusqu'ici :

- pas de tirets cadratins dans les textes ;
- aucun chiffre ni fait inventé, sources vérifiées ;
- les photos publiées portent un nom unique (`<adresse>-featured-<code>.jpg`) pour éviter le cache ;
- ne jamais retirer le code de publication : sans lui, n'importe qui pourrait publier sur le site.
