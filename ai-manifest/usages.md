# Utiliser Sentinelle et connaître ses limites

**Faits observés dans les sources** : Sentinelle surveille des exécutables par leur chemin normalisé, conserve un historique local et présente une interface sombre avec recherche par nom, filtres et tri. Le scan est prévu toutes les 900 ms ; le tableau est rafraîchi toutes les 15 s ou par « Actualiser ». Un exécutable arrêté reste dans l'historique, avec son dernier état connu. Sources : [README](../README.md), `scan_processes`, `render_processes`, `SCAN_INTERVAL_MS` et `DISPLAY_INTERVAL_MS` dans [le programme](../Surveillance%20processus.pyw).

## Obtenir et vérifier un résultat

- Lancer : installer les dépendances indiquées dans le README puis ouvrir `Sentinelle.bat`. Attendu : fenêtre Sentinelle, sans terminal persistant. Le lanceur cherche `pyw.exe`, puis `pythonw.exe`.
- Bloquer : sélectionner un programme, puis « Bloquer ce programme ». Le code enregistre le blocage local, tente l'arrêt et, si nécessaire, demande les règles réseau avec UAC. Une erreur réseau laisse le blocage local enregistré ; contrôler le message et l'état « pare-feu à configurer ».
- Autoriser : retire le blocage local. **Cela ne retire pas les règles réseau** (`toggle_selected`). Utiliser « Retirer le blocage réseau » pour les supprimer ; vérifier séparément les deux états.
- Réseau : « Configurer le pare-feu » crée deux règles, entrante et sortante, pour le chemin exact. Le code refuse l'ajout si un profil du pare-feu est désactivé. L'état affiché provient du fichier local, pas d'une interrogation continue de Windows : une modification externe peut le rendre périmé.
- Fermer : la croix masque la fenêtre ; « Quitter » dans l'icône arrête la surveillance. « Lancer avec Windows » écrit ou retire un lanceur VBS dans le démarrage de l'utilisateur.

Ces opérations ont des effets réels : ce sont des parcours à tester uniquement sur demande autorisée, avec un exécutable sans importance. Aucune n'a été déclenchée pour cet audit documentaire.

## Dialoguer avec le projet

Intention étayée par le README : aider à contrôler les programmes et garder leur historique. Aucun ton produit autonome n'est défini. Exemple fidèle : « Je garde les programmes détectés dans mon historique et j'essaie d'arrêter ceux que tu bloques. Mon contrôle est réactif : ils peuvent démarrer brièvement. » À la relance « Et si tu empêchais tout démarrage ? », expliquer en « je » la limite actuelle ; AppLocker et WDAC sont mentionnés dans le README comme mécanismes Windows distincts, pas comme fonctionnalités implémentées ni décision de migration.

L'accès refusé à un processus et les intervalles de scan limitent le blocage ; l'historique n'est pas un journal exhaustif de sécurité. Voir [les contrôles](technique.md) avant de conclure à une panne.
