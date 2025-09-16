## 📘 Instructions

You can run the tutorials in this repository directly in **Google Colab**, with **no need to install anything locally** or clone the repository.

## 🚀 Run Tutorials in Google Colab

1. Go to [Google Colab](https://colab.research.google.com/).

2. Open a notebook:

    <details><summary> Click to see image </summary>
    <img width="1350" height="520" alt="Opening a notebook" src="https://github.com/user-attachments/assets/68d69c43-1d89-435b-a95e-9c8783d21331" />
    </details>

3. In the *Open Notebook* dialog, switch to the GitHub tab and enter the URL of this repository in the search bar. Press Enter or click the magnifying glass to search.

    <details><summary> Click to see image </summary>
    <img width="1341" height="670" alt="GitHub search in Colab" src="https://github.com/user-attachments/assets/1652a779-b943-4c4a-b4ef-49e89de3d191" />
    </details>

4. A list of available Jupyter notebooks in this repository will appear below. Click on the tutorial you want to run. You can now execute the notebook as usual!

## ⚙️ Setup (First Notebook Cell)

Each tutorial includes an initial setup cell that:
* Installs required packages, including the Illuminator
* Clones this repository (for data files needed by the notebooks)
* Sets the working directory and path for dependencies

⚠️ Note: This cell is configured to run only when a Google Colab environment is detected. The cell may take a few minutes to complete.

All installations and configurations are performed inside the Colab environment, without affecting your local system.

```python
# If running notebook within Google colab, install illuminator and clone educational_material repo to access notebook supporting data
if "google.colab" in str(get_ipython()):
  !pip install Illuminator
  !git clone https://github.com/Illuminator-team/educational_material.git
  import sys
  sys.path.append('/content/educational_material/tutorials/physical_congestion/') 
  %cd /content/educational_material/tutorials/physical_congestion/
``` 
