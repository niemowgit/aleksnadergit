# Moduły aplikacji ViralSquishy

To diagram klas w notacji UML użytej do pokazania odpowiedzialności modułów. Kod PHP definiuje głównie funkcje i skrypty stron, a nie klasy obiektowe.

```mermaid
classDiagram
    direction TB

    class StronySklepu {
      <<moduł PHP>>
      index.php
      sklep.php
      produkt.php
      koszyk.php
      konto.php
    }

    class Uwierzytelnianie {
      <<modul PHP>>
      loginUser(id, username, role)
      getAuthUser()
      isLoggedIn()
      isAdmin()
      logoutUser()
    }

    class KoszykHelpers {
      <<modul PHP>>
      cartGet()
      cartSave(items)
      cartCount()
      cartClear()
    }

    class KonfiguracjaBazy {
      <<modul PHP>>
      getDB() : PDO
      verifyCsrf(token)
      sanitize(value)
    }

    class WarstwaWidoku {
      <<modul PHP>>
      renderHeader(title)
      renderFooter()
      setFlash(type, message)
    }

    class AkcjeKoszyka {
      <<endpoint PHP>>
      add(productId, qty)
      update(productId, qty)
      remove(productId)
    }

    class FinalizacjaZamowienia {
      <<endpoint PHP>>
      validateDelivery()
      createOrder()
      createOrderItems()
      decreaseStock()
    }

    class PanelAdmina {
      <<panel PHP>>
      adminRequire()
      manageProducts()
      manageCategories()
      manageOrders()
      manageUsers()
    }

    class StripeCheckout {
      <<endpoint PHP>>
      createCheckoutSession(orderId)
      redirectToStripe()
    }

    class StripeWebhook {
      <<endpoint PHP>>
      validateSignature(payload)
      updatePaymentStatus(orderId)
    }

    class PDO_MySQL {
      <<baza danych>>
      users
      categories
      products
      orders
      order_items
    }

    StronySklepu ..> WarstwaWidoku : renderuje
    StronySklepu ..> KonfiguracjaBazy : pobiera dane
    StronySklepu ..> Uwierzytelnianie : konto klienta
    StronySklepu ..> KoszykHelpers : koszyk
    AkcjeKoszyka ..> KonfiguracjaBazy : PDO + CSRF
    AkcjeKoszyka ..> KoszykHelpers : zmienia zawartość
    AkcjeKoszyka ..> PDO_MySQL : sprawdza produkt i stan
    FinalizacjaZamowienia ..> KoszykHelpers : odczytuje pozycje
    FinalizacjaZamowienia ..> KonfiguracjaBazy : zapisuje dane
    FinalizacjaZamowienia ..> PDO_MySQL : tworzy zamówienie
    FinalizacjaZamowienia ..> StripeCheckout : rozpoczyna płatność
    StripeCheckout ..> PDO_MySQL : odczytuje zamówienie
    StripeWebhook ..> PDO_MySQL : aktualizuje płatność
    PanelAdmina ..> Uwierzytelnianie : wymaga roli admin
    PanelAdmina ..> KonfiguracjaBazy : pobiera PDO
    PanelAdmina ..> PDO_MySQL : zarządza danymi
```

Diagram oparto na plikach `includes/config.php`, `includes/layout.php`, `cart-action.php`, `koszyk.php`, `stripe-checkout.php`, `stripe-webhook.php` oraz skryptach w `admin/`.
