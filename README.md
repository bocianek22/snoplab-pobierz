# SNOPLAB: pliki do pobrania

Wydania programów **ChannelScout** (fixtury) i **RigCue** (sceny) do QLC+ 5. To repozytorium zawiera tylko pliki wydań (`.exe`) i ich sumy SHA-256. Nie ma tu kodu.

Pobieraj ze strony: https://snoplab-web.vercel.app/pobierz/ (tam są też wymagania i instrukcja).

## Sprawdzenie sumy SHA-256

W PowerShellu, w folderze z plikiem:

```
Get-FileHash .\nazwa-pliku.exe -Algorithm SHA256
```

Wynik musi być taki sam jak suma podana przy wydaniu. Jeśli się różni, nie uruchamiaj pliku.

## Oznaczenia wydań

- `fixtury-vX.Y.Z`: ChannelScout
- `sceny-vX.Y.Z`: RigCue

Programy są niezależnymi narzędziami i nie mają związku z projektem QLC+.
