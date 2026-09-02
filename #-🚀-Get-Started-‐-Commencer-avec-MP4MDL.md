Bienvenue ! Ce guide vous expliquera comment installer et configurer MP4MDL rapidement.

---

## 📦 Installation de MP4MDL

### Méthode pip:

```bash
pip install mp4mdl
```
### Vérifier l'installation

```bash
python -c "from mp4mdl import mp4mdl; print(mp4mdl.__version__)"
```

---

## 🎬 Installation de FFMPEG

FFMPEG est **obligatoire** pour le traitement vidéo. Voici comment l'installer selon votre système.

### Windows

#### Option 1: Avec Chocolatey (Recommandé)

**Étape 1: Installer Chocolatey** (si non installé)

```powershell
Set-ExecutionPolicy Bypass -Scope CurrentUser -Force
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

**Étape 2: Installer FFMPEG**

```powershell
choco install ffmpeg -y
```

✅ **Fini !** FFMPEG est automatiquement ajouté au PATH système.

#### Option 2: Sans Chocolatey

**Étape 1: Télécharger FFMPEG**

1. Visitez : https://ffmpeg.org/download.html
2. Téléchargez la version **Windows Build** (zip ou 7z)
3. Recommandé : [https://www.gyan.dev/ffmpeg/builds/](https://www.gyan.dev/ffmpeg/builds/)

**Étape 2: Extraire les fichiers**

1. Décompressez le fichier zip/7z
2. Vous obtiendrez un dossier `ffmpeg-xxx`

**Étape 3: Ajouter au PATH système**

**Méthode A: Via Variables d'environnement**

1. `Win + P` → **Système** → **Variables d'environnement**
2. **Variables d'environnement système** → **Nouvelle** (ou Modifier)
3. **Nom :** `PATH`
4. **Valeur :** Ajoutez le chemin vers le dossier `ffmpeg-xxx\bin`

**Méthode B: Via PowerShell (plus rapide)**

```powershell
# Remplacez C:\ffmpeg\bin par votre chemin réel
$env:Path += ";C:\ffmpeg\bin"

# Vérifier
ffmpeg -version
```

**Étape 4: Vérifier l'installation**

```cmd
ffmpeg -version
```

Si vous voyez la version de FFMPEG → **Installation réussie !** ✅

---

### Linux

**Debian/Ubuntu :**
```bash
sudo apt-get update
sudo apt-get install ffmpeg
```

**Fedora/RHEL :**
```bash
sudo dnf install ffmpeg
```

**Arch Linux :**
```bash
sudo pacman -S ffmpeg
```

---

### macOS

**Via Homebrew :**
```bash
brew install ffmpeg
```

**Via MacPorts :**
```bash
sudo port install ffmpeg
```

---

## ✅ Vérification Finale

### 1. Vérifier Python

```bash
python --version
```

Doit afficher : `Python 3.6+`

### 2. Vérifier MP4MDL

```bash
python -c "from mp4mdl import mp4mdl; print('MP4MDL installed!')"
```

### 3. Vérifier FFMPEG

```bash
ffmpeg -version
```

### 4. Test rapide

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

---

## 🐛 Dépannage

### Erreur: "No module named 'mp4mdl'"

**Solution :**
```bash
pip install mp4mdl
```

### Erreur: "FFmpeg not found"

**Solution :**
1. Vérifiez que FFMPEG est installé
2. Vérifiez le PATH : `echo %PATH%` (Windows)
3. Redémarrez votre terminal

### Erreur: "Permission denied"

**Solution :**
```bash
# Windows: Exécuter PowerShell en tant qu'administrateur
# Linux/Mac: sudo pip install mp4mdl
```

---

## 📚 Prochaines étapes

Maintenant que tout est installé :

1. Lisez **[Example Basic](example%20basic.md)** pour télécharger votre première vidéo
2. Consultez **[Sites Supportés](sitesuporter.md)** pour connaître les sites compatibles
3. Essayez **[Exemple Téléchargement avec Plusieurs URL](exemple%20telechargement%20avec%20plusieur%20url.md)** pour des fonctionnalités avancées

---
