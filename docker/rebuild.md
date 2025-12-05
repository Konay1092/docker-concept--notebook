# When to Rebuild or Restart

## Code Change (TS/JS)
- restart or hot reload

## Dependency Change (package.json)
- docker-compose up --build

## Dockerfile change
- docker-compose up --build

## Env change
- docker-compose down && docker-compose up -d

## Prisma schema
- prisma generate
- prisma migrate dev
