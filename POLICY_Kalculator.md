# Szeszfok Kalkulátor — Adatvédelmi tájékoztató

Utolsó frissítés: 2026. 09. 08.
Csomagnév: `hu.palinka.palinka_kalkulator`

## Áttekintés

| | |
|---|---|
| Személyes adat gyűjtése | **Nincs** |
| Fiók vagy regisztráció | **Nincs** |
| Reklám | **Nincs** |
| Analitika / követés | **Nincs** |
| Adat megosztása harmadik féllel | **Nincs** |
| Hálózati kapcsolat | 1 db — betűtípus-letöltés |

## Mit tárol az alkalmazás

A Szeszfok Kalkulátor a legutóbb megadott négy értéket — hőmérséklet,
mért szeszfok, kívánt szeszfok, mért mennyiség — a készüléked helyi
tárolójában (`shared_preferences`) menti el, hogy legközelebb ne
kelljen újra beírnod őket.

Ez az adat **soha nem hagyja el a készülékedet**: nem kerül szerverre,
nem kapcsolódik hozzád mint személyhez, és az alkalmazás fejlesztője
sem fér hozzá.

## Külső szolgáltatás: Google Fonts

Első induláskor az alkalmazás betűtípus-fájlokat tölt le a Google
Fonts szolgáltatásból, majd ezeket a készüléken gyorsítótárazza — ezt
követően hálózat nélkül is működik. Ez a letöltés a Google szervereivel
folytatott technikai kapcsolat (az eszköz IP-címe eljut a kéréssel), de
az alkalmazás maga ebből semmilyen adatot nem kap vissza, nem naplóz és
nem használ fel. A Google adatkezelési gyakorlatáról a
[policies.google.com/privacy](https://policies.google.com/privacy)
oldalon tájékozódhatsz.

## Mit nem csinál az alkalmazás

- Nem kér és nem tárol nevet, e-mail címet, telefonszámot vagy
  bármilyen azonosítót.
- Nem fér hozzá a helyzetadatokhoz, a kamerához, a mikrofonhoz vagy a
  névjegyzékhez.
- Nem tartalmaz hirdetést és hirdetési azonosítót.
- Nem tartalmaz analitikai vagy összeomlás-jelentő (crash reporting)
  kódot.
- Nem ad el és nem oszt meg adatot harmadik féllel.

## Adattörlés

A helyben tárolt négy érték az alkalmazás adatainak törlésével
(Beállítások → Alkalmazások → Szeszfok Kalkulátor → Tárhely → Adatok
törlése) vagy az alkalmazás eltávolításával azonnal és teljesen
törlődik.

## Gyermekek adatai

Az alkalmazás nem gyűjt adatot senkitől, így gyermekek adatait sem —
függetlenül attól, hogy ki használja a programot.

## Változások

Ha a jövőben megváltozna, hogy az alkalmazás milyen adatot kezel, ezt a
tájékoztatót frissítjük, és a tetején látható dátumot is aktualizáljuk.

## Kapcsolat

Kérdés esetén: `ide-kerül-a-kapcsolattartási-email@pelda.hu`

---

## English summary

Szeszfok Kalkulátor (package `hu.palinka.palinka_kalkulator`) is an
offline alcohol-strength correction and dilution calculator. It
collects **no personal data**, requires no account, and contains no
ads, analytics, or crash-reporting SDKs. The four input values you
type (temperature, measured strength, target strength, volume) are
saved only in local on-device storage (`shared_preferences`) so you
don't have to re-enter them — this data never leaves your device. The
app's one network request is a one-time font download from Google
Fonts on first launch, cached locally afterwards. Uninstalling the app
or clearing its storage removes all locally saved values.

Contact: `ide-kerül-a-kapcsolattartási-email@pelda.hu`
