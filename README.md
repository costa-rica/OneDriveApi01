# OneDriveApiCaller01

This Python application is built to connect to the OneDrive Azure API and retrieve a specific file (LEFT-OFF.docx) from a OneDrive account.

## Run the application

### 1. get refresh token

- run `python get_auth_token.py`
- a browsers window will open, approve
- on successfull approval, a refresh token will be printed to the console
- copy the refresh token and paste it into the .env file

### 2. run app.py

- run `python app.py`
- the LEFT-OFF.docx file will be downloaded to the current directory

## Azure / App Registration setup

1. Go to Enrta site
2. Register new app
3. Add API permissions
4. Add Redirect URI
5. create certificate & secrets

- source: https://www.youtube.com/watch?v=IVtGHvq-puA
- see second chapter "Create & set up an Azure App & Python environment"

## Project / Code Setup

We have:

- Python 3.11
- OneDrive Azure API credentials (in .env file):
  - Application ID (APPLICATION_ID)
  - Client Secret (CLIENT_SECRET)
- OneDrive account

## Requirements

Create a app.py file that runs a script that downloads the "LEFT-OFF.docx" file using the Microsoft Graph REST API. See file details in the Targeted file info section.

## Targeted file info:

TARGET_FILE_ID = '60DF6D5FEED7AC60!s4170a85f60564e26947547219f91c294'
TARGET_FILE_NAME = 'LEFT-OFF.docx'
