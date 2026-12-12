# Fontes Libres MS

Sélection personnelle de fontes open source pour font-selector.
Le dépôt ne contient pas de fichiers de fonte : `fontes.json` pointe vers le dépôt
GitHub google/fonts (URL absolues).

- `familles.txt` : la liste des familles Google Fonts, à modifier.
- `fonts/` : les fontes hors Google Fonts, un dossier par famille (nom du dossier = nom affiché).
  Organisation libre à l'intérieur ; une ligne « Famille ; classement » dans familles.txt pour les classer.
- `fontes.json` : généré, lu par font-selector.

Mettre à jour (connexion internet nécessaire) :

    python3 ../font-selector/outils/fontes-google.py

puis pousser sur GitHub (`coursweb/fontes-libres`, branche `main`).
L'adresse lue par font-selector est dans la constante `SOURCES_WEB` de `font-selector/index.html`.
