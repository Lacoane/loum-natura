# Données de santé : règles du projet

Les informations recueillies en naturopathie (antécédents, symptômes, habitudes de vie) sont des **données de santé** au sens du RGPD (article 9). Elles imposent des précautions particulières.

## Règles pour le dépôt
- Dépôt privé uniquement.
- Aucune donnée réelle dans le code, les tests, les issues ou les captures. Utiliser des données fictives.
- Aucun secret (mots de passe, clés d'API) versionné : utiliser un fichier `.env` non suivi.

## Points à traiter avant toute mise en service
- **Hébergement** : en France, l'hébergement de données de santé pour le compte d'un tiers exige un hébergeur certifié **HDS** (art. L.1111-8 du Code de la santé publique). À vérifier avec le choix d'hébergeur.
- **Consentement** explicite des personnes accompagnées et information sur l'usage de leurs données.
- **Registre des traitements** et durée de conservation définie.
- **Sécurité** : chiffrement en transit et au repos, authentification forte, journalisation des accès.
- **Droits des personnes** : accès, rectification, export et suppression des données.

> Ce document est un aide-mémoire, pas un avis juridique.
