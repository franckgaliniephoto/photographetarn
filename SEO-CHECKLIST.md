# Checklist SEO locale — PhotographeTarn.fr

## Structure du site

| URL | Cible principale | Volume |
|---|---|---|
| `/` | photographe Tarn, photographe Albi | ~1 850 mots |
| `/photographe-mariage-tarn/` | photographe mariage Tarn | ~1 100 mots |
| `/photographe-albi/` | photographe Albi | ~770 mots |
| `/photo-identite-albi/` | photo identité Albi, e-photo ANTS | ~1 020 mots |
| `/photographe-entreprise-tarn/` | photographe entreprise Tarn | ~900 mots |

Chaque page possède son propre `title`, sa description, son `H1` unique, son
fil d’Ariane balisé et sa FAQ. Elles sont reliées entre elles et à l’accueil.

Une page ne peut se positionner que sur un nombre limité de requêtes : c’est
la raison d’être de cette structure. Il ne s’agit pas de dupliquer un même
contenu, mais de traiter réellement quatre intentions de recherche
différentes.

**Ne pas créer de page par commune.** « Photographe à Réalmont », « Photographe
à Puylaurens » et vingt variantes du même texte constituent du contenu
dupliqué, que Google traite comme tel. Les communes sont déjà couvertes par la
section « secteurs » de l’accueil.

## Réalisé dans le site

- [x] Un seul H1 clair : « Photographe dans le Tarn »
- [x] Titre SEO de 59 caractères, dans la fenêtre recommandée de 50 à 60
- [x] Description SEO unique de 154 caractères
- [x] URL canonique sur `https://photographetarn.fr/`
- [x] Contenu local lisible, sans liste artificielle de mots-clés
- [x] Volume de texte suffisant : environ 1 850 mots, contre 635 auparavant
- [x] Mots-clés principaux répartis entre le title, la meta description, le H1 et les H2
- [x] Toutes les images pourvues d’un attribut `alt` descriptif
- [x] Coordonnées cohérentes : nom, adresse, téléphone, email
- [x] Horaires d’ouverture affichés sur la page et déclarés dans les
      données structurées (`openingHoursSpecification`)
- [x] Présentation des principales prestations (6 blocs)
- [x] Explication du déroulement d’une prestation, en 4 étapes
- [x] Présentation détaillée des zones d’intervention
- [x] Données structurées locales : `WebSite`, `WebPage`, `LocalBusiness`,
      `ProfessionalService`, `Person`, `ImageObject` et `FAQPage`
- [x] FAQ structurée strictement identique à la FAQ visible sur la page,
      condition exigée par Google pour les résultats enrichis
- [x] Image Open Graph 1200 × 630
- [x] Images optimisées et dimensions indiquées
- [x] Design mobile et navigation accessible
- [x] Sitemap et robots.txt
- [x] HTTPS prévu via GitHub Pages
- [x] Pas de redirection automatique

## Répartition des mots-clés

| Expression | Title | Meta description | H1 | H2 |
|---|---|---|---|---|
| dans le Tarn | oui | oui | oui | oui |
| le Tarn | oui | oui | oui | oui |
| Albi / près d’Albi | oui | oui | non | oui |
| Franck G. Photographie | oui | oui | non | oui |
| des images | non | oui | oui | oui |

## Actions à faire après publication

- [ ] Installer Google Search Console
- [ ] Envoyer le sitemap
- [ ] Demander l’indexation
- [ ] Vérifier la fiche Google Business Profile
- [ ] Conserver exactement les mêmes coordonnées partout
- [ ] Obtenir des liens depuis des sites locaux ou professionnels pertinents
- [ ] Ajouter progressivement de vraies photos et réalisations du Tarn
- [ ] Mettre à jour le contenu lorsqu’une prestation évolue
- [ ] Vérifier les performances avec PageSpeed Insights
- [ ] Suivre les requêtes et les pages dans Search Console

## Priorité restante : les liens entrants

L’audit classe le netlinking en priorité haute, et c’est le seul point qui ne
peut pas être réglé depuis le code : un lien entrant se pose sur un site qui
ne vous appartient pas, ou sur un compte auquel vous seul avez accès.

Le plan d’action détaillé, avec les URL à contacter et des messages types
prêts à envoyer, se trouve dans `NETLINKING.md`.

## Éléments à compléter avec vos informations

- Coordonnées GPS exactes du studio, pour un bloc `geo`. À relever sur Google
  Maps : clic droit sur le point exact du studio, les coordonnées apparaissent
  en haut du menu et se copient d’un clic. Elles n’ont pas été déduites de
  l’adresse, une approximation plaçant le point sur la voie plutôt que sur le
  local.
- Avis clients : les extraits de la fiche Google Business Profile doivent être
  fournis tels quels, avec le prénom et le mois de publication. Ils seront
  affichés comme témoignages, sans balisage `Review` ni `aggregateRating` —
  Google interdit de baliser en données structurées des avis collectés sur une
  plateforme tierce, et ignore de toute façon les notes auto-déclarées pour
  les fiches `LocalBusiness`.

## Pour aller encore plus loin

Le meilleur levier futur serait d’ajouter quelques contenus réellement
différents : reportage de mariage dans le Tarn, portraits professionnels à
Albi, séance famille autour de Saint-Juéry, reportage drone immobilier ou
chantier. Il vaut mieux publier peu de contenus solides que multiplier des
pages presque identiques pour chaque commune.
