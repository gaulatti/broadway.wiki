# Docker Deployment

Deploy Stronzi using Docker for consistent, portable deployments across any platform.

## Quick Start

```bash
# Build the image
docker build -t stronzi .

# Run the container
docker run -p 3000:3000 stronzi
```

Access at `http://localhost:3000`

## Dockerfile Overview

The project includes a multi-stage Dockerfile for optimal image size and security.

### Stages

```dockerfile
# Stage 1: Development dependencies
FROM node:20-alpine AS development-dependencies-env
COPY . /app
WORKDIR /app
RUN npm ci

# Stage 2: Production dependencies
FROM node:20-alpine AS production-dependencies-env
COPY ./package.json package-lock.json /app/
WORKDIR /app
RUN npm ci --omit=dev

# Stage 3: Build
FROM node:20-alpine AS build-env
COPY . /app/
COPY --from=development-dependencies-env /app/node_modules /app/node_modules
WORKDIR /app
RUN npm run build

# Stage 4: Production
FROM node:20-alpine
COPY ./package.json package-lock.json /app/
COPY --from=production-dependencies-env /app/node_modules /app/node_modules
COPY --from=build-env /app/build /app/build
WORKDIR /app
CMD ["npm", "run", "start"]
```

### Benefits

**Multi-stage build:**

- Smaller final image (~150-200 MB vs ~1 GB)
- No dev dependencies in production
- Faster deployments
- Better security (less attack surface)

**Alpine Linux:**

- Minimal base image
- Security-focused
- Small size (~5 MB base)

## Building the Image

### Basic Build

```bash
docker build -t stronzi .
```

### With Tag

```bash
docker build -t stronzi:v1.0.0 .
```

### With Build Args

```bash
docker build \
  --build-arg NODE_ENV=production \
  -t stronzi .
```

### Build Options

```bash
docker build \
  --no-cache \          # Force rebuild
  --pull \              # Pull latest base image
  -t stronzi:latest .
```

## Running the Container

### Basic Run

```bash
docker run -p 3000:3000 stronzi
```

### Detached Mode

```bash
docker run -d -p 3000:3000 --name stronzi-app stronzi
```

### With Environment Variables

```bash
docker run \
  -p 3000:3000 \
  -e PORT=3000 \
  -e NODE_ENV=production \
  stronzi
```

### With Custom Port

```bash
docker run -p 8080:3000 stronzi
# Access at localhost:8080
```

### With Restart Policy

```bash
docker run \
  -d \
  -p 3000:3000 \
  --restart unless-stopped \
  --name stronzi \
  stronzi
```

## Docker Compose

### docker-compose.yml

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  stronzi:
    build: .
    ports:
      - '3000:3000'
    environment:
      - NODE_ENV=production
      - PORT=3000
    restart: unless-stopped
    container_name: stronzi-app
```

### Using Docker Compose

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Rebuild and start
docker-compose up -d --build
```

## Container Management

### List Containers

```bash
# Running containers
docker ps

# All containers
docker ps -a
```

### View Logs

```bash
# Follow logs
docker logs -f stronzi-app

# Last 100 lines
docker logs --tail 100 stronzi-app
```

### Stop/Start Container

```bash
# Stop
docker stop stronzi-app

# Start
docker start stronzi-app

# Restart
docker restart stronzi-app
```

### Remove Container

```bash
# Stop and remove
docker rm -f stronzi-app

# Remove image
docker rmi stronzi
```

### Execute Commands

```bash
# Run shell
docker exec -it stronzi-app sh

# Run command
docker exec stronzi-app npm --version
```

## Image Registry

### Docker Hub

**Tag image:**

```bash
docker tag stronzi username/stronzi:latest
```

**Push to Docker Hub:**

```bash
docker login
docker push username/stronzi:latest
```

**Pull from Docker Hub:**

```bash
docker pull username/stronzi:latest
```

### Private Registry

**Tag for private registry:**

```bash
docker tag stronzi registry.example.com/stronzi:latest
```

**Push:**

```bash
docker login registry.example.com
docker push registry.example.com/stronzi:latest
```

## Platform Deployment

### AWS ECS

**1. Push to ECR:**

```bash
# Authenticate
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag
docker tag stronzi:latest \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/stronzi:latest

# Push
docker push \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/stronzi:latest
```

**2. Create ECS task definition** (JSON):

```json
{
  "family": "stronzi",
  "containerDefinitions": [
    {
      "name": "stronzi",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/stronzi:latest",
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [{ "name": "NODE_ENV", "value": "production" }]
    }
  ]
}
```

**3. Create service** via AWS Console or CLI

### Google Cloud Run

```bash
# Build and push
gcloud builds submit --tag gcr.io/PROJECT_ID/stronzi

# Deploy
gcloud run deploy stronzi \
  --image gcr.io/PROJECT_ID/stronzi \
  --platform managed \
  --port 3000 \
  --allow-unauthenticated
```

### Azure Container Apps

```bash
# Push to ACR
az acr build --registry myregistry --image stronzi:latest .

# Deploy
az containerapp create \
  --name stronzi \
  --resource-group myResourceGroup \
  --image myregistry.azurecr.io/stronzi:latest \
  --target-port 3000 \
  --ingress external
```

### Fly.io

Create `fly.toml`:

```toml
app = "stronzi"

[build]
  dockerfile = "Dockerfile"

[[services]]
  internal_port = 3000
  protocol = "tcp"

  [[services.ports]]
    port = 80
    handlers = ["http"]

  [[services.ports]]
    port = 443
    handlers = ["tls", "http"]
```

Deploy:

```bash
fly deploy
```

### Railway

```bash
# Connect to GitHub repo and Railway auto-deploys
# Or use Railway CLI:
railway up
```

### Render

1. Connect GitHub repository
2. Select "Web Service"
3. Docker runtime
4. Auto-deploys on push

## Optimization

### Reduce Image Size

**Use .dockerignore:**

```
node_modules
.git
.gitignore
.env*
*.md
.vscode
.idea
build
dist
coverage
.github
wiki
```

**Multi-stage build:**

- Already implemented
- Removes build artifacts
- Only production deps in final image

### Build Cache

**Optimize layer caching:**

```dockerfile
# Copy package files first
COPY package*.json ./
RUN npm ci

# Then copy source
COPY . .
RUN npm run build
```

### Use Specific Tags

```dockerfile
# ❌ Don't use
FROM node:latest

# ✅ Use specific version
FROM node:20-alpine
```

## Security

### Best Practices

**1. Run as non-root user:**

```dockerfile
# Add to Dockerfile
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001
USER nodejs
```

**2. Scan for vulnerabilities:**

```bash
docker scan stronzi
```

**3. Use official base images:**

```dockerfile
FROM node:20-alpine  # Official Node.js image
```

**4. Minimal base:**

- Using Alpine (5 MB vs 900 MB)
- Only necessary packages

**5. Secrets:**

```bash
# Never in Dockerfile
# Use environment variables or secrets
docker run -e DATABASE_URL=${DATABASE_URL} stronzi
```

## Monitoring

### Health Checks

Add to Dockerfile:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD node -e "require('http').get('http://localhost:3000', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"
```

### Resource Limits

```bash
docker run \
  --memory="512m" \
  --cpus="1.0" \
  -p 3000:3000 \
  stronzi
```

### Container Stats

```bash
# Real-time stats
docker stats stronzi-app

# One-time stats
docker stats --no-stream stronzi-app
```

## Troubleshooting

### Build Issues

**Permission denied:**

```bash
# Use sudo or add user to docker group
sudo docker build -t stronzi .
```

**Out of disk space:**

```bash
# Clean up
docker system prune -a
```

**Slow build:**

```bash
# Check .dockerignore
# Ensure node_modules is excluded
```

### Runtime Issues

**Container exits immediately:**

```bash
# Check logs
docker logs stronzi-app

# Run interactively
docker run -it stronzi sh
```

**Port already in use:**

```bash
# Use different host port
docker run -p 8080:3000 stronzi
```

**Can't connect:**

```bash
# Check container is running
docker ps

# Check port mapping
docker port stronzi-app

# Check logs
docker logs stronzi-app
```

## Development with Docker

### Development Dockerfile

Create `Dockerfile.dev`:

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host"]
```

### Development Compose

`docker-compose.dev.yml`:

```yaml
version: '3.8'

services:
  stronzi-dev:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - '5173:5173'
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
```

Run:

```bash
docker-compose -f docker-compose.dev.yml up
```

## Next Steps

- **[AWS Deployment](AWS-Deployment.md)** - Deploy to AWS
- **[Alternative Platforms](Alternative-Platforms.md)** - Other hosting options
- **[Building Production](Building-Production.md)** - Build optimization

---

[← Back to Building Production](Building-Production.md) | [Next: AWS Deployment →](AWS-Deployment.md)
