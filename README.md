# Hostless Svelte Example

A simple Svelte application demonstrating basic reactive features and component structure.

## Features

- **Reactive Variables**: Demonstrates how Svelte's reactive system works
- **Event Handling**: Shows how to handle user interactions
- **Two-way Data Binding**: Input field that updates in real-time
- **Modern Styling**: Clean, responsive design

## Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open your browser and navigate to `http://localhost:3000`

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## Project Structure

```
├── index.html          # Main HTML file
├── package.json        # Dependencies and scripts
├── svelte.config.js    # Svelte configuration
├── vite.config.js      # Vite build configuration
└── src/
    ├── main.js         # Application entry point
    └── App.svelte      # Main Svelte component
```

## What's Included

The app includes several interactive examples:

1. **Counter**: Increment and decrement buttons demonstrating event handling
2. **Name Input**: Two-way data binding with an input field
3. **Reactive Display**: Shows how variables update automatically

## Learn More

- [Svelte Documentation](https://svelte.dev/docs)
- [Vite Documentation](https://vitejs.dev/)
- [Svelte Tutorial](https://svelte.dev/tutorial)
