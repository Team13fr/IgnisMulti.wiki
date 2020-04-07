# Ygopro Multi
L'outil de traductions est disponible directement sur Pipas APP une application multiplateforme qui réunit tous les services de notre team. Ygopro Multi est juste plus simple à installer et sera plus souvent mis à jour.
- Télécharger Pipas APP ici : [https://team13.fr/pipas/#télécharger](https://team13.fr/pipas/#télécharger)
- Installer l'application.
- Choisissez votre langue en haut à droite.
- Allez dans le menu **Ygopro Multi**.
- Avec le  bouton **Parcourir** sélectioner EDOPro.exe dans son dossier d'installation.
- Il ne vous reste plus qu'à lancer le jeu avec le bouton **Lancer Ygopro** !
# Installation manuelle
- Modifiez le fichier **configs.json** avec un programme comme Notepad ++ dans le dossier **config**
- Ajouter après 
```
{
      "url": "https://github.com/ProjectIgnis/Puzzles",
      "repo_name": "Project Ignis puzzles",
      "repo_path": "./puzzles/Canon collection",
      "has_core": false,
      "should_update": true,
      "should_read": true
    },
```

```json
{
      "url": "https://github.com/Team13fr/IgnisMulti",
      "repo_name": "Team13.fr Multilanguage updates",
      "repo_path": "./config/languages",
      "has_core": false,
      "data_path": "",
      "should_update": true,
      "should_read": true
    }
```
exemple :
```json
{
  "repos": [
    {
      "url": "https://github.com/ProjectIgnis/DeltaHopeHarbinger",
      "repo_name": "Project Ignis updates",
      "repo_path": "./repositories/delta",
      "has_core": true,
      "core_path": "bin",
      "data_path": "",
      "script_path": "script",
      "should_update": true,
      "should_read": true
    },
    {
      "url": "https://github.com/ProjectIgnis/LFLists",
      "repo_name": "Forbidden & Limited Card Lists",
      "repo_path": "./repositories/lflists",
      "has_core": false,
      "should_update": true,
      "should_read": true,
      "lflist_path": "."
    },
    {
      "url": "https://github.com/ProjectIgnis/Puzzles",
      "repo_name": "Project Ignis puzzles",
      "repo_path": "./puzzles/Canon collection",
      "has_core": false,
      "should_update": true,
      "should_read": true
    },
    {
      "url": "https://github.com/Team13fr/IgnisMulti",
      "repo_name": "Team13.fr Multilanguage updates",
      "repo_path": "./config/languages",
      "has_core": false,
      "data_path": "",
      "should_update": true,
      "should_read": true
    }
  ],
  "urls": [
    {
      "url": "default",
      "type": "pic"
    },
    {
      "url": "default",
      "type": "field"
    },
    {
      "url": "default",
      "type": "cover"
    }
  ],
  "servers": [
    {
      "name": "EU Central (Competitive)",
      "address": "185.227.110.90",
      "duelport": 7911,
      "roomaddress": "185.227.110.90",
      "roomlistport": 7922
    },
    {
      "name": "US West (Casual)",
      "address": "146.71.79.166",
      "duelport": 7911,
      "roomaddress": "146.71.79.166",
      "roomlistport": 7922
    }
  ],
  "posixPathExtension": "/usr/local/bin:/Library/Frameworks/Mono.framework/Versions/Current/Commands"
}
```
