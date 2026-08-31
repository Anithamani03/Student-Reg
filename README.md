# Student Registration System

A simple Flask web application for student registration. This project allows users to register student information through a web form and display the submitted data.

## Features

- Clean and user-friendly web interface
- Student registration form with HTML
- Form submission and data display
- Built with Flask, a lightweight Python web framework
- Template-based views using Jinja2

## Project Structure

```
Student Reg/
├── App.py                 # Main Flask application
├── Templates/
│   ├── index.html        # Registration form page
│   └── result.html       # Results display page
└── README.md             # This file
```

## Requirements

- Python 3.x
- Flask

## Installation

1. **Clone or download this repository**

2. **Navigate to the project directory**
   ```bash
   cd "Student Reg"
   ```

3. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

4. **Install Flask**
   ```bash
   pip install flask
   ```

## Running the Application

1. **Start the Flask development server**
   ```bash
   python App.py
   ```

2. **Open your browser and go to**
   ```
   http://127.0.0.1:5000
   ```

3. **To stop the server**, press `CTRL+C` in the terminal

## Usage

1. **Registration Page**: Fill out the student registration form on the home page
2. **Submit**: Click the submit button to process the form
3. **Results**: View the submitted student information on the results page

## File Descriptions

- **App.py**: Main Flask application with routes for the registration form and results display
- **Templates/index.html**: HTML form for student registration
- **Templates/result.html**: Page displaying submitted student information

## How It Works

1. The home route (`/`) displays the registration form from `index.html`
2. The form submits data to the `/result` route
3. The `/result` route processes the POST request and displays results using `result.html`

## Development

This is a development version using Flask's built-in development server with debug mode enabled. For production deployment, use a proper WSGI server like Gunicorn or uWSGI.

## License

MIT License - Feel free to use this project for educational purposes

## Author

Student Registration System

Your site is live at https://anithamani03.github.io/Student-Reg/


