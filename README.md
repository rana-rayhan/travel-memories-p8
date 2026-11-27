# Memories 📸

A full-stack MERN social app where people share memories. Sign up, create a post with a title, message, tags and a photo, then browse, like, search, edit and delete posts in a card feed.

## Features

- **Accounts:** sign up and log in, with hashed passwords (bcrypt) and JWT cookies
- **Create posts:** creator, title, message, tags and an image (stored as base64)
- **Feed:** post cards with image, tags, "time ago", title, short message, "Learn more" and creator
- **Like** a post, with a toast notification
- **Edit** and **delete** posts
- **Search** posts by title or tag
- **Pagination:** 6 posts per page
- **Post detail page** with the full message, image and tags
- Server-side validation with express-validator

## Tech stack

**Frontend** (`client/`)
- React 18, React Router
- Redux Toolkit
- Bootstrap and React Bootstrap
- Axios, date-fns, react-icons, react-toastify

**Backend** (`server/`)
- Node.js and Express
- MongoDB with Mongoose
- JSON Web Tokens, bcryptjs, cookie-parser
- express-validator, cors, morgan

## Getting started

### 1. Requirements

- Node.js 18 or newer
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### 2. Set up the server

```bash
cd server
npm install
```

Create `server/.env`:

```bash
SERVER_PORT=4001
MONGO_ATLAS_URL=your_mongodb_connection_string
JWT_ACTIVATION_KEY=your_jwt_secret
CLIENT_URL=http://localhost:3000
SMTP_USERNAME=your_smtp_username
SMTP_PASSWORD=your_smtp_password
```

Start it:

```bash
npm run dev
```

The API runs on `http://localhost:4001`.

### 3. Set up the client

```bash
cd client
npm install
```

Set your API address in `client/src/api/index.js` (`base`, `url` and `userUrl`), then start it:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## API

### Posts: `/api/posts`

| Method   | Route       | What it does     |
| -------- | ----------- | ---------------- |
| `GET`    | `/`         | Get all posts    |
| `POST`   | `/`         | Create a post    |
| `PUT`    | `/:id`      | Update a post    |
| `DELETE` | `/:id`      | Delete a post    |
| `PUT`    | `/like/:id` | Like a post      |

### Users: `/api/users`

| Method | Route       | What it does          |
| ------ | ----------- | --------------------- |
| `GET`  | `/`         | Get all users         |
| `POST` | `/register` | Create an account     |
| `POST` | `/login`    | Log in (sets a JWT cookie) |
| `POST` | `/logout`   | Log out               |

## Project structure

```
client/
└── src/
    ├── api/              # API base URLs
    ├── app/store.js      # Redux store
    └── components/
        ├── Layouts/      # Header
        ├── Pages/        # Home, Blog (post detail)
        ├── Posts/        # Posts feed, Post card
        ├── Form/         # Create, Update, Sign up, Login, Search
        └── Redux/        # Posts slice

server/
└── src/
    ├── app.js            # Express app and middleware
    ├── index.js          # Server start
    ├── config/db.js      # MongoDB connection
    ├── models/           # User and Post models
    ├── controllers/      # Post and user logic
    ├── routers/          # /api/posts and /api/users
    ├── middlewares/      # Auth (logged in / logged out)
    ├── validator/        # Request validation
    └── helper/           # JWT and cookie helpers
```

## Scripts

**Server**

| Command       | What it does                 |
| ------------- | ---------------------------- |
| `npm run dev` | Start with nodemon           |
| `npm start`   | Start with node              |

**Client**

| Command         | What it does         |
| --------------- | -------------------- |
| `npm start`     | Start the dev server |
| `npm run build` | Build for production |
