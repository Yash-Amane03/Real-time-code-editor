# Rea - Real-Time Collaborative Code Editor

## Project Overview

Rea is a web-based code editor that allows multiple users to write and edit code simultaneously in real-time. It's designed to facilitate collaborative coding sessions, making it ideal for pair programming, team projects, or online coding interviews.

## Tech Stack

- **Frontend**: React.js, TypeScript, Socket.IO
- **Backend**: Node.js, Express.js
- **Others**: Docker, GitHub Actions

## Key Features

- **Real-Time Code Synchronization**: Multiple users can edit the same code file simultaneously, with changes reflected instantly across all clients.
- **Room-Based Collaboration**: Users can join unique rooms using Room IDs.
- **User Presence Indicators**: See who is currently in the room.
- **Syntax Highlighting**: Code is displayed with proper syntax coloring.
- **Responsive Design**: Works on both desktop and mobile devices.

## How It Works

1. **Client-Server Communication**: Clients connect to the server using Socket.IO.
2. **Room Management**: Unique Room IDs are generated, and the server manages connected users per room.
3. **Code Synchronization**: User changes are emitted to the server and broadcasted to other clients.
4. **User Presence**: The server tracks connections and updates the list of active participants.

## Project Structure

- **client/**: React application including components, hooks, and styles.
- **server/**: Node.js server handling WebSocket connections, room management, and API routes.
- **docker-compose.yml**: Multi-container Docker application setup.
- **README.md**: Project overview, setup instructions, and usage guidelines.

## Setup Instructions

### 1. Clone the Repository
```
git clone https://github.com/Yash-Amane03/Real-time-code-editor.git
cd Real-time-code-editor
```

### 2. Install Dependencies

**Client:**
```
cd client
npm install
```

**Server:**
```
cd server
npm install
```

### 3. Running the Application

**Development Mode:**
```
# Start the server
cd server
npm start

# Start the client
cd client
npm start
```

**Docker:**
```
docker-compose up --build
```

### 4. Access the Application

Open your browser and go to `http://localhost:3000` to access the editor.

## Interview Q&A Preparation

### What is Rea?
Rea is a real-time collaborative code editor built using React.js and Node.js, enabling multiple users to code simultaneously.

### Why did you choose this project?
To explore real-time communication and build a collaborative development tool similar to Google Docs for code.

### Challenges faced
Ensuring smooth synchronization across multiple clients, handling WebSocket events efficiently, and preventing data inconsistencies.

### How does real-time synchronization work?
The client emits events on code changes, and the server broadcasts these changes to other clients in the same room instantly.

### How would you scale this application?
Use Redis Pub/Sub for handling high concurrency, and deploy using Kubernetes for better scalability.

## Testing and Deployment

- **Testing**: Use Jest or Mocha for unit tests.
- **Deployment**: Containerize with Docker and deploy on platforms like Heroku, AWS, or DigitalOcean. GitHub Actions can automate CI/CD processes.
