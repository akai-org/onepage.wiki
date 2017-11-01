Kod źródłowy: https://github.com/akai-org/onepage/blob/master/src/js/components/home.js

## Tworzenie komponentu
Nazwa komponentu: `home`

Selektor: `#home`

Dane:
* `title` - tytuł strony
* `subtitle` - podtytuł, umieszczony nad tytułem strony
* `description` - krótki opis strony
* `primaryButton` - główny przycisk Call to Action
    * `text` - tekst przycisku
    * `link` - link przycisku
* `secondaryButton` - pomocniczy przycisk Call to Action
    * `text` - tekst przycisku
    * `link` - link przycisku
* `scrollButton` - przycisk do przescrollowania do następnej sekcji
    * `text` - tekst przycisku
    * `link` - link przycisku (najlepiej selektor sekcji następnej)

## Przykładowy plik konfiguracyjny

    {
        "name": "home",
        "data": {
            "title": "Webstarter 2017",
            "subtitle": "Akai",
            "description": "Zbiór prelekcji wprowadzających w świat webdevelopmentu przygotowanych przez firmy IT we współpracy z Akademickim Kołem Aplikacji Internetowych.",
            "primaryButton": {
                "text": "Zarezerwuj miejsce",
                "link": "#"
            },
            "secondaryButton": {
                "text": "Kontakt",
                "link": "#"
            },
            "scrollButton": {
                "text": "Dowiedz się więcej",
                "link": "#"
            }
        }
    }

## Wygląd wygenerowanego komponentu

![Home](https://user-images.githubusercontent.com/17861616/32252256-e467e442-be94-11e7-9be6-41efe4f9f9b4.png)