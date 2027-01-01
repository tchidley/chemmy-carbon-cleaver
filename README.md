# Chemmy Carbon Cleaver

Interactive chemistry game: blast a tumbling cyclopropane with a ray gun, break a specific C-C bond by homolytic or heterolytic cleavage, and read the RDKit canonical SMILES of the fragment you formed.

**Shoot the bond. Break the molecule. Read the SMILES.**

🎮 **Play it live:** https://tchidley.github.io/chemmy-carbon-cleaver/

## How to play

- A molecule spawns at the top of the playing grid and slowly tumbles as it falls.
- Click the playing grid to fire the ray gun.
- Shots alternate: **red bullet = homolytic cleavage**, **blue bullet = heterolytic cleavage**.
- The region of the molecule the bullet hits determines which bond breaks: 2-3, 1-3, or 1-2.
- A heterolytic hit forms either the hetero or hetero-reverse arrangement.
- Fragment it before it hits the bottom, or lose a heart. You have 3 hearts.
- Lose all 3 hearts and the game is over. Press **Reset** to play again.
- The RDKit canonical SMILES readout stays blank until a fragment forms, then shows that fragment only.

## The chemistry

<img src="images/numbered-cyclopropane.png" alt="Numbered cyclopropane" width="260" align="right">

Starting material: **1-(2-methylcyclopropyl)ethan-1-one** (preferred IUPAC name, PIN)

`CC(=O)C1CC1C`

The numbered cyclopropane shows the bond numbering used throughout the game: carbon **1** carries the acetyl group, carbon **2** carries the Me group, and carbon **3** is the CH2. The **1-2** bond is the bottom bond, **2-3** is the left bond, and **1-3** is the right bond. Each fragment name tells you which of these bonds was cleaved.

- **Homolytic cleavage** - the bonding pair splits evenly, forming a diradical.
- **Heterolytic cleavage** - both electrons go to one carbon, forming a carbocation / carbanion pair (a zwitterion). The hetero and hetero-reverse directions differ in stability.

## Fragmentation library

| File | RDKit canonical SMILES |
|---|---|
| `images/1-2-homo.png` | `CC(=O)[CH]C[CH]C` |
| `images/1-2-hetero.png` | `CC(=O)[CH+]C[CH-]C` |
| `images/1-2-hetero-reverse.png` | `C[CH+]C[CH-]C(C)=O` |
| `images/2-3-homo.png` | `[CH2]C([CH]C)C(C)=O` |
| `images/2-3-hetero.png` | `[CH2+]C([C-]C)C(C)=O` |
| `images/2-3-hetero-reverse.png` | `[CH2-]C([C+]C)C(C)=O` |
| `images/1-3-homo.png` | `[CH2]C(C)[CH]C(C)=O` |
| `images/1-3-hetero.png` | `[CH2-]C(C)[CH+]C(C)=O` |
| `images/1-3-hetero-reverse.png` | `[CH2+]C(C)[CH-]C(C)=O` |

## Repository structure

```text
chemmy-carbon-cleaver/
  index.html
  README.md
  images/
    starting-cyclopropane.png
    chemmy-ray-gun.png
    bullets.png
    1-2-homo.png
    1-2-hetero.png
    1-2-hetero-reverse.png
    2-3-homo.png
    2-3-hetero.png
    2-3-hetero-reverse.png
    1-3-homo.png
    1-3-hetero.png
    1-3-hetero-reverse.png
```

## Run it

Open `index.html` in a browser, or enable GitHub Pages:
Settings > Pages > Deploy from a branch > `main` / `(root)`.

## Built with

HTML, CSS, JavaScript, RDKit canonical SMILES.
