# 💬 Chat-App

A full-stack, real-time **one-on-one chat application** built on a **GraphQL API**, **MongoDB**, and **live pub/sub messaging**. Users register, search for and add friends, and exchange messages that appear instantly — with sensitive data encrypted at rest.

> 🔗 **Live demo:** _add your Vercel URL here_
>
> 📸 _Screenshots in the [Screenshots](#-screenshots) section below_

---

## ✨ Features

- 🔐 **User accounts** — register and log in
- 🔎 **User search** — find other users by name
- 🤝 **Friend requests** — send, accept, and remove requests
- 💬 **Real-time 1-on-1 chat** — messages delivered instantly over Pusher channels
- 🕓 **Persistent history** — conversations stored in MongoDB and reloaded on return
- 🛡️ **Encrypted at rest** — user names and message text are AES-encrypted in the database
- 🚫 **Profanity filtering** — outgoing messages are run through a content filter

---

## 🧱 Tech stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, React Router, Apollo Client, Pusher JS |
| **Backend** | Node.js, Express, Apollo Server (GraphQL) |
| **Database** | MongoDB (native driver) |
| **Real-time** | Pusher (pub/sub channels) |
| **Deployment** | Vercel (serverless API + static UI build) |

---

## 🏗️ Architecture

The app is a single-page React client talking to one **GraphQL endpoint** (`/graphql`). Message history and user data live in MongoDB; live message delivery is handled out-of-band by Pusher so new messages arrive without polling.

```
          GraphQL (HTTP)                       reads / writes
 React ───────────────────────▶  Apollo Server ───────────────▶  MongoDB
 client                          (Express / Node)
   ▲                                   │
   │        live messages              │ trigger
   └──────────────  Pusher  ◀──────────┘
                 (pub/sub channels)
```

- **Queries / mutations** (register, login, search, friend requests, send message, load history) go through GraphQL.
- When a message is sent, the server stores it in MongoDB **and** triggers a Pusher event on that conversation's private channel, so the other user receives it in real time.

---

## 📸 Screenshots

> _Add a few screenshots or a short GIF here — login, the friends list, and a live conversation. This is the first thing a visitor looks at, so it's worth doing._
>
> ```markdown
> ![Login](docs/login.png)
> ![Chat](docs/chat.png)
> ```

---

## 🚀 Getting started

### Prerequisites

- **Node.js 18+**
- A **MongoDB** database — local, or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- A free **[Pusher](https://pusher.com/)** account (for real-time messaging)

### 1. Clone and install

```bash
git clone https://github.com/FarhanAk98/Chat-App.git
cd Chat-App
```

Install dependencies for both the API and the UI:

```bash
cd api && npm install
cd ../ui && npm install
cd ..
```

### 2. Environment variables

**Backend** — create `api/server/env.env`:

```ini
DB_URL=<your MongoDB connection string>
CRYPTO_KEY=<any long random string>
PUSHER_APP_ID=<from your Pusher dashboard>
PUSHER_KEY=<from your Pusher dashboard>
PUSHER_SECRET=<from your Pusher dashboard>
PUSHER_CLUSTER=<e.g. us2>
```

**Frontend** — create `ui/.env`:

```ini
VITE_PUSHER_KEY=<your Pusher key>
VITE_PUSHER_CLUSTER=<e.g. us2>
```

> ⚠️ These files hold secrets and are git-ignored — never commit them.

### 3. Run locally

Start the **backend** (GraphQL API on port `4000`):

```bash
cd api && npm start
```

In a second terminal, start the **frontend** (served on port `3000`):

```bash
cd ui && npm run dev
```

Then open **http://localhost:3000**. In development the UI server proxies `/graphql` to the API.

---

## 📁 Project structure

```
Chat-App/
├── api/                      # GraphQL backend (Node / Express / Apollo)
│   └── server/
│       ├── index.js          # Server entry, Apollo setup, resolvers
│       ├── db.js             # MongoDB access + business logic
│       └── qlschema.graphql  # GraphQL schema (Query / Mutation / Subscription)
├── ui/                       # React + TypeScript frontend (Vite)
│   └── src/
│       ├── client/           # React components (Login, Register, ChatScreen, …)
│       └── server/           # Dev server (vite-express)
└── vercel.json               # Vercel routing (/graphql → API, everything else → UI)
```

---

## 🗺️ Roadmap

- [ ] Automated test suite
- [ ] Dockerized development environment
- [ ] CI/CD pipeline (GitHub Actions)
- [ ] Token-based authentication & per-request authorization

---

## 👤 Author

**Farhan Akhtar** — [GitHub](https://github.com/FarhanAk98)
