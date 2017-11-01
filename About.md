Kod źródłowy: https://github.com/akai-org/onepage/blob/master/src/js/components/about.js

## Tworzenie komponentu
Nazwa komponentu: `about`

Selektor: `#about`

Dane:
* `title` - Główny tekst
* `subtitle` - podtytuł
* `text` - krótki opis wydarzenia
* `image` - Zdjęcie wydarzenia
    * `src` - tekst zdjęcia
    * `alt` - adres zdjęcia

## Przykładowy plik konfiguracyjny
```
{
    	"name": "about",
        "data": {
      	"title": "Z roku na rok rozwój technologiczny nabiera rozpędu",
        "subtitle": "O wydarzeniu",
        "text": [
          "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lectus massa, maximus in diam in, egestas commodo sapien. Etiam molestie ex eget est faucibus ornare. Aenean hendrerit gravida lorem vel commodo. Maecenas varius orci dui, a pellentesque justo rhoncus ut. Nullam eu velit ex. Donec vitae magna vel purus blandit fringilla non et mauris. Vestibulum placerat nulla quis blandit euismod. Phasellus ac neque blandit, molestie lectus sit amet, luctus enim.",
          "Curabitur dictum, metus eget auctor laoreet, tortor velit egestas mauris, ut tincidunt enim lorem a nibh. Vivamus et lacinia elit. Sed suscipit rutrum dolor a ultrices. Suspendisse id vestibulum felis, lacinia lacinia ante."
        ],
        "image": {
          "src": "http://placehold.it/350x350",
          "alt": "Photo"
        }
      }
    }
```

## Wygląd wygenerowanego komponentu

Do uzupełnienia