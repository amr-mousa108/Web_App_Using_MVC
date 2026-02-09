I designed a small Web App during my training at the information Technology Institude (ITI) 
# 👥 Employee Management System

> A modern web-based solution for managing organizational workforce and departments efficiently.

[![.NET](https://img.shields.io/badge/.NET-6.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoft-sql-server)](https://www.microsoft.com/sql-server)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.0-7952B3?logo=bootstrap)](https://getbootstrap.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🎯 What is this?

This is a **3-tier web application** designed to help HR departments and managers handle day-to-day employee and department operations. Built using ASP.NET MVC with a clean separation of concerns across presentation, business, and data layers.

---

## 💡 Why 3-Tier Architecture?

Our application is structured into three distinct layers:

| Layer | What it does | Why it matters |
|-------|--------------|----------------|
| **🖥️ Presentation (.PL)** | Handles UI/UX, user requests | Keeps interface clean and responsive |
| **⚙️ Business Logic (.BLL)** | Processes data, applies rules | Centralizes all business decisions |
| **💾 Data Access (.DAL)** | Talks to database | Simplifies database operations |

This separation means:
- Easy to maintain and update
- Each layer can be tested independently
- Changes in one layer don't break others
- Scalable for future growth

---

## ⚡ What Can It Do?

### Current Capabilities

**👤 Employee Operations**
- Create new employee profiles
- Update existing employee information
- Remove employees from the system
- Browse all employees in the organization
- Link employees to their departments

**🏢 Department Operations**
- Set up organizational departments
- Edit department details
- Delete departments when needed
- View all departments and their employees

---

## 🧰 Built With

**Backend**
- ASP.NET MVC - Web framework
- Entity Framework Core - Database ORM
- C# - Programming language

**Frontend**
- Bootstrap 5 - UI framework
- Razor Views - Template engine
- jQuery - JavaScript library

**Database**
- SQL Server - Data storage

---

## 📂 How It's Organized

```
Solution Root
│
├── 📦 EmployeeManagement.PL          ← Web Interface
│   ├── Controllers/                  ← Handle requests
│   ├── Views/                        ← UI templates
│   └── wwwroot/                      ← CSS, JS, images
│
├── 📦 EmployeeManagement.BLL         ← Business Rules
│   ├── Services/                     ← Business operations
│   └── Interfaces/                   ← Contracts
│
└── 📦 EmployeeManagement.DAL         ← Database Layer
    ├── Models/                       ← Data entities
    ├── Data/                         ← EF Context
    └── Repositories/                 ← Data operations
```

---

## 🚦 Quick Start Guide

### What You Need First

Before running this project, make sure you have:

- **Visual Studio 2022** (Community edition is fine)
- **.NET 6.0 SDK** or newer
- **SQL Server** (Express, LocalDB, or full version)

### Get It Running

**Step 1: Get the code**
```bash
git clone https://github.com/YourUsername/EmployeeManagementSystem.git
```

**Step 2: Configure database**

Edit `appsettings.json` in the PL project:
```json
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER_NAME;Database=EmployeeDB;Trusted_Connection=True;"
}
```

**Step 3: Create database**
```bash
dotnet ef database update --project EmployeeManagement.DAL
```

**Step 4: Launch**
```bash
dotnet run --project EmployeeManagement.PL
```

Visit `https://localhost:5001` 🎉

---

## 📋 Database Design

**Entities and Relationships**

```
Department (1) ──────< (Many) Employee
```

**Department**
```
├─ DepartmentId (PK)
├─ Name
└─ Description
```

**Employee**
```
├─ EmployeeId (PK)
├─ FirstName
├─ LastName
├─ Email
├─ PhoneNumber
├─ HireDate
└─ DepartmentId (FK)
```

---

## 🗺️ Roadmap

### ✔️ Done
- [x] Core architecture setup
- [x] Employee CRUD
- [x] Department management
- [x] Database integration
- [x] Responsive UI

### 🔄 Working On
- [ ] Input validation
- [ ] Error handling
- [ ] Search functionality

### 🔮 Coming Soon
- [ ] User login system
- [ ] Employee photos
- [ ] Salary tracking
- [ ] Leave requests
- [ ] Reports generation
- [ ] Email alerts
- [ ] Data export (Excel/PDF)

---

## 🤔 Common Questions

**Q: Can I use this for my company?**  
A: Yes! It's open source. Customize it as needed.

**Q: What if I find a bug?**  
A: Open an issue on GitHub. We'll look into it.

**Q: Can I contribute?**  
A: Absolutely! Fork it, make changes, submit a PR.

**Q: Is this production-ready?**  
A: Not yet. It's still in development. Use at your own risk.

---

## 🛠️ Development

**Working on a feature?**

1. Create a branch: `git checkout -b feature/my-feature`
2. Make your changes
3. Test thoroughly
4. Commit: `git commit -m 'Add my feature'`
5. Push: `git push origin feature/my-feature`
6. Open a Pull Request

**Code Style**
- Follow C# naming conventions
- Comment complex logic
- Keep methods small and focused
- Write meaningful commit messages

---

## 📞 Get Help

- 📧 Email: amarmousa1223@gmail.com
- 🐛 Issues: [GitHub Issues](https://github.com/amr-mousa108/EmployeeManagementSystem/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/amr-mousa108/EmployeeManagementSystem/discussions)

---

## 👏 Credits

**Created by:** Your Name  
**GitHub:** [@amr-mousa108](https://github.com/amr-mousa108)  
**LinkedIn:** [Amr Mousa](https://www.linkedin.com/in/amr-mousa-0bab79371/)

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

### ⭐ Found this helpful?

**Give it a star!** It helps others discover the project.

[⬆ Back to Top](#-employee-management-system)

</div>

---

**Last Updated:** February 2025  
**Status:** 🚧 Under Active Development
