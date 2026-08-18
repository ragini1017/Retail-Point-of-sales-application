Website Link - https://retail-store-pos-app.netlify.app/

# Retail Store POS Application

A modern, full-stack Point of Sale (POS) application built with the MERN stack for retail store management and inventory control.

## Features

- ✅ **Inventory Management** - CRUD operations for items (add, update, delete, view)
- ✅ **Shopping Cart** - Add multiple items with quantities
- ✅ **Billing System** - Generate and process bills automatically
- ✅ **Customer Tracking** - Maintain customer database and history
- ✅ **Bill Printing** - Print receipts directly from the application
- ✅ **User Authentication** - Secure login and registration system
- ✅ **Responsive Design** - Works seamlessly on desktop and mobile devices

## Tech Stack

### Frontend
- React.js
- Redux (State Management)
- Ant Design (UI Components)
- React Router DOM (Navigation)
- React to Print (Bill Printing)
- Axios (HTTP Client)

### Backend
- Node.js
- Express.js
- Mongoose (MongoDB ODM)
- CORS & Dotenv

### Database
- MongoDB

## Installation & Setup

### Prerequisites
- Node.js and npm installed
- MongoDB connection string
- Git

### Backend Setup
```bash
npm install
npm run server
```

### Frontend Setup
```bash
npm run client-install
npm run client
```

### Run Both Simultaneously
```bash
npm run dev
```

## Project Structure
```
├── server.js                 # Express server entry point
├── dbConnect.js             # MongoDB connection
├── models/                  # Database schemas
│   ├── userModel.js
│   ├── itemsModel.js
│   └── billModel.js
├── routes/                  # API routes
│   ├── userRoute.js
│   ├── itemsRoute.js
│   └── billsRoute.js
└── client/                  # React frontend
    ├── public/
    └── src/
        ├── components/
        ├── pages/
        ├── redux/
        └── resources/
```

## API Endpoints

- **Items**: `/api/items/`
- **Users**: `/api/users/`
- **Bills**: `/api/bills/`

## Contributing

Contributions are welcome! Feel free to fork this repository and submit pull requests.

## License

ISC

