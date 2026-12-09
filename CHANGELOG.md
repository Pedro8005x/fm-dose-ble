# FormicDose – változásnapló

## Kompatibilitás

A weboldal (vezérlőoldal) jelenlegi verziója: **W1.2** (2026-12-09).

| Weboldal | Teljesen kompatibilis firmware | Megjegyzés |
| --- | --- | --- |
| W1.2 | 3.0.0 – 3.1.0 | Készenlét beállítása: 3.1.0-tól. Sorozatszám beírása: 3.0.2-től. 3.0.0 előtti (prototípus) szoftver nem frissíthető Bluetooth-on, csak USB-n |
| W1.1 | 3.0.0 – 3.0.2 | Sorozatszám beírása: 3.0.2-től. 3.0.0 előtti (prototípus) szoftver nem frissíthető Bluetooth-on, csak USB-n |
| W1.0 | 3.0.0 – 3.0.1 | 3.0.0 előtti (prototípus) szoftver nem frissíthető Bluetooth-on, csak USB-n |

Ha a készüléken ezen a tartományon kívüli verzió fut, a weboldal figyelmeztet; egyes funkciók ilyenkor nem biztos, hogy működnek.

Verziószám: **3.F.J** – 3 = hardver, F = nagyobb funkcióbővítés, J = kisebb bővítés / hibajavítás.

## Firmware

### 3.1.0 – 2026-12-09
- Készenlét (Eszköz beállítás, a Képernyő kikapcsolás után): 0 = ki, 1–60 perc, alapból 3 perc. Ha nem fut program, nincs Bluetooth-kapcsolat és ennyi ideig nem nyúltak a készülékhez, magától kikapcsol.
- Kikapcsolt állapot: mélyalvás – a Bluetooth és a processzor leáll, az óra tovább számol; a * gomb rövid megnyomása bekapcsolja.

### 3.0.2 – 2026-12-09
- Sorozatszám: 8 alfanumerikus karakter (A–Z, 0–9), a weboldalról egyszer írható be, utána csak olvasható. Az Állapot menü végén látszik (Sorozatszám), a gyári alaphelyzet nem törli.

### 3.0.1 – 2026-12-09
- Bluetooth párosítás: ha egy telefon párosítást kér (pl. a weboldalról), a készülék a „Bluetooth párosítás” menüpont megnyitása nélkül is feldobja a jóváhagyó képernyőt a 6 jegyű kóddal (# = OK, * = elutasítás). Frissítés, kalibrálás és kézi adagolás közben automatikusan elutasítja.
- Állapot menü: új sorok a végén – Szoftver (verziószám) és Fordítva (a fordítás dátuma és ideje).

### 3.0.0 – 2026-12-09
Első kiadás a megrendelő tesztpéldányához.
- Menürendszer 4 nyelven (magyar, angol, német, francia), kicsi és nagy szövegméret.
- 9 program (gyári: Normál, Utókezelés, Egynapos): napok száma, napi adagszám, napi mennyiség; indítás 60 s visszaszámlálással, futó program nézet, megszakadt program folytatása vagy elvetése.
- Motor kalibrálás (5 ml) és kézi adagolás.
- Hőmérséklet-kompenzáció: abszolút alsó határ és legfeljebb 24 pontos táblázat (a weboldalról állítható).
- Bluetooth: numerikus összehasonlításos párosítás, legfeljebb 4 telefon, vezérlés a weboldalról.
- Szoftverfrissítés Bluetooth-on a weboldalról, jóváhagyás a készülék kijelzőjén.

## Weboldal

### W1.2 – 2026-12-09
- Eszköz beállítások: Készenlét (perc, 0 = ki). Csak azok a mezők látszanak, amelyeket a készülék szoftvere ismer.

### W1.1 – 2026-12-09
- Eszköz beállítások: sorozatszám megjelenítése és egyszeri beírása (megerősítés után).

### W1.0 – 2026-12-09
- Szoftverfrissítés kártya: a készülék és a legújabb elérhető verzió, frissítés vagy újratelepítés, saját .bin fájl, folyamatjelző.
- Változásnapló és kompatibilitási tartomány megjelenítése; figyelmeztetés nem támogatott firmware esetén.
