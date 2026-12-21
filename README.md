# Namo statyba

Asmeninio namo statybos ir įrengimo planavimo programos.

## Programos

- [Grindų eglutės optimizatorius](programos/grindys/ORIEN_grindu_optimizatorius.html) – ORIEN/NORA vinilo lentelių išdėstymas, kryptys, poslinkiai, pjūviai ir optimizavimas.
- [Vonios plytelių planuoklis](programos/vonia/Vonios_plyteliu_planavimo_programa.html) – keturių sienų išklotinės, orientacija, poslinkiai, nišos, maišytuvai ir tekstūros peržiūra.

- [ORIEN montavimo gidas](programos/montavimas/ORIEN_montavimo_gidas.html) – geometrijos perdavimas iš optimizatoriaus, starto lentelė, atskaitos koordinatės ir kontrolinės linijos, detalių eilė, pjūvių žymėjimas ir CSV.

## Naudojimas

Atsisiųsk HTML failą ir atidaryk naršyklėje. Programos veikia vietoje, be serverio ar papildomų bibliotekų. Projektus galima išsaugoti JSON. Grindų optimizatoriuje pasirink „Montavimo gidas“ – aktyvus projektas perduodamas į gidą naršyklėje; atskirai gidui galima įkelti išsaugotą ORIEN JSON. Perduodami duomenys neskelbiami repozitorijoje. Gido geometrijos branduolys sutampa su optimizatoriaus; keičiant geometrijos algoritmą būtina atnaujinti abu HTML failus.

## Tvarka

Kiekvienai programai skirtas atskiras katalogas po `programos/`. Atnaujinant naudoti esamą failą ir Git commit istoriją, o ne kurti dubliuotas failų versijas.
