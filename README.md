# UNO Game Web Application

A full-stack multiplayer UNO-style card game developed as a team project for **CSC 667 at San Francisco State University**.

The application allows users to create accounts, create and join game lobbies, play multiplayer UNO matches, communicate through chat, and interact with other players through a web-based interface.

---

## Live Demo

The application is deployed using **Render** and can be accessed here:

**[Play UNO](https://uno-game-web-application.onrender.com/)**

> The application may take a few moments to load if the Render service has been inactive.

---

## About the Project

The UNO Game Web Application was developed as a collaborative full-stack web development project. Our team worked together to design and implement the frontend, backend, database, multiplayer game logic, and real-time communication required to support a functional online card game.

The application uses **Node.js, Express, TypeScript, and PostgreSQL** for the backend and data layer, with **Socket.IO** providing real-time communication between connected players.

Git and GitHub were used throughout development to manage features, integrate changes, resolve conflicts, and maintain a shared codebase.

---

## My Role & Contributions

My primary role on the team was **Backend and Database Developer**, where I focused on designing the application's relational database and contributing to the backend architecture that supported the multiplayer game.

My contributions included:

* Designing the application's **PostgreSQL relational database**
* Designing tables and relationships for users, sessions, games, participants, cards, moves, statistics, and chat messages
* Creating and maintaining database migrations using **TypeScript and node-pg-migrate**
* Implementing primary keys, foreign keys, and constraints to maintain data integrity
* Writing SQL queries for retrieving, inserting, updating, and organizing application data
* Developing reusable data-access functions used by the backend
* Designing **Express API routes** for communication between the frontend and backend
* Designing **Socket.IO events** for lobby updates, player interactions, and real-time gameplay
* Integrating database functionality with backend application logic
* Testing and debugging database, API, and multiplayer functionality
* Troubleshooting issues between the frontend, backend, database, and real-time communication layers
* Collaborating with team members to integrate backend functionality into the complete application

---

## Features

* User account creation and authentication
* PostgreSQL-backed user sessions
* Game lobby for creating and joining matches
* Ready-up system before starting games
* Real-time multiplayer gameplay
* Turn-based game-state management
* Card drawing and playing
* Skip, Reverse, and Wild card functionality
* Player hand tracking
* Game participant tracking
* Game completion and winner tracking
* Global and in-game chat
* Real-time lobby and game updates
* Persistent PostgreSQL data storage
* Responsive web interface

---

## Technology Stack

### Backend

* TypeScript
* Node.js
* Express
* Socket.IO
* Express Session
* bcrypt
* EJS

### Frontend

* TypeScript
* HTML5
* CSS3
* Vite
* Socket.IO Client
* EJS Templates

### Database

* PostgreSQL
* pg-promise
* node-pg-migrate
* connect-pg-simple

### Deployment

* Render

### Development & Build Tools

* Git
* GitHub
* npm
* TypeScript Compiler
* Vite
* tsx
* ESLint
* Prettier
* Husky

---

## Database Design

The application uses PostgreSQL for persistent storage. The database schema is managed through TypeScript migrations using `node-pg-migrate`.

Major database tables include:

* `users` — user account information
* `session` — authenticated user sessions
* `games` — game information and state
* `gameParticipants` — relationships between users and games
* `deck_cards` — definitions for cards in an UNO deck
* `cards` — individual cards associated with active games
* `moves` — player move history
* `stats` — gameplay statistics
* `chat` — stored chat messages

Foreign keys and constraints are used throughout the schema to maintain relationships and protect data integrity.

---

## Backend Architecture

Backend functionality is separated into several areas:

```text id="owdbmz"
src/backend/
|
|-- config/
|   |-- session.ts
|
|-- db/
|   |-- auth/
|   |-- cards/
|   |-- chat/
|   |-- games/
|   |-- moves/
|   |-- participants/
|   |-- connection.ts
|
|-- middleware/
|   |-- requireGuest.ts
|   |-- requireUser.ts
|
|-- routes/
|   |-- auth.ts
|   |-- chat.ts
|   |-- games.ts
|   |-- lobby.ts
|   |-- readyup.ts
|   |-- root.ts
|
|-- services/
|   |-- gameService.ts
|   |-- moveService.ts
|
|-- sockets/
|   |-- game-socket.ts
|   |-- gameplay-socket.ts
|   |-- pre-game-sockets.ts
|   |-- init.ts
|
|-- views/
|-- server.ts
```

This structure separates database operations, HTTP routes, middleware, game services, and real-time Socket.IO functionality.

---

## API Routes

The Express backend provides routes for authentication, lobby management, chat, game management, and ready-up functionality.

### Authentication

```text id="c2r28g"
GET   /auth/signup
POST  /auth/signup
GET   /auth/login
POST  /auth/login
GET   /auth/logout
```

### Lobby

```text id="yx21rq"
GET   /lobby
GET   /lobby/rejoinable-game
POST  /lobby/update-display-name
```

### Games

```text id="9ej2qk"
GET   /games
POST  /games
GET   /games/:id

POST  /games/:game_id/join
POST  /games/:game_id/start
POST  /games/:game_id/play
POST  /games/:game_id/draw
POST  /games/:game_id/end-turn
POST  /games/:game_id/end

GET   /games/:game_id/turn
GET   /games/:game_id/player_hand
GET   /games/:game_id/players
GET   /games/:game_id/discard_pile
```

### Ready-Up

```text id="xgq7ka"
GET   /readyup/:id
POST  /readyup/:game_id/toggle
GET   /readyup/:game_id/players
```

### Chat

```text id="f1zx2b"
GET   /chat
POST  /chat
```

---

## Real-Time Communication

Socket.IO is used to synchronize game activity between connected players.

### Lobby & Pre-Game Events

```text id="iz9y8l"
games:listing
games:created

game:player_joined
game:player_left
game:player_ready
game:player_unready
game:start
game:state_update
```

### Gameplay Events

```text id="fctikf"
game:card_deal
game:card_draw
game:card_play
game:player_hand_update
game:turn_change
game:end
game:reverse
game:skip
game:color_chosen
```

### Chat Events

```text id="4j0yvk"
chat:listing
chat:message
```

These events allow connected clients to receive updates as players join games, ready up, play or draw cards, change turns, send messages, and complete games.

---

## Project Structure

```text id="gyc5jj"
term-project-project2/
|
|-- Application/
|   |-- migrations/
|   |-- Public/
|   |-- scripts/
|   |
|   |-- src/
|   |   |-- backend/
|   |   |-- frontend/
|   |   |-- shared/
|   |   |-- types/
|   |
|   |-- package.json
|   |-- tsconfig.json
|   |-- vite.config.ts
|
|-- Milestones/
|   |-- Milestone1/
|   |-- Milestone2/
|   |-- Milestone3/
|
|-- README.md
```

---

## Software Engineering Skills Demonstrated

This project provided hands-on experience with:

* Full-stack web application development
* Backend development with Node.js and TypeScript
* Express routing and middleware
* REST-style API design
* PostgreSQL relational database design
* SQL development and data-access functions
* Database migrations and schema maintenance
* Primary and foreign key relationships
* Data integrity and validation
* Authentication and session management
* Real-time communication with Socket.IO
* Multiplayer game-state management
* Frontend and backend integration
* Git and GitHub version control
* Collaborative software development
* Testing and debugging
* Technical documentation
* Web application deployment

---

## Future Improvements

Possible improvements include:

* Additional UNO rules and edge-case handling
* Improved matchmaking and lobby management
* Spectator mode
* User profiles and gameplay statistics
* Game history and match records
* Improved card animations and UI design
* Reconnection handling for interrupted games
* Expanded automated testing
* Improved error handling and validation

---

## Academic Context

This project was developed by a **four-person team** for **CSC 667 at San Francisco State University**.

The project focused on designing and implementing a complete multiplayer web application while gaining experience with full-stack development, relational databases, real-time communication, version control, and collaborative software development.

Because this was a team project, different members contributed to different areas of the completed application. The **My Role & Contributions** section identifies the areas that I personally worked on.

---

## Milestones

* [Milestone 1: Game Decision & Wireframes](Milestones/Milestone1)
* [Milestone 2: Database Schema](Milestones/Milestone2)
* [Milestone 3: Game API Design](Milestones/Milestone3)

---

## Acknowledgements

This project was developed by **Team 2** for CSC 667 at San Francisco State University.

I would like to thank my teammates and instructors for their collaboration, feedback, and support throughout the project.

---

## License

This project is shared for **academic and professional portfolio purposes**.

Anyone using or referencing this repository should follow the applicable academic integrity policies of their instituti
