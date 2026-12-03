# school-app

Student management system in Go (Pemrograman Web, Sessions 11–13):
relational CRUD with JOIN and FOREIGN KEY, login with bcrypt and sessions,
admin/staff roles, user management, a JSON API, CSRF protection,
login rate limiting, idle session expiry, security headers, body-size limit
and server timeouts.

## Run

1. Start MySQL (XAMPP) and run `setup.sql` in phpMyAdmin.
2. `go mod tidy`
3. `go run ./cmd/seedadmin` (once — creates admin / admin123)
4. `go run .` and open http://localhost:8080

## API

| Request | Who |
|---|---|
| POST /api/login | public |
| GET /api/me, /api/majors, /api/students, /api/students/{id} | logged in |
| POST /api/students, PUT /api/students/{id} | logged in + X-CSRF-Token |
| DELETE /api/students/{id} | admin + X-CSRF-Token |
