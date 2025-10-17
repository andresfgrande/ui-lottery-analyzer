# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a React + TypeScript lottery analyzer application that allows users to track and analyze lottery bet patterns. The app analyzes previous lottery results (5-digit numbers) to identify number pair frequencies and generate betting recommendations.

## Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Lint code
npm run lint

# Preview production build
npm run preview
```

## Architecture

### Tech Stack
- **Frontend**: React 19 with TypeScript
- **Build Tool**: Vite
- **Routing**: React Router DOM v7
- **UI Components**: Radix UI (dialogs)
- **Charts**: Recharts
- **Styling**: Plain CSS with theme system

### Environment Variables
The application requires a `.env` file with:
- `VITE_API_URL`: Backend API endpoint URL

### Application Structure

**Context Layer**
- `ThemeContext`: Manages light/dark theme state, persisted to localStorage

**Routing** (src/App.tsx)
- `/` - Dashboard (bet list)
- `/bets/new` - Create new bet
- `/bets/:betId` - Bet detail view

**Services Layer** (src/services/)
All services use fetch API to communicate with the backend specified by `VITE_API_URL`:
- `getBets()`: Fetch all bets
- `getBet(betId)`: Fetch single bet details
- `createBet(request)`: Create new bet analysis
- `updateBet(request)`: Update bet with new previous results
- `deleteBet(betId)`: Delete a bet
- `getUsers()`: Fetch users list

**Data Model** (src/types/)
Core type is `Bet` which contains:
- `betNumbers`: Collection of number pairs organized by position in 5-digit number (positions 0-1, 1-2, 2-3, 3-4)
- `stats`: Frequency statistics for each number pair position
- `guesses`: Generated betting recommendations
- `previousResults`: Array of 5-digit strings representing historical lottery results

**Domain Logic**
`PreviousResults` class (src/types/PreviousResult.ts) provides:
- Validation to prevent duplicate results
- Add/remove operations for managing result lists
- Conversion between primitives and domain objects via `fromPrimitives()` static method

### Key Pages

**Dashboard** (src/pages/Dashboard.tsx)
- Displays list of all bets via `BetList` component
- Navigation to create new bet

**BetDetail** (src/pages/BetDetail.tsx)
- Displays comprehensive bet analysis including:
  - Editable list of previous results
  - Number pairs grouped by position with visual representation
  - Frequency statistics visualized with bar charts (Recharts)
  - Generated betting recommendations
- Edit mode allows adding/removing previous results and saving changes back to API
- Updates trigger recalculation on backend

**NewBet** (src/pages/NewBet.tsx)
- Form to create new bet analysis from list of previous results

### Styling
- CSS modules per page/component (src/styles/)
- Theme system via CSS custom properties controlled by `data-theme` attribute
- Theme persistence via localStorage

## Development Notes

- All API calls return `undefined` on error and log to console
- Number pairs represent consecutive digits in 5-digit lottery numbers
- Position visualization shows which digits are analyzed (e.g., **00**000 for first pair)
- Charts render frequency data for each number pair position separately
- State updates for `PreviousResults` require creating new instances via `fromPrimitives()` to trigger React re-renders
