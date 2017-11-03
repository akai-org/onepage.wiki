Kod źródłowy: https://github.com/akai-org/onepage/blob/master/src/js/components/events.js

## Tworzenie komponentu
Nazwa komponentu: `events`

Selektor: `#events`

Dane:
* `events` - tablica obiektów, które opisują pojedynczą prelekcję. Każdy obiekt zawiera poniższe atrybuty:
    * `title` - tytuł prelekcji
    * `time` - godzina prelekcji
    * `author` - imię, nazwisko i nazwa firmy prelegenta
    * `aboutAuthor` - krótkie przedstawienie prelegenta
    * `information` - tablica stringów (każdy string to zagadnienie poruszone na prelekcji)
    * `image` - zdjęcie prowadzącego
        * `src` - ścieżka do obrazka
        * `alt` - tekst alternatywny


## Przykładowy plik konfiguracyjny

    {
      "name": "events",
      "data": {
      "events": [
          {
            "title": "Web Development, based on Paymentwall experience and business perspective",
            "time": "17:30",
            "author": "Ivan Kovalyov, Paymentwall",
            "aboutAuthor": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras mi tellus, mattis sed faucibus sit amet, euismod in urna. Nulla id felis mollis, condimentum lectus vel, pulvinar libero. Quisque dictum id felis a egestas. Praesent risus mi, feugiat vel dictum nec, maximus vitae risus. Aenean et arcu lectus. Etiam eros orci, semper a convallis et, posuere non ex. Quisque tortor enim, cursus at elit et, pulvinar bibendum mi. Praesent tempor molestie turpis, in porta velit sodales lobortis.",
            "information": [
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce",
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce",
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce"
            ],
            "image": {
              "src": "http://placehold.it/350x350",
              "alt": "Photo"
            }
          },
          {
            "title": "Web Development, based on Paymentwall experience and business perspective",
            "time": "17:30",
            "author": "Ivan Kovalyov, Paymentwall",
            "aboutAuthor": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras mi tellus, mattis sed faucibus sit amet, euismod in urna. Nulla id felis mollis, condimentum lectus vel, pulvinar libero. Quisque dictum id felis a egestas. Praesent risus mi, feugiat vel dictum nec, maximus vitae risus. Aenean et arcu lectus. Etiam eros orci, semper a convallis et, posuere non ex. Quisque tortor enim, cursus at elit et, pulvinar bibendum mi. Praesent tempor molestie turpis, in porta velit sodales lobortis.",
            "information": [
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce",
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce",
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce"
            ],
            "image": {
              "src": "http://placehold.it/350x350",
              "alt": "Photo"
            }
          },
          {
            "title": "Web Development, based on Paymentwall experience and business perspective",
            "time": "17:30",
            "author": "Ivan Kovalyov, Paymentwall",
            "aboutAuthor": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras mi tellus, mattis sed faucibus sit amet, euismod in urna. Nulla id felis mollis, condimentum lectus vel, pulvinar libero. Quisque dictum id felis a egestas. Praesent risus mi, feugiat vel dictum nec, maximus vitae risus. Aenean et arcu lectus. Etiam eros orci, semper a convallis et, posuere non ex. Quisque tortor enim, cursus at elit et, pulvinar bibendum mi. Praesent tempor molestie turpis, in porta velit sodales lobortis.",
            "information": [
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce",
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce",
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce"
            ],
            "image": {
              "src": "http://placehold.it/350x350",
              "alt": "Photo"
            }
          },
          {
            "title": "Web Development, based on Paymentwall experience and business perspective",
            "time": "17:30",
            "author": "Ivan Kovalyov, Paymentwall",
            "aboutAuthor": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras mi tellus, mattis sed faucibus sit amet, euismod in urna. Nulla id felis mollis, condimentum lectus vel, pulvinar libero. Quisque dictum id felis a egestas. Praesent risus mi, feugiat vel dictum nec, maximus vitae risus. Aenean et arcu lectus. Etiam eros orci, semper a convallis et, posuere non ex. Quisque tortor enim, cursus at elit et, pulvinar bibendum mi. Praesent tempor molestie turpis, in porta velit sodales lobortis.",
            "information": [
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce",
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce",
              "Jak szybko dostarczać informacje w każdym miejscu w Polsce"
            ],
            "image": {
              "src": "http://placehold.it/350x350",
              "alt": "Photo"
            }
          }
        ]
      }
    }


## Wygląd wygenerowanego komponentu

todo

