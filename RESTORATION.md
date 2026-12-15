# Restaurer Sentinelle

## Programme

Windows 10/11 et Python avec Tkinter sont nécessaires. La validation de sauvegarde du 15 décembre 2026 utilise CPython 3.11.8 64 bits et les versions de `requirements-lock.txt`. Les minimums compatibles annoncés restent dans `requirements.txt` ; les autres combinaisons ne sont pas validées ici.

Depuis un clone du dépôt, dans PowerShell :

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
.\.venv\Scripts\pythonw.exe '.\Surveillance processus.pyw'
```

Le lancement explicite ci-dessus utilise le venv. `Sentinelle.bat` cherche le Python global (`pyw`, puis `pythonw`) : pour utiliser ce lanceur, installer les dépendances dans cet interpréteur avec `py -m pip install -r requirements-lock.txt`. Aucun build, serveur, compte externe, secret ou fichier `.env` n'est nécessaire. Les deux icônes originales sont conservées dans Git. Le lien de don est facultatif.

## Données privées à sauvegarder séparément

Quitter l'application depuis son icône de notification avant de copier ou restaurer les fichiers. Sauvegarder le dossier `%LOCALAPPDATA%\SurveillanceProcessus` dans un emplacement privé :

| Fichier | Contenu |
| --- | --- |
| `blocked.json` | Tableau JSON de chemins bloqués |
| `firewall_blocked.json` | Tableau JSON des chemins associés aux règles réseau confirmées |
| `process_history.json` | Tableau JSON de programmes, chemins et dates observés |

Ces données personnelles ne sont pas dans GitHub et ne sont pas récupérables depuis cette sauvegarde. Sans elles, le programme démarre avec un état vide et recrée ses fichiers ; aucune base SQL, migration ou seed n'est nécessaire. Les tailles dépendent de l'usage. Ne pas publier ces fichiers.

Les règles du Pare-feu Windows sont un état système distinct : restaurer `firewall_blocked.json` ne recrée pas les règles. Reconfigurer le réseau depuis l'interface et vérifier les règles avec confirmation UAC. Sur une autre machine, réexaminer les anciens chemins ; les programmes peuvent avoir changé d'emplacement. La sauvegarde Git n'exporte ni n'applique le pare-feu.

Le démarrage automatique crée `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\SurveillanceProcessus.vbs`. Le régénérer depuis la case de l'interface après changement de chemin ou de Python ; ne pas recopier un ancien lanceur aveuglément.

## Contrôles

Le contrôle de sauvegarde a porté sur un export propre : syntaxe/import Python, versions disponibles, lecture des deux images, construction de l'interface et persistance JSON dans un répertoire temporaire, avec processus simulés. Aucune installation téléchargée. Aucun arrêt réel de processus, changement du pare-feu, démarrage automatique réel ou redémarrage Windows n'est inclus dans cette validation. Pour un essai manuel, ouvrir la fenêtre, vérifier historique et notification, puis quitter depuis l'icône. Le blocage reste réactif et les outils système protégés doivent rester accessibles.
