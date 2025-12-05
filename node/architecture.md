# Project Architecture

src/ → TypeScript source code
prisma/ → Prisma schema & migrations
dist/ → compiled JavaScript

Flow:
TS → build → JS → Node runs JS → Prisma connects → MySQL stores data
