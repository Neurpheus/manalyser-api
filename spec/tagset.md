# Model cech gramatycznych

[`Tagset`](../src/main/java/org/neurpheus/nlp/morphology/tagset/Tagset.java) definiuje kategorie i znaczniki. Kategoria grupuje wartości (np. przypadek), a znacznik oznacza wybraną wartość. `GrammaticalProperties` reprezentuje zestaw znaczników. `GrammaticalPropertiesList` przechowuje alternatywne zestawy dla formy wieloznacznej.

[`TagsetImpl`](../src/main/java/org/neurpheus/nlp/morphology/baseimpl/TagsetImpl.java) utrzymuje mapowania symboli i identyfikatorów oraz wariant określający nieznane cechy. [`TagsetStreamPacker`](../src/main/java/org/neurpheus/nlp/morphology/baseimpl/TagsetStreamPacker.java) definiuje binarny zapis liczb, tekstu i map. Identyfikatory wymagają spójności z bazą wzorców i binarnymi artefaktami używającymi tego samego tagsetu.

[DTD i przykład](../xml/) opisują wejściowy XML. Pakiet [`tagset.xml`](../src/main/java/org/neurpheus/nlp/morphology/tagset/xml/) zawiera klasy wygenerowane do obsługi tego formatu. Testy klas bazowych pokrywają m.in. porównywanie rezultatów, wczytywanie tagsetu i właściwości gramatyczne. Przy migracji tagsetu trzeba sprawdzić alternatywne analizy i odczyt zapisanych modeli.
