# Ygopro Multi
La herramienta de traducción está disponible directamente en Pipas APP, una aplicación multiplataforma que reúne todos los servicios de nuestro equipo. Ygopro Multi es más simple de instalar y se actualizará con más frecuencia.
- Descargue Pipas APP aquí: [https://team13.fr/pipas/#télécharger](https://team13.fr/pipas/#télécharger)
- Instala la aplicación.
- Elija su idioma en la esquina superior derecha.
- Vaya al menú **Ygopro Multi**.
- Con el botón **Examinar** Seleccione EDOPro.exe en su carpeta de instalación.
- ¡Solo tienes que comenzar el juego con el botón **Lanzar Ygopro**!

**Error: failed to stat '././config/languages'** : Eliminar la carpeta languages en la carpeta **config** y reinicie.

# En el primer lanzamiento
- Espere a que finalice la actualización de la descarga de idiomas. (Progreso en la parte superior izquierda en la pestaña "**Repositories**")  

[![Repositories](https://puu.sh/FuSmK/479079320d.png)](#)
- **Reinicie** EDOPro y seleccione su idioma en las opciones. (acceso directo : **CTRL + O**)

## Instalación manual
### Manera fácil (no recomendado) :
   - Reemplace el archivo **configs.json** en la carpeta **config** con este archivo : [Descargar](https://drive.google.com/drive/folders/1clwKhk4AEbB82l_qwlsbn5WnzCEkUObo?usp=sharing)

### Usuario avanzado (recomendado):
- Edite el archivo **configs.json** con un programa como Notepad ++ en la carpeta **config**
- Añadir después:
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

ejemplo :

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
