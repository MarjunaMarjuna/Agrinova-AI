# Agrinova AI 🌱
### Smart Crop Disease Diagnosis & Care

Agrinova AI is a multilingual crop-health application designed to help farmers inspect crop leaves, receive an AI-assisted disease classification, understand possible symptoms and weather-related risk factors, and review treatment and prevention information.

The project combines a React + TypeScript frontend, a FastAPI backend, a TensorFlow/Keras image-classification model, Groq-powered recommendation generation, and live weather data from Open-Meteo. The interface supports English, Tamil, and Hindi.

> **Important:** Agrinova AI is an educational decision-support prototype. Its predictions and treatment information should not replace confirmation from an agricultural extension officer, plant pathologist, or other qualified expert. Always follow local agricultural guidance and product labels before applying any treatment.

---

## Table of Contents

- [Highlights](#highlights)
- [How It Works](#how-it-works)
- [Supported Crops and Model Classes](#supported-crops-and-model-classes)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Backend API](#backend-api)
- [Model Training](#model-training)
- [Data and Model Files](#data-and-model-files)
- [Current Implementation Notes](#current-implementation-notes)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Contributing](#contributing)
- [License](#license)

---

## Highlights

### 1. Crop-leaf image diagnosis
- Capture a leaf image using the device camera or upload an image from the device.
- Choose a crop before starting the analysis.
- The frontend also provides sample leaf images for demonstration.
- The backend preprocesses the image and runs inference with a TensorFlow/Keras model.

### 2. AI-assisted diagnosis details
- Returns a predicted disease class and model confidence.
- Uses the Groq API to generate supporting explanatory content when the API is configured.
- Provides disease symptoms, possible causes, weather triggers, and treatment/prevention guidance in the response.
- Uses a fallback response when Groq is unavailable or returns invalid output.

### 3. Weather-aware crop health context
- Retrieves current weather and daily precipitation probability from the Open-Meteo forecast API.
- Uses temperature and relative humidity to calculate a simple low, moderate, or high disease-vulnerability level.
- The backend has default coordinates for Coimbatore, Tamil Nadu; coordinates can be supplied to the weather endpoint and prediction request.

### 4. Multilingual experience
- Interface translations are provided for:
  - English
  - Tamil
  - Hindi
- Diagnosis narration can be read aloud using the browser's Speech Synthesis API, where supported.

### 5. Treatment and farm-care information
- Displays organic/biological treatment information, chemical treatment information, and preventive measures returned by the backend.
- Includes a sprayer dosage calculator component.
- Allows a report to be saved to local browser storage and shared through WhatsApp.

### 6. Scan history and settings
- Stores language preference and scan reports in browser `localStorage`.
- Provides a crop-health history screen and report status tracking.
- Includes settings and farmer-support information in the interface.

---

## How It Works

The main diagnosis flow is:

1. The user selects a crop and captures or uploads a leaf image.
2. The frontend sends the image as a Base64 data URI to `POST /predict/json`.
3. FastAPI decodes the image and passes the bytes to the model loader.
4. The model loader resizes the image to **224 × 224**, applies MobileNetV2 preprocessing, and runs inference using `backend/model.keras`.
5. The predicted class and confidence are selected using the crop hint and the class-name list.
6. The backend fetches weather information from Open-Meteo.
7. The backend requests explanatory and treatment content from Groq, if a Groq API key is configured. If not, the fallback diagnosis content is used.
8. The backend returns the diagnosis, confidence, symptoms, weather context, and treatment information to the frontend.
9. The frontend displays the diagnosis and related guidance.

### High-level architecture

```text
┌──────────────────────────────────────────────┐
│           React + TypeScript Frontend        │
│                                              │
│  Camera / Image Upload / Crop Selection      │
│  Diagnosis / Treatment / History / Settings  │
└──────────────────────┬───────────────────────┘
                       │ HTTP + JSON
                       ▼
┌──────────────────────────────────────────────┐
│                 FastAPI Backend              │
│                                              │
│  /predict/json          /weather              │
│       │                     │                 │
│       ▼                     ▼                 │
│  TensorFlow Model       Open-Meteo API        │
│  (MobileNetV2-based)                         │
│       │                                       │
│       ▼                                       │
│  Groq recommendation generation              │
│  (fallback response if unavailable)          │
└──────────────────────┬───────────────────────┘
                       │ JSON response
                       ▼
┌──────────────────────────────────────────────┐
│          Diagnosis and Care Information      │
└──────────────────────────────────────────────┘
```

---

## Supported Crops and Model Classes

The model's `class_names.json` contains **16 classes**:

| Crop group | Model classes |
|---|---|
| Rice | Bacterial leaf blight, Brown spot, Leaf smut |
| Potato | Early blight, Late blight, Healthy |
| Tomato | Bacterial spot, Early blight, Late blight, Leaf mold, Septoria leaf spot, Spider mites, Target spot, Tomato mosaic virus, Tomato yellow leaf curl virus, Healthy |

The user interface currently lists Tomato, Rice, Cotton, Potato, and Chilli as crop choices. However, the checked-in model class list and disease metadata mapping cover rice, potato, and tomato. Cotton and chilli should not be considered supported by the current trained classifier until corresponding classes and mappings are added and tested.

---

## Technology Stack

### Frontend

- **React 19** – component-based user interface
- **TypeScript** – typed frontend code
- **Vite** – development server and build tooling
- **Tailwind CSS** – styling
- **Lucide React** – interface icons
- **Capacitor** – Android application packaging configuration
- **Browser Speech Synthesis API** – spoken diagnosis reports
- **Browser localStorage** – language preference and scan history

### Backend

- **Python**
- **FastAPI** – REST API
- **Uvicorn** – ASGI server
- **TensorFlow / Keras** – image classification and model inference
- **MobileNetV2** – ImageNet-pretrained feature extractor used by the training script
- **Pillow** – image loading and resizing
- **NumPy** – image array processing
- **HTTPX** – asynchronous weather API requests
- **Groq Python SDK** – AI-generated explanation and recommendation content
- **python-dotenv** – environment variable loading
- **Pydantic** – request validation

### External services

- **Open-Meteo Forecast API** – weather information; no API key is required by the current implementation.
- **Groq API** – optional AI-generated explanatory and treatment content; requires a Groq API key.

---

## Project Structure

```text
Agrinova-AI/
│
├── android/                       # Capacitor Android project
│
├── backend/
│   ├── Datasets/
│   │   └── PlantVillage/          # Image dataset (if included locally)
│   ├── .env.example               # Environment variable template
│   ├── class_names.json           # Class order used by the model
│   ├── create_classes.py          # Generates class_names.json from dataset folders
│   ├── groq_service.py            # Groq explanation/recommendation service
│   ├── main.py                    # FastAPI application and endpoints
│   ├── model.keras                # Trained image-classification model
│   ├── model_loader.py            # Model loading, preprocessing, prediction
│   ├── requirements.txt           # Python dependencies
│   ├── train_model.py             # Model training script
│   └── weather_service.py         # Open-Meteo integration and risk calculation
│
├── src/
│   ├── components/
│   │   └── common/                # Shared UI components
│   ├── data/
│   │   └── diseases.ts            # Disease information and sample data
│   ├── i18n/
│   │   └── translations.ts        # English, Tamil, Hindi translations
│   ├── screens/                   # Home, scan, diagnosis, treatment, etc.
│   ├── services/
│   │   ├── apiService.ts          # Frontend API calls
│   │   ├── audioService.ts        # Speech synthesis
│   │   └── storageService.ts      # Browser local storage
│   ├── types/
│   │   └── index.ts               # Shared TypeScript types
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
│
├── capacitor.config.ts
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
├── vite.config.ts
└── .gitignore
```

---

## Prerequisites

Install the following before running the project:

- Node.js and npm
- Python 3.10 or a compatible Python version supported by the TensorFlow release you install
- pip
- Git (optional, for cloning the repository)
- A Groq API key for AI-generated explanations and recommendations (optional)

TensorFlow installation compatibility depends on the operating system and Python version. If installation fails, use a Python version supported by the TensorFlow version available for your platform.

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/MarjunaMarjuna/Agrinova-AI.git
cd Agrinova-AI
```

If the repository URL or capitalization differs, use the exact clone URL shown on your GitHub repository page.

### 2. Install frontend dependencies

From the project root:

```bash
npm install
```

### 3. Create a Python virtual environment

From the project root:

```bash
python -m venv .venv
```

Activate it:

**Windows (PowerShell):**
```powershell
.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
.venv\Scripts\activate
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

### 4. Install backend dependencies

```bash
cd backend
pip install -r requirements.txt
```

Return to the project root when you need to run the frontend:

```bash
cd ..
```

### 5. Configure environment variables

Create a `.env` file inside the `backend/` directory using `.env.example` as a template:

```env
GROQ_API_KEY=your_groq_api_key
```

The Groq key is optional. Without it, the backend uses its fallback diagnosis content. Never commit the real `.env` file or API key to GitHub.

---

## Running the Application

Run the frontend and backend in **separate terminals**.

### Terminal 1: Start the backend

From the project root:

```bash
cd backend
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The backend will be available at:

- API root: `http://127.0.0.1:8000/`
- Interactive API documentation: `http://127.0.0.1:8000/docs`
- Weather endpoint: `http://127.0.0.1:8000/weather`

### Terminal 2: Start the frontend

From the project root:

```bash
npm run dev
```

Vite prints the local development URL in the terminal (commonly `http://localhost:5173`).

> The frontend API service currently uses `http://127.0.0.1:8000` as its API base URL. For a deployed frontend or a physical mobile device, change this to the reachable backend URL and configure CORS appropriately. `127.0.0.1` on a phone refers to the phone itself, not your development computer.

### Create a production frontend build

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

---

## Backend API

The backend is implemented in `backend/main.py`.

### `GET /`

Returns backend status and a short description of the configured services.

### `GET /weather`

Fetches current weather and daily precipitation probability.

Query parameters:

| Parameter | Type | Default |
|---|---|---|
| `lat` | float | `11.0168` |
| `lon` | float | `76.9558` |

Example:

```bash
curl "http://127.0.0.1:8000/weather?lat=11.0168&lon=76.9558"
```

### `POST /predict/json`

Accepts a JSON body containing a Base64-encoded image or data URI.

Example request shape:

```json
{
  "image_base64": "data:image/jpeg;base64,BASE64_IMAGE_DATA",
  "crop_hint": "tomato",
  "language": "en",
  "lat": 11.0168,
  "lon": 76.9558
}
```

Supported language codes in the application are `en`, `ta`, and `hi`.

### `POST /predict`

Accepts a multipart form upload with an image file and optional crop, language, latitude, and longitude fields.

The response includes the predicted class metadata, confidence, generated or fallback explanation fields, weather context, and engine information.

---

## Model Training

The training script is `backend/train_model.py`.

The checked-in script uses:

- MobileNetV2 with ImageNet pretrained weights
- Input image size: **224 × 224**
- Batch size: **32**
- Epochs: **10**
- Validation split: **20%**
- Random horizontal flip and random rotation augmentation
- Frozen MobileNetV2 feature extractor
- Global average pooling and a softmax classification layer
- Adam optimizer and sparse categorical cross-entropy loss

The script saves the trained model as `backend/model.keras` and obtains the class order from the dataset directory structure. The matching class order is stored in `backend/class_names.json` and is used during inference.

### Dataset path note

The current ZIP contains the dataset directory as `backend/Datasets/PlantVillage` (capital **D**), while `train_model.py` and `create_classes.py` refer to a lowercase `datasets/PlantVillage` path. On case-sensitive systems, these paths do not match. Before training or regenerating the class list, either rename the directory to `datasets` or update both scripts to use the actual `Datasets/PlantVillage` path. Keep the training and inference class order consistent.

### Train the model

After fixing the dataset path and installing the backend requirements:

```bash
cd backend
python train_model.py
```

The model is saved to `backend/model.keras`.

> The training script prints final training accuracy. This README does not claim a particular test accuracy or validation performance. Evaluate the model on a separate test set and report appropriate metrics before making performance claims.

---

## Data and Model Files

- `backend/model.keras` is the trained Keras model loaded by the inference service.
- `backend/class_names.json` defines the output class order.
- `backend/Datasets/PlantVillage/` contains the image dataset in the supplied project archive.
- `src/data/diseases.ts` contains disease descriptions, translations, treatment content, and sample/demo data used by the frontend.

Check the dataset's original license and usage conditions before redistributing it publicly. If the dataset is too large for GitHub or should not be redistributed, document how to obtain it and keep it outside the repository.

---

## Current Implementation Notes

These notes describe the code in the supplied project archive:

1. **Model inference:** The backend loads a local Keras model and applies MobileNetV2 preprocessing before prediction.
2. **Class filtering:** Prediction uses the selected crop hint to filter model classes. The available class names are currently for rice, potato, and tomato.
3. **Groq is optional:** The Groq service uses the model identifier `groq/compound-mini`. If the key is absent or the response cannot be parsed as JSON, fallback content is returned.
4. **Weather defaults:** The weather service defaults to latitude `11.0168` and longitude `76.9558` (Coimbatore area). Supply actual field coordinates for location-specific weather.
5. **Weather risk:** The current risk classification is a rule-based interpretation of temperature and relative humidity, not a trained disease forecasting model.
6. **Frontend API address:** `src/services/apiService.ts` points to `http://127.0.0.1:8000`; update it for deployment or mobile-device access.
7. **Heatmap/region display:** The prediction response currently initializes `boundingBoxes` as an empty list. Do not describe this as a trained lesion-localization or segmentation model unless that functionality is implemented and validated.
8. **Offline wording:** Scan history and language preference are stored locally in the browser. The current prediction workflow calls the backend; local storage alone does not make model inference fully offline.
9. **Crop options:** The UI includes cotton and chilli options, but these are not represented in the current model's 16 output classes and metadata mapping.
10. **Treatment guidance:** Generated or predefined treatment content is informational and must be reviewed against local agricultural recommendations and product labels.

---

## Limitations and Future Improvements

Potential next steps include:

- Add and validate model classes for cotton, chilli, and additional locally relevant crops.
- Create a separate test dataset and publish a confusion matrix, precision, recall, F1-score, and per-class results.
- Add image-quality checks and an explicit “unable to determine” response for uncertain inputs.
- Implement and validate genuine explainability or lesion-localization methods before presenting heatmaps as model explanations.
- Replace the hard-coded frontend API URL with environment-based configuration.
- Add authentication and secure user-specific cloud storage if farm records need to sync across devices.
- Add robust offline inference if offline diagnosis is a required feature.
- Validate AI-generated treatment recommendations with agricultural experts and trusted local sources.
- Add automated backend and frontend tests.
- Add deployment instructions for a hosted API and web/mobile frontend.

---

## Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Submit a pull request with a clear description.

---

## License

No license file was identified in the supplied project archive. Add a `LICENSE` file and specify the intended license before presenting the project as open source or allowing reuse.

---

**Agrinova AI — Smart Crop Disease Diagnosis & Care** 🌿
