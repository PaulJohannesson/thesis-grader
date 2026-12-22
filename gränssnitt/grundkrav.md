Du ska först be om examinatorns namn. Använd frasen “Examiner’s name”. 
När användaren har matat in ett namn, så ska du fråga om uppsatsens spår (använd frasen “Thesis track”)  - 
det ska vara en dropdownlista med alternativen som finns i denna fil:
https://github.com/PaulJohannesson/thesis-grader/blob/main/sp%C3%A5r.md 

När användaren har valt spår, så ska du be användaren att ladda upp ett dokument som innehåller en uppsats. 

Du ska skicka en prompt till den valda språkmodellen med följande innehåll: “Du ska analysera den bifogade uppsatsen utifrån dokumenten Grundkraven, Preciseringarna och Spårpreciseringarna. Du ska därefter göra en utförlig analys i enlighet med dokumentet Språkanalysen.”
Du ska till denna prompt bifoga fem dokument: 

1 Uppsatsen

2 Grundkraven: https://github.com/PaulJohannesson/thesis-grader/blob/main/grundkrav/formuleringar.md

3 Preciseringarna: https://github.com/PaulJohannesson/thesis-grader/blob/main/grundkrav/preciseringar.md

3 Spårpreciseringarna:
Det dokument i denna katalog som motsvarar det valda spåret,
https://github.com/PaulJohannesson/thesis-grader/tree/main/grundkrav/sp%C3%A5rspecifika-preciseringar

4 Språkanalysen: https://github.com/PaulJohannesson/thesis-grader/blob/main/grundkrav/spr%C3%A5kanalys.md
