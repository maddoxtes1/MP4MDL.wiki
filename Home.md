# MP4MDL Wiki - Guide d'Utilisation

Bienvenue sur le wiki de MP4MDL ! Cette page vous guide pour télécharger des vidéos depuis différents sites de streaming.

---

## 🎯 Comment Utiliser MP4MDL

### Base : Importez la librairie

```python
from mp4mdl import mp4mdl
```

### Format Général d'URL

Pour chaque site, utilisez le format suivant :

```python
url = "https://nomdu.site/chemin/parametres"
```

---

## 🌐 Sites Supportés avec Exemples

### 1. **Sibnet**

**Site officiel :** https://video.sibnet.ru

**Format d'URL :**
```python
url = "https://video.sibnet.ru/shell.php?videoid=NUMERO_EPISODE"
```

**Exemple d'utilisation :**
```python
from mp4mdl import mp4mdl

url = "https://video.sibnet.ru/shell.php?videoid=5463070"
downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\video.mp4",
    url=url,
    title="synduality_noir"
)
status = downloader.download()
print(f"Download status: {status}")
```

---

### 2. **Vidmoly** (to, biz, org, me, ansembed)

**Sites officiels :** 
- https://vidmoly.to
- https://vidmoly.biz
- https://vidmoly.org
- https://vidmoly.me
- https://ansembed.net

**Format d'URL :**
```python
url = "https://nomdu.site/embed/NUMERO_ID"
```

**Exemple d'utilisation :**
```python
from mp4mdl import mp4mdl

# Exemple pour vidmoly.to
url = "https://vidmoly.to/embed/12345"
downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\video.mp4",
    url=url,
    title="vidmoly_video"
)
status = downloader.download()
print(f"Download status: {status}")
```

**Variations supportées :**
- `https://vidmoly.to/embed/12345`
- `https://vidmoly.biz/embed/12345`
- `https://vidmoly.org/embed/12345`
- `https://vidmoly.me/embed/12345`
- `https://ansembed.net/embed/12345`

---

### 3. **Oneupload**

**Site officiel :** https://oneupload.to

**Format d'URL :**
```python
url = "https://oneupload.to/embed/NUMERO_ID"
```

**Exemple d'utilisation :**
```python
from mp4mdl import mp4mdl

url = "https://oneupload.to/embed/67890"
downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\video.mp4",
    url=url,
    title="oneupload_video"
)
status = downloader.download()
print(f"Download status: {status}")
```

---

### 4. **Sendvid**

**Site officiel :** https://sendvid.com

**Format d'URL :**
```python
url = "https://sendvid.com/watch/NUMERO_ID"
```

**Exemple d'utilisation :**
```python
from mp4mdl import mp4mdl

url = "https://sendvid.com/watch/12345"
downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\video.mp4",
    url=url,
    title="sendvid_video"
)
status = downloader.download()
print(f"Download status: {status}")
```

---

### 5. **Uqload** (vc, is)

**Sites officiels :** 
- https://uqload.vc
- https://uqload.is

**Format d'URL :**
```python
url = "https://uqload.com/download-file-NUMERO_ID.html"
```

**Exemple d'utilisation :**
```python
from mp4mdl import mp4mdl

url = "https://uqload.com/download-file-12345.html"
downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\video.mp4",
    url=url,
    title="uqload_video"
)
status = downloader.download()
print(f"Download status: {status}")
```

**Variations supportées :**
- `https://uqload.vc/download-file-12345.html`
- `https://uqload.is/download-file-12345.html`

---

### 6. **Callistanise** (et Minochinos)

**Sites officiels :** 
- https://callistanise.com
- https://minochinos.com

**Format d'URL :**
```python
url = "https://nomdu.site/watch/NUMERO_ID"
```

**Exemple d'utilisation :**
```python
from mp4mdl import mp4mdl

# Exemple pour callistanise.com
url = "https://callistanise.com/watch/12345"
downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\video.mp4",
    url=url,
    title="callistanise_video"
)
status = downloader.download()
print(f"Download status: {status}")
```

**Variations supportées :**
- `https://callistanise.com/watch/12345`
- `https://minochinos.com/watch/12345`

---

## 📋 Tableau Récapitulatif

| Site | URL Format | Exemple |
|------|-----------|---------|
| **Sibnet** | `https://video.sibnet.ru/shell.php?videoid=NUM` | `https://video.sibnet.ru/shell.php?videoid=5463070` |
| **Vidmoly** | `https://nomdu.site/embed/NUM` | `https://vidmoly.to/embed/12345` |
| **Oneupload** | `https://oneupload.to/embed/NUM` | `https://oneupload.to/embed/67890` |
| **Sendvid** | `https://sendvid.com/watch/NUM` | `https://sendvid.com/watch/12345` |
| **Uqload** | `https://uqload.com/download-file-NUM.html` | `https://uqload.com/download-file-12345.html` |
| **Callistanise** | `https://nomdu.site/watch/NUM` | `https://callistanise.com/watch/12345` |

---

## 🚀 Exemple Complet avec Logger

```python
import logging
from mp4mdl import mp4mdl

# Configurer le logger
logger = logging.getLogger("MonApp")
logger.setLevel(logging.DEBUG)
handler = logging.StreamHandler()
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
handler.setFormatter(formatter)
logger.addHandler(handler)

# URL selon le site
# Exemple : Sibnet
url = "https://video.sibnet.ru/shell.php?videoid=5463070"

# Créer le downloader
downloader = mp4mdl(
    download_path=r"F:\Downloads\temp",
    final_path=r"F:\Downloads\final\episode_01.mp4",
    url=url,
    logger=logger,
    title="Synduality_S1_E1"
)

# Télécharger
status = downloader.download()
print(f"✓ Téléchargement réussi" if status else "✗ Échec du téléchargement")
```

---

## 🔄 Téléchargement Multiple (Multi-Épisodes)

```python
from mp4mdl import mp4mdl

# Liste des URLs (remplacez les numéros par vos propres IDs)
urls = [
    "https://video.sibnet.ru/shell.php?videoid=5463070",  # Épisode 1
    "https://video.sibnet.ru/shell.php?videoid=5463071",  # Épisode 2
    "https://video.sibnet.ru/shell.php?videoid=5463072",  # Épisode 3
]

# Téléchargement séquentiel
for i, url in enumerate(urls, 1):
    filename = f"episode_{i:02d}.mp4"
    downloader = mp4mdl(
        download_path=r"F:\temp",
        final_path=rf"F:\final\{filename}",
        url=url
    )
    status = downloader.download()
    print(f"Épisode {i}: {'✅' if status else '❌'}")
```

---

## ⚡ Téléchargement Concurrent (Multi-Thread)

```python
from mp4mdl import mp4mdl
import threading
from queue import Queue

class MassDownloader:
    def __init__(self, urls, num_threads=4):
        self.urls = urls
        self.temp_path = r"F:\temp"
        self.final_path = r"F:\final"
        self.download_queue = Queue()
        
        # Ajouter les URLs à la file
        for i, url in enumerate(urls):
            self.download_queue.put((url, i + 1))
    
    def worker(self, worker_id):
        while not self.download_queue.empty():
            url, episode_num = self.download_queue.get()
            filename = f"episode_{episode_num:02d}.mp4"
            
            downloader = mp4mdl(
                download_path=self.temp_path,
                final_path=f"{self.final_path}/{filename}",
                url=url
            )
            
            status = downloader.download()
            print(f"Worker {worker_id} - Épisode {episode_num}: {'✅' if status else '❌'}")
            
            self.download_queue.task_done()
    
    def start(self):
        workers = []
        for i in range(4):  # 4 threads
            worker = threading.Thread(target=self.worker, args=(i,))
            worker.start()
            workers.append(worker)
        
        for worker in workers:
            worker.join()

# Utiliser
if __name__ == "__main__":
    urls = [
        "https://video.sibnet.ru/shell.php?videoid=5463070",
        "https://video.sibnet.ru/shell.php?videoid=5463071",
        "https://video.sibnet.ru/shell.php?videoid=5463072",
        "https://video.sibnet.ru/shell.php?videoid=5463073",
        "https://video.sibnet.ru/shell.php?videoid=5463074",
    ]
    
    downloader = MassDownloader(urls=urls, num_threads=4)
    downloader.start()
```

---

## 🐛 Gestion des Erreurs

```python
from mp4mdl import mp4mdl

try:
    downloader = mp4mdl(
        download_path=r"F:\temp",
        final_path=r"F:\final\video.mp4",
        url=url
    )
    
    status = downloader.download()
    
    if status:
        print("✓ Téléchargement réussi!")
    else:
        print("✗ Téléchargement échoué - Vérifiez les logs")
        
except ValueError as e:
    print(f"Erreur de paramètre: {e}")
except Exception as e:
    print(f"Erreur inattendue: {str(e)}")
```

---

## ❓ FAQ

### Q: Pourquoi le téléchargement échoue-t-il ?
**R:** Vérifiez :
- ✅ La connexion internet
- ✅ L'URL est-elle correcte ?
- ✅ FFMPEG est-il installé ?
- ✅ Le dossier temporaire est-il accessible ?

### Q: Quel site utilise MP4MDL ?
**R:** MP4MDL supporte 12 sites :
- Sibnet
- Vidmoly (5 variations)
- Oneupload
- Sendvid
- Uqload (2 variations)
- Callistanise (2 variations)

### Q: Les vidéos sont-elles ré-encodées ?
**R:** Non ! MP4MDL utilise `c='copy'` pour copier les streams sans ré-encoding.

### Q: Comment installer FFMPEG ?
**R:** 
- **Windows :** Télécharger depuis https://ffmpeg.org/download.html
- **Linux :** `sudo apt-get install ffmpeg`
- **macOS :** `brew install ffmpeg`

---

## 📄 Licence

Cette bibliothèque est sous licence **MIT**. Vous pouvez l'utiliser librement pour :
- ✅ Usage personnel
- ✅ Modification du code
- ✅ Usage commercial
- ✅ Distribution
- ✅ Usage privé

Aucune attribution requise.

---

**Version:** 0.1.6  
**Mainteneur:** Maddox  
**Licence:** MIT

---

## 🆘 Besoin d'Aide ?

- **Documentation complète :** `WIKI_DOCUMENTATION.md`
- **Exemples de code :** `EXAMPLES.md`
- **Signaler un bug :** GitHub Issues
- **Questions :** maddoxtes@gmail.com
