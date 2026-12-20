# CIM Dr MERAD

Site vitrine du **Centre d'Imagerie Médicale et de Radiologie CIM Dr MERAD**, à Birtouta (Alger), dirigé par le Dr Lotfi MERAD, médecin radiologue.

**En ligne :** https://cimdrmerad.com/ (FR) · https://cimdrmerad.com/ar/ (AR)

Site statique bilingue (HTML, CSS et JavaScript, sans dépendance ni étape de build), hébergé sur GitHub Pages avec le domaine `cimdrmerad.com`.

## Pages

Chaque page existe en français et en arabe (`/ar/…`, `lang="ar" dir="rtl"`), reliées par le bouton de langue et les balises `hreflang`.

| Page | FR | AR |
|---|---|---|
| Accueil | `/` | `/ar/` |
| Scanner | `/scanner/` | `/ar/scanner/` |
| Échographie et écho-doppler | `/echographie/` | `/ar/echographie/` |
| Radiologie | `/radiologie/` | `/ar/radiologie/` |
| Mammographie | `/mammographie/` | `/ar/mammographie/` |
| Panoramique dentaire | `/panoramique-dentaire/` | `/ar/panoramique-dentaire/` |
| Cytoponction échoguidée | `/cytoponction/` | `/ar/cytoponction/` |
| Le Dr MERAD | `/dr-merad/` | `/ar/dr-merad/` |
| Recrutement manipulateur | `/recrutement/` | `/ar/recrutement/` |
| Recrutement médecin radiologue | `/recrutement/radiologue/` | `/ar/recrutement/radiologue/` |
| Conseils (rubrique) | `/conseils/` | `/ar/conseils/` |
| Politique de confidentialité | `/confidentialite/` | `/ar/confidentialite/` |
| Page d'erreur | `404.html` | (FR et AR sur la même page) |

### Articles Conseils

Rubrique `/conseils/` (FR) et `/ar/conseils/` (AR), du plus récent au plus ancien sur la page de rubrique :

| Article | Chemin (`/conseils/…` et `/ar/conseils/…`) |
|---|---|
| Panoramique dentaire ou dentascanner : quelle différence ? | `panoramique-ou-dentascanner/` |
| Écho-doppler : à quoi ça sert et comment ça se passe ? | `echo-doppler/` |
| Comment se préparer à une radiographie ? | `preparer-sa-radiographie/` |
| Comment lire son compte rendu de radiologie ? | `comprendre-compte-rendu/` |
| Les rayons X sont-ils dangereux ? | `rayons-x-dangereux/` |
| Scanner, écho, radio : faut-il une ordonnance ? | `ordonnance-examen-imagerie/` |
| Coloscanner ou coloscopie : quelle différence ? | `coloscanner-coloscopie/` |
| Mammographie : à quel âge et tous les combien ? | `mammographie-age-frequence/` |
| Comment se préparer à son scanner ? | `preparer-son-scanner/` |
| Scanner, IRM, échographie, radio : quelle différence ? | `scanner-irm-echographie/` |

Chaque article a un bloc « Autres conseils » (3 articles liés) avant l'appel à l'action. Les pages d'examen ont un bloc « À lire aussi » vers les articles correspondants, et l'accueil un bloc « Nos conseils avant votre examen ».

## Fonctionnalités

**Accueil**
- Hero avec badge de note Google, boutons Nous localiser / Écrire sur WhatsApp / Nos services
- 6 cartes d'examens, entièrement cliquables vers leur page
- À propos, Pourquoi nous choisir, galerie « Visite du centre » (photos réelles), avis patients
- Localisation : plan statique (capture Google Maps) qui lance l'itinéraire en un clic, adresse, repères, horaires
- FAQ en accordéon
- Formulaire de contact (nom, examen, question) qui ouvre WhatsApp avec le message déjà rédigé ; rien n'est envoyé à un serveur

**Pages d'examen**
- Présentation avec photo réelle de l'appareil, bloc « Pourquoi chez nous », liste des examens, préparation, avis, FAQ, appel à l'action WhatsApp

**Commun à toutes les pages**
- Barre de navigation fixe avec menu burger sur mobile
- Pied de page en colonnes : Le centre, Nos examens, Nous contacter, lien vers la politique de confidentialité
- Boutons flottants WhatsApp, Facebook, Instagram et retour en haut
- Assistant virtuel (chatbot FAQ) FR/AR, généré en JavaScript, sans backend
- Animations d'apparition au défilement

## SEO et partage

- `title` et `meta description` propres à chaque page, avec la localisation (Birtouta)
- Un seul `h1` par page
- `canonical`, `hreflang` FR/AR/x-default
- Données structurées JSON-LD : `MedicalClinic`, `FAQPage`, `MedicalWebPage`, `BreadcrumbList`, `JobPosting` (manipulateur et radiologue, `hiringOrganization` en `Organization`), `Physician`, `Article` et `CollectionPage` (Conseils)
- Titres de 65 caractères maximum et descriptions de 160 caractères maximum
- Open Graph et Twitter Cards, avec une image de partage 1200×630 par page (`assets/og-*.jpg`)
- `sitemap.xml` (toutes les pages FR et AR) et `robots.txt`
- Google Analytics (GA4)
- IndexNow : fichier de clé `86ce9c68f21e5860a411cd5740267761.txt` à la racine ; après chaque nouvelle page ou modification importante, soumettre les URL à `https://api.indexnow.org/indexnow` (réponse 200 ou 202 = acceptée)

## Structure

```
index.html                  accueil FR
ar/index.html               accueil AR
<examen>/index.html         pages d'examen FR (scanner, echographie, radiologie,
                            mammographie, panoramique-dentaire, cytoponction)
ar/<examen>/index.html      pages d'examen AR
dr-merad/, recrutement/ (+ radiologue/), confidentialite/   pages annexes (FR, et AR sous ar/)
conseils/<article>/index.html   articles Conseils FR (AR sous ar/conseils/)
86ce9c68f21e5860a411cd5740267761.txt   clé IndexNow
404.html                    page d'erreur personnalisée
css/style.css               styles partagés FR/AR (RTL inclus)
js/script.js                menu burger, accordéons FAQ, formulaire WhatsApp,
                            apparitions, retour en haut, chatbot
assets/                     logo, favicon, photos (.jpg + .webp), images de partage (og-*.jpg)
sitemap.xml, robots.txt, CNAME
.gitattributes              fins de ligne LF pour tous les fichiers texte
```

## Conventions

- **Nom officiel** : « Centre d'Imagerie Médicale et de Radiologie CIM Dr MERAD » (AR : « مركز التصوير الطبي والأشعة CIM الدكتور مراد »).
- **Images** : chaque photo existe en `.jpg` et en `.webp`, insérée avec `<picture><source type="image/webp">…<img src="….jpg"></picture>`. Les images de partage `og-*.jpg` restent en JPEG.
- **Pages arabes** : les numéros de téléphone visibles sont entourés de `<span dir="ltr">` pour s'afficher dans le bon ordre.
- **Liens d'appel** au format international : `tel:+21321002273`, `tel:+213552055077`.
- **Contenu interdit sur le site** : aucun prix (même « à partir de »), pas de « prise de rendez-vous » (tout se fait **sans rendez-vous**, sur ordonnance), pas de nom de concurrent, pas de photo de patient.
- **Examens non réalisés** (à ne jamais présenter comme disponibles) : IRM, PET scan, scintigraphie, ostéodensitométrie (DMO), Fibroscan, télémétrie, coloscopie, coroscanner, hystérosalpingographie (HSG, pour l'instant), biopsies (seule la cytoponction échoguidée est faite), artériographie, EEG, anesthésie générale. Doppler : membres inférieurs uniquement (pas de doppler des membres supérieurs, des artères rénales ni pénien). Ne jamais proposer un autre examen à la place d'une IRM prescrite.
- **Écho-doppler** : seul le doppler des membres inférieurs est présenté ; il se fait le samedi et le mardi, de préférence le matin.
- **Note et nombre d'avis Google** (actuellement « 4,7 ★ · 63 avis Google », AR « 63 تقييم على Google ») : affichés à une trentaine d'endroits (badges, pied de bloc avis, FAQ). Les mettre à jour partout en une fois, en FR et en AR.
- **Recrutement** : les candidatures se font par WhatsApp (05 52 05 50 77, lien `wa.me` avec message prérempli), pas par e-mail. Postes à temps partiel, quelques journées par semaine de 8h30 à 16h30.
- **Ajout d'un article Conseils** : ajouter l'entrée en tête de `conseils/index.html` et `ar/conseils/index.html`, au `sitemap.xml` (FR et AR avec `hreflang`), un bloc « Autres conseils », un lien depuis la page d'examen concernée, puis soumettre les URL à IndexNow.
- **Ajout d'une page** : l'ajouter au `sitemap.xml`, au pied de page de toutes les pages si besoin, et à la page 404 s'il s'agit d'un examen.
- **Modification simultanée du HTML et de `js/script.js`** : publier d'abord le script (compatible avec l'ancien HTML), puis le HTML une dizaine de minutes plus tard, à cause du cache navigateur de GitHub Pages.

## Développement local

Les pages utilisent des chemins absolus (`/css/…`, `/assets/…`) : il faut servir le dossier plutôt qu'ouvrir les fichiers directement.

```
python -m http.server 8000
```

Puis ouvrir http://localhost:8000/.

## Déploiement

Déploiement automatique par GitHub Pages à chaque `git push` sur `main` (en ligne après une à deux minutes). Les fichiers sont mis en cache 10 minutes par les navigateurs.

Le dossier `interne/` (documents de travail) est exclu de ce dépôt par `.gitignore`.
