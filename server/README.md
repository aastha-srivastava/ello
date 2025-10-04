# Ello Server

A basic Express.js server for the Ello application.

## Features

- Express.js web framework
- Health check endpoint
- CORS enabled
- Security headers with Helmet
- JSON parsing middleware
- Error handling

## Installation

```bash
cd server
npm install
```

## Usage

### Development
```bash
npm run dev
```

### Production
```bash
npm start
```

## API Endpoints

### Health Check
- **GET** `/health` - Returns server health status
- **Response**: 
  ```json
  {
    "status": "OK",
    "message": "Server is running",
    "timestamp": "2025-10-05T...",
    "uptime": 123.456
  }
  ```

### Root
- **GET** `/` - Welcome message and API info

## Environment Variables

- `PORT` - Server port (default: 3000)

## Dependencies

- express: Web framework
- cors: Cross-Origin Resource Sharing
- helmet: Security headers
- nodemon: Development auto-restart (dev dependency)