# PhotographeTarn.fr — version premium

Site vitrine pour **Franck G. Photographie**, conçu pour être publié gratuitement avec **GitHub Pages** sur le domaine **photographetarn.fr**.

## Pages

| Fichier | URL publiée |
|---|---|
| `index.html` | `/` |
| `photographe-mariage-tarn/index.html` | `/photographe-mariage-tarn/` |
| `photographe-albi/index.html` | `/photographe-albi/` |
| `photo-identite-albi/index.html` | `/photo-identite-albi/` |
| `photographe-entreprise-tarn/index.html` | `/photographe-entreprise-tarn/` |

Chaque sous-page est un fichier HTML autonome : en-tête, pied de page et
balisage y sont identiques à ceux de l’accueil. En cas de modification du menu
ou des coordonnées, **pensez à répercuter le changement sur les cinq fichiers**.
Les horaires et le téléphone apparaissent sur chacun d’eux.

Documents de travail : `SEO-CHECKLIST.md` pour le suivi SEO, `NETLINKING.md`
pour le plan de liens entrants.

## Ce qui est inclus

- design premium, sobre et responsive ;
- logo Franck G. Photographie intégré ;
- aucun délai ni redirection automatique ;
- boutons visibles vers `www.franckgphotographie.fr` ;
- contenu local consacré au Tarn, à Albi et à Saint-Juéry ;
- balises title, description, canonical, Open Graph et Twitter ;
- données structurées `LocalBusiness`, `ProfessionalService`, `WebSite` et `FAQPage` ;
- sitemap XML et fichier robots.txt ;
- page 404 personnalisée ;
- manifeste mobile, favicon et icône Apple ;
- image de partage Facebook / LinkedIn ;
- optimisation des images en WebP ;
- navigation mobile accessible ;
- fichier `llms.txt` de présentation factuelle de l’activité.

## Installation sur GitHub

1. Créer un dépôt public, par exemple `photographetarn`.
2. Décompresser le ZIP.
3. Envoyer **tout le contenu du dossier** à la racine du dépôt.
4. Dans GitHub, ouvrir **Settings → Pages**.
5. Choisir **Deploy from a branch**.
6. Sélectionner la branche `main` et le dossier `/ (root)`.
7. Dans **Custom domain**, saisir `photographetarn.fr`.
8. Une fois le domaine validé, activer **Enforce HTTPS**.

Le fichier `CNAME` est déjà configuré.

## Zone DNS OVH

Pour le domaine racine, utiliser les quatre enregistrements A de GitHub Pages :

| Type | Sous-domaine | Cible |
|---|---|---|
| A | vide ou `@` | `185.199.108.153` |
| A | vide ou `@` | `185.199.109.153` |
| A | vide ou `@` | `185.199.110.153` |
| A | vide ou `@` | `185.199.111.153` |

Pour `www` :

| Type | Sous-domaine | Cible |
|---|---|---|
| CNAME | `www` | `franckgaliniephoto.github.io.` |

Supprimer uniquement les anciennes entrées contradictoires pour `@` ou `www`. La propagation peut demander plusieurs heures.

## Après la mise en ligne

1. Ajouter `photographetarn.fr` dans Google Search Console comme propriété de domaine.
2. Valider la propriété avec l’enregistrement TXT fourni par Google.
3. Envoyer le sitemap : `https://photographetarn.fr/sitemap.xml`.
4. Demander l’indexation de la page d’accueil.
5. Vérifier que le site fonctionne en HTTPS avec et sans `www`.
6. Ajouter un lien vers `photographetarn.fr` depuis une page pertinente du site principal ou depuis un profil professionnel local.

## Conseil important

Ne remettez pas de redirection automatique. Une vraie page locale, utile et différente du site principal, offre une meilleure base de référencement qu’une page vide ou une redirection forcée.

Aucune première position Google ne peut être garantie. Le positionnement dépend aussi de l’ancienneté du domaine, de la concurrence, de la fiche Google Business Profile, des avis, des liens entrants et de la qualité des contenus publiés dans le temps.
