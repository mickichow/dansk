# Dansk v0.4: læserprøve af testkandidaten

Status 16. december 2026: Kandidat. Ikke dokumenteret bedre end v0.3.1 ved blind menneskelig bedømmelse.

## Hvad der er afprøvet

Fire isolerede AI-redigeringskørsler fik de samme 24 nye, fiktive danske tekster, som udvikleren af instruktionerne ikke fik at se. Én generation pr. tekst pr. metode. Samme modelopsætning. Ingen installation eller automatisk aktivering målt i Codex eller Claude. Humanizer blev bedt om at redigere på dansk. Input holdes privat, mens forsøget er åbent.

| Metode | Komma, stavning eller lad-stå, eksakt match |
| --- | ---: |
| Uden skill | 11/12 |
| [Humanizer 5.0.0](https://github.com/blader/humanizer/tree/a7d8ee075f06e624024beac0d4485b179a5e16ab) | 11/12 |
| [Dansk v0.3.1](https://github.com/mickichow/dansk/tree/7a45e52cfd5c47e3aa04e14637e91c10762ebed9) | 12/12 |
| Dansk v0.4.0, denne kandidat | 12/12 |

De to afvigelser var samme case med ændret tegnsætning og linjeskift i en allerede korrekt hilsen. En separat AI-gennemgang af kandidatens 24 svar fandt ingen kritiske skift i betydning og markerede seks mindre tone- eller perspektivnuancer til læservurdering. Det viser ikke, at kandidaten er bedre end v0.3.1.

## Hvad der stadig mangler

To danske læsere skal i hver sit ark rangere de 12 åbne tone- og omskrivningsopgaver uden at kende metoden bag hvert svar. Versionernes placering varierer pr. opgave og pr. læser. Betydning, tone og rang registreres separat. Ligheder bevares, og aftalen om kriterier ændres ikke efter resultatet.

Før vi beskriver v0.4 som et mærkbart løft, kræver vi 0 kritiske betydningsskred, 12/12 i de afgrænsede opgaver, mindst 5/6 godkendte i både tone og omskrivning fra hver læser samt mindst 7/12 åbne opgaver, hvor begge læseres rang giver v0.4 en fordel frem for v0.3.1. Resultater mod almindelig AI og Humanizer opgøres særskilt. Dette er en beslutningsregel for en lille prøve, ikke en videnskabelig konklusion. Ingen læserdata er indsamlet endnu.
