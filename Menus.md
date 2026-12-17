# Menus

Start at `card/index.yml`. Match slot numbers, navigation targets and visibility to the [animal card](Card). Paths below are relative to `menus/`.

## card/genes.yml

```yaml
title: "@gui.card.tab.genes"
rows: 3
section: genes
data-item: PAPER
data-slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
buttons:
  18: {item: ARROW, title: "@gui.card.previous", action: previous}
  22: {item: BOOK, title: "@gui.card.back", action: "open:card/index"}
  26: {item: ARROW, title: "@gui.card.next", action: next}
```

## card/index.yml

```yaml
title: "@gui.card.title"
rows: 4
section: state
data-slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26]
buttons:
  27: {item: ARROW, title: "@gui.card.previous", action: previous}
  29: {item: SPYGLASS, title: "@gui.card.tab.genes", action: "open:card/genes"}
  30: {item: SADDLE, title: "@gui.card.tab.cosmetics", action: cosmetics}
  31: {item: OAK_SAPLING, title: "@gui.card.tab.pedigree", action: "open:card/pedigree"}
  32: {item: LEATHER, title: "@gui.card.tab.skins", action: "open:card/skins"}
  33: {item: WRITABLE_BOOK, title: "@gui.card.tab.journal", action: "open:card/journal"}
  35: {item: ARROW, title: "@gui.card.next", action: next}
```

## card/journal.yml

```yaml
title: "@gui.card.tab.journal"
rows: 3
section: journal
data-item: PAPER
data-slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
buttons:
  18: {item: ARROW, title: "@gui.card.previous", action: previous}
  22: {item: BOOK, title: "@gui.card.back", action: "open:card/index"}
  26: {item: ARROW, title: "@gui.card.next", action: next}
```

## card/pedigree.yml

```yaml
title: "@gui.card.tab.pedigree"
rows: 3
section: pedigree
data-item: MAP
data-slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
buttons:
  18: {item: ARROW, title: "@gui.card.previous", action: previous}
  22: {item: BOOK, title: "@gui.card.back", action: "open:card/index"}
  26: {item: ARROW, title: "@gui.card.next", action: next}
```

## card/skins.yml

```yaml
title: "@gui.card.tab.skins"
rows: 3
section: skins
data-item: LEATHER
data-slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
buttons:
  18: {item: ARROW, title: "@gui.card.previous", action: previous}
  22: {item: BOOK, title: "@gui.card.back", action: "open:card/index"}
  26: {item: ARROW, title: "@gui.card.next", action: next}
```

---

[← Presets](Presets) · [Home](Home) · [Worked Examples →](Worked-Examples)
