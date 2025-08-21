# Basic-Dockerfile
This project demonstrates a simple Docker setup that prints **"Hello, Captain!"** using an Alpine Linux base image.


## Project Structure
Basic-Dockerfile/
├── Dockerfile
├── README.md

## Dockerfile Explanation
FROM alpine:latest → Uses Alpine Linux as the lightweight base image.
CMD ["echo", "Hello, Captain!"] → Prints the message when the container runs.

## Build the Docker image
docker build -t captain-image .

## Run the container
docker run --rm captain-image

## Project URL
https://roadmap.sh/projects/basic-dockerfile