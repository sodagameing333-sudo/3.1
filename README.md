# Minutnik (Zadanie 3.1)

Aplikacja desktopowa w Avalonia UI (`.NET 10`) odmierzająca czas pracy i przerwy oraz licząca skończone cykle.

## Uruchomienie

```powershell
dotnet run --project minutnik/minutnik.csproj
```

## Cztery liczby z lekcji

- **Data pomiaru:** 2026-12-08
- **Narzędzie / IDE:** Antigravity
- **Model:** Gemini 4 Hydrogen

1. **Liczba tokenów pierwszej wiadomości do agenta (PL):** `[UZUPEŁNIJ — wynik z Tokenizer Playground]`
   - Narzędzie do pomiaru: [Tokenizer Playground](https://huggingface.co/spaces/Xenova/the-tokenizer-playground)
2. **Liczba tokenów tej samej wiadomości (EN):** `[UZUPEŁNIJ — wynik z Tokenizer Playground]`
3. **Okno kontekstu modelu:** `1 048 576` tokenów (1M — wspólny budżet na wejście, tokeny myślenia oraz odpowiedź)
   - Źródło: [Gemini 4 Hydrogen — dokumentacja Gemini API](https://ai.google.dev/gemini-api/docs/models/gemini-4-hydrogen)
4. **Maksymalna długość odpowiedzi modelu:** `65 536` tokenów w standardowej odpowiedzi (przy długim dekodowaniu do `1 048 576` tokenów minus tokeny wejściowe)
   - Źródło: [Gemini 4 Hydrogen — dokumentacja Gemini API](https://ai.google.dev/gemini-api/docs/models/gemini-4-hydrogen)

## Wynik próby wpisania `25,5` oraz `25.5`

- **Wpisanie `25,5` w pole długości:** `[UZUPEŁNIJ PO URUCHOMIENIU APLIKACJI — opisz, co pokazał licznik i jak zareagowało pole]`
- **Wpisanie `25.5` w pole długości:** `[UZUPEŁNIJ PO URUCHOMIENIU APLIKACJI — opisz, co pokazał licznik i jak zareagowało pole]`
