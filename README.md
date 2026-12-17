# Londýnské elektroměry: segmentace a vysvětlitelná predikce

Dva úkoly z předmětu Strojové učení 1 na stejném výřezu měření Low Carbon London. Každý úkol má vlastní složku. Měření jsou společná a leží v `data/`.

| Úkol | Složka | Co v ní je |
| --- | --- | --- |
| 1. Segmentace denních profilů | [`1-segmentace/`](1-segmentace/) | k-means a Ward. Výpočet je [segmentace-profilu.ipynb](1-segmentace/segmentace-profilu.ipynb), text [dokumentace.md](1-segmentace/dokumentace.md). |
| 2. Predikce a SHAP | [`2-predikce/`](2-predikce/) | Denní součet v kWh a vysvětlení modelem SHAP. Výpočet je [predikce-spotreby.ipynb](2-predikce/predikce-spotreby.ipynb), prezentace [prezentace.html](2-predikce/prezentace.html). |

Segmentace srovnává oba postupy na společné matici 5 000 normalizovaných profilů z roku 2013 a na společném \(k\).

## Spuštění

```bash
pip install -r requirements.txt
jupyter notebook 1-segmentace/segmentace-profilu.ipynb
jupyter notebook 2-predikce/predikce-spotreby.ipynb
```

Příkazy platí z kořene repozitáře. Notebook najde `data/` i tehdy, když se spustí ze své složky. Půlhodinová měření jsou `LCL-June2015v2_0.csv.gz` až `LCL-June2015v2_3.csv.gz`. Semeno generátoru je 42.

Licence zdrojového archivu je u veřejného záznamu nevyplněná. V repozitáři je jen výřez pro tuto práci.
