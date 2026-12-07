# Mohamed Bouzenad

**Environmental scientist | Remote sensing and spatial data analysis**
Gland, Switzerland | MSc Environmental Science, University of Lausanne (UNIL), January 2026

I work with satellite imagery, drone data and field measurements, and I build the data pipelines and deep learning models to process them. I am looking for a junior position in remote sensing, Earth observation or environmental data analysis in Switzerland.

## Featured project: deep learning super-resolution of Landsat 8 images

Master's thesis (grade 5.25/6), supervised by Prof. Grégoire Mariéthoz and Lucas Schmutz. The goal is to bring the historical Landsat 8 archive (30 m) to the resolution of Sentinel-2 (10 m) without distorting the values scientists use.

- **Data pipeline (Google Earth Engine):** automatic pairing of Landsat 8 and Sentinel-2 scenes (under 10 days apart, cloud cover under 20%), 56 sites chosen by land-cover class, sub-pixel alignment by phase correlation, about 6,000 tile pairs.
- **Models (PyTorch):** EDSR, ESRGAN and a hybrid EDSR-GAN with a spectral angle (SAM) loss, trained on a GPU cluster.
- **Evaluation:** PSNR, SSIM, ERGAS, SAM and NDVI error.
- **Result:** the hybrid model gave the best overall error (ERGAS 58.4 vs 61.0 for EDSR and 76.6 for ESRGAN) and the lowest NDVI error (0.038). Data quality limited performance more than model architecture.

Code: [link to the thesis repository]

## Skills

| Area | Tools |
|---|---|
| Remote sensing | Google Earth Engine, Landsat 5/8, Sentinel-2, spectral indices, drone photogrammetry (Pix4D) |
| GIS | QGIS, ArcGIS Pro, SAGA GIS, PostGIS |
| Programming | Python (PyTorch, rasterio, NumPy, scikit-image), SQL, R, MATLAB, JavaScript |
| Deep learning | CNN, GAN, super-resolution, loss design, model evaluation |
| Field work | EASA drone licence, high-precision GNSS (DGNSS), ground temperature sensors, resistivity tomography |

## Other projects

- **Rock glacier monitoring, Lac des Vaux (Verbier, 2023-2024):** DGNSS on 47 boulders, 6 cm drone elevation models, 13 temperature sensors, 185 m resistivity profile.
- **Urban expansion of Shanghai (1985-2021):** Landsat time series on Google Earth Engine, +2,182 km² built-up area.
- **Landslide susceptibility (Ubaye valley):** logistic regression in Python and QGIS.

## Resumes

[English](CV_EN.pdf) | [Français](CV_FR.pdf) | [Deutsch](CV_DE.pdf)

## Contact

mohamed.bouzenad1998@gmail.com | [LinkedIn](https://www.linkedin.com/in/mohamed-bouzenad-b03694251)
