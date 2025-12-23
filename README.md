# Student Management System - Backend API

A comprehensive RESTful API backend for managing student information, requests, news, and administrative tasks in an educational institution. Built with ASP.NET Core 9.0 and PostgreSQL (Supabase), this API serves as the backend for a mobile application.

## 📋 Table of Contents

- [Features](#features)
- [Technologies](#technologies)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Authentication](#authentication)
- [Project Structure](#project-structure)
- [Development](#development)
- [Docker Support](#docker-support)
- [Contributing](#contributing)

## ✨ Features

### Authentication & Authorization
- **JWT-based Authentication**: Secure token-based authentication
- **Role-based Access Control**: Admin and User roles with different permissions
- **Login/Registration**: Separate authentication for students and staff

### Student Management
- Student profile management (CRUD operations)
- Student class assignment
- Student account management
- Academic information tracking (course year, program type, major, etc.)

### Request Management System
- Students can submit various types of requests
- Request tracking and status management
- Request processing by staff
- Request history and audit trail
- Real-time notifications for request updates

### News & Announcements
- News article management
- Automated news scraping from university website
- News categorization and publishing
- Student notifications for important updates

### Communication Features
- Chat/messaging system for requests
- Group conversations (DoanChat)
- Notification system for important events
- Request-specific chat threads

### Administrative Features
- Staff management
- Class management
- Account type management
- Request type management
- Statistical reports and analytics

## 🛠️ Technologies

- **Framework**: ASP.NET Core 9.0
- **Language**: C# 12.0
- **Database**: PostgreSQL (hosted on Supabase)
- **ORM**: Entity Framework Core 9.0
- **Authentication**: JWT Bearer Token
- **API Documentation**: Swagger/OpenAPI
- **Containerization**: Docker support included
- **Additional Tools**: 
  - Python scripts for web scraping (HUIT news)
  - Npgsql for PostgreSQL connection

## 📦 Prerequisites

- **.NET 9.0 SDK** or later ([Download](https://dotnet.microsoft.com/download/dotnet/9.0))
- **PostgreSQL** (local instance or cloud-hosted like Supabase)
- **Visual Studio 2022** or **VS Code** (with C# extension)
- **Git** for version control
- **Python 3.x** (optional, for news scraping scripts)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd api_appmobile-master
```

### 2. Restore NuGet Packages

```bash
cd QLSV_API
dotnet restore
```

### 3. Update Database Connection String

Edit `appsettings.json` and update the connection string:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=your_host;Port=5432;Username=your_username;Password=your_password;Database=your_database;SSL Mode=Require;Trust Server Certificate=true;"
  }
}
```

### 4. Apply Database Migrations

```bash
dotnet ef database update
```

### 5. Run the Application

```bash
dotnet run
```

The API will be available at:
- HTTP: `http://localhost:5000`
- HTTPS: `https://localhost:5001`
- Swagger UI: `https://localhost:5001/swagger`

## ⚙️ Configuration

### JWT Settings

Configure JWT authentication in `appsettings.json`:

```json
{
  "Jwt": {
    "SecretKey": "your-secret-key-min-32-characters-long",
    "Issuer": "QLSV-API",
    "Audience": "MyAppClient",
    "ExpireDays": 1
  }
}
```

**Important**: Change the `SecretKey` in production!

### Database Configuration

The application supports PostgreSQL with the following features:
- Connection pooling
- Automatic timezone handling
- SSL/TLS encryption
- Entity Framework Core migrations

## 🔌 API Endpoints

### Authentication
- `POST /api/Auth/login` - User login (students & staff)
- `POST /api/Auth/register` - Student registration
- `GET /api/Auth/profile` - Get current user profile

### Students
- `GET /api/SinhVien` - Get all students
- `GET /api/SinhVien/{id}` - Get student by ID
- `POST /api/SinhVien` - Create new student
- `PUT /api/SinhVien/{id}` - Update student
- `DELETE /api/SinhVien/{id}` - Delete student

### Requests (YeuCau)
- `GET /api/YeuCaus` - Get all requests
- `GET /api/YeuCaus/{id}` - Get request by ID
- `POST /api/YeuCaus` - Create new request
- `PUT /api/YeuCaus/{id}` - Update request
- `DELETE /api/YeuCaus/{id}` - Delete request
- `GET /api/YeuCaus/student/{studentId}` - Get requests by student

### Request Processing (XuLyYeuCau)
- `GET /api/XuLyYeuCaus` - Get all request processes
- `POST /api/XuLyYeuCaus` - Process a request
- `PUT /api/XuLyYeuCaus/{id}` - Update request process

### News (TinTuc)
- `GET /api/TinTuc` - Get all news articles
- `GET /api/TinTuc/{id}` - Get news by ID
- `POST /api/TinTuc` - Create new news article
- `PUT /api/TinTuc/{id}` - Update news
- `DELETE /api/TinTuc/{id}` - Delete news

### Notifications (ThongBao)
- `GET /api/ThongBao` - Get all notifications
- `POST /api/ThongBao` - Create notification
- `GET /api/ThongBao/user/{userId}` - Get user notifications

### Staff (NhanVien)
- `GET /api/NhanViens` - Get all staff
- `POST /api/NhanViens` - Create new staff
- `PUT /api/NhanViens/{id}` - Update staff
- `DELETE /api/NhanViens/{id}` - Delete staff

### Classes (Lop)
- `GET /api/Lop` - Get all classes
- `POST /api/Lop` - Create new class
- `PUT /api/Lop/{id}` - Update class
- `DELETE /api/Lop/{id}` - Delete class

### Other Endpoints
- Account Types, Request Types, Chat Messages, Request History, etc.

For complete API documentation, visit the Swagger UI at `/swagger` when running the application.

## 🗄️ Database Schema

### Main Tables

#### SinhVien (Students)
- `Ma_SV` (PK) - Student ID
- `Ten_SV` - Full name
- `Gioi_Tinh` - Gender
- `DiaChi` - Address
- `NgaySinh` - Date of birth
- `KhoaHoc` - Course year
- `BacDaoTao` - Education level
- `LoaiHinhDaoTao` - Training type
- `Nganh` - Major
- `LopHoc` - Class name
- `Email` - Email address
- `MaLop` (FK) - Class ID

#### YeuCau (Requests)
- `Ma_YC` (PK) - Request ID
- `Ma_loaiYC` (FK) - Request type ID
- `Ma_TKSV` (FK) - Student account ID
- `NoiDung` - Request content
- `NgayTao` - Creation date
- `TrangThai` - Status

#### TaiKhoan (Accounts)
- `Ma_TK` (PK) - Account ID
- `TenDangNhap` - Username
- `MatKhau` - Password
- `Ma_NV` (FK) - Staff ID
- `Ma_Loai` (FK) - Account type ID

#### NhanVien (Staff)
- `Ma_NV` (PK) - Staff ID
- `Ten_NV` - Full name
- `Gioi_Tinh` - Gender
- `NgaySinh` - Date of birth
- `DiaChi` - Address
- `SoDienThoai` - Phone number
- `ChucVu` - Position

#### TinTuc (News)
- News article information
- Publication date
- Content and images

### Relationships
- Students belong to Classes
- Requests are submitted by Students
- Requests are processed by Staff
- Notifications are sent to Users

## 🔐 Authentication

The API uses JWT (JSON Web Token) for authentication:

1. **Login**: Send credentials to `/api/Auth/login`
2. **Receive Token**: Get JWT token in response
3. **Use Token**: Include token in Authorization header:
   ```
   Authorization: Bearer <your-token>
   ```

### Role-based Authorization

- **Admin Role**: Full access to all endpoints
- **User Role**: Limited access based on permissions

Example protected endpoint:
```csharp
[Authorize(Roles = "Admin")]
[HttpGet("admin-only")]
public IActionResult AdminOnly() { ... }
```

## 📁 Project Structure

```
api_appmobile-master/
│
├── QLSV_API.sln                    # Solution file
├── Dockerfile                      # Docker configuration
├── .gitignore                      # Git ignore rules
│
└── QLSV_API/                       # Main API project
    ├── Program.cs                  # Application entry point
    ├── appsettings.json           # Configuration file
    ├── QLSV_API.csproj            # Project file
    │
    ├── Controllers/               # API Controllers
    │   ├── AuthController.cs      # Authentication endpoints
    │   ├── SinhVienController.cs  # Student management
    │   ├── YeuCausController.cs   # Request management
    │   ├── TinTucController.cs    # News management
    │   ├── NhanViensController.cs # Staff management
    │   ├── ThongBaoController.cs  # Notifications
    │   ├── LopController.cs       # Class management
    │   └── ...                    # Other controllers
    │
    ├── Model/                     # Entity models
    │   ├── SinhVien.cs           # Student entity
    │   ├── YeuCau.cs             # Request entity
    │   ├── TaiKhoan.cs           # Account entity
    │   ├── NhanVien.cs           # Staff entity
    │   ├── TinTuc.cs             # News entity
    │   ├── LoginModel.cs         # Login DTO
    │   └── ...                    # Other models
    │
    ├── Repository/                # Data access layer
    │   ├── AppDbContext.cs       # EF Core DbContext
    │   └── AppDbContextFactory.cs # DbContext factory
    │
    ├── Service/                   # Business logic
    │   └── AuthenticationService.cs
    │
    ├── Migrations/                # EF Core migrations
    │   └── ...
    │
    └── Python/                    # Python utilities
        ├── huit_scraper.py       # News scraping script
        ├── clean_huit_news_data.py
        └── xuat_csv_vao_sql.py   # CSV to SQL import
```

## 💻 Development

### Adding New Migrations

When you modify entity models:

```bash
dotnet ef migrations add MigrationName
dotnet ef database update
```

### Running Tests

```bash
dotnet test
```

### Code Style

- Follow C# coding conventions
- Use meaningful names for variables and methods
- Add XML comments for public APIs
- Keep controllers thin, move logic to services

## 🐳 Docker Support

### Build Docker Image

```bash
docker build -t qlsv-api .
```

### Run with Docker

```bash
docker run -p 5000:80 -e ConnectionStrings__DefaultConnection="your-connection-string" qlsv-api
```

### Docker Compose (Optional)

Create a `docker-compose.yml` for multi-container setup with PostgreSQL.

## 📊 Python Scripts

### News Scraping

The project includes Python scripts for scraping news from the university website:

```bash
cd QLSV_API/Python
python huit_scraper.py
```

### Data Processing

Clean and import scraped data:

```bash
python clean_huit_news_data.py
python xuat_csv_vao_sql.py
```

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Write clean, maintainable code
- Add unit tests for new features
- Update documentation
- Follow existing code style
- Test thoroughly before submitting PR

## 🔮 Upcoming Features

- [ ] Real-time notifications using SignalR
- [ ] File upload support for request attachments
- [ ] Advanced search and filtering
- [ ] Export data to Excel/PDF
- [ ] Email notification system
- [ ] SMS integration
- [ ] Advanced analytics dashboard
- [ ] Mobile app optimization
- [ ] Caching implementation (Redis)
- [ ] Rate limiting and throttling

## 🐛 Known Issues

- Python scripts require manual configuration
- Connection string needs to be updated manually
- Some endpoints may need additional validation

## 📝 API Versioning

Currently using v1. Future versions will be implemented as needed.

## 🔒 Security Considerations

- Store sensitive data (JWT secret, connection strings) in environment variables or Azure Key Vault
- Use HTTPS in production
- Implement rate limiting
- Add input validation and sanitization
- Use parameterized queries (already implemented with EF Core)
- Regular security audits

## 📞 Support & Contact

For questions or issues:
- Open an issue in the repository
- Contact the development team

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- ASP.NET Core team for the excellent framework
- Entity Framework Core team
- Supabase for PostgreSQL hosting
- All contributors to this project

---

**Note**: This is the backend API only. The frontend mobile application will be provided separately. Make sure to configure CORS settings if you're connecting from a web/mobile frontend.

## 📱 Frontend Integration

This API is designed to work with a mobile application frontend. When integrating:

1. Configure CORS in `Program.cs` if needed
2. Use the base URL provided by your hosting environment
3. Include JWT token in all authenticated requests
4. Handle token expiration and refresh
5. Implement proper error handling for API responses

Example API call from frontend:
```javascript
fetch('https://your-api-url/api/SinhVien', {
  method: 'GET',
  headers: {
    'Authorization': 'Bearer ' + token,
    'Content-Type': 'application/json'
  }
})
```
