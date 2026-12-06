# CinemaTech — Movie Management Platform

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

## Overview

**CinemaTech** is a web-based movie and director management platform designed to simplify the organization, exploration, and visualization of cinematic data.

Built using vanilla JavaScript, HTML5, and CSS3, the application follows a Single Page Application (SPA) approach, providing dynamic navigation without requiring page reloads.

The platform integrates the OMDb API to retrieve movie posters and IMDb ratings, while leveraging browser-based storage to persist application data without requiring a dedicated backend.

## Features

### Movie Management

- Create, view, update, and delete movies (CRUD).
- Manage movie titles, genres, release years, directors, and ratings.
- Automatically retrieve movie posters and available IMDb ratings.
- Search movies in real time.
- Sort movies by title, release year, or rating.
- Confirm deletion through custom dialog boxes.

### Director Management

- Add, edit, and delete directors.
- Associate movies with their respective directors.
- Synchronize director information with associated movies.
- Search and explore directors.
- Display movies associated with a selected director.

### Interactive Dashboard

- Display the total number of movies.
- Display the total number of directors.
- Visualize movie data using Chart.js.
- Automatically update statistics when data changes.

### Authentication

- User registration and login.
- Duplicate username detection.
- Basic credential validation.
- Local authentication simulation for educational purposes.

### User Interface

- Single Page Application navigation.
- Dark and light themes.
- Collapsible sidebar.
- Global search functionality.
- Dynamic movie cards.
- Custom notifications and confirmation dialogs.
- French-language interface.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and interface design |
| JavaScript | Application logic and DOM manipulation |
| Chart.js | Data visualization |
| OMDb API | Movie metadata retrieval |
| LocalStorage | Client-side data persistence |
| Font Awesome | Interface icons |
| Google Fonts | Typography |
| Git & GitHub | Version control and collaboration |

## Project Structure

```text
CinemaTech/
├── Cinetech.html
├── cinetech.css
├── NavigationSPA.js
├── Films.js
├── Realisateurs.js
├── Dashboard.js
├── API.js
├── auth.js
└── README.md
```

| File | Description |
|---|---|
| `Cinetech.html` | Main application interface |
| `cinetech.css` | Application styling |
| `NavigationSPA.js` | Navigation, themes, and global search |
| `Films.js` | Movie management and CRUD operations |
| `Realisateurs.js` | Director management and movie associations |
| `Dashboard.js` | Statistics and chart generation |
| `API.js` | OMDb API integration |
| `auth.js` | Registration and login logic |

## Application Architecture

```text
                 User Interface
                       |
              JavaScript Modules
                       |
        +--------------+--------------+
        |              |              |
     Movies        Directors     Authentication
        |              |              |
        +--------------+--------------+
                       |
                  LocalStorage

     OMDb API ------> Movie Metadata
     Chart.js ------> Dashboard
```

The application uses a modular frontend architecture, separating navigation, data management, authentication, API communication, and visualization into dedicated JavaScript files.

## Getting Started

### Prerequisites

- A modern web browser.
- Git.
- Python 3 or another local development server.
- Internet access for external libraries and OMDb API requests.

### 1. Clone the Repository

```bash
git clone https://github.com/ilyas5555359/CinemaTech.git
cd CinemaTech
```

### 2. Configure the Script Paths

Ensure that the JavaScript paths in `Cinetech.html` match the repository structure.

Since the JavaScript files are located in the root directory, remove the `Javascript/` prefix from their script paths if present.

Ensure that shared application data and functions are initialized before dependent modules execute.

### 3. Configure the OMDb API

Obtain an API key from the official OMDb website:

https://www.omdbapi.com/apikey.aspx

Configure your API key inside `API.js` for local development.

### 4. Launch the Application

Start a local development server:

```bash
python3 -m http.server 8000
```

Open the following address in your browser:

```text
http://localhost:8000/Cinetech.html
```

No npm installation or dedicated database server is required.

## Data Persistence

CinemaTech uses the browser's LocalStorage API to persist:

- Movie records.
- Director information.
- Registered user credentials.

Application data remains available across browser sessions unless the corresponding browser storage is cleared.

## Current Limitations

CinemaTech is an academic frontend project. Its authentication system is a client-side simulation and is not suitable for production use.

User passwords are currently stored locally without secure hashing. External API credentials should also be managed through a backend service in a production environment.

## Future Improvements

- Backend REST API integration.
- Database integration.
- Secure authentication and password hashing.
- Role-based access control.
- Personalized movie recommendations.
- Advanced filtering and pagination.
- Watchlists and favorite movies.
- Automated unit and integration testing.
- Improved mobile compatibility.
- Cloud deployment.

## Learning Objectives

This project demonstrates practical knowledge of:

- Frontend web development.
- Modular JavaScript architecture.
- CRUD operations.
- REST API consumption.
- Asynchronous programming.
- DOM manipulation.
- Client-side data persistence.
- Single Page Application design.
- Data visualization.
- Collaborative software development.

## Authors

**Ilyas El Harougui**

- GitHub: [ilyas5555359](https://github.com/ilyas5555359)

**Oussama Essedraoui**

- GitHub: [OussamaESSEDRAOUI](https://github.com/OussamaESSEDRAOUI)

## Acknowledgments

- [OMDb API](https://www.omdbapi.com/)
- [Chart.js](https://www.chartjs.org/)
- [Font Awesome](https://fontawesome.com/)
- [Google Fonts](https://fonts.google.com/)

---

**CinemaTech — Organize, explore, and visualize cinema.**

Developed as part of an academic software engineering project.
