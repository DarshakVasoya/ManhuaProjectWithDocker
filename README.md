# Manhua-Frontend & Backend Docker Setup

## Prerequisites
- Docker and Docker Compose installed on your machine.

## How to Run
1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd <repo-directory>
   ```

2. **Build and start all services:**
   ```bash
   docker-compose up --build
   ```
   - Access frontend at: `http://localhost:3000`
   - Backend and Redis run internally.

3. **Stop all services:**
   ```bash
   docker-compose down
   ```

## After Code Changes
1. **Rebuild and restart containers:**
   ```bash
   docker-compose build
   docker-compose up --force-recreate
   ```

## Environment Variables
- Edit `.env` files in `Manhua-Frontend-BackendAPI` and `Manhua-Frontend` as needed.
- For Redis connectivity inside Docker, use:
  ```
  REDIS_HOST=redis
  REDIS_PORT=6379
  REDIS_DB=0
  ```

## Environment Files Setup

- On any new machine, replicate the following folder structure:

  ```
  your-project-root/
    Manhua-Frontend/
      .env.local
      # ...other frontend files...
    Manhua-Frontend-BackendAPI/
      .env
      # ...other backend files...
    docker-compose.yml
  ```

- Copy the `.env` file for the backend into `Manhua-Frontend-BackendAPI/.env`.
- Copy the `.env.local` (or `.env`) file for the frontend into `Manhua-Frontend/.env.local` (or `.env`).
- Update environment variable values as needed for your deployment.

This ensures your containers have the correct environment variables when started.

## Install on Another Machine
1. **Install Docker & Docker Compose:**
   ```bash
   sudo apt update
   sudo apt install -y docker.io
   sudo systemctl start docker
   sudo systemctl enable docker
   sudo apt install -y curl
   sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   ```

2. **Clone your project and run:**
   ```bash
   git clone <your-repo-url>
   cd <repo-directory>
   docker-compose up --build
   ```

## Build and Push Images to Docker Hub

1. **Log in to Docker Hub:**
   ```bash
   docker login
   ```

2. **Build images with Docker Compose:**
   ```bash
   docker-compose build
   ```

3. **Tag images for Docker Hub:**
   ```bash
   docker tag yourdockerhubusername/frontend:1.0.0 darshakvasoya/frontend:1.0.0
   docker tag yourdockerhubusername/backend:1.0.0 darshakvasoya/backend:1.0.0
   ```

4. **Push images to Docker Hub:**
   ```bash
   docker push darshakvasoya/frontend:1.0.0
   docker push darshakvasoya/backend:1.0.0
   ```

5. **Pull images on another machine:**
   ```bash
   docker pull darshakvasoya/frontend:1.0.2
   docker pull darshakvasoya/backend:1.0.2
   ```

- Update your `docker-compose.yml` to use these image names for deployment.

## Deploy Images from Docker Hub on Another Machine

1. **Install Docker & Docker Compose:**
   ```bash
   sudo apt update
   sudo apt install -y docker.io
   sudo systemctl start docker
   sudo systemctl enable docker
   sudo apt install -y curl
   sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   ```

2. **Log in to Docker Hub (if needed):**
   ```bash
   docker login
   ```

3. **Pull images from Docker Hub:**
   ```bash
   docker pull darshakvasoya/frontend:1.0.0
   docker pull darshakvasoya/backend:1.0.0
   ```

4. **Update your `docker-compose.yml` to use pulled images:**
   ```yaml
   services:
     frontend:
       image: darshakvasoya/frontend:1.0.0
       ports:
         - "3000:3000"
       environment:
         - NODE_ENV=production
     backend:
       image: darshakvasoya/backend:1.0.0
       ports:
         - "8000:8000"
       environment:
         - PYTHONUNBUFFERED=1
       depends_on:
         - redis
     redis:
       image: redis:7-alpine
       ports:
         - "6379:6379"
   ```

5. **Start your services:**
   ```bash
   docker-compose up
   ```

Your application will now run using images from Docker Hub. No build step is required unless you want to rebuild locally.

## Next.js Environment Variables: Build-time vs Runtime

- **Build-time variables** (e.g., `NEXT_PUBLIC_API_BASE_URL`) must be present in `.env.local` at build time. These are baked into the static frontend and cannot be changed at runtime.
- If you need to change these variables, you must rebuild the frontend image:
  ```bash
  docker-compose build --no-cache
  docker-compose up
  ```
- Do not add `.env.local` to `.dockerignore` if you want it included in the build.

## Docker Compose Networking: Service Name Communication

- To allow containers to communicate, use the service name as the hostname in your environment variables.
- Example for frontend to backend communication:
  ```env
  NEXT_PUBLIC_API_BASE_URL=http://backend:8000
  ```
- In your frontend code, always use `process.env.NEXT_PUBLIC_API_BASE_URL` for API calls.

## Common Issues & Solutions

- **Frontend not reading `.env.local`:**
  - Ensure `.env.local` is present and not ignored by `.dockerignore`.
  - Rebuild the image after changes.
- **Backend not reading `.env`:**
  - Use `env_file:` in `docker-compose.yml` to inject `.env` at runtime.
- **Service-to-service communication:**
  - Use Docker Compose service names (e.g., `backend`, `redis`, `mongodb`) for hostnames in your environment variables.
- **MongoDB/Redis connection errors:**
  - Ensure the service is running and accessible from the container.
  - Use correct hostnames and ports in `.env`.

## Example Docker Compose Service Definitions

```yaml
services:
  frontend:
    image: darshakvasoya/frontend:1.0.2
    build: ./Manhua-Frontend
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    # Use service name for backend API
    env_file:
      - ./Manhua-Frontend/.env.local
  backend:
    image: darshakvasoya/backend:1.0.2
    build: ./Manhua-Frontend-BackendAPI
    ports:
      - "8000:8000"
    environment:
      - PYTHONUNBUFFERED=1
    env_file:
      - ./Manhua-Frontend-BackendAPI/.env
    depends_on:
      - redis
  redis:
    image: redis:7-alpine
    ports:
      - "127.0.0.1:6379:6379"
```

## Summary
- Always rebuild your frontend image if you change build-time environment variables.
- Use Docker Compose service names for internal communication between containers.
- Use `env_file:` to inject environment variables at runtime for backend and frontend.
- Do not ignore `.env.local` in `.dockerignore` if you want it included in the build.
