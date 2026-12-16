
# VALORANT Fantasy

A free-to-play VALORANT esports fantasy platform powered
by official GRID esports data.

## Overview

VALORANT Fantasy allows fans to create fantasy lineups
of professional players, earn points based on real match
performances, and compete on global leaderboards.

The initial release focuses on VCT Pacific, with plans
to expand to other competitive regions.

## Project Status

Currently in early development.

The application foundation has been initialized, and
historical VCT Pacific data has been successfully
retrieved and validated through the GRID API.

## Planned Features

- Matchday-based fantasy competitions
- Five-player lineups with role-based selections
- Duelist, Controller, Sentinel, Initiator and Flex slots
- KDA-based fantasy scoring
- Map-averaged player scores
- Role mismatch penalties
- Global matchday and tournament leaderboards
- Automated esports data synchronization
- User authentication and profile management

## Technology Stack

| Layer | Technology |
| --- | --- |
| Application | Next.js, React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| UI Components | shadcn/ui |
| Database | PostgreSQL |
| ORM | Drizzle ORM |
| Authentication | Supabase Auth |
| Background Worker | Node.js |
| Esports Data | GRID API |
| Unit Testing | Vitest |
| E2E Testing | Playwright |
| CI/CD | GitHub Actions |
| Package Management | npm workspaces |

Some technologies listed above are planned and have
not yet been integrated.

## Architecture

The project follows a modular monorepo architecture,
separating application interfaces, fantasy business
logic, database access and external data integration.

## Getting Started

### Prerequisites

- Node.js 24+
- npm
- Git

### Installation

    npm install

### Start the development server

    npm run dev

Open http://localhost:3000 in your browser.

### Production Build

    npm run build

### Linting

    npm run lint

## Development Roadmap

- [x] Product definition
- [x] Initial GRID API validation
- [x] Technical architecture design
- [x] Repository initialization
- [ ] Project documentation
- [ ] Fantasy scoring engine
- [ ] Database implementation
- [ ] GRID data synchronization
- [ ] Authentication
- [ ] Fantasy lineup builder
- [ ] Global leaderboards
- [ ] Automated testing and CI/CD
- [ ] MVP deployment

## Data and Privacy

The application uses official esports data provided by
GRID. API credentials must remain server-side.

Raw provider data must not be committed to this
repository without appropriate redistribution permission.

## Disclaimer

This is an independent, free-to-play community project.

It is not affiliated with or endorsed by Riot Games.
The platform does not involve betting, wagering or
monetary rewards.
