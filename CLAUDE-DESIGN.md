# Fiche à transmettre à Claude Design — loandrouard.com

Fiche préparée par Claude Code le 15/11/2026, d'après le dépôt (site en ligne sur la branche `main`).
À coller au début de la conversation Claude Design (ou à joindre en fichier), **avec le design system**.
Ce fichier n'est pas publié sur le site.

> **Où est quoi (15/11)** :
> - Version à donner à Claude Design : le document Claude « Fiche pour Claude Design — Home et Press »
>   (https://claude.ai/artifact/CFwEfbWDs7TbNn8vcpsUKP), même contenu que ce fichier, plus les deux points du § 0 bis.
> - Projet Claude Design du site : **transféré dans Claude** le 15/11, artefact « Loan DROUARD | Website »
>   (https://claude.ai/artifact/8QgoyJDEuzufG7uBZUJnop, 498 fichiers sous `project/`). Claude Code peut le lire avec l'outil
>   Artifact (`list` avec `scope: "files"`, puis `read` avec `paths`). Ses pages publiées sont identiques au dépôt
>   (`Video Feedback.dc.html` : même empreinte SHA-256) ; `a-publier/` = l'export du 01/10.
> - Design system complet : **transféré dans Claude** le 15/11, artefact « Loan Drouard Design System »
>   (https://claude.ai/artifact/TskwuKkjaGgjM7ito84qQC), puis **mis à jour le 15/11 depuis Video Feedback** par Claude Code :
>   `project/README.md` (sections « Les univers du site » et « Video Feedback — l'univers technique », corrections du § 3,
>   les 4 règles alignées sur le site), jetons `--or-clair`, `--vf-*`, `--carte-*`, `header-flottant.js` du site, prix et noms
>   des formules. Les deux artefacts « Design System » vides (29/10 et 15/11) sont à ignorer. La version autonome de Claude
>   Design (claude.ai/design) passe en lecture seule le **14 décembre 2026** ; le dépôt n'a que la partie exportée (`_ds/`).
>
> **Le dépôt GitHub du site est public** : n'y déposer ni le projet complet ni rien qui n'est pas encore publié
> (pages Home et Press, photos presse HD, vidéo, notes provisoires).

> **Nouveau nom de la page Video Feedback (décision de Loan du 10/12)** : **« Wushu Consultation »** en anglais,
> **« Consultation Wushu »** en français (« Coaching » écarté : « ce n'est pas du coaching »). Sur le site, « Video Feedback »
> a disparu partout (en-tête et menu, grand titre, onglet, CGV, Privacy, Legal) ; nouvelle adresse `Wushu Consultation.dc.html`,
> l'ancienne redirige. Dans les nouvelles pages (Home, Press), écrire ce nom dans l'en-tête et le menu, et lier vers
> `Wushu Consultation.dc.html`. Le fichier de l'export garde son nom (`Video Feedback.dc.html`, page figée) : ne pas le renommer
> dans Claude Design. Sur téléphone, le grand titre de la page affiche « Consultation » seul quand le nom entier toucherait la
> photo de Loan ; le menu garde le nom entier.

---

## 0. La nouvelle partie : Home, puis Press / Contact (choix de Loan du 15/11)

- **Home d'abord, Press / Contact ensuite.**
- Ces deux pages existent déjà dans le projet Claude Design (`Home.dc.html`, `Press.dc.html`). Elles ont été dessinées avant
  la mise en ligne du 01/10 et n'ont jamais été publiées : les reprendre et les mettre à jour avec le § 2, sans repartir de zéro.
- Ce que l'on sait d'elles (`PASSATION-CLAUDE-CODE.md` § 9) :
  - Home : vidéo d'ouverture (`uploads/hero-full-10mb-….mp4`, 10 Mo, trop lourde pour un téléphone : prévoir une version
    allégée et une image fixe de remplacement) et QR code de contact ;
  - Press : photos HD à télécharger (`assets/photos/press-hd/`, `zip-photos.js`) et notes provisoires à régler (`notesProvisoires`).
- The Journey : aucun fichier connu. Dire si c'est une page à part ou une partie de Home.
- Une fois publiée, Home deviendra la page d'accueil (`/`) à la place de Wushu Consultation (ex-Video Feedback), qui gardera sa
  propre adresse. loandrouard.fr, qui mène aujourd'hui à sa version française, sera à revoir à ce moment-là.
- Adresse de contact à afficher : `contact@loandrouard.com`.

### 0 bis. Les univers du site (consigne de Loan du 15/11)
- Home combine un peu de Wushu Consultation (ex-Video Feedback), de The Journey et de Press. Trois styles différents, mais polices et couleurs
  principales identiques partout (cohérence).
- Wushu Consultation (ex-Video Feedback) : technique, architecte, « dessin », maquette — **unique à cette page**.
- The Journey : beaucoup plus imagé, cinématique, romancé. Press / Contact : à définir avec Loan.

### 0 ter. Relevé dans le projet (15/11)
- `Home.dc.html` affiche encore les anciens noms et prix des formules (« Single Feedback · 49 € », « Quarterly Program · 499 € »).
- `Press.dc.html` affiche `contact@loandrouard.fr` (3 fois) : seule `contact@loandrouard.com` fonctionne (redirection OVH).

## 1. Comment le site est fabriqué : contraintes à respecter

- Le site en ligne est **l'export de Claude Design**, recopié tel quel (pages `*.dc.html`, dossiers `_ds/` et `assets/`, scripts).
  Claude Code applique ensuite une liste de corrections sur la copie (contenu, mobile, version française, performance).
  Ces corrections cherchent des **passages exacts** du fichier exporté.
- Donc : **ne pas modifier** dans Claude Design les pages déjà publiées (Video Feedback, devenue Wushu Consultation, CGV, Privacy, Legal, Sponsors) :
  leur version dans Claude Design est en retard sur le site en ligne, et toute modification casse les corrections.
  Home et Press, jamais publiées, peuvent être modifiées librement. Une page vraiment nouvelle : un nouveau fichier.
- Ne pas renommer le dossier `_ds/loan-drouard-design-system-06a79c98-aed9-4ca8-8b81-69bb72fcc98a`.
- Aucun cookie, outil de statistiques, traceur, bannière, ni nouveau service extérieur (vidéo YouTube ou Vimeo intégrée,
  police en ligne, script tiers…) sans accord de Loan. Seule exception déjà en place : Cloudflare Web Analytics (sans cookie).
- **Mobile dès le départ** : iPhone et Safari en priorité, de 320 px à 2 560 px de large. Pas d'aimantation du défilement
  (« scroll snap ») : retirée à la demande de Loan.
- Images légères (WebP ou JPEG compressé). La texture `enduit-noir.jpg` (518 Ko) gagnerait à être réexportée plus légère (~250 Ko).
- **Léger sur tous les navigateurs** (23/11, même texte dans le document Claude ; méthode complète dans `LEGERETE.md`) : sur
  iPhone, une page trop chargée en couches graphiques se ferme d'elle-même (plantages de novembre, réglés le 22/11).
  - Images : WebP, au plus 3 fois la taille affichée (1 200 px de large pour 400 px affichés).
  - Couches plein écran (lueurs, grain, brumes, voiles) : 6 à 8 superposées au plus ; chacune pèse environ 12 Mo sur iPhone.
  - Lueurs, halos, dégradés : en petites images agrandies.
  - Animations : uniquement `transform` et `opacity` ; pas de flou, d'ombre portée ni de 3D sur un grand élément qui bouge.
  - `will-change` : sur quelques petits éléments, et seulement pendant l'animation.
  - Une seule scène lourde à l'écran à la fois ; ce qui est caché ou hors de l'écran n'est pas dessiné.
  - Selon le navigateur : Safari (iPhone, iPad, Mac) et tous les navigateurs de l'iPhone (moteur WebKit, seul publié sur iOS)
    dessinent chaque couche à sa taille × 3 même affichée réduite, et ferment la page si la mémoire déborde : le plus exigeant,
    concevoir pour lui. Chrome, Edge, Samsung Internet (Blink) redessinent à la taille affichée, sauf pendant un
    `will-change: transform` ; mémoire pleine = zones vides un instant. Firefox (Gecko) ignore tous les `will-change` de la page
    s'ils couvrent plus de 3 fois la surface du document.

## 2. Ce qui a changé sur le site depuis le dernier export

**En-tête**
- Ordinateur (plus de 1 040 px) : nom 21–26 px, liens 13,5–17 px, langues 14–17 px (proportionnels à la largeur).
  Tout en haut de la page, liens visibles ; ils s'effacent en fondu dès qu'on descend (sur Wushu Consultation).
- Mobile : langues EN / FR / 中文 sur la même ligne que le nom ; menu « hamburger » (Home, Wushu Consultation, The Journey,
  Press / Contact) sous les langues.
- Sa hauteur réelle varie selon l'écran : ne pas compter sur `--hauteur-header: 68px`.
- Home, The Journey et Press / Contact portent un petit ruban doré en biais « Coming soon » / « Bientôt » :
  la nouvelle partie le remplacera par un vrai lien.

**Pied de page** : réseaux plus grands (texte 14–16,5 px, icônes 24–28 px) ; sous 770 px de large, Meta et Global côte à côte,
China en dessous.

**Langues** : anglais principal ; français avec `?lang=fr` (loandrouard.fr y mène) ; chinois (中文) annoncé mais pas encore fait.
Prévoir les textes **en anglais et en français**.

**Formules et prix** (décision de Loan du 29/10, noms du 30/10)
- Technical Analysis / Progression Pack / The Way of Performance — en français : Analyse Technique / Pack Évolution / Suivi Performance.
- Prix normaux : 99 €, 249 €, 990 € tous les 3 mois. Pendant une promotion, toujours 49 €, 129 €, 499 € tous les 3 mois
  (prix normal barré ; −50 %, −48 %, −49 %). Offre de lancement terminée le 07/12/2026 : aucune promo en cours, prix normaux seuls.
- Boutons : Analyze My Videos / Get the Pack / Start My Coaching — en français : Analyser mes vidéos / Obtenir le Pack / Commencer mon Suivi.
- Les prix sont gérés à un seul endroit par Claude Code : signaler tout prix écrit dans la nouvelle page.

**Ton** : le site parle désormais à la première personne (« Frame by frame, I break down your routine… »,
« Together, we look at what to improve »), alors que le design system dit « il, jamais je ; jamais nous ».

**Couleurs** : en plus de l'or de base `#A9814A`, le site utilise un **or clair `#C6A05E`** pour le texte doré sur fond sombre
(étiquette d'offre, remise, « unlocked », étiquettes du guide…). Le dessin de l'étude a ses propres encres
(`#1D1B18`, `#8A6936`, `#E0C088`, `#F3E3C0`).

**Photos** : le site a maintenant de vraies photos (crédit David GROUARD) et un dessin d'étude ; le design system dit encore
« aucune photographie fournie ».

## 3. Mises à jour à faire dans le design system

**Fait le 15/11** dans « Loan Drouard Design System » (voir « Où est quoi ») ; les 4 points **[Loan]** ont été alignés
sur Video Feedback (or clair ajouté, exception de l'or pour la zone des cartes, ruban « Coming soon » seule exception
à l'or sous du texte, première personne). Loan peut encore en changer.

Écarts relevés entre le design system (readme, jetons, cartes) et le site en ligne. Les points marqués **[Loan]**
demandent d'abord une décision de Loan ; en attendant, faire comme sur le site en ligne.

1. **Prix et noms des formules** : le readme annonce « 49 € · 129 € · 499 € » comme prix ; ce sont les prix de promotion.
   Mettre les noms et prix du § 2 (readme, composant `Formule`, modèle « Page formules »).
2. **En-tête** : décrire l'en-tête réel (ordinateur et mobile, menu hamburger, effacement des liens) ; corriger
   `--hauteur-header` ; retirer la phrase « Le header collant est opaque, bordé d'un filet 1px », qui contredit
   « intégralement transparent » ; mettre à jour la copie de `header-flottant.js` du design system (plus ancienne que celle du site).
3. **Pied de page mobile** (§ 2) à ajouter.
4. **Or clair `#C6A05E`** : l'ajouter comme jeton documenté (le readme dit « aucune sixième teinte »), ou revenir à `#A9814A` partout. **[Loan]**
5. **« Au plus un or par page »** : le site en montre plusieurs à la fois (offre, remise, formules, « unlocked »).
   Assouplir la règle ou revoir le site. **[Loan]**
6. **Ruban « Coming soon »** : fond dégradé doré sous du texte, contraire à la « règle sans exception » de l'or.
   L'inscrire comme exception, ou le redessiner. **[Loan]**
7. **Voix** : « il, jamais je ; jamais nous » contre le « I / we » du site. **[Loan]**
8. **Majuscules** : le readme cite « Analyse Technique » comme exemple de majuscule interdite ; c'est maintenant le nom
   d'une formule. Préciser que les noms de formules gardent leurs majuscules.
9. **Contradictions internes du readme** :
   - eyebrows « en or » (section Typographie) contre « en gris » (section Couleurs et carte « Eyebrows et étiquettes ») ;
   - « aucun chevron, aucune flèche » contre les icônes `suivant` et `precedent` ;
   - grain « 80 % sur le noir, 2,5 % sur le blanc » contre la carte « 80 % sur le noir comme sur le blanc » ;
   - commentaire de `--rayon-6` (« CTA primaire, cadre média ») alors que le CTA est à 12 px et les cadres à 24 px.
10. **Photos** : remplacer « aucun visuel photographique fourni » par les règles des vraies photos.
11. **Mobile** : le readme dit « pas de maquettes mobiles, kit pensé desktop » ; ajouter les règles mobiles du site
    (en-tête, menu, pied de page, cartes compactes des formules).
12. **Version française** de Video Feedback : textes validés par Loan dans `scripts/traduction-fr.mjs` (à reporter si Loan le souhaite).

Autres corrections du site jamais reportées dans Claude Design : liste « Reporter dans Claude Design » de `MISE-EN-LIGNE.md`.

## 4. Après l'export (travail de Claude Code)

Ne prendre de l'export que les nouvelles pages et leurs fichiers : les pages déjà publiées restent celles du dépôt
(`PAGES_FIGEES` dans `scripts/construire.mjs` arrête la construction sinon).

Ajouter Home puis Press à la liste des fichiers publiés (`scripts/construire.mjs`, avec leurs fichiers listés au
`PASSATION-CLAUDE-CODE.md` § 9), activer leurs liens dans l'en-tête et le menu (et retirer le ruban « Coming soon »),
faire la version française, vérifier sur mobile, publier sur l'adresse de test, puis sur loandrouard.com avec l'accord de Loan.
