**MP4MDL** est une bibliothèque Python optimisée pour télécharger des vidéos MP4 depuis divers sites de streaming.

---

## 📚 Table des Matières

1. [🎯 Comment Utiliser MP4MDL](#-comment-utiliser-mp4mdl)
2. [📦 Installation](#-installation)
3. [🎬 Prérequis](#-prérequis)
4. [🌐 Sites Supportés](#-sites-supportés)
5. [📝 Exemples de Base](#-exemples-de-base)
6. [🔄 Téléchargement avec Plusieurs URL](#-téléchargement-avec-plusieurs-url)
7. [⚡ Téléchargement Simultané (Multi-Thread)](#-téléchargement-simultané-multi-thread)
8. [📋 FAQ](#-faq)

---
## 🎬 Prérequis

### Logiciels Requis

| Logiciel | Version | Note |
|----------|---------|------|
| Python | 3.6+ | Version minimale requise |
| FFMPEG | Tout | **Obligatoire** pour le traitement vidéo |

## 📦 Installation

### Méthode 1: pip (Recommandée)

```bash
pip install mp4mdl
```

### Installation de FFMPEG

**Windows avec Chocolatey :**
```powershell
choco install ffmpeg -y
```

**Windows sans Chocolatey :**
1. Télécharger depuis https://ffmpeg.org/download.html
2. Extraire et ajouter au PATH système
3. Vérifier : `ffmpeg -version`

**Linux :**
```bash
sudo apt-get update
sudo apt-get install ffmpeg
```

**macOS :**
```bash
brew install ffmpeg
```

## 🎯 Comment Utiliser MP4MDL

MP4MDL est simple à utiliser :

```python
from mp4mdl import mp4mdl

downloader = mp4mdl(
    download_path=r"F:\temp",
    final_path=r"F:\final\video.mp4",
    url="https://video.sibnet.ru/shell.php?videoid=12345"
)
status = downloader.download()
print(f"Download status: {status}")
```

**Résultat :** `True` pour succès, `False` pour échec.

👉 **Voir les détails :** [📝 Exemple Basique](example%20basic.md)

---
## 📚 Navigation Rapide

| Page | Description |
|------|-------------|
| [🚀 Get Started](get%20started.md) | Installation complète + FFMPEG |
| [🌐 Sites Supportés](sitesuporter.md) | 12 sites + formats d'URL |
| [📝 Exemple Basique](example%20basic.md) | Exemples de base + logger |
| [🔄 Plusieurs URL](exemple%20telechargement%20avec%20plusieur%20url.md) | Fallback + retry |
| [⚡ Multi-Thread](exemple%20telechargement%20simultaner.md) | Téléchargement concurrent |

---

## 📄 Licence

Cette bibliothèque est sous licence **MIT**. Vous pouvez l'utiliser librement :
- ✅ Usage personnel
- ✅ Modification du code
- ✅ Usage commercial
- ✅ Distribution
- ✅ Usage privé

Aucune attribution requise.

---

## 🤝 Support

Pour de l'aide supplémentaire :
- **Documentation complète :** Tous les fichiers wiki
- **Signaler un bug :** GitHub Issues
- **Questions générales :** maddoxtes@gmail.com

---

**Version:** 0.1.7  
**Mainteneur:** Maddox  
**Licence:** MIT

---