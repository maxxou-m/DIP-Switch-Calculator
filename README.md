> [!TIP]
> **Version en ligne :** [**▶ Ouvrir le calculateur DMX**](https://maxxou-m.github.io/DIP-Switch-Calculator/)
>
> > **Version sur Microsoft Store :** [**▶ Microsoft Store**]([https://maxxou-m.github.io/DIP-Switch-Calculator/](https://apps.microsoft.com/detail/9NZ46BDLXK4B?hl=fr-fr&gl=FR&ocid=pdpshare))

# DMX DIP Switch Calculator

Calculateur interactif d'adresses **DMX512** (`1` à `511`) vers réglette **DIP Switch 9 positions** (`1` à `256`), conçu avec une interface inspirée du matériel rack de studio et de scène.

---

## Fonctionnalités

- **Conversion bidirectionnelle instantanée :**
  - Saisie directe d'une adresse DMX (`1` à `511`), ajustement rapide par pas (`−1` / `+1`) ou remise à zéro (`Reset` à `1`).
  - Manipulation directe des **9 interrupteurs** (clic souris ou clavier via `Espace` / `Entrée`) avec calcul automatique de l'adresse correspondante et blocage du mode tout-OFF.
- **Indicateurs visuels :** Témoins LED verts individuels sous chaque switch actif et repère lumineux `ON`.
- **3 thèmes de boîtier :** Finitions interchangeables à la volée (**Noir mat**, **Rouge scène**, **Bleu studio**).
- **Autonome & multi-support :**
  - **Version Web :** Fichier HTML unique sans dépendance externe, utilisable hors ligne ou via GitHub Pages.
  - **Version Desktop (NeutralinoJS) :** Détection automatique de l'environnement NeutralinoJS activant une fenêtre sans bordure ajustée au boîtier, avec barre supérieure déplaçable et contrôles de fenêtre intégrés.

---

## Correspondance des 9 switchs

| Switch | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Valeur binaire** | `1` | `2` | `4` | `8` | `16` | `32` | `64` | `128` | `256` |

> **Exemple :** Pour l'adresse DMX **13**, activez les switchs **1** (`1`), **3** (`4`) et **4** (`8`) → `1 + 4 + 8 = 13`.

---

## Utilisation

- **En ligne :** Ouvrez directement le calculateur sur [maxxou-m.github.io/DIP-Switch-Calculator](https://maxxou-m.github.io/DIP-Switch-Calculator/).
- **En local :** Téléchargez `index.html` et ouvrez-le dans n'importe quel navigateur moderne.
- **Sur Windows :** Disponible également sur le **Microsoft Store** sous le nom d'éditeur **maxxou**.

---

## Soutenir le projet

Si cet outil vous est utile en prestation ou en studio : [linktr.ee/maxxou.m](https://linktr.ee/maxxou.m)

---

## Licence

Distribué sous licence **MIT**. Voir le fichier `LICENSE` pour plus d'informations.  
Copyright (c) 2026 **maxxou** (`maxxou-m`)
