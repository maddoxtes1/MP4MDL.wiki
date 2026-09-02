Cet exemple vous montre comment utiliser MP4MDL pour télécharger votre première vidéo.

---

## 🎯 Exemple 1: Téléchargement Simple

### Code Complet

```python
from mp4mdl import mp4mdl

# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous avant d'exécuter !
#    - download_path: Dossier temporaire (ex: r"F:\temp")
#    - final_path: Chemin final complet (ex: r"F:\vidéos\mon_video.mp4")
#    - url: URL d'un site supporté (voir [Sites Supportés](sitesuporter.md))
#    - title: Nom optionnel pour le logger

downloader = mp4mdl(
    download_path=r"F:\temp",          # 🔧 CHANGEZ ce chemin
    final_path=r"F:\final\test14.mp4", # 🔧 CHANGEZ ce chemin
    url="https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
    title="test.mp4"                   # 🔧 CHANGEZ ce titre
)

status = downloader.download()
print(f"Download status: {status}")
```

### Explication du Code

| Paramètre | Valeur | Description |
|-----------|--------|-------------|
| `download_path` | `r"F:\temp"` | Dossier temporaire pour le téléchargement |
| `final_path` | `r"F:\final\test14.mp4"` | Chemin final où le fichier sera déplacé |
| `url` | `url` | URL de la vidéo à télécharger |
| `title` | `"test.mp4"` | Nom pour le logger (optionnel) |

### Résultat Possible

```
Download status: True  # ✅ Téléchargement réussi
# ou
Download status: False  # ❌ Échec du téléchargement
```

---

## 🎯 Exemple 2: Avec Logger Personnalisé

### Pourquoi utiliser un logger ?

Un logger permet de :
- ✅ Suivre les progrès en temps réel
- ✅ Diagnostiquer les erreurs
- ✅ Journaliser les événements dans un fichier
- ✅ Déboguer facilement

### Code Complet

```python
import logging
from mp4mdl import mp4mdl

# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !

# Configurer le logger
logger = logging.getLogger("MonApplication")
logger.setLevel(logging.DEBUG)

# Créer un handler pour la console
console_handler = logging.StreamHandler()
console_handler.setLevel(logging.INFO)

# Créer un formatter avec timestamp, niveau et message
formatter = logging.Formatter(
    '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# Appliquer le formatter au handler
console_handler.setFormatter(formatter)

# Ajouter le handler au logger
logger.addHandler(console_handler)

# 🔧 CHANGEZ :
#    - download_path: Chemin temporaire
#    - final_path: Chemin final
#    - url: URL d'un site supporté
#    - title: Nom du logger

downloader = mp4mdl(
    download_path=r"F:\temp",          # 🔧 CHANGEZ ce chemin
    final_path=r"F:\final\test.mp4",   # 🔧 CHANGEZ ce chemin
    url="https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
    logger=logger,
    title="Synduality_S1_E1"           # 🔧 CHANGEZ ce titre
)

# Télécharger
status = downloader.download()
print(f"✓ Téléchargement réussi" if status else "✗ Échec du téléchargement")

```

### Output Attendu

```
2024-01-15 10:30:45,123 - MP4mdl-Synduality_S1_E1 - DEBUG - call de la function sibnet avec les arguments {'url': 'https://video.sibnet.ru/shell.php?videoid=5463070', 'file_name': 'temp_uuid.mp4', 'logger': <Logger MP4mdl-Synduality_S1_E1 (DEBUG)>}
2024-01-15 10:30:45,456 - MP4mdl-Synduality_S1_E1 - DEBUG - status: True
2024-01-15 10:31:30,789 - MP4mdl-Synduality_S1_E1 - DEBUG - Téléchargement réussi : temp_uuid.mp4
✓ Téléchargement réussi
```

### Configurer le Logger avec Fichier

```python
import logging

# Configurer le logger avec fichier et console
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.StreamHandler(),  # Console
        logging.FileHandler('mp4mdl.log')  # Fichier
    ]
)

# Utiliser le logger
downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\test.mp4",
    url="https://video.sibnet.ru/shell.php?videoid=5463070",
    logger=logging.getLogger("MonApp"),
    title="test_download"
)
```

---

## 🎯 Exemple 3: Gestion des Erreurs

### Code avec Try/Except

```python
from mp4mdl import mp4mdl

try:
    downloader = mp4mdl(
        download_path=r"F:\temp",
        final_path=r"F:\final\test.mp4",
        url="https://video.sibnet.ru/shell.php?videoid=5463070"
    )
    
    status = downloader.download()
    
    if status:
        print("✅ Téléchargement réussi!")
    else:
        print("❌ Téléchargement échoué - Vérifiez les logs")
        
except ValueError as e:
    print(f"⚠️ Erreur de paramètre: {e}")
except Exception as e:
    print(f"⚠️ Erreur inattendue: {str(e)}")
```

### Messages d'Erreur Courants

| Message | Cause | Solution |
|---------|-------|----------|
| "Tous les paramètres sont requis" | Paramètres manquants | Vérifier download_path, final_path, url |
| "Le site X n'est pas supporté" | URL d'un site non supporté | Utiliser un site dans la liste supportée |
| "403 Forbidden" | Restrictions d'accès | Vérifier la connexion, utiliser un proxy |
| "Fichier source n'existe pas" | Échec de récupération | Vérifier internet, réessayer |

---

## 🎯 Exemple 4: Chemins Relatifs vs Absolus

### ✅ Chemins Absolus (Recommandé)

```python
downloader = mp4mdl(
    download_path=r"F:\Downloads\temp",
    final_path=r"F:\Downloads\final\video.mp4",
    url="https://video.sibnet.ru/shell.php?videoid=5463070"
)
```

### ⚠️ Chemins Relatifs (Éviter)

```python
# Peut causer des erreurs
downloader = mp4mdl(
    download_path="temp",
    final_path="final/video.mp4",
    url="https://video.sibnet.ru/shell.php?videoid=5463070"
)
```

---

## 🎯 Exemple 5: Nettoyage Automatique

MP4MDL supprime automatiquement le dossier temporaire après un téléchargement réussi.

```python
# Le dossier temp sera supprimé automatiquement
downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\test.mp4",
    url="https://video.sibnet.ru/shell.php?videoid=5463070"
)
status = downloader.download()
# Le dossier temp a été nettoyé automatiquement
```

---

## 📝 Résumé

| Fonction | Usage |
|----------|-------|
| `download_path` | Dossier temporaire |
| `final_path` | Dossier final |
| `url` | URL de la vidéo |
| `logger` | Logger personnalisé (optionnel) |
| `title` | Nom du logger (optionnel) |
| `download()` | Lancer le téléchargement |

---

**Version:** 0.1.6  
**Mainteneur:** Maddox
