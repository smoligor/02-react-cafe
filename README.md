# React Café

A small feedback widget for Sip Happens Café. Visitors rate the service as
Good, Neutral or Bad, and the app shows the collected statistics: the number of
votes per option, the total, and the percentage of positive feedback. The votes
can be reset at any time.

## Tech stack

- React 19
- TypeScript
- Vite
- CSS Modules with modern-normalize
- Prettier

## Getting started

```bash
npm install
npm run dev
```

## Scripts

- `npm run dev` - start the development server
- `npm run build` - type-check and build for production
- `npm run preview` - preview the production build
- `npm run lint` - run the linter
- `npm run format` - format the project with Prettier

## Project structure

```text
src/
  components/
    App/
    CafeInfo/
    Notification/
    VoteOptions/
    VoteStats/
  types/
    votes.ts
```
