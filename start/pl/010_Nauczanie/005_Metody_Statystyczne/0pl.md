---
title : Metody Statystyczne
---

<center>
[![](https://upload.wikimedia.org/wikipedia/commons/7/74/Normal_Distribution_PDF.svg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original)](https://commons.wikimedia.org/wiki/File:Normal_Distribution_PDF.svg)
</center>



# Zawartość:

* [Organizacja](#organizacja)
* [Wykłady](#wykłady)



# Organizacja

<center>
**TRYB PROWADZENIA ZAJĘĆ**
</center>

Tryb prowadzenia zajęć jest zgodny z harmonogramem zjazdów. 
Tryb prowadzenia zarówno wykładu jak i ćwiczeń 
może się zmieniać dlatego proszę na bieżąco
monitorować harmonogram 
przesłany przez organizatorów.

<center>
**ZAKRES MATERIAŁU**
</center>

- prawdopodobieństwo w podejściu aksjomatycznym
- właściwości prawdopodobieństwa
- interpretacje prawdopodobieństwa
- zmienne losowe
- rozkłady prawdopodobieństwa
- wielowymiarowe zmienne losowe
- zmiana zmiennych losowych
- estymacja punktowa, przedziałowa
- procesy stochastyczne
- łańcuchy Markova
- rodzaje łańcuchów Markova
- stany stacjonarne
- procesy liczące
- procesy kolejkowe

<center>
**WYKŁAD (Kacper Topolnicki)**
</center>

Na ocenę z wykładu końcową składać się będą:

- kolokwium końcowe (50% oceny)
- ocena z ćwiczeń (50% oceny)

Kolokwium z zagadnień związanych z wykładem zostanie przeprowadzone podczas ostatnich ćwiczeń, 
będzie ono miało wpływ jedynie na ocenę z wykładu.




# Wykłady

<center>
**LITERATURA**
</center>

Podręczniki:

- [*Probability, Random Processes, and Statistical Analysis* Hisashi Kobayashi, Brian L. Mark, William Turin](https://www.cambridge.org/core/books/probability-random-processes-and-statistical-analysis/1909C657E4758038B54C4235B3AD0FDF)
- [*Probability and Statistics for Computer Scientists* Michael Baron](https://www.routledge.com/Probability-and-Statistics-for-Computer-Scientists/Baron/p/book/9781138044487)
- [*Probability Theory: The Logic of Science*  E. T. Jaynes (Author), G. Larry Bretthorst (Editor)](https://www.amazon.com/Probability-Theory-Science-T-Jaynes/dp/0521592712)
  - są równiez dostępne  [nagrania](https://youtube.com/playlist?list=PL9v9IXDsJkktefQzX39wC2YG07vw7DsQ_&si=SYkFZQd4WvUxzdRC) wykładów powiązane z tą książką

Popularne:

- [*Thinking, Fast and Slow* Daniel Kahneman](https://en.wikipedia.org/wiki/Thinking,_Fast_and_Slow)
- [*Bernoulies Fallacy* Aubrey Clayton](https://www.amazon.com/Bernoullis-Fallacy-Statistical-Illogic-Science/dp/0231199945)

<center>
**WYKŁAD KORZYSTA RÓWNIEŻ**
</center>

- [probabilitycourse](https://www.probabilitycourse.com/)
- [wikipedia](https://www.wikipedia.org/) 😀

<center>
**MATERIAŁY DODATKOWE**
</center>

- [Instrukcją instalacji](https://fais.uj.edu.pl/documents/41628/5097967/Oprogramowanie+Mathematica_na_Uniwersytecie_Jagiello%C5%84skim_WFAIS.pdf/e644e1f3-74bb-408e-9f64-529bc329d1e7) programu Mathematica (aka WolframNB).
  - **UWAGA** wszędzie gdzie to konieczne należy wpisywać uniwersytecki adres e-mail. Licencją objęty jest uniwersytet a e-mail stanowi metodę weryfikacji, że jesteście państwo studentami uczelni. Informacja o aktywacji studenckich kont pocztowych dostępna jest [tutaj](https://pomocit.uj.edu.pl/poczta_studenci) 
    w zakładce “Aktywacja kont pocztowych dla studentów i doktorantów”.

<center>
**BŁĘDY, UWAGI, SUGESTIE**
</center>

Błędy, sugestie, uwagi proszę zgłaszać na adres email [kacper.topolnicki@uj.edu.pl](mailto:kacper.topolnicki@uj.edu.pl). 
Dziękuję!

<center>
**wykład 1**
</center>

1. Aksjomaty Kolmogorova, prawdopodobieństwo subiektywne:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQBk59HfZeF3RYKzVcpog_KjAcIQBhNDc8epJ7fkeEV_qCY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vj4pBn), [notatki](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/kolmogorow.pdf)
2. Prawo Bayesa, problem urny:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQDyElUwQeTRTpJK6u-aAJvoAeZ7K0owWjgeDmtfjPxH1jE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=rOfmvl), [notatki](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/urn_theory.pdf)
    b) praktyczna implementacja w języku [Julia](https://julialang.org/): [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQBgZwii3oVdRZRVsg1uNo0lATMlbf60ZurjmYU7fIuz0LE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=nIu4cg), [program](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/urn_julia.jl)
3. Problem Montiego Halla:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQCZou8vwzh2RJywR45QlsiJAU8GWTNF6siOLR_Ek2YbnZ8?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=FQ1V1v), [notatki](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/monty_hall_theory.pdf)
    b) praktyczna implementacja w języku python: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQDtE63bpss2T4P2AAcQ0i3wATBGis7Jpgk7KGGJG_ytc6w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=03pgzR), [program](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/monty_hall_python.py)
4. Zmienne losowe:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQCVEBjqmCeQS6xWw0xU2P97AYfcJymleNbOK-N5otw0Lbg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=oAtfQH), [notatki](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/zmienne_losowe.pdf)
5. Centralne twierdzenie graniczne, rozkład normalny, rozkład Cauchiego:
    a) praktyczny przykład w Wolfram Language: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQDA8nomQpu0SLQ-xYRi1fayAVr3W0FsnlIjuSJ8VRM948g?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=3JRoNM), [notebook](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/central_limit_theorem_wolfram_language.nb)
    b) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQAYgz-MVuwaS4sebt3IaFUCAQ8RrVh2xmGLTQWvej7Yx7k?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=3xFIUC), [notatki](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/central_limit_theorem_theory.pdf)
6. Zmiana zmiennych losowych:
    a) praktyczny przykład w Wolfram Language: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQC9k9XLRellTpr0usAwPE1SAUly3TNAJ9K2Tzru-9ns8_w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=3oQk0C), [notebook](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/zmiana_zmiennych_losowych_wolfram_language.nb)
    b) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/IQC3mFxBXlZ2TLUKvMblzK1yASLMDSEVbKgbxxUFcRV5_AU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=zhbvth), [notatki](./start/pl/010_Nauczanie/005_Metody_Statystyczne/010_Wykłady/zmiana_zmiennych_losowych.pdf)
7. YouTube:
    a) [3Blue1Brown, twierdzenie Bayesa 1](https://youtu.be/U_85TaXbeIo?si=SMrmKcbswmv4Lb71)
    b) [3Blue1Brown, twierdzenie Bayesa 2](https://youtu.be/HZGCoVF3YvM?si=d1c0Pb1I9AgZLq_d)
    c) [Veritasium, problemy 1](https://youtu.be/R13BD8qKeTg?si=wQyXEI_Yrd1VGhzJ)
    d) [Veritasium, problemy 2](https://youtu.be/42QuXLucH3Q?si=Ruep1yX8AQ0pFfDl)

<center>
**wykład 2**
</center>

1. Rozkład normalny, jeszcze raz:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQrlTWj3kPaWQYCxhHY95JjQEgUDfNo_ua_BI5hpFbtmRFluCw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0), [notatki](https://ujchmura-my.sharepoint.com/:b:/g/personal/kacper_topolnicki_uj_edu_pl/cQqYCqFAxieaS5K7i2DXRPX1EgUDv_du87pdbNh5Y6oVSPLuBQ)
    b) wielowymiarowy rozkład normalny: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQpk2k-zL21eS4aZpOKiSoEdEgUDgZowmRZQtOzAwi4VZyp9yg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0)
2. Estymacja punktowa:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQpcr--BZxOsRJJ8IxGTuPnUEgUD6AyB9hFGxrE1XPs0Dr1Hdg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0) , [notatki](https://ujchmura-my.sharepoint.com/:b:/g/personal/kacper_topolnicki_uj_edu_pl/cQrzg2RBAiK8QqWzp404PhBqEgUD03BKTgu60vUC9xQXSr3wKw)
    b) praktyczny przykład w Wolfram Language: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQpwSdQFhefRSopP57_C5mihEgUDEIcNU-7Chs4gPnMS0te7LQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0) , [notebook](https://ujchmura-my.sharepoint.com/:u:/g/personal/kacper_topolnicki_uj_edu_pl/cQrymdSvqe0xQbc0Eu3ksjQwEgUDOYPvTUPMPTqlwsc_Bd_yzg)
3. Estymacja przedziałowa:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQqz6OHEk7jETZf_D1OdLpNpEgUDGNZLqeN9mpJpMP7x_b3k5w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0), [notatki](https://ujchmura-my.sharepoint.com/:b:/g/personal/kacper_topolnicki_uj_edu_pl/cQpsd5PR8pkGT6cKw5PyftXwEgUDdwEfFsqDxX5CSD-dGQyI_g)
    b) praktyczny przykład w Wolfram Language: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQoJyDGwl034Q7eaBBWaAOVKEgUDF0znNIPQVb5IpgvQTZn0dw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0), [notebook](https://ujchmura-my.sharepoint.com/:u:/g/personal/kacper_topolnicki_uj_edu_pl/cQq2g8kL-wfJQpggA9JwXfwIEgUDG-J0fMyCMtw7AlCxPg7ycg)
4. Łańcuchy Markova:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQr8Ft1xVnAJSbO0TPjd-Y19EgUDxAf_Ywj80Cydxtahnl854A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0), [notatki](https://ujchmura-my.sharepoint.com/:b:/g/personal/kacper_topolnicki_uj_edu_pl/cQopExkr49-sTr_2HqYjgLIEEgUDF4GqQOVnATGcGG4vn_iIJw)
5. Algorytm Metropolisa Hastingsa, estymacja parametrów rozkładu Cauchiego:
    a) teoria: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQrzt8LIe8O8RLYLze0fVofxEgUD69Buh6lMSo7ZJWvAL2A43A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0), [notatki](https://ujchmura-my.sharepoint.com/:b:/g/personal/kacper_topolnicki_uj_edu_pl/cQqi-CFDhlgqSInRQNekaxYVEgUDNjQ5Ch3h9ZstaxxTsp9AFA)
    b) praktyczny przykład w języku Julia: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQo2tL9dcrTHR7he9DhohdegEgUDLVtaA09c7bSIfBmj7RNmcw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0), [notebook Pluto](https://ujchmura-my.sharepoint.com/:u:/g/personal/kacper_topolnicki_uj_edu_pl/cQpYE6MMU38XQpjRlGL4evDAEgUDa19_GzJpGdwAyH6QbUvdDw)
6. Ukryte modele Markova, algorytm Viterbiego: 
    a) praktyczny przykład w Wolfram Language: [nagranie](https://ujchmura-my.sharepoint.com/:v:/g/personal/kacper_topolnicki_uj_edu_pl/cQp7Y5LqF_HnQrB2HO9dCGYzEgUDfa2RjXTFFhafjhwrrdYwTQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0), [notebook](https://ujchmura-my.sharepoint.com/:u:/g/personal/kacper_topolnicki_uj_edu_pl/cQo9ygeY7W6tSKHyxJeE7v_xEgUDCN7E75w-7tv8OHho5aO8Hg)
7. YouTube: 
    a) [normalizednerd, ukryte modele Markova](https://youtu.be/RWkHJnFj5rY?si=YtnPJoLTmJ2QjLG0)
    b) [numberphile, page rank](https://youtu.be/v7n7wZhHJj8?si=LBKRB_CqBv370EGE)

