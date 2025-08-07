# Chat App

This is a simple real-time chat application where you can chat live with multiple users. The app uses Node.js, Express, and Socket.io.

## Features
- Real-time messaging
- Shows total number of connected users
- Typing feedback
- Simple and attractive UI
- Sound notification on new message

## Technologies Used
- Node.js
- Express.js
- Socket.io
- HTML, CSS, JavaScript (Frontend)

## Installation

1. Clone this project:
   ```bash
   git clone https://github.com/Sgrpokhriyal2003/Chat-Application
   cd chat-app2
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the app:
   ```bash
   npm start
   ```
   Or in development mode:
   ```bash
   npm run dev
   ```
4. Open in your browser:
   ```
   http://localhost:4000
   ```

## Folder Structure
```
chat-app2/
  ├── app.js                # Main server code
  ├── package.json          # Project details and dependencies
  └── public/               # Frontend files (HTML, CSS, JS, sound)
      ├── index.html
      ├── style.css
      ├── client.js        #client side code
      └── public_message-tone.mp3
```

## How to Use
- Enter your name (or keep the default "anonymous")
- Type your message and send
- All users will instantly see the messages
- When someone is typing, "is typing" feedback will be shown
