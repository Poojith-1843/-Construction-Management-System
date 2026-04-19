Construction Management System
==============================

This project is a web-based Construction Management System that combines a backend API for managing project and division data with a machine learning model for predicting construction material requirements. The system is built with Python using the Flask framework and connects to an Oracle database.

### Features

*   **Project Management**:
    
    *   View all projects.
        
    *   Register new projects.
        
    *   Retrieve project and division data.
        
*   **Division Management**:
    
    *   Register new divisions with a project ID and number of workers.
        
    *   Delete divisions.
        
*   **Materials Prediction**:
    
    *   A machine learning model predicts the required quantity of bricks, cement, steel, and wood based on construction parameters.
        

### Prerequisites

*   Python 3.x
    
*   Oracle Database
    
*   A CSV dataset named construction\_materials\_dataset.csv located at C:\\Users\\rajuv\\.
    
*   Database tables project and division with appropriate columns as used in the Python script.
    

### Installation

1.  ```Bash
    git clone https://github.com/harshadatta123/construction-management-system.git
    cd construction-management-system
    ```
    
2.  ```Bash
    pip install Flask flask-cors oracledb scikit-learn pandas
    ```
    
3.  **Database Setup**:
    
    *   Ensure an Oracle database is running and accessible.
        
    *   Update the connection string in guru.py with your database credentials if different from the default user="system", password="hero", dsn="localhost:1521/XE".
        
    *   Create the project and division tables as per the SQL queries in guru.py. The project table should contain a column named pid, and the division table should have pid, division\_no, and no\_workers columns.
        
4.  **Dataset**:
    
    *   Place your construction\_materials\_dataset.csv file at the specified path C:\\Users\\rajuv\\construction\_materials\_dataset.csv. This is a hardcoded path and needs to be adjusted if the file is located elsewhere.
        

### Usage

1.  ```Bash
    python guru.py
    ```
    The application will start on http://127.0.0.1:5000 in debug mode.
    
2.  **Access the Web Interface**:
    
    *   Open Untitled-1.html in your web browser to view projects and register new ones.
        
    *   After registering a project, click the button that appears and you will be redirected to bantu.html, where you can manage divisions and use the materials predictor.
        
3.  **Materials Prediction**:
    
    *   The bantu.html page includes a form to predict construction materials. Enter the required values for land area, number of floors, number of rooms, and house design, then click "Predict Materials". The results will be displayed on the page.
