# Installation
 - Placez ce fichier [(Télécharger)](https://drive.google.com/drive/folders/1clwKhk4AEbB82l_qwlsbn5WnzCEkUObo?usp=sharing) "**user_configs.json**" dans le dossier **ProjectIgnis\config**

## Au premier lancement
- Attendez la fin de la mise à jour du téléchargement des langues. (Progression en haut à gauche dans l'onglet "**Repositories**")  

[![Repositories](https://puu.sh/FuSmK/479079320d.png)](#)
- **Relancez** EDOPro et sélectionnez votre langue dans les options. (raccourci : **CTRL + O**)

## Erreurs communes
### Error: failed to stat '././config/languages'** 
Supprimer le répertoire languages dans le dossier **ProjectIgnis\config* et relancez.

### Une carte n'est pas traduite en français : 
La règle c'est "pas de traduction officiel" => le patch gère pas donc ça inclue OCG et les cartes qui vienne juste de sortir et qui sont pas encore sortie en France.

Si les cartes que vous dites rentre pas dans cette règle :
- Il manque ou la traduction sur Le site **Yugipedia** ou on récupère les traductions et vous pouvez ou allez vous même la compléter ou me mp les cartes pour que je le face.
- Et enfin si c'est pas traduit  pour aucune de ses raisons  vous pouvez me mp pour que  on recherche  le bug.

### Je ne vois plus les serveurs et les images des cartes pour jouer ausecour ! 
Et bien mon petit tu as suivie une vidéo YouTube au lieu du tutoriel fr officiel sur le wiki  :tiphat: 

Il faut restaurer le fichier **config.json** dans le dossier **ProjectIgnis/config** dans sont état d'origine 
Voici ce qu'il doit contenir en __**version 41.0.2**__ :

### config.json

```json
{
	"repos": [
		{
			"url": "https://github.com/ProjectIgnis/DeltaBagooska",
			"repo_name": "Project Ignis updates",
			"repo_path": "./repositories/delta-bagooska",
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
			"address": "eu.projectignis.org",
			"duelport": 7912,
			"roomaddress": "eu.projectignis.org",
			"roomlistprotocol": "http",
			"roomlistport": 7923
		},
		{
			"name": "EU Central (Competitive)",
			"address": "eu.projectignis.org",
			"duelport": 7911,
			"roomaddress": "eu.projectignis.org",
			"roomlistprotocol": "http",
			"roomlistport": 7922
		},
		{
			"name": "US West (Casual)",
			"address": "us.projectignis.org",
			"duelport": 7911,
			"roomaddress": "us.projectignis.org",
			"roomlistprotocol": "http",
			"roomlistport": 7922
		},
		{
			"name": "US West (Competitive)",
			"address": "us.projectignis.org",
			"duelport": 7912,
			"roomaddress": "us.projectignis.org",
			"roomlistprotocol": "http",
			"roomlistport": 7923
		},
		{
			"name": "Asia Central (Casual/Competitive)",
			"address": "ignis-duel.ygopro.cn",
			"duelport": 44444,
			"roomaddress": "ignis-room.ygopro.cn",
			"roomlistprotocol": "https",
			"roomlistport": 443
		}
	],
	"posixPathExtension": "/usr/local/bin:/Library/Frameworks/Mono.framework/Versions/Current/Commands"
}

```



### Du jour au lendemain toutes les carte sont passer en anglais alors que tout marcher bien avant !
C'est un bug courant de mise à jour de la traduction signaler le moi au plus vite en privé qu'on répare  ça !

### Les nouvelles cartes ne sont pas traduites ! 
Attendez que le patch soit  mis à jour, ça peut prendre du temps. 
Dernière mise à jour : **21/12/2025 16:29:46**