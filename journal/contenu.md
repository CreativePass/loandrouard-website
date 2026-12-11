# Contenu : textes, prix, pages

Décisions de Loan à respecter (détail dans `CLAUDE.md` et `MISE-EN-LIGNE.md`) :
- Nom de la page (10/12) : Wushu Consultation / Consultation Wushu (ex-Video Feedback, fichier de l'export inchangé).
- Pages figées depuis le 15/11 : Video Feedback (Wushu Consultation), CGV, Privacy, Legal, Sponsors (version de l'export du 01/10 + corrections de construction). Nouvelles pages : Home puis Press.
- Prix (29/10) : 99 / 249 / 990 € ; promo toujours 49 / 129 / 499 €. Offre de lancement en cours depuis le 29/10, sans date de fin.
- Noms (30/10) : Technical Analysis / Analyse Technique, Progression Pack / Pack Évolution, The Way of Performance / Suivi Performance.
- Version française : `?lang=fr`, textes validés dans `scripts/traduction-fr.mjs`.

## Historique
(Ajouter ici chaque changement de texte ou de contenu, le plus récent en haut.)

### 10/12 — « Video Feedback » devient « Wushu Consultation » / « Consultation Wushu » (⏳ essai de Loan)
- Demande : faire disparaître le nom partout (CGV, onglet…). « Coaching » proposé, écarté par Loan (« ce n'est pas du coaching »).
- Fait ✅ : en-tête et menu (nom entier), onglet, grand titre, CGV (version du 10/12), Privacy, Legal, dessin de l'étude, adresse (`Wushu Consultation.dc.html`, ancienne adresse → 301). Contrôle de construction : plus aucun « Video Feedback » servi. Stripe : rien à changer.
- Grand titre sur téléphone ✅ : « Consultation » seul si le nom entier touche Loan (anglais sur iPhone ; français tient en entier sauf petit écran).
- Essayé ❌ : garder la règle de réduction d'origine seule → « CONSULTATION » passait sur le pied de Loan (iPhone 390 × 664). Borne au bord droit ajoutée par précaution (sur une seule ligne, la règle d'origine ne regarde pas le bord de l'écran).
- Fichiers : `scripts/construire.mjs` (`NOM_10_12`, `NOM_COURT_*`, `SERVI`), `scripts/traduction-fr.mjs` (`NOM`, `PAGE_VF`, `TITRE_NOM`), `worker/site.js`, `scripts/verifier.mjs`.
