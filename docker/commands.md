# Essential Docker & Compose Commands

## Start
    docker-compose up -d

## Stop
    docker-compose down

## Rebuild
    docker-compose up --build

## Inside Container
    docker-compose exec app bash

## Logs
    docker-compose logs -f app

Memory Trick: S B U E L
Stop → Build → Up → Exec → Logs
