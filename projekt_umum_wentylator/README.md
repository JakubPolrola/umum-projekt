# UMUM/SMDM – analiza drgań wentylatora KOENIC KTF 2221 M

Projekt „Vibration analysis of a rotating machine”, Jakub Półrola, AGH WIMiR.

## Zawartość

- `UMUM_analiza_drgan_wentylator.ipynb` – notebook (sekcje 0–9)
- `dane/wentylator_KTF2221M_surowe.csv` – surowy eksport z phyphox (Samsung, akcelerometr z g, fs ≈ 406 Hz); jeden plik zawiera nagrania test, R0, R1, R2 jedno po drugim
- `zdjecia/` – montaż telefonu, tabliczka znamionowa, kadr z wideo slow-motion

## Uruchomienie

Notebook pobiera dane i zdjęcia z tego repozytorium. Adres ustawia się w zmiennej `URL_REPO` w komórce z parametrami:

```
URL_REPO = "https://raw.githubusercontent.com/<login>/<repozytorium>/main/"
```

W Google Colab: Plik → Otwórz notatnik → GitHub → wkleić adres repozytorium, potem Środowisko wykonawcze → Uruchom wszystko.
