# Loum Natura

Application maison destinée à améliorer l'accompagnement naturopathique : suivi des personnes accompagnées, bilans de vitalité, programmes d'hygiène de vie et suivi dans le temps.

> Statut : cadrage. Aucun choix technique n'est encore figé (voir [docs/decisions](docs/decisions)).

## Arborescence

```
loum-natura/
├── app/                 Code de l'application (pile technique à décider)
├── design/              Jetons de la charte (tokens.json, tokens.css), logo
├── docs/
│   ├── vision.md        Objectifs, utilisateurs, périmètre
│   ├── fonctionnalites.md  Liste des fonctionnalités, priorisée
│   ├── donnees-sante.md Règles RGPD / données de santé
│   ├── charte-graphique.md  Charte graphique (couleurs, typos, ton)
│   └── decisions/       Décisions d'architecture (ADR)
└── .github/             Modèles d'issues et de pull requests
```

## Confidentialité

Ce dépôt doit rester **privé**. Aucune donnée réelle de personne accompagnée ne doit y être versionnée (ni base de données, ni export, ni capture d'écran). Voir [docs/donnees-sante.md](docs/donnees-sante.md).

## Licence

Propriétaire, tous droits réservés. Voir [LICENSE](LICENSE).
