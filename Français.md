# Ygopro Multi
L'outil de traductions est disponible directement sur Pipas APP une application multiplateforme qui réunit tous les services de notre team. Ygopro Multi est juste plus simple à installer et sera plus souvent mis à jour.
- Télécharger Pipas APP ici : [https://team13.fr/pipas/#télécharger](https://team13.fr/pipas/#télécharger)
- Installer l'application.
- Choisissez votre langue en haut à droite.
- Allez dans le menu **Ygopro Multi**.
- Avec le  bouton **Parcourir** sélectionner EDOPro.exe dans son dossier d'installation.
- Lancer le jeu avec le bouton **Lancer Ygopro** !

**Error: failed to stat '././config/languages'** : Supprimer le répertoire languages dans le dossier **config** et relancez.

# Au premier lancement
- Attendez la fin de la mise à jour du téléchargement des langues. (Progression en haut à gauche dans l'onglet "**Repositories**")  

[![Repositories](https://puu.sh/FuSmK/479079320d.png)](#)
- **Relancez** EDOPro et sélectionnez votre langue dans les options. (raccourci : **CTRL + O**)

## Installation manuelle
### Moyen facile (non recommandé) :
 - Remplacez le fichier **configs.json** dans le dossier **config** par ce fichier : [Télécharger](https://drive.google.com/drive/folders/1clwKhk4AEbB82l_qwlsbn5WnzCEkUObo?usp=sharing)

### Utilisateur avancé (recommandé) : 
- Modifiez le fichier **configs.json** avec un programme comme Notepad ++ dans le dossier **config**.
- Ajouter après:
```
{
  "repos": [
```

```json
{
      "url": "https://github.com/Team13fr/IgnisMulti",
      "repo_name": "Team13.fr Multilanguage updates",
      "repo_path": "./config/languages",
      "is_language": true,
      "language": "",
      "data_path": "",
      "should_update": true,
      "should_read": true
    },
```
exemple :
```json
{
	"repos": [
		{
			"url": "https://github.com/Team13fr/IgnisMulti",
			"repo_name": "Team13.fr Multilanguage updates",
			"repo_path": "./config/languages",
			"is_language": true,
			"language": "",
			"data_path": "",
			"should_update": true,
			"should_read": true
		},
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
			"lflist_path": ".",
			"should_update": true,
			"should_read": true
		},
		{
			"url": "https://github.com/ProjectIgnis/Puzzles",
			"repo_name": "Project Ignis puzzles",
			"repo_path": "./puzzles/Canon collection",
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
			"name": "EU Central (Casual)",
			"address": "185.227.110.90",
			"duelport": 7912,
			"roomaddress": "185.227.110.90",
			"roomlistport": 7923
		},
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
		},
		{
			"name": "US West (Competitive)",
			"address": "146.71.79.166",
			"duelport": 7912,
			"roomaddress": "146.71.79.166",
			"roomlistport": 7923
		}
	],
	"posixPathExtension": "/usr/local/bin:/Library/Frameworks/Mono.framework/Versions/Current/Commands"
}
```
