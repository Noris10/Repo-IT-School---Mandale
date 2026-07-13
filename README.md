# Repo IT School - Mandale

Repository personal folosit pentru teme, exerciții și proiecte realizate în cadrul cursului IT School.

## Cum se realizează o mandala

O mandala este un desen geometric circular, construit prin repetarea unor modele în jurul unui punct central. Mai jos sunt câțiva pași generali și exemple de tehnici.

### Pași generali

1. **Punctul central** - marchează centrul foii/canvas-ului; totul se construiește pornind de aici.
2. **Cercuri concentrice** - desenează cu compasul (sau programatic) mai multe cercuri de raze diferite, ca ghidaje.
3. **Împărțirea în sectoare** - împarte cercul în 8, 12 sau 16 sectoare egale, folosind linii care trec prin centru (unghiuri egale, ex. 360°/12 = 30°).
4. **Model de bază** - desenează un motiv simplu (petală, triunghi, punct, linie curbă) într-un singur sector.
5. **Repetiție prin rotație** - copiază/rotește motivul de bază în jurul centrului pentru fiecare sector, obținând simetrie radială.
6. **Straturi succesive** - adaugă modele noi pe fiecare cerc concentric, de la centru spre exterior, variind complexitatea.
7. **Finisare** - contur, umbrire sau colorare, respectând simetria.

### Exemplu manual (hârtie + compas)

- Trasează un cerc cu compasul.
- Marchează 12 puncte egal distanțate pe cerc (folosind un raportor, la fiecare 30°).
- Unește punctele opuse prin linii care trec prin centru.
- În fiecare "felie" desenează aceeași formă (ex. o petală sau un romb).
- Colorează simetric, folosind aceleași culori în poziții opuse.

### Exemplu programatic (pseudocod)

```
centru = (x0, y0)
raza = 100
numar_sectoare = 12
unghi = 360 / numar_sectoare

pentru i de la 0 la numar_sectoare:
    unghi_curent = i * unghi
    deseneaza_motiv(centru, raza, unghi_curent)
```

Ideea cheie este **simetria radială**: un singur motiv desenat o dată și repetat prin rotație în jurul centrului, eventual pe mai multe straturi (cercuri concentrice) cu raze și modele diferite.
