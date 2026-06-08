# Secure Multi-User Authentication System

A production-ready, enterprise-grade authentication system with comprehensive security features, built with Node.js, Express.js, PostgreSQL, and Sequelize ORM.

## 🚀 Features

### Core Authentication
- ✅ User registration with email/WhatsApp verification
- ✅ JWT authentication (RS256 RSA)
- ✅ Email OTP verification
- ✅ WhatsApp OTP via Twilio
- ✅ Two-Factor Authentication (2FA) with backup codes
- ✅ Session management with refresh token rotation
- ✅ Account lockout protection (5 failed attempts → 30 min lock)

### Password Recovery & Reset
- ✅ Complete forgot password flow with email/WhatsApp OTP
- ✅ Recovery token (10 min expiry) for password reset
- ✅ Password history (prevent last 5 reuses)
- ✅ Password expiry policy (90 days, warn at 14 days)
- ✅ Strong password policy enforcement

### Post-Reset Security Verification
- ✅ Security Questions verification (3 questions, all must be correct)
- ✅ Post-Reset OTP verification (email/WhatsApp)
- ✅ Account relock if 3+ failed security question attempts
- ✅ Audit logging of all post-reset activities
- ✅ Full session creation only after all steps pass

### Security & Protection
- ✅ Rate limiting (login, OTP, API endpoints)
- ✅ CAPTCHA after 3 failed login attempts (hCaptcha)
- ✅ Geo-location tracking (country, city per login)
- ✅ Suspicious activity alerts (email alerts on new country login)
- ✅ Device fingerprinting (detect new devices)
- ✅ Helmet security headers
- ✅ CORS with environment-based whitelist
- ✅ Input validation & sanitization (express-validator)
- ✅ Soft delete (paranoid mode) on all models
- ✅ SQL injection prevention (Sequelize parameterized queries only)
- ✅ XSS protection

### User Features
- ✅ Profile management (view, update)
- ✅ Login history (paginated, with geo-location)
- ✅ Audit logs (all account activities)
- ✅ GDPR data export (all user data as JSON)
- ✅ Account deletion (soft delete)

### Infrastructure & Operations
- ✅ Winston structured logging (error, warn, info, debug)
- ✅ Centralized error handling (AppError class)
- ✅ Async error wrapper (asyncHandler utility)
- ✅ Service layer architecture
- ✅ Repository pattern for data access
- ✅ Swagger/OpenAPI 3.0 documentation
- ✅ Docker support (Dockerfile + docker-compose.yml)
- ✅ Database seeding (3 test users)
- ✅ Postman collection with all endpoints
- ✅ Environment-based configuration (joi validation)

## 📋 API Endpoints

### Authentication
```
POST   /api/auth/register
POST   /api/auth/verify-email
POST   /api/auth/resend-email-otp
POST   /api/auth/verify-whatsapp
POST   /api/auth/login
POST   /api/auth/verify-2fa
POST   /api/auth/forget-password
POST   /api/auth/send-recovery-otp
POST   /api/auth/verify-recovery-otp
POST   /api/auth/reset-password
POST   /api/auth/verify-security-questions
POST   /api/auth/verify-post-reset-otp
POST   /api/auth/resend-post-reset-otp
POST   /api/auth/refresh-token
POST   /api/auth/logout
POST   /api/auth/logout-all
```

### User Management
```
GET    /api/user/profile
PUT    /api/user/profile
GET    /api/user/login-history
GET    /api/user/audit-logs
POST   /api/user/export-data
DELETE /api/user/delete-account
```

## 📦 Installation

### Prerequisites
- Node.js v18+
- PostgreSQL 12+
- npm or yarn

### Local Setup

1. **Clone and install dependencies**
```bash
cd "User Authentication System"
npm install
```

2. **Configure environment variables**
```bash
cp .env.example .env
# Edit .env with your values (see .env.example for detailed documentation)
```

3. **Generate RSA keys for JWT**
```bash
# Generate RSA private key
openssl genrsa -out private.pem 2048

# Generate public key from private key
openssl rsa -in private.pem -pubout -out public.pem

# Copy the keys to .env (convert newlines to \n)
cat private.pem | tr '\n' '~' | sed 's/~/\\n/g'
```

4. **Database setup**
```bash
# Create database
createdb auth_system

# Run migrations and seeds
npm run db:init
```

5. **Start development server**
```bash
npm run dev
```

Server runs on `http://localhost:3000`
Swagger docs available at `http://localhost:3000/api/docs`

## 🐳 Docker Setup

```bash
# Using docker-compose
docker-compose up -d

# Containers:
# - auth-app (Node.js server on port 3000)
# - postgres (PostgreSQL on port 5432)
# - pgadmin (PgAdmin on port 5050)
```

## 🔑 Key Environment Variables

```
# JWT (RS256 RSA Keys)
JWT_PRIVATE_KEY=<your-private-key>
JWT_PUBLIC_KEY=<your-public-key>
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=auth_system
DB_USER=postgres
DB_PASSWORD=<strong-password>

# Security
BCRYPT_SALT_ROUNDS=12
PASSWORD_EXPIRY_DAYS=90
PASSWORD_HISTORY_LIMIT=5

# Email (Nodemailer)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=<app-specific-password>

# Twilio (WhatsApp)
TWILIO_ACCOUNT_SID=<your-sid>
TWILIO_AUTH_TOKEN=<your-token>
TWILIO_PHONE_NUMBER=+1234567890

# CAPTCHA (hCaptcha)
HCAPTCHA_SECRET_KEY=<your-secret>
HCAPTCHA_SITE_KEY=<your-site-key>

# CORS
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

## 🗄️ Database Schema

### Core Tables
- **Users**: User accounts with authentication info
- **SecurityQuestions**: 3 security questions per user (post-reset verification)
- **PasswordHistory**: Last 5 password hashes
- **PasswordResetOtps**: Recovery OTP records
- **Otps**: Verification OTPs (email, WhatsApp, 2FA)

### Sessions & Activity
- **UserSessions**: Active sessions with refresh tokens
- **LoginHistory**: All login attempts with geo-location
- **AuditLogs**: Complete audit trail of user activities
- **TrustedDevices**: Devices to skip 2FA
- **BackupCodes**: 2FA backup codes (10 per user)

## 🔐 Security Implementation

### Password Security
- bcrypt with saltRounds: 12
- Strong password policy (uppercase, lowercase, numbers, special chars)
- Password history (prevent reuse of last 5 passwords)
- Password expiry (90 days, warn at 14 days)
- Passwords hashed before storing in database

### Token Security
- JWT RS256 (asymmetric, RSA keys)
- Access token: 15 minutes
- Refresh token: 7 days with rotation
- Refresh token rotation on each use (old token invalidated)
- All refresh tokens stored as bcrypt hashes

### OTP Security
- 6-digit OTPs
- All OTPs bcrypt hashed before storage
- Expiry: 5-10 minutes
- Max 5 verification attempts per OTP
- Max 3 resend requests per hour

### Account Protection
- Account lockout: 5 failed attempts → 30 min lock
- Rate limiting on login, OTP, API endpoints
- CAPTCHA required after 3 failed logins
- Suspicious activity alerts (email on new country login)
- Device fingerprinting to detect new devices
- Geo-location tracking on all logins

### Input Protection
- express-validator for all inputs
- SQL injection prevention (Sequelize parameterized queries)
- XSS protection via input sanitization
- Helmet security headers
- CORS with whitelist

## 📊 Complete Forgot Password & Post-Reset Flow

### Phase 1: Recovery (Forgot Password)

1. **Identify User** → `POST /api/auth/forgot-password`
2. **Choose Channel** → `POST /api/auth/send-recovery-otp` (email/WhatsApp)
3. **Verify OTP** → `POST /api/auth/verify-recovery-otp` (returns recovery token, 10 min)
4. **Reset Password** → `POST /api/auth/reset-password` (with recovery token)
   - All sessions invalidated
   - Confirmation email sent

### Phase 2: Post-Reset Verification (New Login After Password Reset)

5. **Login with New Password** → `POST /api/auth/login`
   - System detects post-reset login
   - No tokens issued yet
   - Returns tempToken + 3 security questions

6. **Answer Security Questions** → `POST /api/auth/verify-security-questions` (with tempToken)
   - All 3 answers must be correct
   - If 3+ wrong attempts → 30 min account lock
   - Returns new tempToken with sqVerified: true
   - OTP sent to all verified channels

7. **Verify Post-Reset OTP** → `POST /api/auth/verify-post-reset-otp` (with sqVerified tempToken)
   - Max 5 OTP attempts
   - If valid → access token + refresh token issued
   - Full session created
   - Login complete ✓

## 📝 Example Workflow

```javascript
// 1. Register
POST /api/auth/register
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!",
  "securityQuestions": [
    { "question": "Pet name?", "answer": "Fluffy" },
    { "question": "Birth city?", "answer": "NewYork" },
    { "question": "Mother maiden?", "answer": "Smith" }
  ]
}

// 2. Verify Email OTP
POST /api/auth/verify-email
{ "otpId": "uuid", "code": "123456" }

// 3. Login
POST /api/auth/login
{ "email": "john@example.com", "password": "SecurePass123!" }

// 4. Verify 2FA OTP
POST /api/auth/verify-2fa
{ "otpId": "uuid", "code": "123456" }

// 5. Use API with access token
GET /api/user/profile
Authorization: Bearer <access_token>

// 6. Refresh token
POST /api/auth/refresh-token
{ "refreshToken": "<refresh_token>" }
```

## 📚 API Documentation

Full Swagger OpenAPI 3.0 documentation available at:
```
GET /api/docs
```

## 🧪 Testing

Import Postman collection:
- File: `postman_collection.json`
- Contains all endpoints with example requests/responses
- Includes auth flow examples
- Pre-configured environment variables

## 🛠️ Development

### Project Structure
```
src/
├── config/           (environment, database, logger)
├── controllers/      (request handlers)
├── middleware/       (auth, error, validation, rate limits)
├── models/          (Sequelize models)
├── repositories/    (data access layer)
├── routes/          (API routes)
├── services/        (business logic)
├── utils/           (helpers: JWT, password, errors)
├── validators/      (input validation rules)
├── email-templates/ (Handlebars templates)
├── migrations/      (database migrations)
├── seeders/         (test data)
├── swagger.js       (OpenAPI config)
├── app.js           (Express app setup)
└── server.js        (server entry point)
```

### Service Layer Pattern
- Controllers are thin, call services
- Services contain all business logic
- Repositories handle all database queries
- Clear separation of concerns
- Easy to test and maintain

### Error Handling
- Custom `AppError` class
- Global error handler middleware
- Async error wrapper (`asyncHandler`)
- Structured error logging
- User-friendly error messages

### Logging
- Winston structured logging
- Log levels: error, warn, info, debug
- Separate files for error/combined logs
- Request/response logging
- Audit logging for security events

## 🔄 Deployment

### Heroku
```bash
# Create Heroku app
heroku create your-app-name

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set JWT_PRIVATE_KEY=<your-key>
# ... set other variables

# Deploy
git push heroku main
```

### AWS/DigitalOcean
- Use Dockerfile for containerization
- Deploy with Docker Compose
- Set environment variables in deployment
- Configure PostgreSQL RDS
- Setup SMTP/Twilio credentials

## 📞 Support

### Issues & Debugging
1. Check logs in `logs/` directory
2. Review Swagger docs at `/api/docs`
3. Check .env configuration
4. Verify database connection
5. Check Twilio/email service credentials

### Common Issues

**"Database connection failed"**
- Verify PostgreSQL is running
- Check DB_HOST, DB_PORT, DB_USER, DB_PASSWORD
- Ensure database exists: `createdb auth_system`

**"JWT verification failed"**
- Verify JWT_PRIVATE_KEY and JWT_PUBLIC_KEY are set correctly
- Check RSA key format (use `\n` for newlines in .env)

**"Email not sending"**
- Verify SMTP credentials
- For Gmail, use app-specific password (not regular password)
- Check firewall allows outbound SMTP (port 587)

**"OTP not received"**
- Verify Twilio credentials
- Check phone number format (E.164)
- Verify Twilio has WhatsApp enabled

## 📄 License

MIT License - see LICENSE file for details

## 🙏 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open Pull Request

---

**Built with ❤️ for secure authentication**
