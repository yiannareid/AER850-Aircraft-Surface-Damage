# AER850-Aircraft-Surface-Damage
CNN-based classification of aircraft surface cracks and dents.

## Preprocessed Dataset

The preprocessed aircraft surface damage dataset is stored in Google Drive.

The folder contains:
- Training, validation and test data
- Processed NumPy arrays
- labels.csv files

[Access Preprocessed Dataset](https://drive.google.com/drive/folders/17yqPTRVLfFhGlOhKD-J-8FkNmi0sj-3G?usp=sharing)

## How to Run the Code

### 1. Download the Dataset
- Open the Google Drive link provided above.
- Download the preprocessed dataset as a ZIP file.
- Rename the downloaded file to `phase_ii_processed.zip`.
- Do not extract the ZIP file.

### 2. Upload the Dataset
- Open your own Google Drive.
- Select New > File upload.
- Upload `phase_ii_processed.zip` directly to My Drive.
- Do not place the ZIP file inside another folder.

### 3. Open the Notebook
- Open Google Colab.
- Select File > Open notebook > GitHub.
- Paste the URL of this GitHub repository.
- Select the Phase III notebook.

### 4. Run the Code
- Select Runtime > Change runtime type.
- Select a GPU as the hardware accelerator.
- Select Runtime > Run all.
- Authorize Google Drive access when prompted.

The code automatically extracts the ZIP file and loads the
preprocessed dataset. No changes to the dataset path are
required, provided the ZIP file has the correct name,
location and internal folder structure.

