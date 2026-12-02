# TripCraft – Travel Itinerary Planner

\<p align="center">   \<a href="[https://tripcraft-planner.streamlit.app/](https://tripcraft-planner.streamlit.app/)">     \<img src="[https://img.shields.io/badge/Live%20Demo-Streamlit-FF4B4B?logo=streamlit&logoColor=white](https://img.shields.io/badge/Live%20Demo-Streamlit-FF4B4B?logo=streamlit\&logoColor=white)" alt="Live Demo">   \</a>   \<img src="[https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-3776AB?logo=python\&logoColor=white)" alt="Python">   \<img src="[https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit&logoColor=white](https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit\&logoColor=white)" alt="Streamlit">   \<img src="[https://img.shields.io/badge/API-REST%20%7C%20HTTP-blue](https://img.shields.io/badge/API-REST%20%7C%20HTTP-blue)" alt="API Integration"> \</p>

**TripCraft** is a Python-based travel itinerary planner that helps users create personalized multi-day travel plans based on their destination, trip duration, budget, and interests.

The application integrates external APIs to retrieve destination coordinates, weather forecasts, and nearby attractions. It combines this information with itinerary selection and budget estimation to provide a convenient travel-planning experience.

**Live application:** [https://tripcraft-planner.streamlit.app/](https://tripcraft-planner.streamlit.app/)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [API Integrations](#api-integrations)
- [Application Workflow](#application-workflow)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running the Application](#running-the-application)
- [Deployment](#deployment)
- [Limitations](#limitations)
- [Data Sources and Attribution](#data-sources-and-attribution)
- [License](#license)
- [Author](#author)

## Project Overview

Planning a trip involves considering available attractions, weather conditions, travel interests, and expenses. TripCraft brings these elements together in a single application.

Users can provide:

- **Destination:** The city or location they plan to visit.
- **Duration:** Number of travel days.
- **Budget:** Estimated trip budget in Canadian dollars (CAD).
- **Interests:** Categories such as history, food, nature, shopping, and culture.

The application retrieves relevant destination and weather information, discovers nearby attractions, and generates a day-by-day itinerary with estimated expenses.

The repository contains two application entry points:

- `app.py` – Interactive web application built with Streamlit.
- `tripcraft.py` – Command-line version of the itinerary planner.

## 📸 Application Screenshots

### 1. Home Page & Trip Preferences

The home page lets users select a destination, trip duration, budget, and travel interests.

<p align="center">
  <img src="screenshots/dashboard.png" alt="TripCraft Home Page" width="700"/>
</p>

### 2. Weather Forecast & Budget Overview

Shows the weather forecast and estimated expenses to help users plan their trip.

<p align="center">
  <img src="screenshots/weather.png" alt="Weather Forecast and Budget" width="700"/>
  <img src="screenshots/nearby-loc.png" alt="Generated Travel Itinerary" width="700"/>

</p>

### 3. Personalized Travel Itinerary & OpenStreetmap

Displays a day-by-day itinerary with nearby attractions tailored to the user's interests.

<p align="center">
  <img src="screenshots/streamlit.png" alt="Streamlit app & OpenStreetMap" width="700"/>
  <img src="screenshots/itinerary.png" alt="Generated Travel Itinerary" width="700"/>

</p>

## Key Features

### Personalized Itinerary Generation

- Generate multi-day travel itineraries based on user inputs.
- Select activities according to travel interests.
- Incorporate nearby attractions into the itinerary.
- Rank attraction recommendations using interest relevance and geographic distance.

### Destination and Weather Information

- Resolve destination names into geographic coordinates.
- Retrieve daily weather forecasts.
- Display minimum and maximum temperatures and precipitation probability.
- Provide basic weather-aware travel suggestions.

### Nearby Attraction Discovery

- Retrieve nearby places and attractions using OpenStreetMap data.
- Categorize attractions using available map tags.
- Calculate geographic distance using the Haversine formula.
- Display available admission-price information.

### Budget Estimation

- Estimate activity, food, and transportation expenses.
- Display estimated total costs and remaining budget.
- Identify attractions for which admission pricing is unavailable.
- Download the generated itinerary as a text file.

### Error Handling

- Validate user inputs.
- Handle HTTP request failures and unavailable external services.
- Use an alternative Overpass service when the primary service is unavailable.

## Technology Stack

| Technology                 | Purpose                                                   |
| -------------------------- | --------------------------------------------------------- |
| Python                     | Core application logic, calculations, and data processing |
| Streamlit                  | Interactive web interface                                 |
| Requests                   | HTTP communication with external APIs                     |
| Open-Meteo                 | Destination geocoding and weather forecasts               |
| OpenStreetMap Overpass API | Nearby attraction discovery                               |
| JSON                       | API response data format                                  |
| Git and GitHub             | Version control and source code hosting                   |
| Streamlit Community Cloud  | Application deployment                                    |

## API Integrations

TripCraft integrates external HTTP APIs to retrieve information dynamically.

### 1. Open-Meteo Geocoding API

**Purpose:** Converts a destination name into geographic coordinates.

**Endpoint:**
`https://geocoding-api.open-meteo.com/v1/search`

**HTTP method:** GET

The application uses the returned location information, including latitude and longitude, to support subsequent weather and attraction queries.

### 2. Open-Meteo Weather Forecast API

**Purpose:** Retrieves weather forecast information for the selected destination.

**Endpoint:**
`https://api.open-meteo.com/v1/forecast`

**HTTP method:** GET

Weather information includes:

- Daily minimum temperature
- Daily maximum temperature
- Maximum precipitation probability
- Weather condition codes

### 3. OpenStreetMap Overpass API

**Purpose:** Retrieves nearby attractions and points of interest around the selected destination.

**Endpoint:** Overpass API interpreter service.

**HTTP method:** POST

The application submits an Overpass QL query to discover mapped places such as museums, historic locations, tourist attractions, parks, gardens, and viewpoints.

The returned JSON data is processed to categorize, rank, and display relevant attractions.

### API Communication and Data Processing

- Python's `requests` library is used to send HTTP GET and POST requests.
- Query parameters are passed to the geocoding and weather endpoints.
- Overpass QL queries are submitted through HTTP POST.
- JSON responses are parsed and processed by the application.
- Request exceptions and HTTP errors are handled to improve application reliability.

The current integrations do not require API keys for the requests used by this project.

## Application Workflow

The main Streamlit application follows this workflow:

```text
             User Input
                  |
                  v
       Validate Trip Details
                  |
                  v
       Destination Geocoding
          (Open-Meteo API)
                  |
          +-------+-------+
          |               |
          v               v
     Weather API     Nearby Places API
     (GET Request)   (POST Request)
          |               |
          v               v
    Process Weather   Process Attraction
       Response          JSON Data
          |               |
          |               v
          |         Rank Attractions
          |         by Interest and
          |            Distance
          |               |
          +-------+-------+
                  |
                  v
        Generate Itinerary
                  |
                  v
        Estimate Trip Costs
                  |
                  v
        Display in Streamlit
                  |
                  v
        Download Itinerary
```

## Project Structure

```text
tripcraft-python/
│
├── app.py                 # Streamlit web application
├── tripcraft.py           # Command-line application
├── requirements.txt       # Python package dependencies
├── trip_itinerary.txt     # Generated itinerary text file
│
├── screenshots/           # Application screenshots
│
├── README.md              # Project documentation
├── LICENSE                # Project license
└── .gitignore             # Git ignore configuration
```

## Getting Started

Follow these steps to run TripCraft locally.

### Prerequisites

- Python 3.x
- Git
- pip (Python package installer)

### 1. Clone the repository

The latest web application is maintained on the `feature/dynamic-itinerary` branch.

```bash
git clone --branch feature/dynamic-itinerary --single-branch https://github.com/Dipika2020/tripcraft-python.git
```

Navigate to the project directory:

```bash
cd tripcraft-python
```

### 2. Create a virtual environment

**Windows:**

```bash
py -m venv .venv
```

Activate it using Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

Or PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The application dependencies are maintained in `requirements.txt`.

### 4. Run the Streamlit application

```bash
python -m streamlit run app.py
```

Open the local URL displayed in the terminal, usually:

`http://localhost:8501`

## Running the Command-Line Application

The repository also includes a terminal-based version of TripCraft.

Run:

```bash
python tripcraft.py
```

Follow the prompts in the terminal to generate an itinerary.

## Deployment

The Streamlit web application is hosted on **Streamlit Community Cloud**.

| Deployment Detail     | Configuration                                                                 |
| --------------------- | ----------------------------------------------------------------------------- |
| Live application      | [tripcraft-planner.streamlit.app](https://tripcraft-planner.streamlit.app/)   |
| GitHub repository     | [Dipika2020/tripcraft-python](https://github.com/Dipika2020/tripcraft-python) |
| Deployment branch     | `feature/dynamic-itinerary`                                                   |
| Main application file | `app.py`                                                                      |
| Dependency file       | `requirements.txt`                                                            |
| Hosting platform      | Streamlit Community Cloud                                                     |

The deployment uses the dependencies specified in `requirements.txt`. Updates pushed to the configured deployment branch can trigger a redeployment.

## Limitations

- **Estimated expenses:** Budget calculations are estimates and should not be treated as confirmed travel prices.
- **Admission pricing:** Admission prices are not consistently available in OpenStreetMap. Unknown admission fees are excluded from the estimate, so actual expenses may be higher.
- **Food and transportation:** These costs use predefined daily estimates rather than live restaurant or transportation prices.
- **Attraction coverage:** Results depend on the information available in OpenStreetMap and the availability of Overpass API services.
- **Weather forecast:** The application requests up to 16 forecast days from Open-Meteo, even though the trip-duration input supports longer trips.
- **Bookings:** The application does not make reservations or bookings.
- **Data persistence:** The application does not provide user accounts or persistent trip storage.
- **Command-line version:** The terminal application is a simpler implementation and does not include all the live API integrations available in the Streamlit application.
- **AI integration:** Itinerary selection is based on application logic and predefined activity data; it does not use a generative AI model.

## Data Sources and Attribution

### OpenStreetMap

Nearby attraction data is retrieved from OpenStreetMap contributors through the Overpass API.

OpenStreetMap data is available under the Open Database License (ODbL).

[OpenStreetMap Copyright and License](https://www.openstreetmap.org/copyright)

### Open-Meteo

Geocoding and weather forecast information are provided by Open-Meteo.

[Open-Meteo](https://open-meteo.com/) | [API Documentation](https://open-meteo.com/en/docs)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

**Deepika Venkatesan**

Master of Applied Computing (AI Specialization)

- GitHub: [Dipika2020](https://github.com/Dipika2020)
- LinkedIn: [Deepika Venkatesan](https://www.linkedin.com/in/deepika-venkatesan21/)
