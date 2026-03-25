We will list our backend endpoints here with example requests.

# User Management
### Example Requests
**Register**
POST `/api/auth/register`, with example body:

```
{
  "name": "Ben",
  "email": "ben@test.com",
  "password": "test"
}
```

**Login**
POST `/api/auth/login`, with example body:

```
{
  "email": "ben@test.com",
  "password": "test"
}
```

# Vehicle Management
**Create a Bicycle**
POST `/api/vehicles/bicycles`

Creates a new bicycle in the system.
Example request body:
```
{
  "location": { "latitude": 45.4956, "longitude": -73.5734 },
  "providerId": 1,
  "costPerMinute": 0.15
}
```
---

**Create a Scooter**
POST `/api/vehicles/scooters`

Creates a new scooter in the system.
Example request body:
{
```
"location": { "latitude": 45.5017, "longitude": -73.5673 },
"providerId": 2,
"costPerMinute": 0.20,
"maxRange": 50.0
}
```
---

**Create a Car**
POST `/api/vehicles/cars`

Creates a new car in the system.
Example request body:
```
{
"location": { "latitude": 45.5088, "longitude": -73.5550 },
"providerId": 3,
"costPerMinute": 0.50,
"licensePlate": "ABC345XY",
"seatingCapacity": 5
}
```
---

**Get Vehicle by ID**
GET `/api/vehicles/{vehicleId}`

Retrieves a specific vehicle by its ID.
No request body

---

**Get All Vehicles**
GET `/api/vehicles`

Retrieves all vehicles in the system.
No request body

---

**Get Vehicles by Status**
GET `/api/vehicles/status/{status}`

Retrieves all vehicles with a specific status (AVAILABLE, IN_USE, MAINTENANCE, OUT_OF_SERVICE).
No request body

---

**Get Vehicles by Provider**
GET `/api/vehicles/provider/{providerId}`

Retrieves all vehicles owned by a specific provider.
No request body

---

**Update Vehicle Status**
PATCH `/api/vehicles/{vehicleId}/status?status={status}`

Updates the status of a specific vehicle.
No request body

---

**Update Vehicle Location**
PATCH `/api/vehicles/{vehicleId}/location`

Updates the location of a specific vehicle.
Example request body:
```
{
"latitude": 45.5200,
"longitude": -73.5400
}
```

---

**Delete Vehicle**
DELETE `/api/vehicles/{vehicleId}`

Deletes a specific vehicle from the system.
No request body

---

# Vehicle Reservation API
## 1. Create Reservation

- **Method:** `POST`
- **Path:** `/api/vehicles/{vehicleId}/reservations`
- **Description:** Creates a reservation for a specific vehicle for the authenticated user.

### Example Request

```http
POST /api/vehicles/12/reservations HTTP/1.1
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

```json
{
  "startLocation": {
    "latitude": 45.5017,
    "longitude": -73.5673
  },
  "endLocation": {
    "latitude": 45.5088,
    "longitude": -73.5617
  },
  "city": "Montreal",
  "startDate": "2026-03-25T09:00:00",
  "endDate": "2026-03-25T10:30:00"
}
```

### Example Response (`201 Created`)

```http
HTTP/1.1 201 Created
Location: /api/reservations/101
Content-Type: application/json
```

```json
{
  "reservationId": 101,
  "userId": 5,
  "vehicleId": 12,
  "city": "Montreal",
  "status": "CONFIRMED",
  "startLocation": {
    "latitude": 45.5017,
    "longitude": -73.5673
  },
  "endLocation": {
    "latitude": 45.5088,
    "longitude": -73.5617
  }
}
```

---

## 2. Get Current User Reservations

- **Method:** `GET`
- **Path:** `/api/reservations`
- **Description:** Returns all reservations for the authenticated user.

### Example Request

```http
GET /api/reservations HTTP/1.1
Authorization: Bearer <your-jwt-token>
```

### Example Response (`200 OK`)

```json
[
  {
    "reservationId": 101,
    "userId": 5,
    "vehicleId": 12,
    "city": "Montreal",
    "status": "CONFIRMED",
    "startLocation": {
      "latitude": 45.5017,
      "longitude": -73.5673
    },
    "endLocation": {
      "latitude": 45.5088,
      "longitude": -73.5617
    }
  },
  {
    "reservationId": 102,
    "userId": 5,
    "vehicleId": 19,
    "city": "Montreal",
    "status": "CANCELLED",
    "startLocation": {
      "latitude": 45.5001,
      "longitude": -73.5705
    },
    "endLocation": {
      "latitude": 45.5033,
      "longitude": -73.5552
    }
  }
]
```

---

## 3. Get Reservation By ID

- **Method:** `GET`
- **Path:** `/api/reservations/{reservationId}`
- **Description:** Returns one reservation if it belongs to the authenticated user.

### Example Request

```http
GET /api/reservations/101 HTTP/1.1
Authorization: Bearer <your-jwt-token>
```

### Example Response (`200 OK`)

```json
{
  "reservationId": 101,
  "userId": 5,
  "vehicleId": 12,
  "city": "Montreal",
  "status": "CONFIRMED",
  "startLocation": {
    "latitude": 45.5017,
    "longitude": -73.5673
  },
  "endLocation": {
    "latitude": 45.5088,
    "longitude": -73.5617
  }
}
```

---

## 4. Cancel Reservation

- **Method:** `DELETE`
- **Path:** `/api/reservations/{reservationId}`
- **Description:** Cancels a reservation if it belongs to the authenticated user.

### Example Request

```http
DELETE /api/reservations/101 HTTP/1.1
Authorization: Bearer <your-jwt-token>
```

### Example Response (`204 No Content`)

```http
HTTP/1.1 204 No Content
```

---

## Common Error Cases

### Example Validation Error (`400 Bad Request`)

```json
{
  "message": "Start location is required"
}
```

### Example Unauthorized (`401 Unauthorized`)

```json
{
  "message": "Authentication required"
}
```

### Example Forbidden (`403 Forbidden`)

```json
{
  "message": "You do not have access to this reservation"
}
```

### Example Not Found (`404 Not Found`)

```json
{
  "message": "Reservation not found"
}
```

### Example Conflict (`409 Conflict`)

```json
{
  "message": "Vehicle already reserved in this period"
}
```

# Rental Lifecycle
