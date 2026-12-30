# Mergington High School Activities API

A simple FastAPI application that lets visitors view extracurricular activities
and lets authenticated teachers manage student registrations.

## Features

- View all available extracurricular activities and participants
- Teacher login, sign-up, and unregister controls
- Public view of activities and their participants

## Getting Started

1. Install the dependencies:

   ```
   pip install -r requirements.txt
   ```

2. Configure teacher credentials in your local environment. Do not commit
   credentials to the repository.

   ```
   export TEACHER_USERNAME=teacher
   export TEACHER_PASSWORD='replace-with-a-long-random-password'
   # For local HTTP development only:
   export COOKIE_SECURE=false
   ```

3. Run the application:

   ```
   uvicorn src.app:app --reload
   ```

4. Open your browser and go to:
   - Activities: http://localhost:8000
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

For local HTTP development, set `COOKIE_SECURE=false`. The setting defaults to
`true`; keep it enabled when serving the application over HTTPS. In production,
serve credentials and session cookies only over HTTPS.

## API Endpoints

| Method | Endpoint                                                             | Description                                       |
| ------ | -------------------------------------------------------------------- | ------------------------------------------------- |
| GET    | `/activities`                                                        | Publicly list activities and current participants |
| GET    | `/auth/status`                                                       | Check whether the current browser session is logged in |
| POST   | `/auth/login`                                                        | Log in with configured teacher credentials        |
| POST   | `/auth/logout`                                                       | End the current teacher session                   |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu`    | Teacher-only: sign up a student                   |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Teacher-only: unregister a student                |

## Data Model

Activities are stored in memory and include their description, schedule,
maximum participant count, and list of student emails. Activity data and teacher
sessions reset when the server restarts. Teacher credentials are supplied
through environment variables and are not stored in the repository. Teacher
sessions expire after eight hours and are process-local, so run a single worker
unless sessions are moved to shared storage.
