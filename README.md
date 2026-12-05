# 1165 Objets 3D — Site web statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 1165_Objets_3D »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/1165_Objets_3D/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 6 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Galerie locale d'objets 3D et de musique de Pascal Delfosse, navigable
intégralement hors-ligne depuis le système de fichiers (`file://`) ou un
petit serveur HTTP local.

## Ouverture locale

Double-cliquer sur **`index.html`** à la racine du dossier. Le site
s'ouvre dans le navigateur par défaut. Aucune installation requise,
aucun accès Internet nécessaire.

## Arborescence

```
1165_Objets_3D/
├── index.html                          ← accueil racine (hub)
├── README.md
├── image/
│   ├── index.html                      ← hub des collections image
│   ├── 1165_Objets_3D_01/
│   │   ├── index.html                  ← page 1 (50 images)
│   │   ├── page-2.html                 ← page 2
│   │   ├── page-3.html
│   │   ├── page-4.html                 ← page 4 (dernière)
│   │   └── G03*.jpg                    ← 200 images
│   ├── 1165_Objets_3D_02/  …           ← idem (200 images, 4 pages)
│   ├── 1165_Objets_3D_03/  …
│   ├── 1165_Objets_3D_04/  …
│   ├── 1165_Objets_3D_05/  …
│   └── 1165_Objets_3D_06/              ← 165 images, 4 pages
└── musique/
    ├── index.html                      ← galerie audio
    └── Musique (1..7).mp3
```

## Fonctionnalités

### Trois menus en haut de chaque page
1. **Menu principal** : 11 entrées vers les sections externes du site
   Pascal Delfosse (ouvrent dans un nouvel onglet).
2. **Menu social** : Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** : *Musique* (ouvre le lecteur en fenêtre séparée),
   *Police* (cycle 5 polices), *Accueil* (retour à la racine), *Mode clair/sombre*.

Les trois menus sont **centrés horizontalement** sur toute page, via un
triple verrouillage : règles CSS `!important`, attributs `style=""`
inline, et application JavaScript au chargement avec
`setProperty(..., 'important')`.

### Galeries d'images
- Grille adaptative, 50 images par page.
- Nom de fichier et taille affichés sous chaque vignette.
- Clic sur une image → **lightbox plein écran** avec :
  - flèches gauche/droite (clavier ou boutons) pour naviguer ;
  - `Échap` pour fermer.

### Lecteur musique
- Bouton *Musique* dans la barre d'outils ouvre `musique/index.html`
  dans une **fenêtre nommée** (`lecteurMusique`, 480×380). La même
  fenêtre est réutilisée lors des navigations → l'audio persiste.
- Lecteurs HTML5 natifs, `preload="none"` pour limiter la bande passante.

### Persistance
- **Thème** clair/sombre conservé dans `localStorage["theme"]`.
- **Police** courante conservée dans `localStorage["font-idx"]`.
- Stockage entouré de `try/catch` pour rester compatible avec les
  navigateurs qui bloquent le stockage en `file://`.

### Pagination
Pages de **50 médias maximum**. Navigation explicite :
*Précédent*, numéros de page, *Suivant*. La page courante est
non-cliquable et stylée distinctement.

## Charte visuelle

- **Palette** : bleu marine `#0a1d3e`, doré `#c8a958` / `#d4af37`,
  gris `#4a5568`, blanc `#fafafa`.
- **Motifs d'arrière-plan** variant par page : grille blueprint,
  verticales de façade, lignes diagonales de construction, points
  dorés, croisillons.
- **Formes de tuiles** variant sur les pages hub : cercle, hexagone,
  losange, trapèze, rectangle, carré.
- **Animations** : transitions ≤300 ms uniquement, sauf le gradient
  animé du bouton *Musique* (accent décoratif explicitement permis).

## Ressources externes (échec silencieux)

Chaque page déclare en `<head>` :
- `style.css`, `basedusite.css`, `script.js` depuis
  `filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/` ;
- `favicondepascal.png` / `.ico`.

Toutes les balises portent `onerror="this.remove()"`. Si l'accès
Internet est indisponible, ces ressources échouent silencieusement
sans casser la page : tout le CSS et le JavaScript nécessaires au
fonctionnement sont **inlinés** dans chaque fichier HTML.

> Note : `menu.js` distant est **volontairement exclu**. Il exécutait
> `header.innerHTML = menuContent + header.innerHTML` ce qui aurait
> détruit la barre d'outils. Le menu équivalent est reproduit en HTML
> inline.

## Compatibilité

Chrome, Firefox, Edge modernes (sortis depuis ≤2 ans).

## Récapitulatif

- **Pages HTML produites** : 27
  - 1 accueil racine
  - 1 hub image
  - 6 sous-galeries image × 4 pages = 24
  - 1 page musique
- **Médias indexés** : 1172
  - 1165 images (200×5 + 165)
  - 7 fichiers audio MP3
- **Collections** : 7 (6 dossiers image + 1 dossier musique)

---

*Site généré par un script Python déterministe (supprimé après la
livraison finale, conformément à la spécification §12).*
