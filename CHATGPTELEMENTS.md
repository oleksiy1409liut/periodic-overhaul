# Periodic Overhaul — Element Tracker

This file tracks chemical elements used or planned for the mod. Each element is listed once; ores, alloys, compounds, and intermediate materials do not count as separate elements.

## Progress

- **Implemented / represented in gameplay:** 41 / 118
- **Completion:** 34.7%
- **Not yet implemented / represented:** 77

## Element list

| Element | Symbol | Current representation / status |
|---|---:|---|
| Aluminium | Al | Item |
| Beryllium | Be | Item |
| Boron | B | Liquid |
| Calcium | Ca | Item |
| Cadmium | Cd | Item |
| Chromium | Cr | Item |
| Cobalt | Co | Item |
| Copper | Cu | Item |
| Chlorine | Cl | Liquid |
| Fluorine | F | Liquid |
| Germanium | Ge | Item |
| Gold | Au | Item |
| Iron | Fe | Item |
| Indium | In | Item |
| Lead | Pb | Item |
| Lithium | Li | Item |
| Magnesium | Mg | Item |
| Manganese | Mn | Item |
| Molybdenum | Mo | Item |
| Neodymium | Nd | Item |
| Nickel | Ni | Item |
| Phosphorus | P | Item |
| Rhenium | Re | Item |
| Silver | Ag | Item |
| Silicon | Si | Item |
| Sodium | Na | Item |
| Sulfur | S | Item |
| Tin | Sn | Item |
| Thorium | Th | Item |
| Titanium | Ti | Item |
| Tungsten | W | Item |
| Zinc | Zn | Item |
| Barium | Ba | Refined item |
| Hafnium | Hf | Refined item |
| Tantalum | Ta | Powder and rod items |
| Zirconium | Zr | Rod item |
| Niobium | Nb | Refined item |
| Vanadium | V | Rod item |
| Hydrogen | H | Vanilla hydrogen liquid |
| Nitrogen | N | Represented by nitric oxide (NO) |
| Oxygen | O | Air gas liquid |

## Recent additions detected

- **Niobium (Nb):** `content/items/refined/refined-niobium.hjson`.
- **Vanadium (V):** `content/items/refined/vanadium-rod.hjson`. Its source chain includes vanadiferous ore and vanadium residue.

## Counting rules

- An element counts when it is implemented or represented as a usable material in the mod, including an existing vanilla material the mod uses.
- Hydrogen counts through vanilla hydrogen; oxygen counts through the air gas liquid; nitrogen counts through nitric oxide (NO), even though nitric oxide is a compound rather than elemental nitrogen.
- Compounds, ores, alloys, and intermediates do not count as additional elements; a compound only represents an element when explicitly used as that element's gameplay material.
- Ore blocks and ore chunks are not counted as elements by themselves.
- Recheck this file against `content/items/` and `content/liquids/` whenever new elemental materials are added.
