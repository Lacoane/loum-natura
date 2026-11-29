# Design

Fichiers techniques de la charte graphique, décrite dans [docs/charte-graphique.md](../docs/charte-graphique.md).

- `tokens.json` : jetons (couleurs clair/sombre, typographie, espacements, arrondis, ombre). Source de vérité.
- `tokens.css` : les mêmes jetons en variables CSS, prêts pour une application web.
- `logo/loum-logo-192.png` : icône actuelle du site, seule version du logo disponible (basse définition).

Quand la pile technique sera choisie (web ou mobile), générer les jetons de la plateforme à partir de `tokens.json`.
