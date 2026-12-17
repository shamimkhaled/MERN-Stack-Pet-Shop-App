# MERN Stack Pet Shop App

A full-stack pet shop REST API for managing pet products, categories, orders, and breeding posts. The backend is built with Node.js, Express, and MongoDB, with JWT authentication, role-based admin access, image uploads, Braintree payments, and cash-on-delivery support.

> This repository currently contains the backend API and does not include a `client` directory or frontend package.

## Features

- User registration, login, password reset, and profile updates
- JWT-based authentication and protected routes
- Admin authorization for category and product management
- Product search, filtering, pagination, category browsing, and related products
- Product photo uploads with MongoDB binary storage
- Breeding-post creation, listing, photo storage, pagination, and status updates
- Braintree Sandbox payments and cash-on-delivery orders
- User order history and admin order/status management

## Tech Stack

- **Runtime:** Node.js
- **API:** Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens and bcrypt
- **Payments:** Braintree
- **Uploads:** `express-formidable`
- **Utilities:** dotenv, cors, morgan, slugify
- **Development:** nodemon and concurrently

## Prerequisites

- Node.js and npm
- MongoDB, either local or hosted
- A Braintree Sandbox account for payment endpoints

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/shamimkhaled/MERN-Stack-Pet-Shop-App.git
   cd MERN-Stack-Pet-Shop-App
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root:

   ```env
   PORT=8080
   DEV_MODE=development
   MONGO_URL=mongodb://127.0.0.1:27017/pet-shop
   JWT_SECRET=replace-with-a-long-random-secret

   BRAINTREE_MERCHANT_ID=your-sandbox-merchant-id
   BRAINTREE_PUBLIC_KEY=your-sandbox-public-key
   BRAINTREE_PRIVATE_KEY=your-sandbox-private-key
   ```

4. Start the API:

   ```bash
   npm start
   ```

   For automatic restarts during development:

   ```bash
   npm run server
   ```

The API is available at `http://localhost:8080` by default.

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | API port. Defaults to `8080`. |
| `DEV_MODE` | No | Mode name shown in the startup log. |
| `MONGO_URL` | Yes | MongoDB connection string. |
| `JWT_SECRET` | Yes | Secret used to sign and verify JWT access tokens. |
| `BRAINTREE_MERCHANT_ID` | For payments | Braintree Sandbox merchant ID. |
| `BRAINTREE_PUBLIC_KEY` | For payments | Braintree Sandbox public key. |
| `BRAINTREE_PRIVATE_KEY` | For payments | Braintree Sandbox private key. |

Keep `.env` private. Never commit real credentials or payment secrets.

## Authentication

Login returns a JWT. Send it in the `Authorization` header for protected routes:

```http
Authorization: <jwt-token>
```

Admin-only routes require the logged-in user to have `role: 1`. Regular users use `role: 0`.

## API Routes

All endpoints are prefixed with `/api/v1`.

### Authentication and users

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Public | Register a user |
| `POST` | `/auth/login` | Public | Login and receive a JWT |
| `POST` | `/auth/forgot-password` | Public | Reset a password with security answer |
| `GET` | `/auth/test` | Admin | Test protected admin access |
| `GET` | `/auth/user-auth` | Authenticated | Verify a user token |
| `GET` | `/auth/admin-auth` | Admin | Verify admin access |
| `PUT` | `/auth/profile` | Authenticated | Update the current user profile |
| `GET` | `/auth/orders` | Authenticated | Get the current user's orders |
| `GET` | `/auth/all-orders` | Admin | Get all orders |
| `PUT` | `/auth/order-status/:orderId` | Admin | Update an order status |

### Categories

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/category/create-category` | Admin | Create a category |
| `PUT` | `/category/update-category/:id` | Admin | Update a category |
| `GET` | `/category/get-category` | Public | List categories |
| `GET` | `/category/single-category/:slug` | Public | Get a category by slug |
| `DELETE` | `/category/delete-category/:id` | Admin | Delete a category |

### Products

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/product/create-product` | Admin | Create a product with a photo |
| `PUT` | `/product/update-product/:pid` | Admin | Update a product |
| `GET` | `/product/get-product` | Public | List recent products |
| `GET` | `/product/get-product/:slug` | Public | Get a product by slug |
| `GET` | `/product/product-photo/:pid` | Public | Get stored product photo |
| `DELETE` | `/product/:pid` | Public* | Delete a product |
| `POST` | `/product/product-filters` | Public | Filter products |
| `GET` | `/product/product-count` | Public | Count products |
| `GET` | `/product/product-list/:page` | Public | Get paginated products |
| `GET` | `/product/search/:keyword` | Public | Search product name and description |
| `GET` | `/product/related-product/:pid/:cid` | Public | Get related products |
| `GET` | `/product/product-category/:slug` | Public | Get products in a category |
| `GET` | `/product/braintree/token` | Public | Generate a Braintree client token |
| `POST` | `/product/braintree/payment` | Authenticated | Create a Braintree payment and order |
| `POST` | `/product/payment/cash-on-delivery` | Authenticated | Create a cash-on-delivery order |

\*The delete route is declared without authentication middleware; apply admin protection before production use.

### Breeding posts

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/post/create-post` | Authenticated | Create a breeding post with a photo |
| `GET` | `/post/get-post` | Public | List recent posts |
| `GET` | `/post/post-photo/:pid` | Public | Get stored post photo |
| `GET` | `/post/post-count` | Public | Count posts |
| `GET` | `/post/post-list/:page` | Public | Get paginated posts |
| `PUT` | `/post/post-status/:postId` | Admin | Update a post status |

## Example Requests

### Register

```bash
curl -X POST http://localhost:8080/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "password123",
    "phone": "1234567890",
    "address": "Test Address",
    "answer": "Security answer"
  }'
```

### Login

```bash
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

## Project Structure

```text
.
├── config/
│   └── db.js
├── controllers/
│   ├── authController.js
│   ├── categoryController.js
│   ├── postController.js
│   └── productController.js
├── helpers/
│   └── authHelper.js
├── middlewares/
│   └── authMiddleware.js
├── models/
│   ├── categoryModel.js
│   ├── orderModel.js
│   ├── productModel.js
│   ├── userModel.js
│   └── userPostModel.js
├── routes/
│   ├── authRoute.js
│   ├── categoryRoutes.js
│   ├── postRoute.js
│   └── productRoutes.js
├── package.json
└── server.js
```

## Available npm Scripts

| Script | Command | Description |
| --- | --- | --- |
| `start` | `npm start` | Start the API with Node.js |
| `server` | `npm run server` | Start the API with nodemon |

The `client` and `dev` scripts are included in `package.json`, but the repository does not currently contain a `client` directory.

## Notes

- MongoDB stores product and breeding-post photos directly in binary fields.
- Product and post listings return up to 12 recent records; paginated endpoints return 3 records per page.
- Order statuses: `Not Process`, `Processing`, `Shipped`, `Delivered`, and `Cancel`.
- The Braintree integration uses the Sandbox environment.
- No automated test suite is currently configured.

## Author

Shamim Khaled

## License

ISC
