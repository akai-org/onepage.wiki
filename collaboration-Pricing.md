Kod źródłowy: https://github.com/akai-org/onepage/blob/master/src/js/components/collaborationPricing.js

## Tworzenie komponentu
Nazwa komponentu: `collaborationPricing`

Selektor: `#collaboration`

Dane:
* `title` - tytuł sekcji wyświetlony na na samej górze
* `text` - krótka zajawka wyświetlana pod tytułem
* `collaboration` - obiekt opisujący wszystkie warunki współpracy (atrybuty opisane poniżej)
    * `benefits` - obiekt opisujący profity dla firm
        * `name` - nazwa listy benefitów
        * `categories` - lista wszystkich benefitów dla firm (stringi)
        * `plans` - lista pakietów współpracy (w zależności od ceny)
            * `name` - nazwa pakietu
            * `price` - cena pakietu
            * `period` - jednostka czasu, której dotyczy cena (np. semestr)
            * `benefits` - lista benefitów danego pakietu (lista o tej samej długości, co 'categories'!!!). Zawiera w zależności od odpowiadającemu jej wartości w liście `categories` wartość boolean, lub wartość typu string.
    * `additional` - obiekt z informacjami dodatkowymi pod tabelką (drobna czcionka)
        * `title` - tytuł informacji dodatkowej (pogrubiony tekst)
        * `text` - treść informacji dodatkowej
    * `cta` - call to action - przycisk zachęcający do współpracy
        * `text` - tekst wewnątrz przycisku
        * `link` - url, do którego przenosi przycisk cta

## Przykładowy plik konfiguracyjny

    "name": "collaborationPricing",
      "data": {
        "title": "Chcesz promować swoją firmę?",
        "text": "W grupie można osiągnąć więcej. Zapoznaj się z ofertą skierowaną do firm zajmujących się developmentem dla web oraz mobile.",
        "collaboration": {
          "benefits": {
            "name": "Co dostajesz?",
            "categories": [
              "Logo na stronie",
              "Dostęp do grupy AKAI Praca",
              "Możliwość wystawienia materiałów promocyjnych na eventach (rollup, ulotki)",
              "Logo na grafikach eventów",
              "Logo na stronie promującej event",
              "Udostępnianie postów z wydarzeniami i ofertami pracy na Fanpage FB"
            ]
          },
          "plans": [
            {
              "name": "Bronze",
              "price": "200 zł",
              "period": "semestr",
              "benefits": [
                "Logo w sekcji brązowej",
                true,
                false,
                false,
                false,
                false
              ]
            },
            {
              "name": "Silver",
              "price": "500 zł",
              "period": "semestr",
              "benefits": [
                "Logo w sekcji srebrnej",
                true,
                true,
                true,
                true,
                false
              ]
            },
            {
              "name": "Gold",
              "price": "1000 zł",
              "period": "semestr",
              "benefits": [
                "Logo w sekcji złotej",
                true,
                true,
                true,
                true,
                true
              ]
            }
          ]
        },
        "additional": {
          "title": "Nota",
          "text": "Możesz także skorzystać z bezpłatnego pakietu Copper, w którym zapewniamy umieszczenie logo na stronie wydarzenia i na Fanpage w postach promujących wydarzenie, w którym sponsor bierze udział oraz Wspieranie darmowych niekomercyjnych eventów skierowanych do społeczności."
        },
        "cta": "Wybrałeś pakiet współpracy?",
        "contactButton": {
          "text": "Skontaktuj się z nami",
          "link": "#"
        }
      }
    }

## Wygląd wygenerowanego komponentu

todo

