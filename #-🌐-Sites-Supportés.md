MP4MDL supporte **12 sites** de streaming populaires. Voici la liste complète avec leurs formats d'URL.

---

## 📊 Tableau des Sites Supportés

| # | Site | URL Format | Exemple d'URL | Type |
|---|------|-----------|---------------|------|
| 1 | **Sibnet** | `https://video.sibnet.ru/shell.php?videoid=NUM` | `https://video.sibnet.ru/shell.php?videoid=5463070` | MP4 Direct |
| 2 | **Vidmoly** | `https://nomdu.site/embed/NUM` | `https://vidmoly.to/embed/12345` | HLS (m3u8) |
| 3 | **Vidmoly.biz** | `https://vidmoly.biz/embed/NUM` | `https://vidmoly.biz/embed/12345` | HLS (m3u8) |
| 4 | **Vidmoly.org** | `https://vidmoly.org/embed/NUM` | `https://vidmoly.org/embed/12345` | HLS (m3u8) |
| 5 | **Vidmoly.me** | `https://vidmoly.me/embed/NUM` | `https://vidmoly.me/embed/12345` | HLS (m3u8) |
| 6 | **Ansembed.net** | `https://ansembed.net/embed/NUM` | `https://ansembed.net/embed/12345` | HLS (m3u8) |
| 7 | **Oneupload** | `https://oneupload.to/embed/NUM` | `https://oneupload.to/embed/67890` | HLS (m3u8) |
| 8 | **Sendvid** | `https://sendvid.com/watch/NUM` | `https://sendvid.com/watch/12345` | MP4 via Meta |
| 9 | **Uqload.vc** | `https://uqload.com/download-file-NUM.html` | `https://uqload.com/download-file-12345.html` | HLS (m3u8) |
| 10 | **Uqload.is** | `https://uqload.com/download-file-NUM.html` | `https://uqload.com/download-file-12345.html` | HLS (m3u8) |
| 11 | **Callistanise** | `https://nomdu.site/watch/NUM` | `https://callistanise.com/watch/12345` | HLS (m3u8) |
| 12 | **Minochinos** | `https://nomdu.site/watch/NUM` | `https://minochinos.com/watch/12345` | HLS (m3u8 obfusqué) |

---

## 🎯 Groupes de Sites

### Vidmoly Family
Les sites suivants utilisent le **même format d'URL** :

```python
url = "https://vidmoly.to/embed/12345"
url = "https://vidmoly.biz/embed/12345"
url = "https://vidmoly.org/embed/12345"
url = "https://vidmoly.me/embed/12345"
url = "https://ansembed.net/embed/12345"
```

**Format :** `https://nomdu.site/embed/NUM`

### Uqload Family
Les sites suivants utilisent le **même format d'URL** :

```python
url = "https://uqload.com/download-file-12345.html"
url = "https://uqload.vc/download-file-12345.html"
url = "https://uqload.is/download-file-12345.html"
```

**Format :** `https://uqload.com/download-file-NUM.html`

### Callistanise Family
Les sites suivants utilisent le **même format d'URL** :

```python
url = "https://callistanise.com/watch/12345"
url = "https://minochinos.com/watch/12345"
```

**Format :** `https://nomdu.site/watch/NUM`

---

## 📋 Résumé par Format

| Format | Sites |
|--------|-------|
| `https://video.sibnet.ru/shell.php?videoid=NUM` | Sibnet |
| `https://nomdu.site/embed/NUM` | Vidmoly, Vidmoly.biz, Vidmoly.org, Vidmoly.me, Ansembed.net |
| `https://oneupload.to/embed/NUM` | Oneupload |
| `https://sendvid.com/watch/NUM` | Sendvid |
| `https://uqload.com/download-file-NUM.html` | Uqload, Uqload.vc, Uqload.is |
| `https://nomdu.site/watch/NUM` | Callistanise, Minochinos |

---

## 🔍 Détails Techniques

### Sibnet
- **Format :** MP4 direct
- **Méthode :** Regex sur les scripts JS
- **Vitesse :** Rapide
- **Requiert FFMPEG :** Non

### Vidmoly Family
- **Format :** HLS (m3u8)
- **Méthode :** Master playlist → Meilleure qualité
- **Vitesse :** Optimisé
- **Requiert FFMPEG :** Oui

### Oneupload
- **Format :** HLS (m3u8)
- **Méthode :** Master playlist → Meilleure qualité
- **Vitesse :** Optimisé
- **Requiert FFMPEG :** Oui

### Sendvid
- **Format :** MP4 via meta tag
- **Méthode :** Extraction via `og:video`
- **Vitesse :** Rapide
- **Requiert FFMPEG :** Non

### Uqload Family
- **Format :** HLS (m3u8)
- **Méthode :** Déobfuscation du JavaScript
- **Vitesse :** Optimisé
- **Requiert FFMPEG :** Oui

### Callistanise Family
- **Format :** HLS (m3u8 obfusqué)
- **Méthode :** Déobfuscation complète + Meilleure qualité
- **Vitesse :** Optimisé
- **Requiert FFMPEG :** Oui

---

## ⚠️ Notes Importantes

### Sites avec Déobfuscation
- **Callistanise** et **Uqload** nécessitent une déobfuscation du JavaScript
- MP4MDL gère automatiquement ce processus
- Aucune action manuelle requise

### Sites avec Multi-qualité
- **Vidmoly**, **Oneupload**, **Uqload**, **Callistanise**
- MP4MDL sélectionne automatiquement la **meilleure qualité**
- Format : `m3u8` avec plusieurs streams

### Sites Sans FFMPEG
- **Sibnet** et **Sendvid**
- Téléchargement direct MP4
- Pas de re-encoding nécessaire

---

## 🌍 Sites Officiels

### Sibnet
- 🌐 [https://video.sibnet.ru](https://video.sibnet.ru)

### Vidmoly
- 🌐 [https://vidmoly.to](https://vidmoly.to)
- 🌐 [https://vidmoly.biz](https://vidmoly.biz)
- 🌐 [https://vidmoly.org](https://vidmoly.org)
- 🌐 [https://vidmoly.me](https://vidmoly.me)
- 🌐 [https://ansembed.net](https://ansembed.net)

### Oneupload
- 🌐 [https://oneupload.to](https://oneupload.to)

### Sendvid
- 🌐 [https://sendvid.com](https://sendvid.com)

### Uqload
- 🌐 [https://uqload.com](https://uqload.com)
- 🌐 [https://uqload.vc](https://uqload.vc)
- 🌐 [https://uqload.is](https://uqload.is)

### Callistanise
- 🌐 [https://callistanise.com](https://callistanise.com)
- 🌐 [https://minochinos.com](https://minochinos.com)

---

**Version:** 0.1.6  
**Mainteneur:** Maddox
