# aulilkez.app

A modern template for building full-stack React applications with React Router, TypeScript, and Tailwind CSS.

## Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Run the Development Server
```bash
npm run dev
```
The application will be available at `http://localhost:5173`.

## Building for Production

To create an optimized production build, run:
```bash
npm run build
```
The output will be in the `build/` directory, containing both client-side assets and the server-side code.

## Deployment

This application is ready for deployment on any platform that supports Node.js or Docker containers.

### Docker

Build and run the Docker container:
```bash
# Build the image
docker build -t aulilkez.app .

# Run the container
docker run -p 3000:3000 aulilkez.app
```

### Manual

Deploy the `build/` directory and your `package.json` file to your preferred hosting provider. The built-in server is production-ready.