# Model domenowy sklepu ViralSquishy

Diagram pokazuje pojęciowy model danych. Tabele MySQL odwzorowano jako klasy encji. `Koszyk` i `PozycjaKoszyka` są przechowywane po stronie klienta w podpisanym ciasteczku z sesją jako zapasowym źródłem; nie są tabelami SQL.

```mermaid
classDiagram
    direction LR

    class Uzytkownik {
      +int id
      +string username
      +string email
      +string password
      +enum role
      +datetime created_at
    }

    class Kategoria {
      +int id
      +string name
      +string slug
      +int sort_order
    }

    class Produkt {
      +int id
      +int category_id
      +string name
      +string slug
      +string description
      +decimal price
      +int stock
      +string image
      +bool is_featured
      +bool is_active
    }

    class Koszyk {
      +string storage
      +getItems()
      +saveItems()
      +clear()
    }

    class PozycjaKoszyka {
      +int productId
      +string name
      +decimal price
      +int qty
    }

    class Zamowienie {
      +int id
      +int user_id
      +string name
      +string email
      +string phone
      +string address
      +string city
      +string postal_code
      +decimal total
      +enum status
      +datetime created_at
      +string payment_status
      +string payment_provider
      +string delivery_method
      +string parcel_locker
    }

    class PozycjaZamowienia {
      +int id
      +int order_id
      +int product_id
      +string name
      +decimal price
      +int qty
    }

    class Administrator {
      <<rola Uzytkownika>>
    }

    Uzytkownik "0..1" --> "0..*" Zamowienie : sklada
    Kategoria "0..1" --> "0..*" Produkt : grupuje
    Zamowienie "1" *-- "1..*" PozycjaZamowienia : zawiera
    Produkt "0..1" --> "0..*" PozycjaZamowienia : wskazuje produkt
    Koszyk "1" *-- "0..*" PozycjaKoszyka : zawiera
    Produkt "1" --> "0..*" PozycjaKoszyka : dodany jako
    Administrator --|> Uzytkownik
```

Relacje odpowiadają kluczom obcym z `install.sql`: usunięcie użytkownika pozostawia zamówienie bez `user_id`, usunięcie kategorii odłącza produkty, usunięcie zamówienia usuwa jego pozycje, a usunięcie produktu pozostawia pozycję zamówienia z pustym `product_id`. Klasa `Administrator` obrazuje rolę `admin` pola `users.role`; nie jest osobną tabelą.
