# 🏢 Employee Management System

A modern Employee Management application built with **React**, **Redux Saga**, and **Bootstrap**, featuring a mock backend powered by **JSON Server**.

## ✨ Features

- ✅ **Full CRUD Operations**: Create, Read, Update, and Delete employees
- 🎨 **Premium Bootstrap UI**: Professional, responsive design
- 📊 **Pagination**: Navigate through employee lists with ease (5 per page)
- 🔄 **Redux Saga**: Elegant side-effect management
- 💾 **Data Persistence**: All changes saved to JSON database
- 📱 **Responsive**: Works on desktop, tablet, and mobile

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

### Running the Application

**IMPORTANT:** You need to run BOTH servers simultaneously!

#### Option 1: Two Terminals (Recommended)

**Terminal 1 - Start JSON Server (Backend):**
```bash
npx json-server db.json --port 5000
```
✅ Server runs at: `http://localhost:5000`

**Terminal 2 - Start React App (Frontend):**
```bash
npm start
```
✅ App runs at: `http://localhost:3000`

#### Option 2: Install Concurrently

```bash
npm install --save-dev concurrently
```

Add to `package.json` scripts:
```json
"dev": "concurrently \"npx json-server db.json --port 5000\" \"npm start\""
```

Then run:
```bash
npm run dev
```

## 📖 Usage

### Adding an Employee
1. Fill out the form with employee details (Name and Email are required)
2. Click "➕ Add" button
3. Employee appears in the table below

### Editing an Employee
1. Click "✏️ Edit" button on any employee row
2. Form populates with employee data
3. Make changes and click "💾 Update"

### Deleting an Employee
1. Click "🗑️ Delete" button on any employee row
2. Confirm the deletion
3. Employee is removed from the list

### Pagination
- Navigate using "Previous" and "Next" buttons
- Click page numbers to jump to specific pages
- Shows 5 employees per page

## 🏗️ Project Structure

```
employee-saga-app/
├── src/
│   ├── components/
│   │   ├── EmployeeForm.jsx     # Add/Edit form
│   │   └── EmployeeList.jsx    # Table with pagination
│   ├── features/employee/
│   │   └── employeeSlice.js     # Redux slice
│   ├── store/
│   │   ├── saga/
│   │   │   └── employeeSaga.js  # Saga middleware
│   │   └── store.js             # Redux store
│   ├── App.js                   # Main component
│   └── main.jsx                 # Entry point
├── db.json                      # JSON Server database
├── ARCHITECTURE.md              # Architecture documentation
└── DEVELOPMENT_GUIDE.md         # Development guide
```

## 🛠️ Tech Stack

- **Frontend:** React 18.3.1
- **State Management:** Redux Toolkit + Redux Saga
- **UI Framework:** Bootstrap 5.3.8
- **Backend (Mock):** JSON Server 1.0.0
- **HTTP Client:** Axios 1.13.2

## 📚 Documentation

- [ARCHITECTURE.md](./ARCHITECTURE.md) - System architecture and data flow
- [DEVELOPMENT_GUIDE.md](./DEVELOPMENT_GUIDE.md) - Detailed development guide

## 🐛 Troubleshooting

**Issue:** Port already in use
- **Solution:** Kill the process or use a different port

**Issue:** Employee list not showing
- **Solution:** Make sure JSON Server is running on port 5000

**Issue:** Changes not persisting
- **Solution:** Verify JSON Server is running and check `db.json` file

## 📝 API Endpoints

JSON Server automatically creates REST endpoints:

- `GET /employees` - Fetch all employees
- `POST /employees` - Create new employee
- `PUT /employees/:id` - Update employee
- `DELETE /employees/:id` - Delete employee

## 🎯 Future Enhancements

- [ ] Search and filter functionality
- [ ] Sort by columns
- [ ] Export to CSV/Excel
- [ ] Employee photos
- [ ] Advanced validation

## 📄 License

MIT

## 👨‍💻 Author

Built with ❤️ using React, Redux Saga, and Bootstrap
