🌌 Deep Learning Model for Predicting Exoplanet Atmospheric Composition
Atmospheric Gases, Cloud Layers and Thermal Conditions from Transit Spectra

📌 Overview
This project focuses on exoplanet atmospheric retrieval using deep learning techniques applied to transit spectroscopy data.
The model learns spectral absorption patterns to predict:
🌫 Atmospheric gas composition (H₂O, CO₂, CH₄, NH₃, etc.)
☁ Cloud and haze layer characteristics
🌡 Thermal profile and temperature structure
The goal is to provide a fast, data-driven alternative to traditional Bayesian atmospheric retrieval methods.

🎯 Objectives
Process transit spectra and stellar metadata
Extract meaningful spectral absorption features
Train deep learning models for atmospheric inference
Predict gases, cloud properties, and thermal conditions
Visualize spectral signatures and model predictions

📊 Dataset Description
1️⃣ train.csv
Contains transit spectral flux values for each exoplanet observation.

2️⃣ train_star_info.csv
Includes stellar and planetary contextual information such as:
Star temperature
Radius
Gravity
Orbital parameters
These features help improve atmospheric prediction accuracy.

3️⃣ wavelengths.csv
Defines wavelength grid corresponding to spectral measurements used to detect molecular absorption bands.

🧠 Methodology
Data preprocessing
Noise handling
Normalization
Spectral alignment
Feature extraction
Absorption feature learning
Spectral pattern representation
Deep learning model
Neural network trained on spectral + stellar data
Multi-target prediction for gases, clouds, and temperature
Prediction & visualization
Atmospheric composition estimation
Spectral reconstruction
Interpretability plots

⚙️ Installation
git clone https://github.com/your-username/exoplanet-atmospheric-retrieval.git
cd exoplanet-atmospheric-retrieval
pip install -r requirements.txt

▶️ How to Run
Open the notebook:
jupyter notebook notebooks/model.ipynb
Run all cells to reproduce preprocessing, training, and predictions.

📈 Expected Outputs
Atmospheric gas probability predictions
Cloud/haze detection indicators
Thermal structure estimation
Transit spectra visualization plots

🚀 Future Work
Transformer-based spectral retrieval
Uncertainty-aware atmospheric prediction
JWST observational data integration
Real-time atmospheric inference dashboard

👨‍💻 Author

Author
Pragatheesh A
AI & Data Science Enthusiast
