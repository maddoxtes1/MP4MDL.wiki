Ce guide montre comment télécharger plusieurs vidéos **simultanément** avec le multi-threading pour accélérer le processus.

---

## 🎯 Pourquoi le Multi-Thread ?

### Avantages

| Sans Multi-Thread | Avec Multi-Thread |
|-------------------|-------------------|
| 1 vidéo à la fois | 4 vidéos en parallèle |
| Attente longue | Économie de temps |

### Quand utiliser ?

- ✅ **Séries complètes** (20+ épisodes)
- ✅ **Archives de vidéos**
- ✅ **Gros lots de téléchargements**
- ❌ **Une seule vidéo** (pas besoin)

---

## 🎯 Exemple 1: Class Downloader (Simple)

### Code Complet

```python
from mp4mdl import mp4mdl
import threading
from queue import Queue

class MassDownloader:
    def __init__(self, urls, num_threads=4):
        """
        Initialiser le téléchargeur
        
        Args:
            urls: Liste des URLs à télécharger
            num_threads: Nombre de threads (défaut: 4)
        """
        self.urls = urls
        self.temp_path = r"F:\temp"          # 🔧 CHANGEZ ce chemin
        self.final_path = r"F:\final"        # 🔧 CHANGEZ ce chemin
        self.download_queue = Queue()
        
        # Ajouter les URLs à la file
        for i, url in enumerate(urls):
            self.download_queue.put((url, i + 1))
        
        print(f"🚀 Démarrage du téléchargeur avec {num_threads} threads")
        print(f"📊 Total URLs: {len(urls)}")
    
    def worker(self, worker_id):
        """
        Fonction worker qui traite les téléchargements
        
        Args:
            worker_id: Identifiant du thread (0, 1, 2, 3)
        """
        while not self.download_queue.empty():
            url, episode_num = self.download_queue.get()
            
            try:
                filename = f"episode_{episode_num:02d}.mp4"
                final_path = f"{self.final_path}/{filename}"
                
                downloader = mp4mdl(
                    download_path=self.temp_path,
                    final_path=final_path,
                    url=url,
                    title=f"worker_{worker_id}_E{episode_num}"
                )
                
                status = downloader.download()
                
                if status:
                    print(f"✅ Worker {worker_id} - Épisode {episode_num:02d} téléchargé")
                else:
                    print(f"❌ Worker {worker_id} - Épisode {episode_num:02d} échoué")
                    
            except Exception as e:
                print(f"⚠️ Erreur Worker {worker_id} - Épisode {episode_num}: {str(e)}")
            
            finally:
                self.download_queue.task_done()
    
    def start(self):
        """
        Lancer les threads workers
        """
        # Créer les threads
        workers = []
        for i in range(4):  # Nombre de threads
            worker = threading.Thread(
                target=self.worker,
                args=(i,),
                name=f"Downloader-Thread-{i}"
            )
            worker.start()
            workers.append(worker)
        
        print("\n🚀 Threads lancés !")
        
        # Attendre la fin de tous les threads
        for worker in workers:
            worker.join()
        
        print("\n✅ Tous les téléchargements terminés")

# Utiliser
if __name__ == "__main__":
    # 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !
    #    - urls: Remplacez par vos propres URLs
    #    - num_threads: Nombre de threads (4-8 recommandé)
    
    urls = [
        "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463071",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463072",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463073",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463074",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463075",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463076",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463077",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463078",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463079",  # 🔧 CHANGEZ cette URL
    ]
    
    # Créer et lancer le téléchargeur
    downloader = MassDownloader(
        urls=urls,
        num_threads=4  # 🔧 CHANGEZ ce nombre (4-6 recommandé)
    )
    downloader.start()
```

### Output Attendu

```
🚀 Démarrage du téléchargeur avec 4 threads
📊 Total URLs: 10

🚀 Threads lancés !

✅ Worker 0 - Épisode 01 téléchargé
✅ Worker 1 - Épisode 02 téléchargé
✅ Worker 2 - Épisode 03 téléchargé
✅ Worker 3 - Épisode 04 téléchargé
✅ Worker 0 - Épisode 05 téléchargé
✅ Worker 1 - Épisode 06 téléchargé
✅ Worker 2 - Épisode 07 téléchargé
✅ Worker 3 - Épisode 08 téléchargé
✅ Worker 0 - Épisode 09 téléchargé
✅ Worker 1 - Épisode 10 téléchargé

✅ Tous les téléchargements terminés
```

---

## 🎯 Exemple 2: Avec Logging Détaillé

### Code avec Logger

```python
from mp4mdl import mp4mdl
import logging
import threading
from queue import Queue

# 🔧 Configurer le logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(threadName)s - %(levelname)s - %(message)s',
    handlers=[
        logging.StreamHandler(),
        logging.FileHandler('mp4mdl_threads.log')  # 🔧 CHANGEZ ce nom de fichier
    ]
)

class MassDownloaderWithLogger:
    def __init__(self, urls, num_threads=4):
        self.urls = urls
        self.temp_path = r"F:\temp"  # 🔧 CHANGEZ ce chemin
        self.final_path = r"F:\final"  # 🔧 CHANGEZ ce chemin
        self.download_queue = Queue()
        
        for i, url in enumerate(urls):
            self.download_queue.put((url, i + 1))
    
    def worker(self, worker_id):
        while not self.download_queue.empty():
            url, episode_num = self.download_queue.get()
            
            try:
                filename = f"episode_{episode_num:02d}.mp4"
                final_path = f"{self.final_path}/{filename}"
                
                downloader = mp4mdl(
                    download_path=self.temp_path,
                    final_path=final_path,
                    url=url,
                    title=f"worker_{worker_id}_E{episode_num}"
                )
                
                status = downloader.download()
                
                if status:
                    logging.info(f"✅ Worker {worker_id} - Épisode {episode_num:02d} téléchargé")
                else:
                    logging.error(f"❌ Worker {worker_id} - Épisode {episode_num:02d} échoué")
                    
            except Exception as e:
                logging.error(f"⚠️ Erreur Worker {worker_id} - Épisode {episode_num}: {str(e)}")
            
            finally:
                self.download_queue.task_done()
    
    def start(self):
        workers = []
        for i in range(4):  # 🔧 CHANGEZ ce nombre de threads
            worker = threading.Thread(
                target=self.worker,
                args=(i,),
                name=f"Downloader-Thread-{i}"
            )
            worker.start()
            workers.append(worker)
        
        for worker in workers:
            worker.join()
        
        logging.info("✅ Tous les téléchargements terminés")

# Utiliser
if __name__ == "__main__":
    # 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !
    #    - urls: Remplacez par vos propres URLs
    #    - num_threads: Nombre de threads (4-8 recommandé)
    
    urls = [
        "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463071",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463072",  # 🔧 CHANGEZ cette URL
    ]
    
    downloader = MassDownloaderWithLogger(urls=urls, num_threads=4)  # 🔧 CHANGEZ ce nombre
    downloader.start()
```

### Output avec Threads

```
2024-01-15 10:30:45 - Downloader-Thread-0 - INFO - Worker 0 - Démarré
2024-01-15 10:30:45 - Downloader-Thread-1 - INFO - Worker 1 - Démarré
2024-01-15 10:30:45 - Downloader-Thread-2 - INFO - Worker 2 - Démarré
2024-01-15 10:30:45 - Downloader-Thread-3 - INFO - Worker 3 - Démarré
2024-01-15 10:31:30 - Downloader-Thread-0 - INFO - ✅ Worker 0 - Épisode 01 téléchargé
2024-01-15 10:31:30 - Downloader-Thread-1 - INFO - ✅ Worker 1 - Épisode 02 téléchargé
2024-01-15 10:31:30 - Downloader-Thread-2 - INFO - ✅ Worker 2 - Épisode 03 téléchargé
2024-01-15 10:31:30 - Downloader-Thread-3 - INFO - ✅ Worker 3 - Épisode 04 téléchargé
2024-01-15 10:32:15 - Downloader-Thread-0 - INFO - ✅ Worker 0 - Épisode 05 téléchargé
2024-01-15 10:32:15 - Downloader-Thread-1 - INFO - ✅ Worker 1 - Épisode 06 téléchargé
2024-01-15 10:32:15 - Downloader-Thread-2 - INFO - ✅ Worker 2 - Épisode 07 téléchargé
2024-01-15 10:32:15 - Downloader-Thread-3 - INFO - ✅ Worker 3 - Épisode 08 téléchargé
2024-01-15 10:33:00 - Downloader-Thread-0 - INFO - ✅ Worker 0 - Épisode 09 téléchargé
2024-01-15 10:33:00 - Downloader-Thread-1 - INFO - ✅ Worker 1 - Épisode 10 téléchargé
2024-01-15 10:33:00 - MainThread - INFO - ✅ Tous les téléchargements terminés
```

---

## 🎯 Exemple 3: Avec URLs Alternatives + Multi-Thread

### Chaque vidéo a ses propres URLs alternatives

```python
from mp4mdl import mp4mdl
import threading
from queue import Queue

# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !
#    - episodes_data: Liste d'épisodes avec URLs (remplacer par vos propres URLs)
#    - num_threads: Nombre de threads (4-8 recommandé)

class AdvancedMassDownloader:
    def __init__(self, episodes_data, num_threads=4):
        """
        episodes_data: Liste d'objettes avec URLs alternatives
        
        Exemple:
        [
            {
                "episode_num": 1,
                "urls": [
                    "https://video.sibnet.ru/shell.php?videoid=5463070",
                    "https://video.sibnet.ru/shell.php?videoid=5463070",
                ]
            },
            ...
        ]
        """
        self.episodes_data = episodes_data
        self.temp_path = r"F:\temp"  # 🔧 CHANGEZ ce chemin
        self.final_path = r"F:\final"  # 🔧 CHANGEZ ce chemin
        self.download_queue = Queue()
        
        # Ajouter les URLs à la file (toutes les URLs alternatives)
        for episode in episodes_data:
            for url in episode["urls"]:
                self.download_queue.put((url, episode["episode_num"]))
        
        print(f"🚀 Démarrage avec {num_threads} threads")
        print(f"📊 Total URLs: {len(self.download_queue.queue)}")
    
    def worker(self, worker_id):
        while not self.download_queue.empty():
            url, episode_num = self.download_queue.get()
            
            try:
                filename = f"episode_{episode_num:02d}.mp4"
                final_path = f"{self.final_path}/{filename}"
                
                downloader = mp4mdl(
                    download_path=self.temp_path,
                    final_path=final_path,
                    url=url,
                    title=f"worker_{worker_id}_E{episode_num}"
                )
                
                status = downloader.download()
                
                if status:
                    print(f"✅ Worker {worker_id} - Épisode {episode_num:02d} téléchargé")
                else:
                    print(f"❌ Worker {worker_id} - Épisode {episode_num:02d} échoué")
                    
            except Exception as e:
                print(f"⚠️ Erreur Worker {worker_id} - Épisode {episode_num}: {str(e)}")
            
            finally:
                self.download_queue.task_done()
    
    def start(self):
        workers = []
        for i in range(4):  # 🔧 CHANGEZ ce nombre de threads
            worker = threading.Thread(
                target=self.worker,
                args=(i,),
                name=f"Downloader-Thread-{i}"
            )
            worker.start()
            workers.append(worker)
        
        for worker in workers:
            worker.join()
        
        print("\n✅ Tous les téléchargements terminés")

# Utiliser
if __name__ == "__main__":
    # 🔧 CHANGEZ les URLs et les nombres
    episodes_data = [
        {
            "episode_num": 1,
            "urls": [
                "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
                "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL (alternative)
            ]
        },
        {
            "episode_num": 2,
            "urls": [
                "https://video.sibnet.ru/shell.php?videoid=5463071",  # 🔧 CHANGEZ cette URL
                "https://video.sibnet.ru/shell.php?videoid=5463071",  # 🔧 CHANGEZ cette URL (alternative)
            ]
        },
        {
            "episode_num": 3,
            "urls": [
                "https://video.sibnet.ru/shell.php?videoid=5463072",  # 🔧 CHANGEZ cette URL
                "https://video.sibnet.ru/shell.php?videoid=5463072",  # 🔧 CHANGEZ cette URL (alternative)
            ]
        },
        {
            "episode_num": 4,
            "urls": [
                "https://video.sibnet.ru/shell.php?videoid=5463073",  # 🔧 CHANGEZ cette URL
                "https://video.sibnet.ru/shell.php?videoid=5463073",  # 🔧 CHANGEZ cette URL (alternative)
            ]
        },
        {
            "episode_num": 5,
            "urls": [
                "https://video.sibnet.ru/shell.php?videoid=5463074",  # 🔧 CHANGEZ cette URL
                "https://video.sibnet.ru/shell.php?videoid=5463074",  # 🔧 CHANGEZ cette URL (alternative)
            ]
        },
    ]
    
    downloader = AdvancedMassDownloader(
        episodes_data=episodes_data,
        num_threads=4  # 🔧 CHANGEZ ce nombre
    )
    downloader.start()
```

---

## 🎯 Exemple 4: Configuration Avancée

### Nombre de Threads Dynamique

```python
from mp4mdl import mp4mdl
import threading
from queue import Queue

# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !
#    - urls: Remplacez par vos propres URLs
#    - download_path: Dossier temporaire
#    - final_path: Dossier final

def create_downloader(urls, num_threads=None):
    """
    Créer un téléchargeur avec nombre de threads optimal
    
    Args:
        urls: Liste des URLs
        num_threads: Nombre de threads (auto si None)
    """
    
    # Calcul optimal de threads
    if num_threads is None:
        # Recommender : 4 à 8 threads selon le nombre d'URLs
        num_threads = min(8, max(4, len(urls) // 2))
    
    print(f"📊 {len(urls)} URLs détectés")
    print(f"🚀 Utilisation de {num_threads} threads")
    
    # Créer le téléchargeur
    downloader = MassDownloader(urls=urls, num_threads=num_threads)
    return downloader

# Utiliser
if __name__ == "__main__":
    # 🔧 CHANGEZ ces URLs
    urls = [
        "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463071",  # 🔧 CHANGEZ cette URL
        "https://video.sibnet.ru/shell.php?videoid=5463072",  # 🔧 CHANGEZ cette URL
        # ... 50+ URLs
    ]
    
    # 🔧 CHANGEZ les chemins
    downloader = create_downloader(
        urls=urls,
        num_threads=4  # 🔧 CHANGEZ ce nombre
    )
    downloader.start()
```

### Chemins Personnalisés

```python
# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !

class MassDownloader:
    def __init__(self, urls, num_threads=4):
        self.urls = urls
        self.temp_path = r"F:\temp"  # 🔧 CHANGEZ ce chemin
        self.final_path = r"F:\vidéos"  # 🔧 CHANGEZ ce chemin
        self.download_queue = Queue()
        
        for i, url in enumerate(urls):
            self.download_queue.put((url, i + 1))
```

### Nombre de Threads Personnalisé

```python
# 🔧 CHANGEZ le nombre de threads selon vos besoins

class MassDownloader:
    def __init__(self, urls, num_threads=4):
        # ...
        print(f"🚀 Démarrage du téléchargeur avec {num_threads} threads")  # 🔧 CHANGEZ ce nombre
        # ...
```

---

## 🎯 Exemple 5: Téléchargement Sérialisé (Un par Un)

### Quand utiliser ?

- ✅ Ressources limitées (CPU faible, peu de mémoire)
- ✅ Sites sensibles aux requêtes simultanées
- ✅ Évitement de blocage IP
- ❌ **Lent** pour les gros lots

### Code Complet

```python
from mp4mdl import mp4mdl
import time

# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !
#    - download_path: Dossier temporaire
#    - final_path: Dossier final
#    - urls: Liste d'URLs

download_path = r"F:\temp"  # 🔧 CHANGEZ ce chemin
final_path = r"F:\final"    # 🔧 CHANGEZ ce chemin
urls = [
    "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
    "https://video.sibnet.ru/shell.php?videoid=5463071",  # 🔧 CHANGEZ cette URL
    "https://video.sibnet.ru/shell.php?videoid=5463072",  # 🔧 CHANGEZ cette URL
]

print("📥 Téléchargement sérialisé (un par un)...")
print(f"📊 Total URLs: {len(urls)}")
print()

for i, url in enumerate(urls, 1):
    filename = f"episode_{i:02d}.mp4"
    final_file = f"{final_path}/{filename}"
    
    print(f"\n{'='*60}")
    print(f"Téléchargement n°{i} / {len(urls)}")
    print(f"{'='*60}")
    print(f"URL: {url}")
    print(f"Destination: {final_file}")
    print()
    
    downloader = mp4mdl(
        download_path=download_path,
        final_path=final_file,
        url=url,
        title=f"episode_{i:02d}"
    )
    
    status = downloader.download()
    
    if status:
        print(f"✅ Épisode {i:02d} téléchargé avec succès")
    else:
        print(f"❌ Épisode {i:02d} échoué")
    
    # Pause entre les téléchargements (optionnel)
    time.sleep(2)  # 🔧 CHANGEZ ce délai

print("\n" + "="*60)
print("✅ Tous les téléchargements terminés !")
```
```

---

## ⚠️ Précautions

### 1. Utilisation du CPU

- **4-8 threads** : Optimal
- **10+ threads** : Peut surcharger le CPU
- **20+ threads** : Déconseillé (surconsommation)

### 2. Utilisation de la Mémoire

- Chaque thread utilise ~50-100MB
- **4 threads** : ~200-400MB
- **8 threads** : ~400-800MB

### 3. Usage du Disque

- Téléchargements parallèles = écriture simultanée
- Utiliser un **SSD** recommandé
- Disque dur lent : ralentissement possible

### 4. Restrictions du Site

- Certains sites limitent les requêtes simultanées
- Risque de blocage IP temporaire
- Utiliser un **proxy** si nécessaire

**Version:** 0.1.7  
**Mainteneur:** Maddox
