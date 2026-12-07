# Diagramy klas ViralSquishy

Diagramy opracowano na podstawie kodu PHP z `viralsquishy pliki/ViralSquishy-GitHub-bez-sekretow.zip` oraz schematu `install.sql`.

## Pliki

- [Model domenowy i relacje danych](model-domenowy.md) — użytkownicy, produkty, koszyk, zamówienia i płatności.
- [Moduły aplikacji PHP](moduly-aplikacji.md) — strony, wspólne funkcje, panel administratora i integracja Stripe.

**Uwaga:** projekt jest napisany głównie proceduralnie. Drugi diagram przedstawia moduły jako bloki z metodami/funkcjami, a nie klasy istniejące dosłownie w kodzie. Model domenowy jest diagramem pojęciowym odwzorowującym tabele oraz dane koszyka.

## Zgodność ze schematem

Diagram modelu uwzględnia tabele `users`, `categories`, `products`, `orders` i `order_items` z `install.sql`. Pola dostawy i płatności widoczne w kodzie aplikacji są opcjonalnymi rozszerzeniami tabeli `orders` — aplikacja sprawdza ich dostępność przed użyciem.
