# Checkpoint-2

A simple Express.js application demonstrating RESTful API development with CRUD operations for managing invoices.

## Description

This project is a Week 2 checkpoint focused on learning and implementing:
- Express.js framework
- Middleware usage
- RESTful routing
- HTTP request methods (GET, POST, PUT, DELETE)

## Features

- **Create Invoice**: Add new invoices with client name, amount, and status
- **Read All Invoices**: Retrieve all invoices from the system
- **Read Single Invoice**: Get a specific invoice by ID
- **Update Invoice**: Modify the status of an existing invoice
- **Delete Invoice**: Remove an invoice from the system

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js (v5.2.1)
- **Development Tool**: nodemon (for automatic server restart)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd checkpoint-2
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

### Start the server

Development mode (with auto-restart):
```bash
npm start
```

The server will start on `http://localhost:3000`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/invoices | Get all invoices |
| GET | /api/invoices/:id | Get invoice by ID |
| POST | /api/invoices | Create new invoice |
| PUT | /api/invoices/:id | Update invoice status |
| DELETE | /api/invoices/:id | Delete invoice |

### Request Examples

**Create Invoice:**
```json
POST /api/invoices
Content-Type: application/json

{
  "client": "Example Corp",
  "amount": 1500,
  "status": "pending"
}
```

**Response (201 Created):**
```json
{
  "id": 4,
  "client": "Example Corp",
  "amount": 1500,
  "status": "pending"
}
```

**Get All Invoices:**
```
GET /api/invoices
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "client": "Acme Corp",
    "amount": 5000,
    "status": "paid"
  },
  {
    "id": 2,
    "client": "Globex Inc",
    "amount": 3000,
    "status": "pending"
  }
]
```

**Update Invoice Status:**
```json
PUT /api/invoices/1
Content-Type: application/json

{
  "status": "paid"
}
```

## Project Structure

```
checkpoint-2/
├── .gitignore
├── app.js              # Main application file
├── package.json        # Project dependencies and scripts
├── package-lock.json   # Locked dependency versions
└── README.md           # Project documentation
```

## Sample Data

The application comes pre-loaded with sample invoices:

| ID | Client | Amount | Status |
|----|--------|--------|--------|
| 1 | Acme Corp | $5,000 | paid |
| 2 | Globex Inc | $3,000 | pending |
| 3 | Soylent Co | $7,000 | overdue |

## Middleware

- **JSON Parser**: Automatically parses incoming JSON request bodies

## Error Handling

- **400 Bad Request**: Invalid invoice data (missing client or invalid amount)
- **404 Not Found**: Invoice with specified ID doesn't exist
- **204 No Content**: Successfully deleted an invoice

## License

ISC

## Author

Dzivor Daniel Dodzi

