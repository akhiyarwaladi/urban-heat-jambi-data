# Paket data latihan Urban Heat Jambi

Rilis **v1.0.0** memuat data latihan untuk Kota Jambi dan sekitarnya. Citra optik memakai komposit 2021. Data suhu harian dan ringkasan suhu mencakup Juli–September 2021. Paket berisi empat GeoTIFF, dua GeoJSON, parameter studi, metadata pengolahan, dan modul Python untuk menjalankan analisis.

[Unduh ZIP latihan v1.0.0](https://github.com/akhiyarwaladi/urban-heat-jambi-data/releases/download/v1.0.0/Paket_Colab_Urban_Heat_Jambi.zip)

Sel **Persiapan** di notebook latihan mengunduh ZIP ini secara otomatis dan memeriksa SHA-256 sebelum ekstraksi.

## Sumber dan atribusi

| Data | Pengolahan dalam paket | Atribusi |
|---|---|---|
| Sentinel-2 SR Harmonized | Komposit median 2021 pada grid kerja studi | Contains modified Copernicus Sentinel data [2021]. [Katalog](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED) · [Ketentuan Copernicus](https://cds.climate.copernicus.eu/licences/ec-sentinel) |
| ESA WorldCover 10 m 2021 v200 | Label tutupan diselaraskan ke grid kerja | © ESA WorldCover project 2021. Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium. [Dataset](https://doi.org/10.5281/zenodo.7254221) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| NASA Terra MOD11A1 v6.1 | Potongan suhu harian dan kode mutu pada grid MODIS asli, beserta ringkasan periode | NASA LP DAAC at the USGS EROS Center. [Dataset](https://doi.org/10.5067/MODIS/MOD11A1.061) |
| SRTM 1 Arc-Second Global v3 | Elevasi diselaraskan ke grid kerja | NASA, USGS, dan JPL-Caltech. [Dataset](https://doi.org/10.5067/MEaSUREs/SRTM/SRTMGL1.003) |
| geoBoundaries gbOpen IDN ADM2 | Satu fitur Kota Jambi dipilih dan disederhanakan dari batas tahun 2020 | BPS, World Food Programme, dan OCHA ROAP melalui geoBoundaries. [Metadata](https://www.geoboundaries.org/api/current/gbOpen/IDN/ADM2/) · [CC BY 3.0 IGO](https://creativecommons.org/licenses/by/3.0/igo/) |
| Natural Earth 1:10m Admin 1 | Geometri konteks dipotong dan disederhanakan untuk inset | Made with Natural Earth. [Domain publik](https://www.naturalearthdata.com/about/terms-of-use/) |
