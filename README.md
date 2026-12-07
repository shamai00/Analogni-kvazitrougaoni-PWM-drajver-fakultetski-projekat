### Kvazitrougaoni PWM drajver sa dva NE555 tajmera

Fakultetski projekat, izradjen u okviru predmeta **Prakticna elektronika** (odbranjen 24. 9. 2024). na Fakultetu Tehnickih Nauka, Novi Sad


## Zadatak

> Generisati PWM signal promjenljivog faktora ispune po kvazitrougaonom zakonu podesive ucestanosti kojim se kontrolise sijalica, pomocu dva 555 tajmera.

Prvobitna ideja bila je promjena faktora ispune po sinusnom zakonu. Nakon konsultacija sa mentorom odabran je **kvazitrougaoni** modulisuci signal, jer je tehnoloski znatno jednostavniji, a efekat „disanja“ svjetla ostaje isti.


## Stampana ploca

Ploča je jednoslojna (bakar na donjoj strani) i ima dvije zicne veze (J1 i J2) na gornjoj strani. Izradjena je metodom UV osvjetljavanja. Dizajn je uradjen u programu Altium Designer.

## Struktura repozitorijuma

```
.
├── README.md
├── projektna_dokumentacija.pdf     # kompletna dokumentacija projekta
├── hardware/
│   ├── gerbers/
│   ├── images/
│   │   ├── PCB.pdf
│   │   └── silk.pdf
│   └── bom.xlsx   
└── simulation/     # LTspice seme (.asc) i biblioteke (.lib, .asy)

```

## Primjedbe i poznata ogranicenja

Primjedbe nakon odbrane projekta:

1. **Simbol komparatora.** Za komparator je trebalo koristiti standardni simbol (trougao), a ne pravougaonik, jer je sema u ovom obliku slabije citljiva.
2. **Zajednicka masa.** *Common ground* nije potreban u ovoj aplikaciji.
3. **Literatura.** U tekstu dokumentacije nisu pomenuti svi izvori koji su navedeni u spisku literature.


## Autori

- Aleksandar Cvijetić
- Olivera Ružić

**Mentor:** dr Kalman Babković

Predmet: Praktična elektronika · 2024.
