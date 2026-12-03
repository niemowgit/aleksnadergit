![Schemat relacji tabel bazy danych ViralSquishy](./diagram-bazy-danych.png)

# Diagram bazy danych ViralSquishy

Diagram oparty na definicjach tabel i kluczy obcych z `install.sql`.

```mermaid
erDiagram
    USERS {
        INT id PK
        VARCHAR username
        VARCHAR email UK
        VARCHAR password
        ENUM role
        DATETIME created_at
    }

    CATEGORIES {
        INT id PK
        VARCHAR name
        VARCHAR slug UK
        TINYINT sort_order
    }

    PRODUCTS {
        INT id PK
        INT category_id FK "nullable"
        VARCHAR name
        VARCHAR slug UK
        TEXT description
        DECIMAL price
        INT stock
        VARCHAR image
        VARCHAR image2
        VARCHAR image3
        VARCHAR image4
        BOOLEAN is_featured
        BOOLEAN is_active
        DATETIME created_at
    }

    ORDERS {
        INT id PK
        INT user_id FK "nullable"
        VARCHAR name
        VARCHAR email
        VARCHAR phone
        VARCHAR address
        VARCHAR city
        VARCHAR postal_code
        DECIMAL total
        ENUM status
        TEXT notes
        DATETIME created_at
    }

    ORDER_ITEMS {
        INT id PK
        INT order_id FK
        INT product_id FK "nullable"
        VARCHAR name "product name snapshot"
        DECIMAL price "price snapshot"
        INT qty
    }

    CATEGORIES o|--o{ PRODUCTS : "kategoria produktów"
    USERS o|--o{ ORDERS : "klient składa zamówienia"
    ORDERS ||--o{ ORDER_ITEMS : "zawiera pozycje"
    PRODUCTS o|--o{ ORDER_ITEMS : "produkt w pozycji"
```

## Zasady relacji

- Usunięcie kategorii ustawia `products.category_id` na `NULL`.
- Usunięcie użytkownika ustawia `orders.user_id` na `NULL`; zamówienie pozostaje w historii.
- Usunięcie zamówienia usuwa jego pozycje (`order_items`) kaskadowo.
- Usunięcie produktu ustawia `order_items.product_id` na `NULL`; nazwa i cena zapisane w pozycji zamówienia pozostają.
- Produkt może nie mieć kategorii, zamówienie może być gościem, a pozycja zamówienia może nie wskazywać już istniejącego produktu.

