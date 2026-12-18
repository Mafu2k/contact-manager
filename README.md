# Menedżer Kontaktów

Książka adresowa w czystym JavaScripcie, bez frameworka. Kontakty pobiera z testowego API
[DummyJSON](https://dummyjson.com/docs/users), a na liście można je wyszukiwać, sortować,
dodawać, edytować i usuwać. DummyJSON tylko symuluje zapis, więc zmiany nie są zapisywane na serwerze.
Po odświeżeniu strony lista wraca do stanu z API.

W `localStorage` aplikacja zapisuje:

- ulubione i ostatnio oglądane kontakty,
- wybrane sortowanie,
- szkic niedokończonego formularza,
- kopię listy kontaktów, dzięki której lista jest dostępna także wtedy, gdy API nie odpowiada.

## Uruchomienie

```bash
npm install
npm start        # serwer deweloperski webpacka
npm run build    # wersja produkcyjna w dist/
```

## Kod

- `js/main.js` podpina zdarzenia i steruje przepływem,
- `js/api.js` to warstwa nad `fetch` do komunikacji z DummyJSON,
- `js/ui.js` renderuje listę oraz obsługuje filtrowanie, sortowanie i modal,
- `js/storage.js` zawiera wszystko, co dotyczy `localStorage`.

## Licencja

MIT
