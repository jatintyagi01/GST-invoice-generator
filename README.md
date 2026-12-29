# GST Invoice Generator

A full-stack GST Invoice Management System built using the MERN stack (MongoDB, Express.js, React.js, and Node.js). The application allows users to create and manage GST-compliant invoices with automatic tax calculations, secure authentication, and an interactive admin dashboard.

## 🚀 Features

- **User Authentication:** Secure login and registration using JWT authentication.
- **Role-Based Access Control:** Protected routes and role-based permissions.
- **Dynamic Invoice Generation:** Create and manage invoices with customer and product details.
- **Automatic GST Calculation:** Automatically calculates CGST, SGST, and IGST based on invoice details.
- **Real-Time Total Calculation:** Dynamically calculates subtotal, tax amount, and final invoice total.
- **PDF Invoice Generation:** Generate PDF-ready invoices for business records.
- **Admin Dashboard:** Interactive dashboard for monitoring users, invoices, and sales analytics.
- **User Management:** Admin can manage application users.
- **Invoice Tracking:** Track and manage generated invoices.
- **Search & Filter:** Easily search and filter invoice records.
- **Responsive Design:** User-friendly interface optimized for different screen sizes.

## 🛠️ Tech Stack

**Frontend**
- React.js
- JavaScript (ES6+)
- HTML5
- CSS3
- Tailwind CSS
- React Hooks
- Recharts

**Backend**
- Node.js
- Express.js
- RESTful APIs
- JWT Authentication

**Database**
- MongoDB

**Tools**
- Git & GitHub
- VS Code
- Postman

## 📂 Project Structure

```text
GST-Invoice-Generator/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   ├── server.js
│   └── package.json
│
└── README.md
```

*Note: Adjust the folder structure above to match your actual repository.*

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd GST-Invoice-Generator
```

### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend server:

```bash
node server.js
```

### 3. Setup Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at the local URL displayed by Vite.

## 🧮 GST Calculation

The application supports automatic GST calculations:

- **CGST:** Central Goods and Services Tax.
- **SGST:** State Goods and Services Tax.
- **IGST:** Integrated Goods and Services Tax.

For intra-state transactions:

```text
CGST = Taxable Amount × GST Rate / 2
SGST = Taxable Amount × GST Rate / 2
```

For inter-state transactions:

```text
IGST = Taxable Amount × GST Rate
```

Final Invoice Amount:

```text
Total Amount = Taxable Amount + Total GST
```

## 🔐 Security

- JWT-based authentication.
- Protected application routes.
- Role-based access control.
- Secure API endpoints.
- MongoDB-based data storage.

## 📊 Admin Dashboard

The admin dashboard provides:
- User management.
- Invoice tracking.
- Sales analytics.
- Interactive charts using Recharts.

## 👨‍💻 Author

**Jatin Tyagi**

- GitHub: [@jatintyagi01](https://github.com/jatintyagi01)
- LinkedIn: [Jatin Tyagi](https://www.linkedin.com/in/jatintyagi2204/)

---

⭐ If you find this project useful, consider giving it a star!
