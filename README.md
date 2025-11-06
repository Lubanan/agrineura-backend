# AgriNeura Backend - ML Models API

Python Flask backend that connects the AgriNeura Portal to the actual crop yield prediction dataset.

## Setup Instructions

### 1. Install Python Dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 2. Add Dataset

Download your dataset and place it in the `backend` folder:
- File name: `yield_df.csv`
- Location: `d:\ANDROID STUDIO\ML\backend\yield_df.csv`

### 3. Run the Backend Server

```bash
python app.py
```

Server will start on `http://localhost:5000`

## API Endpoints

### Health Check
- **GET** `/api/health`
- Returns server status and dataset info

### Yield Prediction (Linear Regression)
- **POST** `/api/predict-yield`
- Body: `{ "rainfall": 1000, "temperature": 25, "nitrogen": 50, "phosphorus": 40, "potassium": 40 }`

### Crop Health Analysis (KNN)
- **POST** `/api/analyze-health`
- Body: `{ "ndvi": 0.74, "chlorophyll": "High", "soilMoisture": 65, "plantHeight": 42 }`

### Weather Classification (Naive Bayes)
- **POST** `/api/classify-weather`
- Body: `{ "temperature": 25, "humidity": 60, "windSpeed": 10, "pressure": 1013 }`

### Soil Analysis (SVM)
- **POST** `/api/analyze-soil`
- Body: `{ "ph": 6.5, "nitrogen": 50, "phosphorus": 40, "potassium": 40, "organicMatter": 3 }`

### Crop Recommendation (Decision Tree)
- **POST** `/api/recommend-crop`
- Body: `{ "soilType": "Loamy", "rainfall": 1000, "temperature": 25, "season": "Kharif" }`

### Dataset Statistics
- **GET** `/api/dataset-stats`
- Returns dataset statistics and top producers

## ML Models Used

1. **Linear Regression** - Yield prediction based on environmental factors
2. **KNN** - Crop health analysis comparing to 5 nearest neighbors
3. **Naive Bayes** - Weather pattern classification
4. **SVM** - Soil quality analysis
5. **Decision Tree** - Crop recommendations
6. **CNN** - (Requires image processing library - currently simulated)

## Dataset

- **Source**: Crop Yield Prediction Dataset
- **Records**: 28,242 entries
- **Countries**: 101
- **Crops**: 10 types
- **Years**: 1990-2013
- **Features**: Area, Item, Year, Rainfall, Pesticides, Temperature, Yield

## CORS Configuration

CORS is enabled to allow requests from the React frontend running on `http://localhost:5173`

## Notes

- All models are trained on-the-fly when the server starts
- For production, save trained models as .pkl files
- Dataset must be present in the backend folder
- CNN for disease detection would require additional image processing libraries (TensorFlow/PyTorch)
