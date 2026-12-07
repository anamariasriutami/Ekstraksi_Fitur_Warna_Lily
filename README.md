# Lily Color Feature Extraction (HSV + GLCM)

Computer Vision coursework, Informatics Engineering, ITN Malang.

This notebook extracts **color** and **texture** features from 10 images of lily flowers (Asiatic, Oriental, bicolor, and dyed varieties) and exports the results to an Excel file. The features can be used as input for a classification model in a later step.

## How it works

1. Load every image (`.jpg`, `.jpeg`, `.png`, `.bmp`) from the `Lily_Asli/` folder
2. Resize each image to 300 × 300 pixels
3. Convert the image from BGR to **HSV** (Hue, Saturation, Value) color space
4. Calculate the **mean** and **standard deviation** of each HSV channel
5. Build a **GLCM** (Gray-Level Co-occurrence Matrix) from the Value channel and calculate its **contrast**
6. Save all features to `Hasil_Ekstraksi_Lily_HSV.xlsx`

## Extracted features

| Feature | Meaning |
|---|---|
| `hue_mean` | Average color tone (OpenCV hue range: 0 to 179) |
| `saturation_mean` | Average color intensity (0 to 255) |
| `value_mean` | Average brightness (0 to 255) |
| `hue_std`, `saturation_std`, `value_std` | How varied each channel is across the image |
| `texture_contrast` | GLCM contrast; higher values mean sharper local brightness changes |

## Results

| Image | Hue mean | Sat. mean | Val. mean | Hue std | Sat. std | Val. std | Texture contrast |
|---|---|---|---|---|---|---|---|
| Asiatic Orange | 16.9 | 173.4 | 153.7 | 16.4 | 70.8 | 64.0 | 312.4 |
| Asiatic Purple | 108.6 | 62.4 | 126.2 | 42.2 | 34.6 | 78.4 | 200.9 |
| Asiatic White | 45.4 | 74.1 | 125.0 | 28.7 | 58.5 | 69.9 | 316.6 |
| Asiatic Yellow | 24.3 | 112.9 | 83.4 | 34.8 | 93.3 | 86.4 | 255.6 |
| Bicolor Maroon White | 45.9 | 89.9 | 119.0 | 36.6 | 70.5 | 79.3 | 257.8 |
| Blue Dye | 40.8 | 58.4 | 156.8 | 32.2 | 51.6 | 50.3 | 316.0 |
| Oriental Pink Soft | 66.2 | 63.0 | 163.8 | 70.6 | 50.1 | 52.7 | 211.9 |
| Oriental Pink Spotted | 106.6 | 66.7 | 140.9 | 60.6 | 43.8 | 55.3 | 374.1 |
| Oriental Pink Stargazer | 75.8 | 127.8 | 162.4 | 80.9 | 54.9 | 77.5 | 234.4 |
| Oriental White Spots | 21.2 | 70.8 | 92.9 | 23.0 | 43.0 | 61.0 | 182.5 |

**Example observation:** the orange Asiatic lily has the highest saturation (173.4), which matches its strong, vivid color.

## Tech stack

Python, OpenCV, NumPy, pandas, scikit-image, Google Colab

## How to run

1. Open `2318006AnaEkstraksiFiturPython.ipynb` in Google Colab
2. Upload the `Lily_Asli` folder to your Google Drive
3. Change `folder_path` in the notebook to match your folder location
4. Run all cells

## Limitations

- Features are calculated on the whole image, so the background also affects the values. Segmenting the flower first would give more accurate features.
- Hue is circular (red appears near both 0 and 179), so the plain average can be misleading for red and pink flowers.

## Author

Ana Maria Sri Utami
