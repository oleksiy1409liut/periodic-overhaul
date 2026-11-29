# Periodic Overhaul — Element Tracker

This file tracks chemical elements used or planned for the mod. Each element is listed once; ores, alloys, compounds, and intermediate materials do not count as separate elements.

## Progress

- **Implemented as standalone elemental materials:** 38 / 118
- **Completion:** 32.2%
- **Not yet implemented as standalone elemental materials:** 80
- Hydrogen (H), Nitrogen (N), and Oxygen (O) remain tracked as requested, even though standalone elemental forms have not yet been found.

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
| Niobium | Nb | Refined item (file currently labels its symbol as “Mb”; chemical symbol corrected here) |
| Vanadium | V | Rod item |
| Hydrogen | H | Tracked by request; no standalone elemental material found yet |
| Nitrogen | N | Tracked by request; no standalone elemental material found yet |
| Oxygen | O | Tracked by request; no standalone elemental material found yet |

## Recent additions detected

- **Niobium (Nb):** `content/items/refined/refined-niobium.hjson`. The file's display name says Niobium, but its name field currently uses the incorrect symbol “Mb”; the correct chemical symbol is **Nb**.
- **Vanadium (V):** `content/items/refined/vanadium-rod.hjson`. Its source chain includes vanadiferous ore and vanadium residue.

## Counting rules

- Only standalone elemental materials count toward the **38 implemented** total.
- Hydrogen, nitrogen, and oxygen are included in the tracker, but are not counted as implemented until standalone elemental forms are added.
- Air, water, acids, oxides, salts, ores, and other compounds or mixtures do not count as standalone elemental forms.
- Ore blocks and ore chunks are not counted as elements by themselves.
- Recheck this file against `content/items/` and `content/liquids/` whenever new elemental materials are added.
