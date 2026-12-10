## Q1: Why does the app run in a container at all?
The container packages the app, the exact Python version, and its dependencies into one image that runs the same way everywhere.
## Q2: Which base image, and why that one?
python:3.12-slim, because It's the official Python image, so Python is already installed and security updates are maintained.
## Q3: What does each step in your Dockerfile achieve?
FROM: starts from a small Linux system with Python 3.12.

WORKDIR /code: sets the folder where everything happens.

COPY requirements.txt: copies the list of dependencies first.

RUN pip install: installs the dependencies. Doing this before copying the code means Docker can reuse this step when only the code changes, so rebuilds are faster.

COPY app: copies the application code.

EXPOSE 8000: notes that the app uses port 8000.

CMD: starts the app with uvicorn on port 8000. 0.0.0.0 makes it reachable from outside the container.
