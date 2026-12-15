# Fonctionnement, données et diagnostic

**Architecture observée** : un seul programme [Surveillance processus.pyw](../Surveillance%20processus.pyw), fonctions `path_key`, `process_label`, classe `ProcessGuard`, puis entrée `__main__`. Tkinter gère l'interface et les tâches `after`; psutil les processus ; pystray la notification ; Pillow l'image. Le README requiert Windows 10/11 et Python 3.11+. [requirements.txt](../requirements.txt) fixe seulement des minimums : psutil 5.9, pystray 0.19.5, Pillow 10.0. Aucune installation ni validation de compatibilité réelle n'a été faite ici.

## Données et effets

`DATA_DIR` pointe vers `%LOCALAPPDATA%/SurveillanceProcessus` (repli sur le dossier utilisateur). `blocked.json` contient les chemins bloqués, `firewall_blocked.json` les chemins dont les règles réseau ont été confirmées, `process_history.json` les entrées historiques (chemin, nom, démarrage, première et dernière détection). Les écritures passent par un fichier `.tmp` remplacé ; les lectures invalides reviennent à un ensemble ou historique vide. Les chemins et noms peuvent être privés : ne pas les publier.

`scan_processes` agrège par chemin, pas par instance : plusieurs PID du même exécutable ne constituent pas des lignes indépendantes. `stop_blocked` appelle `terminate()` et gère notamment `AccessDenied`; un accès refusé peut laisser un programme actif. `is_protected` exclut les noms de `NEVER_BLOCK` et le PID courant.

`apply_firewall_rules` normalise le chemin, fabrique un identifiant SHA-256 tronqué et utilise PowerShell élevé (UAC) pour les règles persistantes `MiniBloqueur-<identifiant>-Inbound/Outbound`. Un échec est remonté ; un ajout échoué tente de retirer ses règles. Ne pas lancer cette méthode pour simplement documenter le projet.

`toggle_startup` écrit `%APPDATA%/Microsoft/Windows/Start Menu/Programs/Startup/SurveillanceProcessus.vbs`, avec l'interpréteur et le chemin du programme. Déplacer le projet peut rendre ce lanceur obsolète. Les icônes sont [Sentinelle.ico](../Sentinelle.ico) et [Sentinelle.png](../Sentinelle.png).

## Diagnostic et validation à proposer

- Pas de fenêtre : vérifier Python, dépendances, lanceur et présence des images ; le code affiche une erreur sur import manquant. Ne pas installer automatiquement pour une simple question.
- Programme encore actif : distinguer retard du tableau, scan, accès refusé et protection volontaire. Vérifier le chemin exact et l'état local sans promettre une interdiction absolue.
- Réseau encore bloqué après autorisation : autoriser localement ne supprime pas le réseau ; voir [usages](usages.md). Si l'état réseau diverge, contrôler les règles Windows, l'UAC et les profils sans modifier automatiquement le pare-feu.
- Historique disparu : vérifier le chemin de données et la validité JSON ; les erreurs de lecture reviennent à vide et certaines erreurs de sauvegarde sont ignorées. Sauvegarder avant toute intervention.

Aucune suite de tests ni CI n'a été trouvée. Pour un futur changement autorisé : lecture ciblée, contrôle syntaxique sans import, puis essais manuels Windows convenus pour scan, historique, autorisation/réseau, notification et démarrage selon la zone touchée. Un test du pare-feu, un arrêt de processus ou l'écriture du démarrage ont des effets système ; ils n'ont pas été exécutés pendant cette mission.


## Validation après déplacement — 15 décembre 2026

Le projet a été déplacé dans son dossier courant. Le script utilisateur de démarrage `SurveillanceProcessus.vbs` a été corrigé : répertoire courant et chemin du programme, encodage UTF-16 conservé. Python 3.11 existant conservé. Aucun changement de code nécessaire : ressources relatives à APP_DIR, données conservées dans AppData. Un prochain déplacement nécessitera de régénérer ce lanceur.

Contrôles réussis : dépendances disponibles ; interface et notification ; scan et historique ; activation/désactivation du démarrage dans un dossier temporaire ; blocage d'une copie isolée de ping.exe avec une politique temporaire. Politiques utilisateur et pare-feu inchangés par ces tests. Le vrai lanceur Windows a ensuite démarré pythonw depuis le nouveau chemin : fenêtre Sentinelle présente et répondante. Application laissée ouverte. Aucun redémarrage ni nouveau logon Windows effectué ; pare-feu non testé.

## Sauvegarde reproductible — 15 décembre 2026

La procédure [RESTORATION.md](../RESTORATION.md) décrit le lancement depuis un clone, les versions figées et les états AppData/pare-feu/démarrage à sauvegarder ou reconstruire séparément. La sauvegarde Git conserve les sources, icônes et la mémoire du projet ; elle exclut les données utilisateur. Validation sur export propre : syntaxe/import, dépendances locales, images, interface et JSON avec processus simulés et données temporaires. Pas de test réel du pare-feu, de terminaison de processus ou du démarrage dans cette mission.
