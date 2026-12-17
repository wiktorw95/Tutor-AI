
# SocraticLM

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Domain](https://img.shields.io/badge/Domain-NLP-blue)

Projekt badawczo-rozwojowy dotyczący generowania wskazówek
dydaktycznych metodą sokratyczną z wykorzystaniem LLM.

## Kamień milowy 01 – Wybór tematu i określenie zakresu

### 1. Temat i cel projektu

**Tytuł roboczy:** Rozwój i ewaluacja modelu językowego
generującego sokratyczne wskazówki dydaktyczne
na podstawie pytań i kodu źródłowego studentów.

Projekt bazuje na istniejącym rozwiązaniu
[PJA-Sensei-AI](https://github.com/PJASensei-Flipped-Classroom/PJA-Sensei-AI/tree/feature/cloud-local-llm-switch).

Głównym celem jest analiza, rozwój oraz ewaluacja
komponentu odpowiedzialnego za generowanie odpowiedzi
przy użyciu dużych modeli językowych.

Model ma wspierać samodzielną naukę programowania
poprzez generowanie pytań i wskazówek naprowadzających,
zamiast podawania gotowych rozwiązań.

### 2. Definicja problemu NLP

- **Zadanie NLP:** warunkowe generowanie tekstu.
- **Zastosowanie:** wsparcie studentów podczas
  samodzielnego rozwiązywania zadań programistycznych.
- **Wejście:** pytanie studenta w języku angielskim,
  opcjonalnie zawierające fragment kodu Python.
- **Wyjście:** kontekstowa wskazówka dydaktyczna
  lub pytanie naprowadzające w języku angielskim.

#### Przykład ilustracyjny

**Wejście:**

> Why does my recursive function never terminate?

**Oczekiwane wyjście:**

> What condition should stop the recursive calls?
> Does each subsequent call bring you closer
> to satisfying that condition?

### 3. Zakres projektu

W zakresie projektu:

- Analiza istniejącego komponentu AI PJA-Sensei-AI.
- Rozwój mechanizmu generowania odpowiedzi sokratycznych.
- Dostosowanie zachowania modelu językowego.
- Testowanie modelu na zewnętrznych przykładach.
- Ewaluacja jakości generowanych odpowiedzi.

Poza zakresem projektu:

- Rozwój frontendu i backendu aplikacji.
- Integracja z dodatkowymi platformami edukacyjnymi.
- Trenowanie dużego modelu językowego od podstaw.
- Automatyczne wykonywanie kodu źródłowego.

### 4. Źródła danych

#### Główne źródło – PJA-Sensei-AI

Podstawą projektu będzie istniejące repozytorium
PJA-Sensei-AI, w szczególności jego komponent AI.

Potencjalnie wykorzystane zostaną:

- Istniejące prompty systemowe.
- Scenariusze dydaktyczne.
- Przykładowe problemy programistyczne.
- Przypadki testowe modelu językowego.

Materiały zostaną zweryfikowane pod kątem przydatności
do zadania NLP oraz możliwości ich ponownego wykorzystania.

#### Dodatkowe źródło – Hugging Face

[PACT – Socratic Coding Tutor](https://huggingface.co/datasets/AndreiSobo/PACT-Socratic-Coding-Tutor)

- Liczba rekordów: około 227.
- Język: angielski.
- Format: konwersacyjny.
- Dziedzina: programowanie i algorytmika.
- Odpowiedzi referencyjne: syntetyczne wskazówki sokratyczne.

Zbiór zostanie wykorzystany przede wszystkim jako
zewnętrzne źródło przykładów ewaluacyjnych.

Pozwoli sprawdzić, czy model poprawnie interpretuje
problemy programistyczne oraz generuje odpowiedzi
zgodne z metodą sokratyczną.

Wstępnie zidentyfikowane przykłady dotyczą między innymi
operacji na napisach, listach, liczbach i strukturach danych.
Pełna przydatność odpowiedzi wymaga dalszej weryfikacji.

### 5. Ryzyko i plan awaryjny

Potencjalne ryzyka:

- Niewystarczająca liczba przypadków testowych.
- Niska jakość syntetycznych odpowiedzi referencyjnych.
- Generowanie gotowych rozwiązań przez model.
- Ograniczenia dostępu do materiałów źródłowych.

W przypadku niewystarczającej jakości dostępnych danych
zostanie przygotowany autorski zbiór problemów
programistycznych wraz z oczekiwanymi wskazówkami
sokratycznymi.

### 6. Status projektu

- [x] Wybór tematu.
- [x] Określenie problemu NLP.
- [x] Określenie zakresu.
- [x] Identyfikacja potencjalnych źródeł danych.
- [ ] Weryfikacja materiałów i rekordów.
- [ ] Dobór metod i metryk.
- [ ] Analiza istniejącego rozwiązania.
- [ ] Rozwój komponentu AI.
- [ ] Ewaluacja wyników.

---

PJATK | Przetwarzanie Języka Naturalnego | 2026/2027
