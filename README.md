# Clignoteur LED a base de NE555 (KiCad)

Mini-projet complet de conception electronique realise sous KiCad : saisie du schema (ERC valide), routage PCB double face avec plan de masse GND (DRC valide) et exports de fabrication.

## Rendu 3D
![Rendu 3D du PCB](docs/pcb_3d1.png)

## Caracteristiques
- **Alimentation :** 5 V DC via connecteur 2 broches (J1)
- **Oscillateur :** NE555P en mode astable (R1 = 10k, R2 = 100k, C1 = 10uF)
- **Sortie :** LED 5 mm avec resistance de limitation 330 ohms
- **PCB :** 2 couches avec plan de masse sur B.Cu

## Contenu du depot
- Fichiers sources KiCad (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`)
- `docs/` : schema PDF et rendus 3D PNG
- `production/` : fichiers Gerber (`.gbr`), percage (`.drl`) et BOM (`bom.csv`)
