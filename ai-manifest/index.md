# Sentinelle · mémoire du projet

Sentinelle est un outil desktop Windows destiné à la personne qui veut observer les exécutables détectés, conserver leur historique et contrôler leur exécution et leur réseau. Le projet est nommé « Bloqueur de Logiciel » dans ce dossier ; l'interface et le README utilisent Sentinelle.

**Limites indispensables** : le blocage est réactif, pas une interdiction de lancement garantie. Les règles réseau sont distinctes et nécessitent une confirmation UAC. Ne pas promettre une protection absolue ; préserver PowerShell, Git, les processus système protégés et Sentinelle elle-même. Sources : [README](../README.md), `NEVER_BLOCK` et `ProcessGuard.is_protected` dans le programme.

[Instructions selon la demande](instructions/index.md)

- Comprendre l'intention, utiliser l'interface ou parler à Sentinelle → [Usages et limites](usages.md).
- Retrouver l'architecture, les données, le lancement ou diagnostiquer un incident → [Fonctionnement et contrôles](technique.md).
- Contribuer, préserver les contraintes et distinguer une proposition d'une décision → [Règles locales](regles-locales.md).

Cette mémoire décrit une lecture des sources au 14 décembre 2026 ; aucune exécution métier n'a été effectuée pour la créer. Les capacités décrites sont observées dans le code, leur bon fonctionnement sur le poste n'est pas attesté. Aucun MCP propre au projet ni protocole automatisé de test n'a été trouvé dans les fichiers suivis examinés.


Le 15 décembre 2026, une validation locale après déplacement a complété le constat documentaire initial : lancement Windows et contrôles isolés réussis, détaillés dans [Fonctionnement et contrôles](technique.md).
