# Kontrakty API morfologii

Punktem wejścia jest [`DefaultMorphologyFactory`](../src/main/java/org/neurpheus/nlp/morphology/DefaultMorphologyFactory.java). Odczytuje konfigurację `META-INF/services`, wykrywa komponenty i wybiera implementacje według języka, deklarowanej dokładności, szybkości i właściwości. Testy samego API instancjonują klasy bazowe. Użycie fabryki do analizy polskiej wymaga dostawcy z `manalyser` oraz odpowiednich danych językowych.

| Interfejs | Odpowiedzialność |
|---|---|
| `MorphologicalComponent` | Metadane, lokalizacja, właściwości, inicjalizacja i uzyskanie instancji |
| `Stemmer` | Zwrócenie stemu lub możliwych wyników sprowadzenia formy |
| `Lemmatizer` | Forma hasłowa i wyniki lematyzacji |
| `MorphologicalAnalyser` | Analizy słowa z cechami gramatycznymi |
| `WordFormGenerator` | Wytworzenie formy realizującej zadany zestaw cech |
| `AnalysisResult`, `MorphologicalAnalysisResult` | Forma i waga wyniku oraz opcjonalna informacja gramatyczna |

[`AbstractMorphologicalAnalyser`](../src/main/java/org/neurpheus/nlp/morphology/baseimpl/AbstractMorphologicalAnalyser.java) adaptuje analizę do lematyzacji. Wartość dokładności jest właściwością komponentu i wyniku używaną do wyboru oraz sortowania. Interpretację historycznych wag definiuje implementacja analizatora.

[Przewodnik API](../api-guide/doc/morphology-api-guide.html) i [model UML](../manalyser-api-model/) opisują historyczny interfejs integracji. Przed zmianą kontraktu należy porównać deklaracje Java z istniejącymi usługami i wynikami.
