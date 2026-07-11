# RafeekCenter

Prywatna, wewnętrzna aplikacja do raportowania sprzedaży i rozliczania prowizji na
Allegro, używana wyłącznie przez właściciela konta do własnych celów księgowych.

## Co robi

- Odczytuje dane produktów i zamówień z systemu magazynowego Apilo.
- Odczytuje dane własnych ofert, kategorii i zamówień z Allegro REST API.
- Na tej podstawie liczy koszty, prowizje (w tym Allegro Smart!) i zysk.

## Zakres integracji z Allegro API

Integracja jest wyłącznie **odczytowa (GET)** — aplikacja nigdy nie tworzy, nie
edytuje i nie usuwa żadnych danych na Allegro (ofert, zamówień, itp.). Służy
jedynie do generowania raportów na potrzeby właściciela konta.

## Zasięg

Aplikacja jednostanowiskowa, nie jest publicznie dostępna i nie jest
udostępniana innym sprzedającym.

## Kontakt

info@rafeek.pl
