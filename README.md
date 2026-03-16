# Workout API

A small .NET REST API for tracking workouts.

This project is a quick brush-up app to practice backend fundamentals before interviews. The goal is not depth in one area, but to touch each concept once so nothing feels unfamiliar.

## Why this project

- Uses .NET for API development
- Includes unit tests
- Runs in Docker
- Is deployable to Kubernetes in theory
- Mimics a real backend service with clean endpoints and data flow

## Core idea

Build a REST API where athletes can create and view workouts.

Example workout fields:

- `id`
- `date`
- `activityType` (run, lift, bike, etc.)
- `durationMinutes`
- `notes`

## Suggested endpoints

- `GET /api/workouts` - list all workouts
- `GET /api/workouts/{id}` - get one workout
- `POST /api/workouts` - create a workout
- `PUT /api/workouts/{id}` - update a workout
- `DELETE /api/workouts/{id}` - delete a workout

## Tech stack

- ASP.NET Core Web API
- xUnit (or NUnit) for unit tests
- Docker for containerization
- Kubernetes manifests (optional, for deployment practice)

## Quick start

1. Create API and test projects.
2. Build the workout model, service, and controller.
3. Add unit tests for core service behavior.
4. Add a Dockerfile and run locally in a container.
5. (Optional) Add basic Kubernetes YAML (Deployment + Service).

## Goal for tonight

Spend 2-3 hours shipping a simple but complete backend slice:

- API working locally
- tests passing
- container builds and runs
- deployment shape understood
