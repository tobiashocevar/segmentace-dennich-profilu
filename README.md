# Londýnské elektroměry: segmentace a vysvětlitelná predikce

Dva úkoly z předmětu Strojové učení 1 na stejném výřezu měření Low Carbon London.

1. Segmentace denních profilů, k-means a Wardovo hierarchické shlukování. Dokumentace je v [dokumentace.md](dokumentace.md), výpočet v [segmentace-profilu.ipynb](segmentace-profilu.ipynb).
2. Predikce denní spotřeby a vysvětlení modelem SHAP. Dokumentace i výpočet jsou v [predikce-spotreby.ipynb](predikce-spotreby.ipynb).

Segmentace srovnává oba postupy na společné matici 5 000 normalizovaných profilů z roku 2013 a na společném \(k\).

## Spuštění

```bash
pip install -r requirements.txt
jupyter notebook segmentace-profilu.ipynb
jupyter notebook predikce-spotreby.ipynb
```

Notebook se spouští z této složky. Půlhodinová měření jsou ve `data/` jako `LCL-June2015v2_0.csv.gz` až `LCL-June2015v2_3.csv.gz`. Semeno generátoru je 42.

Licence zdrojového archivu je u veřejného záznamu nevyplněná. V repozitáři je jen výřez pro tuto práci.
