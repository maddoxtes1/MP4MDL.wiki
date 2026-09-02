Ce guide montre comment télécharger des vidéos avec plusieurs approches :
1. **URLs alternatives** pour la même vidéo (fallback automatique)
2. **Liste d'URLs différentes** (téléchargement séquentiel)

---

## 🎯 Exemple 1: URLs Alternatives (Fallback)

### Pourquoi utiliser des URLs alternatives ?

Certains sites bloquent les IP ou ont des restrictions. Avoir plusieurs URLs pour la même vidéo augmente les chances de succès.

### Code Complet

```python
from mp4mdl import mp4mdl

# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !
#    - download_path: Dossier temporaire
#    - final_path: Chemin final
#    - urls_alternatives: Liste d'URLs (remplacer par vos propres URLs)
#    - Le code teste automatiquement chaque URL jusqu'à succès

urls_alternatives = [
    "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
    "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
    "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
]

# Télécharger avec fallback automatique
for attempt, url in enumerate(urls_alternatives, 1):
    print(f"\n{'='*60}")
    print(f"Tentative n°{attempt}")
    print(f"URL: {url}")
    print(f"{'='*60}")
    
    downloader = mp4mdl(
        download_path=r"F:\temp",          # 🔧 CHANGEZ ce chemin
        final_path=r"F:\final\test.mp4",   # 🔧 CHANGEZ ce chemin
        url=url,
        title=f"fallback_{attempt}"
    )
    
    status = downloader.download()
    
    if status:
        print(f"✅ Téléchargement réussi à la tentative n°{attempt}")
        print(f"✓ Vidéo sauvegardée dans: {r'F:\final\test.mp4'}")
        break  # Arrêter après succès
    
    else:
        print(f"❌ Échec à la tentative n°{attempt}, prochaine URL...")
```

### Fonctionnement

1. **Tentative 1 :** Télécharge avec URL #1
2. **Si échec :** Passe à URL #2
3. **Si échec :** Passe à URL #3
4. **Si succès :** Arrête et sauvegarde

### Résultat

```
============================================================
Tentative n°1
URL: https://video.sibnet.ru/shell.php?videoid=5463070
============================================================
✅ Téléchargement réussi à la tentative n°1
✓ Vidéo sauvegardée dans: F:\final\test.mp4
```

---

## 🎯 Exemple 2: Liste d'URLs Différentes (Séquentiel)

### Scénario

Vous avez une liste de vidéos différentes à télécharger, une par une.

### Code Complet

```python
from mp4mdl import mp4mdl

# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !
#    - download_path: Dossier temporaire
#    - final_path: Dossier final
#    - urls_episodes: Liste d'URLs (remplacer par vos propres URLs)

urls_episodes = [
    "https://video.sibnet.ru/shell.php?videoid=5463070",  # 🔧 CHANGEZ cette URL
    "https://video.sibnet.ru/shell.php?videoid=5463071",  # 🔧 CHANGEZ cette URL
    "https://video.sibnet.ru/shell.php?videoid=5463072",  # 🔧 CHANGEZ cette URL
    "https://video.sibnet.ru/shell.php?videoid=5463073",  # 🔧 CHANGEZ cette URL
    "https://video.sibnet.ru/shell.php?videoid=5463074",  # 🔧 CHANGEZ cette URL
]

# Chemins
download_path = r"F:\temp"  # 🔧 CHANGEZ ce chemin
final_path = r"F:\final"    # 🔧 CHANGEZ ce chemin

# Télécharger chaque vidéo
success_count = 0
fail_count = 0

for i, url in enumerate(urls_episodes, 1):
    filename = f"episode_{i:02d}.mp4"
    final_file = f"{final_path}/{filename}"
    
    print(f"\n{'='*60}")
    print(f"Épisode {i:02d}")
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
        success_count += 1
    else:
        print(f"❌ Épisode {i:02d} échoué")
        fail_count += 1

# Résumé
print("\n" + "="*60)
print("RÉSUMÉ")
print("="*60)
print(f"Total: {len(urls_episodes)} vidéos")
print(f"Succès: {success_count}")
print(f"Échecs: {fail_count}")
print(f"Taux de réussite: {(success_count/len(urls_episodes))*100:.1f}%")
```

### Output Attendu

```
============================================================
Épisode 01
============================================================
URL: https://video.sibnet.ru/shell.php?videoid=5463070
Destination: F:\final\episode_01.mp4

✅ Épisode 01 téléchargé avec succès

============================================================
Épisode 02
============================================================
URL: https://video.sibnet.ru/shell.php?videoid=5463071
Destination: F:\final\episode_02.mp4

✅ Épisode 02 téléchargé avec succès

============================================================
Épisode 03
============================================================
URL: https://video.sibnet.ru/shell.php?videoid=5463072
Destination: F:\final\episode_03.mp4

❌ Épisode 03 échoué

============================================================
RÉSUMÉ
============================================================
Total: 5 vidéos
Succès: 4
Échecs: 1
Taux de réussite: 80.0%
```

---

## 🎯 Exemple 3: URLs Alternatives + Liste (Avancé)

### Combinaison des deux approches

Chaque vidéo a ses propres URLs alternatives.

### Code Complet

```python
from mp4mdl import mp4mdl

# 🔧 ⚠️ IMPORTANT : MODIFIEZ les valeurs ci-dessous !
#    - download_path: Dossier temporaire
#    - final_path: Dossier final
#    - episodes_data: Liste d'épisodes avec URLs (remplacer par vos propres URLs)

# Liste d'épisodes avec URLs alternatives pour chaque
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
]

download_path = r"F:\temp"  # 🔧 CHANGEZ ce chemin
final_path = r"F:\final"    # 🔧 CHANGEZ ce chemin

success_count = 0

for episode in episodes_data:
    episode_num = episode["episode_num"]
    urls = episode["urls"]
    filename = f"episode_{episode_num:02d}.mp4"
    final_file = f"{final_path}/{filename}"
    
    print(f"\n{'='*60}")
    print(f"Épisode {episode_num:02d}")
    print(f"{'='*60}")
    
    # Tenter chaque URL alternative
    for attempt, url in enumerate(urls, 1):
        downloader = mp4mdl(
            download_path=download_path,
            final_path=final_file,
            url=url,
            title=f"episode_{episode_num:02d}_attempt_{attempt}"
        )
        
        status = downloader.download()
        
        if status:
            print(f"✅ Épisode {episode_num:02d} téléchargé (tentative n°{attempt})")
            success_count += 1
            break  # Succès, passer à l'épisode suivant
        else:
            print(f"  → Échec tentative n°{attempt}, prochaine URL...")
    
    else:
        print(f"❌ Épisode {episode_num:02d} échoué après {len(urls)} tentatives")

print(f"\nTotal succès: {success_count}/{len(episodes_data)}")
```

---

## 🎯 Exemple 4: Avec Retry Automatique

### Ajout de re-tentatives avec délai

```python
from mp4mdl import mp4mdl
import time

def download_with_retry(url, max_retries=3, delay=5):
    """Télécharger avec re-tentatives en cas d'échec"""
    
    for attempt in range(1, max_retries + 1):
        try:
            downloader = mp4mdl(
                download_path=r"F:\temp",
                final_path=rf"F:\final\video_{attempt}.mp4",
                url=url
            )
            
            status = downloader.download()
            
            if status:
                print(f"✅ Téléchargement réussi à l'essai n°{attempt}")
                return True
            
            else:
                print(f"❌ Échec à l'essai n°{attempt}")
                
        except Exception as e:
            print(f"❌ Erreur à l'essai n°{attempt}: {str(e)}")
        
        if attempt < max_retries:
            print(f"  Attente de {delay} secondes avant la prochaine tentative...")
            time.sleep(delay)
    
    print(f"❌ Échec après {max_retries} tentatives")
    return False

# Utiliser avec une liste d'URLs
urls = [
    "https://video.sibnet.ru/shell.php?videoid=5463070",
    "https://video.sibnet.ru/shell.php?videoid=5463071",
    "https://video.sibnet.ru/shell.php?videoid=5463072",
]

for i, url in enumerate(urls, 1):
    print(f"\n{'='*60}")
    print(f"Téléchargement URL {i}")
    print(f"{'='*60}")
    download_with_retry(url)
```

---

## 📝 Comparaison des Approches

| Approche | Usage | Avantages |
|----------|-------|-----------|
| **Fallback** | URLs alternatives pour même vidéo | Augmente le succès |
| **Séquentiel** | Liste de vidéos différentes | Simple, clair |
| **Combinaison** | Alternatives + liste | Robuste pour séries |
| **Retry** | Re-tentatives automatiques | Gestion échecs |

---

## ⚡ Performance

### Téléchargement Séquentiel

- **Vitesse :** Une vidéo à la fois
- **Utilisation CPU :** Faible
- **Mémory :** Optimale
- **Usage disque :** Étape par étape

### Téléchargement Concurrent (Voir [Exemple Simultané](exemple%20telechargement%20simultaner.md))

- **Vitesse :** Plus rapide
- **Utilisation CPU :** Élevée
- **Mémory :** Plus élevée
- **Usage disque :** Parallèle

---

**Version:** 0.1.7
**Mainteneur:** Maddox
