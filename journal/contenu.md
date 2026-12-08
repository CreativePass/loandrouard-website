# Contenu : textes, prix, pages

Décisions de Loan à respecter (détail dans `CLAUDE.md` et `MISE-EN-LIGNE.md`) :
- Pages figées depuis le 15/11 : Video Feedback, CGV, Privacy, Legal, Sponsors (version de l'export du 01/10 + corrections de construction). Nouvelles pages : Home puis Press.
- Prix (29/10) : 99 / 249 / 990 € ; promo toujours 49 / 129 / 499 €. Offre de lancement du 29/10 terminée le 07/12 (prix normaux partout).
- Noms (30/10) : Technical Analysis / Analyse Technique, Progression Pack / Pack Évolution, The Way of Performance / Suivi Performance.
- Version française : `?lang=fr`, textes validés dans `scripts/traduction-fr.mjs`.

## Historique
(Ajouter ici chaque changement de texte ou de contenu, le plus récent en haut.)

### 07/12 — fin de l'offre de lancement, prix normaux partout (✅, en ligne)
- Problème : Loan arrête la promo (personne n'a acheté) ; retour à 99 / 249 / 990 € partout, étiquette « Launch offer / Offre de lancement » à retirer des cartes (EN et FR).
- Fait : `OFFRE.fin` au 07/12 (page et Worker), phase « après » écrite en dur à la construction ✅ ; CGV : article 05 sans l'offre, Pack 83 €, version du 7 décembre ✅ ; liens de secours Stripe aux prix normaux créés, anciens désactivés ✅ ; session de paiement relue chez Stripe : prix normaux sans réduction ✅.
- Piège : sans la ligne de l'offre, le prix des petites cartes mobiles passait sous le « + » → prix forcé sous le nom ✅.
- Fichiers : `scripts/construire.mjs` (OFFRE, LIENS_PRIX_NORMAUX, CGV_0712, CSS des petites cartes), `cloudflare/api-worker.js`.
