# KiCAD-design-blocks
Design blocks for your basic KiCAD needs. The aim for them is to be useful, versatile, universal, standardized, FOSS and leverage the new features in KiCAD.  

Here are the things that my blocks should be:
- Modular
- Easy to implement
- "Standardized"
- Manufacturer and LCSC part number

## Desing blocks

## USB-C
<img width="1434" height="900" alt="image" src="https://github.com/user-attachments/assets/ec44285d-3878-49f2-a0a4-9aba22e1eb1a" />

## Cool Icon pack
so your PCB can glow with cute icons and symbols.  

## Instalation

Design blocks require **KiCad 9.0 or newer**.

### 1. Download the repository

```bash
git clone https://github.com/Tomas-Kuchta-FPV/KiCAD-design-blocks.git
```

Or download the ZIP from GitHub releases and extract it.

### 2. Add the library to KiCad

1. Open KiCad and go to **Preferences → Manage Design Block Libraries**.
2. Choose the **Global Libraries** tab (available in all projects) or **Project Specific Libraries** tab (this project only).
3. Click the **folder icon** (Add existing library) and select the `Thomases.kicad_blocks` folder.
4. Click **OK**.

### 3. Use the blocks

In the Schematic Editor, open **Place → Add Design Block**, pick a block from the `Thomases` library, and place it on your sheet.

### Tips

- Pull updates with `git pull` inside the cloned folder.
- Keep the cloned folder in a permanent location, since KiCad references it by path.
- more here https://forum.kicad.info/t/pcb-design-block-usage/64686  
