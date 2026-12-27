# Mordgåtor online

Mordgåtor som löses tillsammans i mobilen eller datorn. Spelarna antecknar på papper.

https://sweviktor95.github.io/Mordg-tor-Online/

## Innehåll

- `index.html`: hela sidan (startsida, val av version, dokument, kodlås, ledtrådar och svar)
- `fall/lista.js`: alla fall som visas på startsidan
- `fall/<id>.js`: ett fall per fil
- `utskrift/<id>.pdf`: fallet för utskrift, där varje dokument börjar på ett eget papper
- `ikon/` och `manifest.webmanifest`: ikonen på hemskärmen
- `bilder/<id>/`: foton till fallet, skapade med AI

Sidan är statisk och behöver inget byggsteg. Utskriftsversionen ligger färdig som PDF.

Låst material är krypterat med koden från spelet. Ledtrådar och lösningar är bara kodade i base64, så den som letar i koden kan läsa dem.
