# Architecture Decisions

## MongoDB Version
`mongo:8` didn't work correctly in the EC2 environment, so I switched to `mongo:7.0.43-jammy`, which worked successfully.

## MongoDB Networking
The backend connects to MongoDB using `mongodb://mongodb:27017`.

Here, `mongodb` is the Docker Compose service name. Using `localhost` would point to the backend container itself.

## Frontend API and Nginx
The frontend initially used `localhost:8000` for API requests. This caused problems when accessing the application remotely.

Changed the API URL to `/api` and configured Nginx to forward requests to the backend.

## Database Security
MongoDB doesn't need public access. The backend communicates with it through the Docker network, so its port isn't published on the EC2 host.

## CI/CD Approach
Initially explored Jenkins-based deployment. For this project, I chose GitHub Actions to build and push Docker images and deploy them to EC2 through SSH.

This keeps image building separate from application deployment.

## Infrastructure
Selected a single EC2 instance with Docker Compose to keep the architecture simple and reduce infrastructure costs.


