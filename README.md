# Agenci PL: własni agenci Claude po polsku

Zbuduj własnego asystenta AI do pracy w firmie, bez programowania.
Odpowiadasz na kilka pytań po polsku, a Claude tworzy agenta, którego uruchamiasz jedną komendą.

- **`/agenci:kreator`** buduje agenta dopasowanego do Twojej firmy.
- **`/agenci:sklep`** instaluje gotowego agenta z katalogu.

---

## Instalacja (jednorazowo, około 1 minuty)

**Potrzebujesz:** płatnego planu Claude (Pro, Max, Team lub Enterprise) i strony claude.ai albo aplikacji Claude na komputerze.

1. Otwórz **claude.ai** i kliknij **Plugins** w menu po lewej stronie.
   <!-- ZRZUT EKRANU: menu z zaznaczonym „Plugins” -->
2. Kliknij **+** (lub **Add**) i wybierz **Add marketplace**.
   <!-- ZRZUT EKRANU -->
3. Wybierz **Add from a repository** i wklej ten adres:

   ```
   https://github.com/Ryver966/agenci-pl
   ```

   <!-- ZRZUT EKRANU -->
4. Gdy katalog się pojawi, włącz **Sync automatically**. Dzięki temu nowe wersje i nowi agenci będą przychodzić sami.
5. Otwórz **Agenci PL** na liście i kliknij **Add**.
   <!-- ZRZUT EKRANU -->
6. Otwórz nową rozmowę, wpisz **/** i wybierz **agenci:kreator**.

Jeśli kreator przywita Cię po polsku, wszystko działa. 🎉

> Nazwy przycisków mogą się nieco różnić, jeśli aplikacja jest w innym języku lub Claude zmieni wygląd strony. Szukaj słów „Plugins” i „marketplace”.

---

## Jak tego używać

**Własny agent:** wpisz `/agenci:kreator` i opisz, w czym ma pomagać, np.

```
/agenci:kreator agent do wyceny kursów i rozliczeń z uczestnikami
```

Kreator zapyta, którą drogą chcesz iść:

- **Standardowo (polecane):** kilka pytań, projekt do akceptacji i pomoc z dostępami. Agent jest lepiej dopasowany i bardziej szczegółowy, bo dostaje więcej informacji o Twojej pracy.
- **Szybko:** 2 pytania i gotowe. Agent jest bardziej ogólny, ale sam dopyta o brakujące rzeczy przy pierwszych zadaniach.
Potem uruchamiasz go jego własną komendą, np. `/wyceny-kursow`.

**Gotowy agent:** wpisz `/agenci:sklep`, wybierz agenta z listy i zatwierdź zapis.

**Poprawianie agenta:** poprawiaj go normalnie w rozmowie, a agent sam zapyta, czy zapisać zmiany na stałe.
Możesz też wpisać `/agenci:kreator popraw nazwa-agenta`.

---

## Pytania

**Nie widzę „Plugins” albo „Add marketplace”.**
Na planie darmowym wtyczki nie są dostępne. Na planie Team lub Enterprise dodawanie katalogów mógł wyłączyć administrator firmy. Poproś go, by dodał ten katalog dla całej organizacji.

**Komenda nie pojawia się po wpisaniu /.**
Otwórz nową rozmowę. Możesz też po prostu napisać: „Użyj kreatora agentów”.

**Czy moje dane trafiają do autora tej wtyczki?**
Nie. Wtyczka to wyłącznie instrukcje dla Claude. Rozmowy i agenci zostają na Twoim koncie.

**Czy muszę podawać hasła lub klucze?**
Nigdy w rozmowie. Jeśli agent potrzebuje dostępu do innej aplikacji, kreator przeprowadzi Cię przez to krok po kroku, a klucze zostają u Ciebie.

---

## Dla osób technicznych (Claude Code)

```
/plugin marketplace add Ryver966/agenci-pl
/plugin install agenci@agenci-pl
```

Wtyczki dodane na claude.ai synchronizują się też do Claude Code na tym samym koncie.
