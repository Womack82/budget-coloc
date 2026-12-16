# Mon budget coloc

Petite app web (une seule page, pensée pour le cellulaire) qui montre combien il reste par mois quand on emménage en colocation en 2027.

- **Ma planification** : ce qui reste par mois avant septembre 2027 et à partir de septembre, avec le détail de ce qui rentre et de ce qui sort.
- **Mes réglages** : des curseurs pour les heures, le taux horaire, les pourboires, l'aide des parents, le logement, les dépenses et les vacances. Les réglages sont gardés dans le navigateur (localStorage).

## Hypothèses de calcul (reprises du fichier Excel)

- Paie aux 2 semaines : 26 paies par année, soit 26/12 par mois en moyenne.
- Paie nette = taux × heures/sem. × 2 × 26/12 × 0,9 (environ 10 % de retenues).
- Pourboires : 275 $ aux 2 semaines pour 21 h, au prorata des heures.
- 30 h/sem. jusqu'à fin août, puis 21 h dès septembre.
- Vacances non payées : chaque semaine retire une semaine de paie et de pourboires du mois choisi.
- Aide des parents, loyer, charges et épicerie à partir du mois d'emménagement. Loyer et charges partagés à 2.

Valeurs de départ : environ 622 $ par mois d'avril à août (moyenne, juillet compris) et 56 $ par mois dès septembre.

## Icône

Le logo « Le curseur » (une maison comme poignée de curseur) sert d'icône : `icons/icon.svg` pour l'onglet, `icons/apple-touch-icon.png` pour l'écran d'accueil iPhone, et `manifest.webmanifest` pour Android.
