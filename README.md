# Raw C-band weather radar data of the XRAD network (Catalonia), 21 September 2025

Raw volume scans from the four C-band weather radars of the XRAD network, operated by the Meteorological Service of Catalonia (Meteocat). The files cover 21 September 2025, from 16:00 to 17:00 UTC.

They are the radar input for the illustrative case (16:06 UTC) processed with the [QI_radar](https://github.com/meteocat/QI_radar) software, version 1.0.1 ([10.5281/zenodo.25761249](https://doi.org/10.5281/zenodo.25761249)).

## Contents

120 files, 62,300,160 bytes (62.3 MB). There is one folder per radar, with 30 files each: 10 cycles, one every 6 minutes, of 3 volumes.

| Folder | Radar | Latitude (°N) | Longitude (°E) | Altitude (m) | First scan start (UTC) | Last scan end (UTC) | Size (bytes) |
|---|---|---|---|---|---|---|---|
| `CDVRAW20250921` | CDV, Creu del Vent | 41.60192 | 1.40283 | 825 | 16:00:06 | 16:59:10 | 16,367,616 |
| `LMIRAW20250921` | LMI, La Miranda | 41.09175 | 0.86348 | 910 | 16:00:07 | 16:59:08 | 13,559,808 |
| `PBERAW20250921` | PBE, Puig Bernat | 41.37335 | 1.88197 | 631 | 16:00:08 | 16:59:24 | 17,977,344 |
| `PDARAW20250921` | PDA, Puig d'Arques | 41.88882 | 2.99717 | 542 | 16:00:07 | 16:59:24 | 14,395,392 |

Coordinates, altitudes and times are those stored in the files.

### Volumes

| Volume (`scan_name`) | Elevations (°) | Range of last gate | Moments |
|---|---|---|---|
| `PPIVOL_A` | 0.6 | 249 km | DBTH, DBZH |
| `PPIVOL_B` | 0.6, 0.8, 1.0, 1.3, 1.7, 2.0, 3.0 | 148 km (CDV), 129 km (LMI, PBE, PDA) | DBTH, DBZH, VRADH (and WRADH for PBE) |
| `PPIVOL_C` | 4, 5, 6, 8, 10, 13, 16, 21, 27 | 148 km (CDV), 129 km (LMI, PBE, PDA) | DBTH, DBZH, VRADH |

All sweeps have 360 rays, a gate spacing of 1 km and a first gate at 2 km. Moment names follow xradar: DBTH is total reflectivity, DBZH is corrected reflectivity, VRADH is radial velocity and WRADH is spectrum width.

## File format and names

The files are in the binary Vaisala Sigmet IRIS RAW format, as recorded, with no conversion.

Example: `CDV250921160622.RAW0FPF`

| Part | Meaning |
|---|---|
| `CDV` | Radar code |
| `250921160622` | Approximate scan start in UTC, `YYMMDDhhmmss` |
| `RAW` | IRIS RAW product |
| `0FPF` | Suffix assigned by the acquisition system |

The name does not state the volume; read it from `scan_name` inside the file.

## Reading the files

With Python and [xradar](https://docs.openradarscience.org/projects/xradar/) (tested with version 0.11.1):

```python
import xradar as xd

vol = xd.io.open_iris_datatree("CDVRAW20250921/CDV250921160622.RAW0FPF", reindex_angle=False)
print(vol.attrs["scan_name"])             # PPIVOL_B
print(vol["sweep_fixed_angle"].values)    # elevations
dbzh = vol["sweep_0"]["DBZH"]             # reflectivity of the lowest sweep
```

## Files used in the figures

Figures 3 and 5 of the associated manuscript (in review) use these `PPIVOL_B` files:

| File | Figure 3 (LUE, CDV radar) | Figure 5 (LUE and 1 km CAPPI composites) |
|---|---|---|
| `CDVRAW20250921/CDV250921160622.RAW0FPF` | yes | yes |
| `LMIRAW20250921/LMI250921160624.RAW0FPG` | | yes |
| `PBERAW20250921/PBE250921160625.RAW0FPJ` | | yes |
| `PDARAW20250921/PDA250921160624.RAW0FPH` | | yes |

The remaining 116 files are not used in these figures.

To run QI_radar, install the package versions in its `requirements.txt`. The software also needs a digital elevation model, which is **not included** here. It can be obtained from the [Institut Cartogràfic i Geològic de Catalunya (ICGC)](https://www.icgc.cat).

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE](LICENSE).

## How to cite

> Meteorological Service of Catalonia (Meteocat). *Raw C-band weather radar data of the XRAD network (Catalonia), 21 September 2025* (Version 1.0.0) [Data set]. Zenodo.

The DOI and publication year are given in the Zenodo record of this dataset.

## Contact

vivesnil@gmail.com
