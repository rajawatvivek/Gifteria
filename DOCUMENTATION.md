# Gifteria Project Documentation

## 1. Project Overview

**Gifteria** is a Node.js web application built with **Express.js** and **EJS** templates.  
The current implementation provides a basic multi-route structure with:

- A home page rendered from `views/index.ejs`
- A product interface page rendered from `views/product_interface.ejs`
- Static assets served from the `public/` directory

This project follows the standard Express application layout and is suitable as a starter base for expanding into a complete gifting platform (product browsing, gift suggestions, checkout, and user management).

## 2. Tech Stack

- **Runtime**: Node.js
- **Server Framework**: Express `~4.16.1`
- **Template Engine**: EJS `~2.6.1`
- **Logging**: Morgan `~1.9.1`
- **Cookie Parsing**: cookie-parser `~1.4.4`
- **Dev Server**: Nodemon `^3.1.11`

## 3. Project Structure

```text
gift/
|-- app.js
|-- bin/
|   `-- www
|-- routes/
|   |-- index.js
|   |-- product.js
|   |-- users.js
|   `-- datatypes.js
|-- views/
|   |-- index.ejs
|   |-- product_interface.ejs
|   `-- error.ejs
|-- public/
|   |-- project.css
|   |-- images/
|   |   `-- giftbox.png
|   `-- stylesheets/
|       `-- style.css
|-- package.json
`-- package-lock.json
```

## 4. Application Flow

### 4.1 Server Bootstrap

The application starts through `bin/www`, which:

1. Loads the Express app from `app.js`
2. Sets port from `process.env.PORT` (default: `3000`)
3. Creates an HTTP server
4. Starts listening and handles startup errors

### 4.2 Express App Configuration (`app.js`)

`app.js` configures:

- View directory: `views/`
- View engine: `ejs`
- Middleware:
  - `morgan` logger
  - JSON and URL-encoded body parsers
  - Cookie parser
  - Static file serving from `public/`
- Routers:
  - `/` -> `routes/index.js`
  - `/users` -> `routes/users.js`
  - `/product` -> `routes/product.js`
- 404 forwarding and centralized error handler

### 4.3 Route Behavior

#### `GET /`

- File: `routes/index.js`
- Renders `views/index.ejs`
- Passes `title: "Express"`

#### `GET /product/product_interface`

- File: `routes/product.js`
- Renders `views/product_interface.ejs`

#### `GET /users`

- File: `routes/users.js`
- Returns plain text response: `"respond with a resource"`

## 5. View Layer

### 5.1 Home View (`views/index.ejs`)

Displays:

- Title from route data (`<%= title %>`)
- Welcome message
- Styles from `public/stylesheets/style.css`

### 5.2 Product Interface (`views/product_interface.ejs`)

Current UI includes:

- Branding label (`Gifteria`)
- Bootstrap CSS from CDN
- Google Font (`Oswald`)
- Custom stylesheet from `/project.css`

The layout uses a centered container and a bordered card structure intended for the product page.

### 5.3 Error View (`views/error.ejs`)

Displays:

- Error message
- HTTP status code
- Stack trace (in development mode)

## 6. Static Assets and Styling

### 6.1 `public/project.css`

Defines core style primitives for `product_interface.ejs`, including:

- Centered flex layout (`.maincontainer`)
- Card dimensions and border (`.box`)
- Typography for brand text (`.textstyle`)

### 6.2 `public/images/giftbox.png`

Intended logo/brand image for the product interface page.

## 7. Setup and Run Guide

## 7.1 Prerequisites

- Node.js 18+ recommended
- npm

## 7.2 Installation

```bash
npm install
```

## 7.3 Start Development Server

```bash
npm start
```

The app runs on:

- `http://localhost:3000` (default)
- or the port defined in `PORT`

## 7.4 Useful URLs

- Home: `http://localhost:3000/`
- Product interface: `http://localhost:3000/product/product_interface`
- Users endpoint: `http://localhost:3000/users`

## 8. Current Gaps and Improvement Opportunities

The codebase is at an early scaffold stage. These are practical next improvements:

1. Replace placeholder homepage content (`Express`) with Gifteria branding.
2. Correct product view image markup (currently image tag syntax is invalid in `product_interface.ejs`).
3. Add semantic HTML structure and reusable layout partials.
4. Introduce data models for products and categories.
5. Add API endpoints for product listing/search/filter.
6. Add input validation and structured error responses.
7. Add automated tests (route-level and rendering tests).
8. Improve CSS responsiveness and consistent spacing units.

## 9. Troubleshooting

### App fails to start

- Verify dependencies are installed: `npm install`
- Check port conflicts: set `PORT=3001` (or another free port)

### Static files not loading

- Confirm files are under `public/`
- Check path references begin with `/` in EJS files

### Route returns 404

- Verify route prefix + route path combination:
  - router mounted at `/product`
  - endpoint defined as `/product_interface`
  - full URL becomes `/product/product_interface`

## 10. Roadmap Suggestion

A practical sequence for evolving Gifteria:

1. Stabilize UI and branding consistency
2. Define product data contract and in-memory/mock data
3. Build browse and detail pages
4. Add cart/session support
5. Add database integration
6. Add authentication and admin product management
7. Add deployment configuration and CI checks

---

This documentation reflects the current implementation in the repository and can be extended alongside feature development.
