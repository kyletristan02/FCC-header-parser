# Request Header Parser Microservice

## Overview

This is a simple Node.js microservice built as part of the freeCodeCamp APIs and Microservices curriculum. The application is designed to parse HTTP request headers and return client information including IP address, preferred language, and user agent software. It serves as a learning project to demonstrate basic API development concepts using Express.js.

The microservice provides a single endpoint `/api/whoami` that extracts and returns request header information in JSON format, making it useful for understanding how web browsers and clients communicate with servers.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Static File Serving**: Uses Express.js built-in static file middleware to serve CSS and HTML files from the `public` and `views` directories
- **Simple HTML Interface**: Single-page application with basic HTML providing usage examples and documentation
- **Minimal Styling**: Basic CSS using Roboto font family for clean presentation

### Backend Architecture
- **Framework**: Express.js web framework for handling HTTP requests and routing
- **Server Structure**: Single-file application (`index.js`) containing all route definitions and server configuration
- **Middleware Stack**: 
  - CORS enabled for cross-origin requests (required for freeCodeCamp testing)
  - Static file serving for frontend assets
  - Environment variable support via dotenv

### API Design
- **RESTful Endpoints**: 
  - `GET /` - Serves the main HTML interface
  - `GET /api/hello` - Simple test endpoint returning greeting
  - `GET /api/whoami` - Main functionality endpoint (referenced in HTML but not yet implemented)
- **Response Format**: JSON responses for API endpoints
- **Error Handling**: Basic Express.js error handling with CORS configuration for legacy browser support

### Application Flow
1. Client requests are received by Express server
2. Static files served directly from public directory
3. API endpoints extract request headers and return parsed information
4. CORS headers ensure cross-origin compatibility for testing platforms

## External Dependencies

### Core Dependencies
- **Express.js (^4.18.1)**: Web application framework for Node.js handling routing, middleware, and HTTP server functionality
- **CORS (^2.8.1)**: Cross-Origin Resource Sharing middleware enabling API access from different domains, specifically configured for freeCodeCamp testing requirements
- **Dotenv (^8.2.0)**: Environment variable loader for managing configuration settings like port numbers

### Development Environment
- **Node.js Runtime**: JavaScript runtime environment for server-side execution
- **NPM**: Package manager for dependency management and script execution

### External Services
- **freeCodeCamp Testing Platform**: The API is designed to be remotely testable by freeCodeCamp's automated testing system, requiring specific CORS configuration
- **Google Fonts**: External font service providing Roboto font family for frontend styling