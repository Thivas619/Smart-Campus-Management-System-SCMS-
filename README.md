[README.md](https://github.com/user-attachments/files/26939774/README.md)
# Smart Campus Management System (SCMS)
**Cardiff Metropolitan University — Java Spring Boot Prototype**

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Spring Boot 3.2.5 |
| Language | Java 17 |
| Database | H2 In-Memory |
| Security | Spring Security (HTTP Basic, Role-based) |
| Testing | JUnit 5 + Spring Boot Test |
| Build | Maven |

---

## Design Patterns Used

| Category | Pattern | Where |
|----------|---------|-------|
| **Creational** | Factory Method | `RoomFactory` — creates pre-configured rooms by type |
| **Structural** | Facade | `CampusFacade` — unified interface over all services |
| **Behavioural** | Observer | `CampusEventPublisher` + `NotificationObserver` — auto-notify on events |

---

## Project Structure

```
src/main/java/com/cardiffmet/scms/
├── ScmsApplication.java          # Entry point
├── config/
│   └── DataSeeder.java           # Pre-populates H2 with demo data
├── controller/
│   ├── RoomController.java
│   ├── BookingController.java
│   ├── MaintenanceController.java
│   ├── NotificationController.java
│   └── UserController.java       # Also contains AdminController, AuthController
├── dto/
│   └── Requests.java             # All request DTOs (inner classes)
├── exception/
│   ├── GlobalExceptionHandler.java   # @RestControllerAdvice
│   ├── BookingConflictException.java
│   ├── DuplicateDataException.java
│   ├── InvalidBookingException.java
│   ├── InvalidMaintenanceStateException.java
│   ├── ResourceNotFoundException.java
│   └── UnauthorizedActionException.java
├── facade/
│   └── CampusFacade.java         # STRUCTURAL: Facade pattern
├── factory/
│   └── RoomFactory.java          # CREATIONAL: Factory pattern
├── model/
│   ├── User.java
│   ├── Room.java
│   ├── Booking.java
│   ├── MaintenanceRequest.java
│   └── Notification.java
├── observer/
│   ├── NotificationObserver.java # BEHAVIOURAL: Observer interface
│   └── CampusEventPublisher.java # BEHAVIOURAL: Subject / publisher
├── repository/
│   ├── UserRepository.java
│   ├── RoomRepository.java
│   ├── BookingRepository.java
│   ├── MaintenanceRepository.java
│   └── NotificationRepository.java
├── security/
│   ├── SecurityConfig.java       # Spring Security configuration
│   └── AuthHelper.java           # Resolves current principal to User entity
└── service/
    ├── UserService.java
    ├── RoomService.java
    ├── BookingService.java
    ├── MaintenanceService.java
    └── NotificationService.java  # Also implements NotificationObserver
```

---

## Running the Application

### Prerequisites
- Java 17+
- Maven 3.8+

### Start
```bash
cd scms
mvn spring-boot:run
```

The app starts on **http://localhost:8080**. H2 console available at **http://localhost:8080/h2-console** (JDBC URL: `jdbc:h2:mem:scmsdb`).

### Run Tests
```bash
mvn test
```

> **Note:** Test #15 (`booking_onInactiveRoom_intentionalFailureDemo`) is designed to **fail** intentionally to demonstrate that the inactive-room guard is working. All other 15 tests should pass.

---

## Default Credentials (seeded on startup)

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@cardiffmet.ac.uk | admin123 |
| Staff | staff@cardiffmet.ac.uk | staff123 |
| Student | student@cardiffmet.ac.uk | student123 |

Authentication uses **HTTP Basic Auth** on every request.

---

## API Endpoints

### Auth
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/auth/me` | All | Get current user info |

### Rooms
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/rooms` | All | List all active rooms (optional `?minCapacity=30`) |
| GET | `/api/rooms/{id}` | All | Get room by ID |
| POST | `/api/rooms` | Admin | Add a new room |
| PUT | `/api/rooms/{id}` | Admin | Update room details |
| DELETE | `/api/rooms/{id}` | Admin | Deactivate a room |

### Bookings
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/bookings` | All | Create a booking |
| GET | `/api/bookings/me` | All | My bookings |
| GET | `/api/bookings` | Admin | All bookings |
| DELETE | `/api/bookings/{id}` | Owner/Admin | Cancel booking |

### Maintenance
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/maintenance` | All | Submit maintenance request |
| GET | `/api/maintenance` | Admin | All requests |
| GET | `/api/maintenance/me` | All | My submitted requests |
| PUT | `/api/maintenance/{id}/assign` | Admin | Assign to staff |
| PUT | `/api/maintenance/{id}/status` | Assignee/Admin | Update status |

### Notifications
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/notifications` | All | My notifications |
| GET | `/api/notifications/unread` | All | Unread only |
| PUT | `/api/notifications/{id}/read` | All | Mark as read |
| PUT | `/api/notifications/read-all` | All | Mark all as read |

### Users (Admin only)
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/users` | Admin | All users |
| POST | `/api/users` | Admin | Register user |
| DELETE | `/api/users/{id}` | Admin | Deactivate user |

### Admin Dashboard
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/admin/dashboard` | Admin | Analytics summary |

---

## Example Requests (curl)

### Create a booking
```bash
curl -X POST http://localhost:8080/api/bookings \
  -u staff@cardiffmet.ac.uk:staff123 \
  -H "Content-Type: application/json" \
  -d '{
    "roomId": 1,
    "startTime": "2025-06-01T10:00:00",
    "endTime": "2025-06-01T12:00:00",
    "purpose": "Lecture"
  }'
```

### Submit a maintenance request
```bash
curl -X POST http://localhost:8080/api/maintenance \
  -u student@cardiffmet.ac.uk:student123 \
  -H "Content-Type: application/json" \
  -d '{
    "roomId": 1,
    "description": "Projector not working",
    "urgency": "HIGH"
  }'
```

### Get admin dashboard
```bash
curl http://localhost:8080/api/admin/dashboard \
  -u admin@cardiffmet.ac.uk:admin123
```

---

## Exception Handling

All exceptions are caught by `GlobalExceptionHandler` and returned as structured JSON:

```json
{
  "status": 409,
  "error": "Conflict",
  "message": "Room 'TEST-101' is already booked between 2025-06-01T10:00 and 2025-06-01T12:00.",
  "timestamp": "2025-05-01T14:30:00"
}
```

| Exception | HTTP Status |
|-----------|-------------|
| `ResourceNotFoundException` | 404 |
| `BookingConflictException` | 409 |
| `DuplicateDataException` | 409 |
| `InvalidBookingException` | 400 |
| `InvalidMaintenanceStateException` | 400 |
| `UnauthorizedActionException` | 403 |
| Bean Validation failures | 400 |
| All other exceptions | 500 |
