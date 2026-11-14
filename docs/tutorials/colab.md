# Colab notebook

For running posture classification without installing anything. The notebook is self-contained and downloads the model automatically.

## Steps

1. Open the notebook in Colab:
   [PAAL_Posture_Classification.ipynb](https://colab.research.google.com/github/AkbarDevop/paal-pipeline/blob/main/PAAL_Posture_Classification.ipynb)
2. Run the first cell and allow access to your Google Drive.
3. Paste the Drive path to your data folder into the text field.
4. Click the play button on each cell, top to bottom.

Code cells are collapsed, so you only see titles and the path field.

!!! tip "Data in “Shared with me”"
    Colab can't see folders that are only shared with you. In Google Drive, right-click the folder → **Organize → Add shortcut** → **My Drive**, then use the shortcut's path.

## What you get

The same outputs as the command-line pipeline: predictions CSV, posture heatmap and Excel reports. The notebook uses the same pig-presence detector and camera ID rules. See [outputs](posture.md#outputs).
