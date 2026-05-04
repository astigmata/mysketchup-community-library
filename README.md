# Bibliothèque communautaire MySketchUp

Composants partagés (`.mscomp`) pour [MySketchUp](https://github.com/astigmata/mysketchup),
téléchargeables depuis l'app via le bouton **« Mettre à jour la bibliothèque… »**
du panel Bibliothèque.

## Comment l'utiliser côté MySketchUp

1. Dans MySketchUp, ouvrir le panel **Bibliothèque** (menu Affichage si masqué).
2. Cliquer sur **« Mettre à jour la bibliothèque… »**.
3. Au premier clic, l'app demande l'URL du repo. Coller :
   ```
   https://raw.githubusercontent.com/astigmata/mysketchup-community-library/main/
   ```
4. Les composants apparaissent sous la section **« Bibliothèque communautaire »**
   du panel.

L'URL est mémorisée — les fois suivantes, un seul clic suffit. La sync vérifie
le sha256 de chaque composant et ne télécharge que ce qui a changé.

## Composants actuellement disponibles

| Catégorie | Nom | Taille | Description |
|-----------|-----|--------|-------------|
| Escalier | Escalier béton 2.20 m (cave/garage) | ~45 Ko | Escalier droit 12 marches, calculé Blondel |
| Béton armé | Chaînage horizontal 4 m | ~125 Ko | Béton armé 20×20×400 cm + ferraillage HA12/HA8 |
| Maçonnerie | Parpaing creux 50×20×20 | ~2 Ko | Format standard FR |

## Contribuer un nouveau composant

1. Crée le composant dans MySketchUp (sélection multi-faces → clic droit
   → **« Enregistrer comme composant… »**) — il apparaît dans
   `~/Documents/MySketchUp/library/`.

2. Copie-le dans le repo cloné :

   ```bash
   cp ~/Documents/MySketchUp/library/<nom>.mscomp \
       <chemin-clone>/mysketchup-community-library/components/
   ```

3. Régénère le manifest avec hashes :

   ```bash
   cd mysketchup-community-library
   python /chemin/vers/mysketchup/scripts/build_library_manifest.py
   ```

4. Commit + push :

   ```bash
   git add manifest.json components/<nom>.mscomp
   git commit -m "Ajout: <Description courte>"
   git push
   ```

## Structure du repo

```
mysketchup-community-library/
├── README.md
├── manifest.json          ← liste signée (sha256) — généré par script
└── components/
    ├── escalier-220-cave.mscomp
    ├── chainage-h-400.mscomp
    └── parpaing-50-20-20.mscomp
```

## Format `manifest.json`

```json
{
  "version": 1,
  "components": [
    {
      "name": "Escalier béton 2.20 m (cave/garage)",
      "category": "Escalier",
      "file": "components/escalier-220-cave.mscomp",
      "sha256": "<hex64>",
      "size": 44952,
      "description": "Escalier droit 12 marches, calculé Blondel",
      "author": "Astigmata"
    }
  ]
}
```

Le sha256 est vérifié côté app à chaque téléchargement (anti-MITM, anti-cache
CDN obsolète). Les entrées invalides (chemin avec `..`, hash mal formé, taille
négative) sont silencieusement filtrées.
