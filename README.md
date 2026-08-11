# QuickBlog — Full-Stack AI-Powered Blogging Platform

QuickBlog is a full-stack blogging platform that combines a public-facing reading experience with a private administrative dashboard for content management. The platform integrates Google Gemini AI to assist authors with content creation and uses ImageKit for optimized, high-performance image delivery.

**Live Application:** [https://quick-blog-liuf-prasanna.vercel.app/](https://quick-blog-liuf-prasanna.vercel.app/)

---

## Table of Contents

1. [Overview](#overview)
2. [Technology Stack](#technology-stack)
3. [High-Level Architecture](#high-level-architecture)
4. [Repository Structure](#repository-structure)
5. [Module-by-Module Breakdown](#module-by-module-breakdown)
   - [Client (Frontend and Dashboards)](#1-client-frontend-and-dashboards)
   - [Server (Backend API)](#2-server-backend-api)
6. [Key Integrations](#key-integrations)
7. [Application Data Flow](#application-data-flow)
8. [API Endpoints](#api-endpoints)
9. [Environment Variables](#environment-variables)
10. [Getting Started](#getting-started)
11. [Deployment](#deployment)
12. [Future Improvements](#future-improvements)
13. [License](#license)

---

## Overview

QuickBlog is organized as a monorepo containing two applications:

- **client** — The complete user-facing interface, including the public reading experience and the private, authenticated dashboard used by authors and administrators to manage content.
- **server** — The backend API responsible for database operations, authentication, image processing, and AI-assisted content generation.

The client communicates exclusively with the server through a REST API. All persistent data, including blog posts and comments, is stored in MongoDB, while uploaded images are offloaded to ImageKit rather than stored directly in the database.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend and Admin Dashboard | React, Vite, Tailwind CSS |
| Backend API | Node.js, Express.js |
| Database | MongoDB (via Mongoose) |
| Authentication | Token-based authentication (JWT) |
| Image Hosting and Optimization | ImageKit |
| AI Content Assistance | Google Gemini AI |
| File Upload Handling | Multer |
| Hosting / Deployment | Vercel |

---

## High-Level Architecture

The application follows a client-server architecture in which a single React application serves both public readers and authenticated administrators, communicating with a dedicated backend API for all data and AI operations.

```
quickblog/
├── client/     → Frontend application (User view + Admin panels)
└── server/     → Backend API (Database, AI integrations, logic)
```

The client is deployed as a single Vite-built React application, with routing internally distinguishing between public routes (for readers) and protected admin routes (for content managers). The server is deployed independently and is the sole point of contact with MongoDB, ImageKit, and the Gemini AI service.

---

## Repository Structure

```
quickblog/
├── client/
│   └── src/
│       ├── assets/
│       ├── components/
│       │   └── admin/
│       ├── context/
│       ├── pages/
│       │   └── admin/
│       ├── App.jsx
│       ├── main.jsx
│       └── index.css
└── server/
    ├── configs/
    ├── controllers/
    ├── middleware/
    ├── models/
    ├── routes/
    ├── server.js
    └── vercel.json
```

---

## Module-by-Module Breakdown

### 1. client/ (Frontend and Dashboards)

Built with **React**, **Tailwind CSS**, and **Vite**. This application serves both the public blog and the authenticated admin dashboard from a single codebase.

**Entry Points**

| File | Responsibility |
|---|---|
| `main.jsx` | Mounts the React application to the DOM. |
| `App.jsx` | Central routing hub, mapping application pages to their corresponding URL paths. |
| `index.css` | Global style definitions and Tailwind CSS directives. |

**Public Components (`src/components/`)**

| File | Responsibility |
|---|---|
| `BlogCard.jsx` | Renders a preview block for a single post, shown on the homepage and listing views. |
| `BlogList.jsx` | Grid layout wrapper that organizes and renders multiple `BlogCard` components. |
| `Header.jsx` | Prominent visual banner welcoming readers to the site. |
| `Navbar.jsx` | Global top navigation menu present across the public site. |
| `Footer.jsx` | Bottom bar containing copyright and branding information. |
| `Loader.jsx` | Loading animation displayed while content is being fetched. |
| `Newsletter.jsx` | Email subscription form for update notifications. |

**Admin Components (`src/components/admin/`)**

| File | Responsibility |
|---|---|
| `Login.jsx` | Secure login panel restricting access to administrative users. |
| `Sidebar.jsx` | Side navigation panel used throughout the admin dashboard layout. |
| `BlogTableItem.jsx` | Single row representing one blog post within the management list view. |
| `CommentTableItem.jsx` | Single row representing one user comment, with options to view or delete it. |

**State Management (`src/context/`)**

| File | Responsibility |
|---|---|
| `AppContext.jsx` | Holds global application state, including logged-in status and active reader or author data, accessible to all components via React Context. |

**Public Pages (`src/pages/`)**

| File | Responsibility |
|---|---|
| `Home.jsx` | Main homepage that groups the header, blog list, and newsletter signup into a single view. |
| `Blog.jsx` | Dedicated article-reading screen displaying the full content of a selected post. |

**Admin Pages (`src/pages/admin/`)**

| File | Responsibility |
|---|---|
| `Layout.jsx` | Core structural shell wrapping all admin panel views, typically including the sidebar and navbar. |
| `Dashboard.jsx` | Overview panel presenting general metrics about the blog. |
| `AddBlog.jsx` | Composition form used to write and publish new blog posts, including AI-assisted content generation. |
| `ListBlog.jsx` | Management panel listing all drafted and published posts. |
| `Comments.jsx` | Moderation dashboard for reviewing, approving, and managing reader comments. |

---

### 2. server/ (Backend API)

Built with **Node.js**, **Express**, **MongoDB**, **ImageKit**, and **Google Gemini AI**. The server handles all business logic, data persistence, authentication, and integration with third-party services.

**Entry Point**

| File | Responsibility |
|---|---|
| `server.js` | Primary application launchpad; initializes the Express server, registers middleware, and mounts all routes. |
| `vercel.json` | Deployment configuration mapping the backend onto Vercel's serverless hosting. |

**Configuration (`configs/`)**

| File | Responsibility |
|---|---|
| `db.js` | Establishes and manages the connection to the MongoDB database. |
| `gemini.js` | Configures the integration with Google's Gemini AI models for content assistance features. |
| `imageKit.js` | Connects to the ImageKit platform for dynamic image storage and optimization. |

**Controllers (`controllers/`)**

Controllers contain the core business logic executed when an API route is requested.

| File | Responsibility |
|---|---|
| `adminController.js` | Handles administrative logic, including dashboard metrics and security controls. |
| `blogcontroller.js` | Handles creating articles, deleting entries, and adding or managing comments. |

**Middleware (`middleware/`)**

| File | Responsibility |
|---|---|
| `auth.js` | Validates authentication tokens to confirm a request has the required permissions. |
| `multer.js` | Parses multipart form uploads to safely handle incoming image file streams. |

**Models (`models/`)**

Models define the schema and structure of documents stored in MongoDB.

| File | Responsibility |
|---|---|
| `Blog.js` | Defines the structure of an article, including title, body text, cover image, and author. |
| `Comment.js` | Defines the structure of a user comment, including username, content text, and date. |

**Routes (`routes/`)**

| File | Endpoint Prefix | Responsibility |
|---|---|---|
| `adminRoutes.js` | `/api/admin` | Endpoints dealing with administrative commands and metrics. |
| `blogRoutes.js` | `/api/blog` | Endpoints dealing with reading, creating, and modifying posts and comments. |

---

## Key Integrations

**Google Gemini AI (`gemini.js`)**
Enables AI-assisted content features on the backend. This integration supports authors in generating blog topic ideas, drafting content, or summarizing text directly from the `AddBlog.jsx` composition screen.

**ImageKit Cloud (`imageKit.js`)**
Rather than storing large binary image data inside MongoDB, uploaded images pass through the `multer.js` middleware and are pushed to ImageKit, which handles storage, transformation, and delivery optimization so that the live site loads quickly regardless of image size.

**MongoDB Database (`db.js`)**
Serves as the permanent data store for every article, comment, and related metadata across the platform.

---

## Application Data Flow

**Reading a Blog (Public)**

1. When a visitor loads the homepage, the client requests the list of published posts from the `/api/blog` endpoints defined in `blogRoutes.js`.
2. `blogcontroller.js` retrieves the corresponding records from MongoDB via `Blog.js` and returns them for rendering in `BlogList.jsx` and `BlogCard.jsx`.
3. Selecting a post navigates to `Blog.jsx`, which fetches and displays the full article content.

**Publishing a Blog Post (Admin)**

1. An authenticated author composes a new post in `AddBlog.jsx`, optionally using Gemini AI assistance for drafting or generating content.
2. Any uploaded cover image is processed by the `multer.js` middleware and forwarded to ImageKit via `imageKit.js`.
3. `blogcontroller.js` stores the resulting image URL alongside the post content in MongoDB using the `Blog.js` schema.

**Managing Comments (Admin)**

1. Readers submit comments on individual blog posts, which are stored via the `Comment.js` model.
2. Administrators review submitted comments in `Comments.jsx`, which lists entries using `CommentTableItem.jsx`.
3. Approval or deletion actions are sent to the backend, validated by `auth.js`, and processed by `blogcontroller.js`.

**Authentication (Admin)**

1. An administrator logs in via `Login.jsx`, submitting credentials to the backend.
2. `adminController.js` verifies the credentials and issues an authentication token.
3. Subsequent admin requests include this token, which is validated by the `auth.js` middleware before reaching protected controller functions.

---

## API Endpoints

All endpoints are served under the base URL of the deployed backend.

**Admin (`/api/admin`)**
- `POST /login` — Authenticate an administrator and issue an authentication token.
- `GET /dashboard` — Retrieve summary metrics for the admin dashboard.
- `GET /comments` — Retrieve all comments across posts for moderation.
- `POST /delete-comment` — Remove a specific comment.
- `POST /approve-comment` — Approve a pending comment for public display.

**Blog (`/api/blog`)**
- `POST /add` — Publish a new blog post (admin only).
- `GET /all` — Retrieve all published blog posts.
- `POST /delete` — Remove an existing blog post (admin only).
- `POST /:id` or `GET /:id` — Retrieve a single blog post's full content.
- `POST /add-comment` — Submit a new comment on a post.
- `POST /comments` — Retrieve comments associated with a specific post.
- `POST /generate` — Generate AI-assisted content or topic suggestions via Gemini AI.

Note: Exact route names, HTTP methods, and parameter conventions should be verified against `routes/adminRoutes.js` and `routes/blogRoutes.js` in the backend source, as naming may vary slightly by implementation.

---

## Environment Variables

Each application requires its own environment configuration.

**server/.env**
```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
GEMINI_API_KEY=your_google_gemini_api_key
```

**client/.env**
```
VITE_BASE_URL=your_deployed_backend_url
```

---

## Getting Started

The following steps describe how to set up and run the entire monorepo locally.

### Prerequisites

- Node.js (v18 or later recommended)
- npm or yarn
- A MongoDB Atlas cluster (or local MongoDB instance)
- An ImageKit account
- A Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/quickblog.git
cd quickblog
```

### 2. Set Up the Server

```bash
cd server
npm install
```

Create a `.env` file in the `server/` directory using the variables listed in the [Environment Variables](#environment-variables) section, then start the server:

```bash
npm run server
```

By default, the backend will run on `http://localhost:4000` (or the port defined in `server.js`).

### 3. Set Up the Client

```bash
cd ../client
npm install
```

Create a `.env` file in the `client/` directory pointing `VITE_BASE_URL` to your running backend instance, then start the development server:

```bash
npm run dev
```

### 4. Access the Application

- Public site and admin dashboard: `http://localhost:5173` (or the port Vite assigns)
- Backend API: `http://localhost:4000`

Admin routes are typically accessible under a path such as `/admin`, gated behind the `Login.jsx` authentication screen.

---
