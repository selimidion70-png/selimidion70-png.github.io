# Portfolio – Dion Selimi

Portfolio personnel de **Dion Selimi**, développeur web (front-end et PHP) en formation à l'EFP Bruxelles (2025–2027).

👉 En ligne : **https://selimidion70-png.github.io/**

Site statique en **HTML et CSS**, avec un petit script JavaScript pour le menu burger sur téléphone (sans framework), écrit en **mobile-first**, accessible, avec un thème bleu marine et cyan et une mise en page prévue pour l'impression.

## Contenu

- Présentation, fiche « disponible pour un stage », à propos, compétences
- Projets :
  - **BE CHILL** – site PHP MVC avec réservation et paiement Stripe (examen d'atelier, 45/50), en ligne : https://dion.alwaysdata.net/
  - **DripFit.ks** – boutique de vêtements en PHP MVC (stock par taille et couleur)
  - **Parfumeria** – boutique de parfums en PHP MVC (contenances, codes promo)
  - **Be Chill Landing page** – hackathon EFP en équipe
  - **Aegis Bank** – page d'accueil mobile-first, en ligne dans le dossier `aegis-bank/` : https://selimidion70-png.github.io/aegis-bank/
- Parcours et contact

## Organisation du CSS

`style.css` est écrit en **mobile-first** : les styles de base sont ceux du téléphone, puis des media queries `min-width` ajoutent la mise en page pour les écrans plus larges.

| Écran | Media query |
|-------|-------------|
| Téléphone | styles de base |
| Petit mobile | `@media (min-width: 480px)` |
| Tablette | `@media (min-width: 768px)` |
| Ordinateur | `@media (min-width: 1024px)` |

Les couleurs et la police (IBM Plex Sans) sont regroupées en variables CSS en haut du fichier.

## Modifier

- Textes : `index.html`
- Menu burger (téléphone) : `script.js` — sans JavaScript, tous les liens restent visibles
- Couleurs et mise en page : `style.css`
- Captures d'écran des projets : dossier `img/`
- Image affichée quand le lien est partagé (LinkedIn, WhatsApp…) : `img/apercu-partage.png`

## Contact

- Email : selimidion70@gmail.com
- GitHub : [selimidion70-png](https://github.com/selimidion70-png)
- LinkedIn : [dion-selimi-662878340](https://www.linkedin.com/in/dion-selimi-662878340/)
