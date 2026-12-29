# Contenu : textes, prix, pages

Décisions de Loan à respecter (détail dans `CLAUDE.md` et `MISE-EN-LIGNE.md`) :
- Nom de la page (10/12) : Wushu Consultation / Consultation Wushu (ex-Video Feedback, fichier de l'export inchangé).
- Pages figées depuis le 15/11 : Video Feedback (Wushu Consultation), CGV, Privacy, Legal, Sponsors (version de l'export du 01/10 + corrections de construction). Nouvelles pages : Home puis Press.
- Prix (29/10) : 99 / 249 / 990 € ; promo toujours 49 / 129 / 499 €. Offre de lancement du 29/10 terminée le 07/12 (prix normaux partout).
- Noms (30/10) : Technical Analysis / Analyse Technique, Progression Pack / Pack Évolution, The Way of Performance / Suivi Performance.
- Version française : `?lang=fr`, textes validés dans `scripts/traduction-fr.mjs`.

## Historique
(Ajouter ici chaque changement de texte ou de contenu, le plus récent en haut.)

### 29/12 — 武必行 (Wu Bi Xing) retiré de « Powered by » / « Avec le soutien de » (✅, en ligne le 29/12, `cde09f27`)
- Demande : collaboration terminée (octobre 2026). Une seule mention sur le site : le pied de page commun à toutes les pages.
- Fait ✅ : Wushu Performance reste seul et centré, un seul faisceau droit vers le nom (recalculé tout seul d'après la liste) ; hauteur du bloc inchangée. La construction s'arrête si 武必行 revient (nouvelle page Home ou Press comprise).
- Fichiers : `scripts/construire.mjs` (deux corrections « Powered by » et un contrôle). `Sponsors.dc.html` (export figé) inchangé.

### 10/12 — « Video Feedback » devient « Wushu Consultation » / « Consultation Wushu » (✅, en ligne le 11/12, `7c5623c6`)
- Demande : faire disparaître le nom partout (CGV, onglet…). « Coaching » proposé, écarté par Loan (« ce n'est pas du coaching »).
- Fait ✅ : en-tête et menu (nom entier), onglet, grand titre, CGV (version du 10/12), Privacy, Legal, dessin de l'étude, adresse (`Wushu Consultation.dc.html`, ancienne adresse → 301). Contrôle de construction : plus aucun « Video Feedback » servi. Stripe : rien à changer.
- Grand titre sur téléphone ✅ : « Consultation » seul si le nom entier touche Loan (anglais sur iPhone ; français tient en entier sauf petit écran).
- Essayé ❌ : garder la règle de réduction d'origine seule → « CONSULTATION » passait sur le pied de Loan (iPhone 390 × 664). Borne au bord droit ajoutée par précaution (sur une seule ligne, la règle d'origine ne regarde pas le bord de l'écran).
- Piège : la mise en ligne du 07/12 (fin de l'offre) n'était pas dans `main` → fusionnée avant de publier, sinon retour des prix promo. Toujours comparer `npx wrangler deployments list` à la dernière mise en ligne notée.
- Fichiers : `scripts/construire.mjs` (`NOM_10_12`, `NOM_COURT_*`, `SERVI`), `scripts/traduction-fr.mjs` (`NOM`, `PAGE_VF`, `TITRE_NOM`), `worker/site.js`, `scripts/verifier.mjs`.

### 07/12 — fin de l'offre de lancement, prix normaux partout (✅, en ligne)
- Problème : Loan arrête la promo (personne n'a acheté) ; retour à 99 / 249 / 990 € partout, étiquette « Launch offer / Offre de lancement » à retirer des cartes (EN et FR).
- Fait : `OFFRE.fin` au 07/12 (page et Worker), phase « après » écrite en dur à la construction ✅ ; CGV : article 05 sans l'offre, Pack 83 €, version du 7 décembre ✅ ; liens de secours Stripe aux prix normaux créés, anciens désactivés ✅ ; session de paiement relue chez Stripe : prix normaux sans réduction ✅.
- Piège : sans la ligne de l'offre, le prix des petites cartes mobiles passait sous le « + » → prix forcé sous le nom ✅.
- Fichiers : `scripts/construire.mjs` (OFFRE, LIENS_PRIX_NORMAUX, CGV_0712, CSS des petites cartes), `cloudflare/api-worker.js`.
