# Development Workflow

## 1. Edit code
Auto reload via volume mount.

## 2. Add dependencies
    docker-compose up --build

## 3. Change env
    docker-compose down && docker-compose up -d

## 4. Change Dockerfile
    docker-compose up --build

## 5. Logs
    docker-compose logs -f app
