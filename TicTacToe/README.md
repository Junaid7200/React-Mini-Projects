# Tic Tac Toe

Two player tic tac toe in React and TypeScript. It detects the winner, shows whose turn it is, and keeps a move history so you can jump back to any earlier move. Built while following the classic React tutorial to practice lifting state up and immutable updates. Part of [React Mini Projects](../README.md).

## Run it

```bash
npm install
npm run dev
```

## Structure

- `src/components/Game.tsx` holds the history, current step and turn
- `src/components/Board.tsx` and `Square.tsx` render the grid
- `src/helper.tsx` has `calculateWinner`, which checks the 8 winning lines

## Stack

React 19, TypeScript, Vite, React Compiler (Babel plugin).
