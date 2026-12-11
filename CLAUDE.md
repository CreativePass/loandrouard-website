# Site loandrouard.com — consignes pour Claude Code

Loan n'est pas développeur : réponses en français, simples, une manipulation à la fois.

## Règles
- **Demander l'accord de Loan avant toute action sur Stripe, Cloudflare ou les DNS**, y compris chaque mise en ligne (`npm run publier`, `publier:api`, `publier:redirection`). Les lectures sont libres. Exception : l'adresse de test (`npm run publier:essai`), accord permanent de Loan du 30/10 (« pour l'adresse test pas besoin de me demander »).
- Ne jamais demander la clé secrète Stripe dans la conversation.
- Les pages `*.dc.html` viennent de l'outil de design : ne rien réécrire, reformater ni convertir. Seules les corrections listées dans `scripts/construire.mjs` (contenu), `scripts/optimisations.mjs` (performance) et `scripts/traduction-fr.mjs` (version française) sont appliquées, sur la copie `public/`.
- **Nom de la page (décision de Loan du 10/12)** : « Wushu Consultation » en anglais, « Consultation Wushu » en français (« Coaching » refusé). « Video Feedback » ne doit plus apparaître nulle part sur le site : la construction s'arrête sinon. Le fichier de l'export garde son nom (`Video Feedback.dc.html`) ; la page est servie sous `Wushu Consultation.dc.html`, l'ancienne adresse redirige (`worker/site.js`). Sur téléphone, le grand titre affiche « Consultation » seul si le nom entier touche Loan ; le menu garde le nom entier.
- **Pages déjà publiées figées** (demande de Loan du 15/11) : Video Feedback (page Wushu Consultation), CGV, Privacy, Legal et Sponsors restent la version de l'export du 01/10 ; leur version dans Claude Design est en retard sur le site. Un nouvel export ne les remplace jamais (seules les nouvelles pages, Home puis Press, sont ajoutées). Contrôle : `PAGES_FIGEES` dans `scripts/construire.mjs` arrête la construction si l'une d'elles change.
- Pas d'analytics, cookies, traceurs, bannière ni CSP sans demande de Loan. Exception : Cloudflare Web Analytics (sans cookie), gardé par Loan le 29/10/2026 et décrit dans la page Privacy.
- **Terminer chaque réponse par un résumé** : réponses aux questions posées, puis liste de ce que Loan doit faire.
- **Site léger sur iPhone et sur tous les navigateurs (demande de Loan du 23/11)** : pour tout changement, sur cette page ou une autre, suivre la méthode et les règles par navigateur de `LEGERETE.md` (mesurer toute la page et les gestes, dessiner chaque calque à la finesse que l'écran affiche, ne pas dessiner ce qui ne se voit pas, image inchangée) et respecter le budget de `scripts/verif-memoire.mjs` avant chaque mise en ligne.
- **Journal (demande de Loan du 21/11)** : avant de chercher la cause d'un problème, lire le fichier de sa catégorie dans `journal/` (voir `journal/LISEZ-MOI.md`) pour ne pas refaire une piste déjà essayée ; après chaque changement, y ajouter une entrée courte (problème, pistes essayées ✅ / ❌ / ⏳, fichiers). Concis : les détails vont dans `PERFORMANCE.md` ou `MISE-EN-LIGNE.md`.

## Prix et promotions (décision de Loan du 29/10/2026)
- Prix normaux : Analyse Technique / Technical Analysis 99 €, Pack Évolution / Progression Pack 249 €, Suivi Performance / The Way of Performance 990 € tous les 3 mois (noms du 30/10 ; avant : Single feedback, 3× feedback pack, Quarterly program).
- **À chaque promotion, les prix promo sont toujours ceux-ci : 49 €, 129 € et 499 € tous les 3 mois** (prix normal barré, réduction : −50 %, −48 %, −49 %). Un programme souscrit pendant une promo reste à 499 € tant qu'il n'est pas résilié.
- Chez Stripe : coupons `lancement-single`, `lancement-pack`, `lancement-prog` (sans date limite ; leur nom affiché, « Offre de lancement / Launch offer », est à changer si la promo porte un autre nom). Dates de la promo : `OFFRE` dans `scripts/construire.mjs` et `cloudflare/api-worker.js` (voir MISE-EN-LIGNE.md).
- Offre de lancement du 29/10/2026 **terminée le 07/12/2026** (Loan, personne n'avait acheté) : prix normaux partout (page, paiement, CGV, liens de secours Stripe). Coupons gardés chez Stripe pour la prochaine promo ; pour en lancer une : nouvelles dates dans `OFFRE` (deux fichiers), étiquette et nom des coupons à adapter, CGV article 05.

## Où trouver quoi
- `journal/` : journal des changements par catégorie (plantages mobile, zoom, défilement, cartes, Safari, chargement, contenu, outils), à lire en premier.
- `PASSATION-CLAUDE-CODE.md` : cahier des charges d'origine (liste blanche, paiement, vérifications § 8, plus tard § 9).
- `MISE-EN-LIGNE.md` : fonctionnement actuel (hébergement, redirections, Worker API, e-mails Stripe), commandes, état et retour arrière.
- `scripts/traduction-fr.mjs` : version française de la page Wushu Consultation (`?lang=fr`), nom de la page (`NOM`), textes anglais → français validés par Loan.
- `CLAUDE-DESIGN.md` : fiche à transmettre à Claude Design pour les nouvelles parties du site (Home puis Press, choix de Loan du 15/11), écarts entre le design system et le site, consigne des univers (Home, Video Feedback, The Journey, Press). Projet du site et design system transférés dans Claude le 15/11 (liens dans le fichier). Claude Design autonome (claude.ai/design) ferme le 14/12/2026. Le dépôt GitHub est public : rien de non publié dedans.
- `PERFORMANCE.md` : optimisations de performance (mesures avant/après, ce qui reste possible) et comment re-mesurer (`scripts/mesurer.mjs`).
- `LEGERETE.md` : méthode et règles pour un site léger sur iPhone et tous les navigateurs (comment Safari compte la mémoire, ce que font Chrome et Firefox, ce qui a marché, repères, consignes pour les nouvelles pages).

## Republier
1. Ajouter à la racine les nouvelles pages de l'export et leurs fichiers, sans remplacer les pages figées (règle ci-dessus).
2. `npm install` (une fois), `npm run construire` (contrôles), `node scripts/verif-memoire.mjs` (budget de mémoire sur iPhone : toute la page et les gestes qui l'ont fait planter, 22/11), puis, avec l'accord de Loan, `npm run publier`.
3. Vérifier : `npm run verifier -- https://loandrouard.com` et comparer les fichiers servis à `public/`.

Adresse de test (jamais loandrouard.com) : `npm run publier:essai` (voir MISE-EN-LIGNE.md). **Accord permanent de Loan depuis le 01/11/2026 : publier sur l'adresse de test sans demander** (le dire dans la réponse). loandrouard.com (`npm run publier`) et les autres mises en ligne demandent toujours son accord.

Le jeton Cloudflare est dans l'environnement (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`).
Une seule conversation à la fois doit mettre le site en ligne : la dernière publication remplace la précédente.

## Branches
Chaque conversation part de `main` (la version en ligne). Après une mise en ligne, fusionner le travail dans `main` (demande de fusion GitHub, avec l'accord de Loan), pour que la conversation suivante reparte de la bonne version.
