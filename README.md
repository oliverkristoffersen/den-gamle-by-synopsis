# Dagsprognose for Den Gamle By

Løsningsmodel til 1. semesterprojektet i dataanalyse. Modellen forudsiger antal gæster pr. dag ud fra kalender, ferier, krydstogtskibe, arrangementer og vejr.

Koden ligger i `loesningsmodel.qmd`. Billetdata er ikke lagt op, fordi de tilhører museet og indeholder kundenumre. Alle datafiler afleveres i WISEflow.

## Datafiler

Koden kan først køre, når disse filer ligger i en mappe, der hedder `data`, ved siden af qmd-filen:

| Fil | Indhold |
|:---|:---|
| `entranceLogs_anonymiseret_2023_2025.parquet` | Scanninger ved indgangen |
| `itemNo.csv` | Billettyper |
| `krydstogt_anloeb.csv` | Anløb i Aarhus fra VisitAarhus |
| `den_gamle_by_datoer.csv` | Datoer for Aftenjul |
| `udenlandske_skoleferier.csv` | Ferier i Tyskland og Norge |
| `arrangementer_aarhus.csv` | Arrangementer i Aarhus |
| `helligdage_nager.csv` | Helligdage. Hentes fra Nager.Date, hvis filen mangler |
| `vejr_dmi_oedum.csv` | Vejr. Hentes fra DMI, hvis filen mangler |

## Kør koden

1. Installer pakkerne: `pip install pandas numpy matplotlib scikit-learn statsmodels pyarrow requests jupyter`. scikit-learn skal være version 1.4 eller nyere.
2. Åbn mappen i Positron, og kør alle celler i `loesningsmodel.qmd`.
