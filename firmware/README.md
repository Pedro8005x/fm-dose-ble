# FormicDose – kiadott szoftverek

A weboldal „Szoftverfrissítés” kártyája ebből a mappából tölti le a legújabb szoftvert.

Új kiadás:
1. Arduino IDE: *Sketch → Export Compiled Binary*. A sketch mappájában a `build/…/FormicDose_v4.ino.bin` a feltöltendő fájl
   (nem a `.merged.bin` és nem a `.bootloader.bin`).
2. Töltsd fel ide pl. `FormicDose_3.0.1.bin` néven.
3. Írd át a `version.json`-t:

```json
{
  "version": "3.0.1",
  "file": "FormicDose_3.0.1.bin",
  "notes": "Rövid leírás a változásokról",
  "sha256": ""
}
```

A `version` egyezzen a firmware `FD_VERSION` értékével. A `sha256` elhagyható (üres); ha meg van adva, a weboldal letöltés után ellenőrzi.
A régi .bin fájlok maradhatnak, a weboldal mindig a `version.json`-ban megadottat kínálja.
