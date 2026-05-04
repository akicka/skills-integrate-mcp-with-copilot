# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Role-based login for admin and participant
- Protected participant actions with Bearer token authentication
- Sign up and unregister for activities (authenticated users)

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Run the application:

   ```
   python app.py
   ```

3. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                                                         |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities with their details and current participant count |
| POST   | `/auth/login/admin`                                               | Login as admin and receive Bearer token                            |
| POST   | `/auth/login/participant`                                         | Login as participant and receive Bearer token                      |
| GET    | `/auth/me`                                                        | Return current authenticated session user                          |
| GET    | `/admin/activities`                                               | Admin-only activities endpoint                                     |
| GET    | `/participant/activities`                                         | Participant/admin endpoint                                         |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Protected signup endpoint                                          |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Protected unregister endpoint                                  |

## Demo credentials

- Admin: `teacher` / `teach123`
- Participant: `student` / `learn123`

Use the token returned from login as an Authorization header:

`Authorization: Bearer <access_token>`

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
