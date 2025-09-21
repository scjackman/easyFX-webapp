# EasyFX 

'EasyFX' is a simple web-app for converting between currencies using yfinance.

## Stack

This app utilises a HTML/JS frontend with a Flask backend. The backend utilises the yfinance python library to retrieve live FX rates.

## Setup and Usage

This app may be deployed directly to Heroku. No config vars are required, although you may explicitly set the following config in deployment settings: 'APP_SETTINGS:config.ProductionConfig'.

This app may also be run locally using Flask local hosting. To run locally, use pip install yfinance to install to your venv. 

## Future

This app is provided as an example full stack web app only.

