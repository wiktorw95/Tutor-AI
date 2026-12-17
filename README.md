
# SocraticLM

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Domain](https://img.shields.io/badge/Domain-NLP-blue)
![Language](https://img.shields.io/badge/Language-Python-blue)

Model językowy wspomagający samodzielną naukę programowania
z wykorzystaniem metody sokratycznej.

## Kamień milowy 01 – Wybór tematu i określenie zakresu

### 1. Temat i cel projektu

**Tytuł roboczy:** Generowanie sokratycznych wskazówek
dydaktycznych na podstawie pytań i kodu źródłowego studentów.

Celem projektu jest dostosowanie istniejącego modelu językowego
do wspomagania samodzielnej nauki programowania. Model będzie
generował pytania i wskazówki naprowadzające, zamiast podawać
gotowe rozwiązania.

Projekt stanowi rozwinięcie koncepcji modułu AI projektu
[PJA-Sensei-AI](https://github.com/PJASensei-Flipped-Classroom/PJA-Sensei-AI/tree/feature/cloud-local-llm-switch),
ograniczone do zagadnień przetwarzania języka naturalnego.

### 2. Definicja problemu NLP

- **Zadanie NLP:** warunkowe generowanie tekstu
  (Conditional Text Generation).
- **Zastosowanie:** wsparcie studentów podczas samodzielnego
  rozwiązywania problemów programistycznych.
- **Wejście:** pytanie studenta w języku angielskim,
  opcjonalnie zawierające fragment kodu Python.
- **Wyjście:** kontekstowa wskazówka lub pytanie naprowadzające
  w języku angielskim, bez podawania gotowego rozwiązania.

#### Przykład ilustracyjny

**Wejście:**

> Why does my recursive function never terminate?

**Oczekiwane wyjście:**

> What condition should stop the recursive calls?
> Does each subsequent call bring you closer to that condition?

### 3. Granice projektu

W zakresie projektu:

- Przygotowanie danych dydaktycznych.
- Dostosowanie zachowania istniejącego modelu językowego.
- Generowanie wskazówek metodą sokratyczną.
- Obsługa podstawowych problemów programistycznych w Pythonie.
- Ewaluacja poprawności i jakości generowanych odpowiedzi.

Poza zakresem projektu:

- Implementacja frontendu, backendu i API.
- Automatyczne wykonywanie kodu źródłowego.
- Trenowanie dużego modelu językowego od podstaw.
- Obsługa wszystkich języków naturalnych i programowania.

### 4. Wstępne sprawdzenie danych

#### Źródło i dostęp

Główne źródło danych:

[PACT – Socratic Coding Tutor](https://huggingface.co/datasets/AndreiSobo/PACT-Socratic-Coding-Tutor)

- Liczba rekordów: 227.
- Język: angielski.
- Format plików: Parquet.
- Struktura danych: wiadomości system, user i assistant.
- Dziedzina: programowanie w Pythonie i algorytmika.
- Dostęp: publiczny.
- Deklarowana licencja: MIT.

Zbiór zawiera syntetyczne przykłady problemów programistycznych,
błędnych prób rozwiązania oraz referencyjnych wskazówek
sokratycznych.

Dodatkowym potencjalnym źródłem danych są scenariusze
dydaktyczne projektu PJA-Sensei-AI, pod warunkiem
uzyskania zgody na ich wykorzystanie.

#### Wstępna ocena przydatności

Na podstawie publicznego podglądu zbioru danych
zidentyfikowano następujące przykładowe zadania:

| Zadanie | Tematyka | Przydatność tematyczna |
|---|---|---|
| Palindrome Number | Operacje na liczbach | Wysoka |
| Roman To Integer | Konwersja danych | Wysoka |
| Longest Common Prefix | Przetwarzanie napisów | Wysoka |
| Valid Parentheses | Struktury danych | Wysoka |
| Merge Two Sorted Lists | Listy i algorytmy | Wysoka |

Format konwersacyjny oraz tematyka rekordów odpowiadają
założeniom projektu. Pełna poprawność odpowiedzi
referencyjnych wymaga dalszej weryfikacji.

#### Ryzyko i plan awaryjny

Potencjalne ryzyka:

- Niewielka liczba dostępnych przykładów.
- Niepoprawne lub zbyt bezpośrednie odpowiedzi syntetyczne.
- Powtarzające się warianty tych samych zadań.
- Ograniczenia wynikające z praw do danych źródłowych.

W przypadku niewystarczającej liczby lub jakości danych
zostanie przygotowany autorski zbiór problemów
programistycznych wraz ze zweryfikowanymi wskazówkami
sokratycznymi.

### 5. Status projektu

- [x] Wybór tematu projektu.
- [x] Definicja problemu NLP.
- [x] Określenie granic projektu.
- [x] Identyfikacja źródła danych.
- [x] Wstępna ocena tematyki i formatu danych.
- [ ] Szczegółowa weryfikacja odpowiedzi referencyjnych.
- [ ] Dobór metod i metryk.
- [ ] Przygotowanie modelu.
- [ ] Ewaluacja wyników.

---

Projekt realizowany w ramach przedmiotu
Przetwarzanie Języka Naturalnego – PJATK 2026/2027.
