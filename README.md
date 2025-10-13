# Rea — Real-Time Collaborative Code Editor, Canvas & Chat App

## 🚀 Project Overview

**Rea** is a full-stack, web-based collaborative platform that allows multiple users to **code, draw, and chat together in real time**. It combines a syntax-aware code editor, a shared drawing canvas (whiteboard), and an instant messaging system — all synchronized across participants using Socket.IO. It's ideal for remote pair programming, interviews, teaching, and collaborative brainstorming.

---

## 🧩 Tech Stack

- **Frontend:** React.js, TypeScript, Socket.IO (client), HTML5 Canvas API, CSS/Tailwind
- **Backend:** Node.js, Express.js, Socket.IO (server)
- **Database (optional):** MongoDB (for persistence of rooms, chat history, snapshots)
- **DevOps:** Docker, docker-compose, GitHub Actions (CI/CD)
- **Optional Scaling:** Redis (Socket.IO adapter), Nginx (load balancing), Kubernetes

---

## 🌟 Full Feature List

- Real-time multi-user **code editor** (syntax highlighting via Monaco or CodeMirror)
- Real-time **collaborative canvas** (draw, erase, change color/brush, clear)
- **Chat** system with timestamps and usernames
- **Room-based collaboration** (unique room IDs for each session)
- **User presence** indicators (who's online in the room)
- Cursor & selection sharing (show other users' cursors)
- Event **throttling/debouncing** for performance
- Optional persistence (save chat history, code snapshots, canvas images)
- Containerized with **Docker** and automated via **GitHub Actions**

---

## 📁 Project Structure (Suggested)

```
Real-time-code-editor/
│
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── Editor/
│       │   │   ├── CodeEditor.tsx
│       │   │   └── editorStyles.css
│       │   ├── Canvas/
│       │   │   ├── CanvasBoard.tsx
│       │   │   └── canvasUtils.ts
│       │   ├── Chat/
│       │   │   ├── ChatBox.tsx
│       │   │   └── MessageItem.tsx
│       │   └── Common/
│       │       ├── RoomList.tsx
│       │       └── UserList.tsx
│       ├── hooks/
│       │   └── useSocket.ts
│       ├── utils/
│       └── App.tsx
│
├── server/
│   ├── index.js
│   ├── socket/
│   │   ├── editor.js
│   │   ├── canvas.js
│   │   └── chat.js
│   └── routes/
│       └── rooms.js
│
├── docker-compose.yml
├── Dockerfile.client
├── Dockerfile.server
├── .github/workflows/ci.yml
└── README.md
```

---

## 🔧 Setup Instructions

### 1) Clone
```bash
git clone https://github.com/Yash-Amane03/Real-time-code-editor.git
cd Real-time-code-editor
```

### 2) Install dependencies
**Client:**
```bash
cd client
npm install
```

**Server:**
```bash
cd server
npm install
```

### 3) Run locally (dev)
Open two terminals:

**Terminal 1 — Server**
```bash
cd server
npm start
# or: node index.js (if start not configured)
```

**Terminal 2 — Client**
```bash
cd client
npm start
```

Visit: `http://localhost:3000`

### 4) Run with Docker (recommended)
```bash
docker-compose up --build
```

---

## 🧠 STAR + TECH (Concise Script for Interviews)

**S (Situation):** I built Rea — a real-time collaborative app combining a code editor, drawing canvas, and chat — to learn about real-time synchronization and provide a unified collaboration tool.

**T (Task / Role):** I was the full-stack developer: designed frontend components (React + TypeScript), implemented backend (Node + Express), and integrated Socket.IO for real-time events. I also containerized the app with Docker and set up CI via GitHub Actions.

**A (Action / Tech):** React + TypeScript for a maintainable frontend; Node.js + Express for an event-driven backend; Socket.IO for real-time bi-directional comms; HTML5 Canvas API for drawing. I created namespaces (`/editor`, `/canvas`, `/chat`) and used debouncing/throttling to optimize event frequency.

**R (Result):** The app enables synchronized coding, drawing, and chatting with low-latency updates and works reliably in local and containerized environments. It's showcased in my portfolio to demonstrate full-stack and real-time engineering skills.

**TECH (Reflection):** Learned about socket scaling, event-driven design, state synchronization challenges, and deployment pipelines.

---

## 🧩 How the Main Modules Work (with Code Examples)

Below are minimal, illustrative code snippets you can adapt. They are **simplified** to show the core idea: real-time event flow for editor, canvas, and chat.

### 1) Server — `server/index.js` (Node + Express + Socket.IO)

```javascript
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const app = express();
const server = http.createServer(app);
const io = new Server(server, {
  cors: { origin: '*' }
});

// Namespaces
const editorNS = io.of('/editor');
const canvasNS = io.of('/canvas');
const chatNS = io.of('/chat');

// Simple in-memory room state (for demo)
const rooms = {};

// Editor namespace
editorNS.on('connection', socket => {
  console.log('Editor client connected:', socket.id);
  socket.on('join-room', ({ roomId, user }) => {
    socket.join(roomId);
    socket.to(roomId).emit('user-joined', { user });
    // Send existing code if any
    if (rooms[roomId] && rooms[roomId].code) {
      socket.emit('load-code', rooms[roomId].code);
    }
  });

  socket.on('code-change', ({ roomId, code }) => {
    // Save latest code (simple approach)
    rooms[roomId] = rooms[roomId] || {};
    rooms[roomId].code = code;
    socket.to(roomId).emit('remote-code-change', { code });
  });

  socket.on('disconnect', () => {
    console.log('Editor client disconnected', socket.id);
  });
});

// Canvas namespace
canvasNS.on('connection', socket => {
  socket.on('join-room', ({ roomId, user }) => {
    socket.join(roomId);
    if (rooms[roomId] && rooms[roomId].canvas) {
      socket.emit('load-canvas', rooms[roomId].canvas);
    }
  });

  socket.on('draw', ({ roomId, drawData }) => {
    rooms[roomId] = rooms[roomId] || {};
    // Optionally save incremental strokes
    rooms[roomId].canvas = rooms[roomId].canvas || [];
    rooms[roomId].canvas.push(drawData);
    socket.to(roomId).emit('remote-draw', drawData);
  });
});

// Chat namespace
chatNS.on('connection', socket => {
  socket.on('join-room', ({ roomId, user }) => {
    socket.join(roomId);
    socket.to(roomId).emit('system-message', { text: `${user.name} joined.` });
  });

  socket.on('message', ({ roomId, message }) => {
    // Broadcast to room
    chatNS.to(roomId).emit('message', message);
  });
});

const PORT = process.env.PORT || 5000;
server.listen(PORT, () => console.log(`Server listening on ${PORT}`));
```

> **Notes:** For production use, replace in-memory `rooms` with a persistent store (MongoDB or Redis) and use the Socket.IO Redis adapter to scale across instances.

---

### 2) Client — `client/src/hooks/useSocket.ts` (basic socket hook)

```typescript
import { useEffect, useRef } from 'react';
import { io, Socket } from 'socket.io-client';

export function useSocket(namespace: string, onEvents: (socket: Socket) => void) {
  const socketRef = useRef<Socket | null>(null);

  useEffect(() => {
    const socket = io(`${window.location.origin}${namespace}`, { transports: ['websocket'] });
    socketRef.current = socket;
    socket.on('connect', () => console.log('connected to', namespace));
    onEvents(socket);
    return () => {
      socket.disconnect();
      socketRef.current = null;
    };
  }, [namespace, onEvents]);

  return socketRef;
}
```

---

### 3) Client — Code Editor Component (simplified)
Uses Monaco or CodeMirror — here is a minimal pattern for emitting code changes.

```tsx
import React, { useEffect, useRef, useState } from 'react';
import { useSocket } from '../hooks/useSocket';

export default function CodeEditor({ roomId, user }) {
  const [code, setCode] = useState('// start coding');
  const socketRef = useSocket('/editor', socket => {
    socket.emit('join-room', { roomId, user });
    socket.on('load-code', ({ code }) => setCode(code));
    socket.on('remote-code-change', ({ code }) => setCode(code));
  });

  // Throttle sending edits
  const sendCodeChange = (newCode) => {
    setCode(newCode);
    const socket = socketRef.current && socketRef.current.current;
    if (socket) socket.emit('code-change', { roomId, code: newCode });
  };

  return (
    <textarea
      value={code}
      onChange={(e) => sendCodeChange(e.target.value)}
      style={{ width: '100%', height: '400px' }}
    />
  );
}
```

---

### 4) Client — Canvas Component (simplified)

```tsx
import React, { useRef, useEffect } from 'react';
import { useSocket } from '../hooks/useSocket';

export default function CanvasBoard({ roomId, user }) {
  const canvasRef = useRef(null);
  const socketRef = useSocket('/canvas', socket => {
    socket.emit('join-room', { roomId, user });
    socket.on('load-canvas', (strokes) => {
      // replay strokes
      const ctx = canvasRef.current.getContext('2d');
      strokes.forEach(s => drawStroke(ctx, s));
    });
    socket.on('remote-draw', (drawData) => {
      const ctx = canvasRef.current.getContext('2d');
      drawStroke(ctx, drawData);
    });
  });

  useEffect(() => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');
    let drawing = false;

    const start = (e) => {
      drawing = true;
      ctx.beginPath();
      const pos = getPos(e, canvas);
      ctx.moveTo(pos.x, pos.y);
    };

    const draw = (e) => {
      if (!drawing) return;
      const pos = getPos(e, canvas);
      ctx.lineTo(pos.x, pos.y);
      ctx.stroke();
      // emit throttled draw event
      const socket = socketRef.current && socketRef.current.current;
      if (socket) socket.emit('draw', { roomId, drawData: { x: pos.x, y: pos.y } });
    };

    const end = () => { drawing = false; };

    canvas.addEventListener('mousedown', start);
    canvas.addEventListener('mousemove', draw);
    window.addEventListener('mouseup', end);

    return () => {
      canvas.removeEventListener('mousedown', start);
      canvas.removeEventListener('mousemove', draw);
      window.removeEventListener('mouseup', end);
    };
  }, []);

  return <canvas ref={canvasRef} width={800} height={400} style={{ border: '1px solid #ddd' }} />;
}

// Helper functions (implement getPos and drawStroke as required)
```

---

### 5) Client — Chat Component (simplified)

```tsx
import React, { useEffect, useState } from 'react';
import { useSocket } from '../hooks/useSocket';

export default function ChatBox({ roomId, user }) {
  const [messages, setMessages] = useState([]);
  const [text, setText] = useState('');
  const socketRef = useSocket('/chat', socket => {
    socket.emit('join-room', { roomId, user });
    socket.on('message', (msg) => setMessages(prev => [...prev, msg]));
    socket.on('system-message', (msg) => setMessages(prev => [...prev, { system: true, text: msg.text }]));
  });

  const send = () => {
    const socket = socketRef.current && socketRef.current.current;
    if (!text.trim()) return;
    const message = { user, text, timestamp: Date.now() };
    socket.emit('message', { roomId, message });
    setText('');
  };

  return (
    <div>
      <div style={{ height: 200, overflowY: 'auto' }}>
        {messages.map((m, i) => <div key={i}>{m.system ? m.text : `${m.user.name}: ${m.text}`}</div>)}
      </div>
      <input value={text} onChange={e => setText(e.target.value)} />
      <button onClick={send}>Send</button>
    </div>
  );
}
```

---

## 🔒 Security & Production Notes

- **Authentication:** Use JWTs and validate them during socket handshake (e.g., `io.use(...)` middleware).  
- **Transport Security:** Serve via HTTPS/WSS in production.  
- **Rate Limiting:** Protect endpoints and socket events from abuse.  
- **Input Sanitization:** Sanitize chat messages and any HTML input to prevent XSS.  
- **Persistence:** Use MongoDB (or other DB) to persist chat logs and code snapshots.  
- **Scaling:** Use `socket.io-redis` adapter to share socket events across multiple Node instances.

---

## 🚀 Deployment (Docker + GitHub Actions - example snippets)

### `docker-compose.yml` (example)

```yaml
version: '3.8'
services:
  server:
    build:
      context: ./server
      dockerfile: Dockerfile.server
    ports:
      - '5000:5000'
    environment:
      - NODE_ENV=production
  client:
    build:
      context: ./client
      dockerfile: Dockerfile.client
    ports:
      - '3000:3000'
```

### GitHub Actions (basic `ci.yml`)

```yaml
name: CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install & Build Server
        run: |
          cd server
          npm ci
          npm run build || true
      - name: Install & Build Client
        run: |
          cd client
          npm ci
          npm run build || true
      - name: Build Docker Compose
        run: docker-compose up --build -d
```

---

## 📚 Interview Q&A (Comprehensive)

> **Tip:** Read the STAR+TECH section above, and use the following Q&A as a drill. Try answering out loud, then compare with the sample answers.

### Quick (1-line) answers
- **What is Rea?** A real-time collaboration platform with code editor, canvas, and chat.  
- **Main stack?** React, TypeScript, Node.js, Express, Socket.IO.  
- **Why Socket.IO?** Reconnection, rooms, namespaces, and easier event handling.

### Common interview questions (selected)
1. How does your app handle real-time updates?  
2. How do you scale Socket.IO across multiple servers?  
3. How do you handle conflict resolution when two users edit the same text?  
4. What is the difference between WebSocket and Socket.IO?  
5. How do you secure socket connections?  
6. Explain how you’d persist chat and code history.  
7. How does the canvas replay strokes on new connections?  
8. Why use TypeScript? How did it help?  
9. What are namespaces and rooms in Socket.IO?  
10. How did you test multi-user behavior?

*(For full interview prep, create a separate `INTERVIEW_QA.md` — included in this repo is a condensed version.)*

---

## ✅ Future Enhancements

- Implement **Operational Transformation (OT)** or **CRDTs** for robust conflict resolution.  
- Add **user authentication & profiles** with JWT and OAuth (GitHub/Google).  
- Add **file persistence** and versioning for code & canvas.  
- Integrate **code execution service** (Judge0 or a custom sandbox) for running code snippets.
- Add **voice/video** for richer collaboration.

---

## 📌 Credits & Author

**Yash Amane** — Full-Stack Developer  
GitHub: https://github.com/Yash-Amane03

---

## 📄 License
MIT License — feel free to reuse and adapt for learning and portfolio purposes.
