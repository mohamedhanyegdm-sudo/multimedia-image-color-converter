# Multimedia Processing GUI

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohamedhanyegdm-sudo/multimedia-image-color-converter/blob/main/Multimedia_Project_Sections_1_to_7.ipynb)

An interactive Google Colab notebook for the Multimedia course project (Faculty of Computers and Information, Sinai University). Upload an image and press a button to run an operation on it. Section 2 works on sound. The last cell of the notebook runs every part together.

## Sections

1. RGB to Grayscale
2. Sound Waves and Loudness
3. Reading, Resizing, Rotating and Binary Images
4. Cropping, Resizing, Rescaling and Quantization
5. Image Histogram
6. CMY, CMYK and HSV
7. DCT and Wavelet Transform

## Team

- Mohamed Hany: Section 1
- Ahmed Yasser Ali: Sections 2, 3
- Adham Reda Faisal: Sections 4, 5
- Ali Mahmoud Mohamed: Section 6
- Ahmed Ibrahim: Section 7

## How to run in Google Colab

1. Click the **Open In Colab** badge above.
2. Choose **Runtime > Run all**.
3. In the Setup cell, press **Upload Image** and choose a picture.
4. Press any button in a section, or use the last cell for the full program.

## How to run locally

```bash
pip install -r requirements.txt jupyter
jupyter notebook Multimedia_Project_Sections_1_to_7.ipynb
```

The GUI uses `ipywidgets`, so it needs Jupyter Notebook or JupyterLab with widget support (or Colab).

## Project files

- `Multimedia_Project_Sections_1_to_7.ipynb`: the notebook
- `requirements.txt`: Python packages used
