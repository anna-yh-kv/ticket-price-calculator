# Ticket Price Calculator

## Analys

Programmet beräknar biljettpriset utifrån besökarens ålder.

Enligt kravbeskrivningen gäller följande priser:

- 0–12 år: 50 kr
- 13–64 år: 100 kr
- 65 år och äldre: 80 kr
- Negativ ålder: ValueError

## Åtgärdad bug

Jag upptäckte att villkoret för barnpriset även inkluderade åldern 13 år. Enligt kravbeskrivningen ska barnpriset endast gälla till och med 12 år.

Jag ändrade villkoret så att åldersgränsen följer kravbeskrivningen.

## Testning

De ursprungliga enhetstesterna blev godkända, men de saknade tester för vissa viktiga åldersgränser.

Jag kompletterade testerna med gränsvärden för att kontrollera att programmet ger rätt pris vid åldrarna 12, 13 och 64 år.

Efter ändringen kördes testerna igen och de blev godkända.