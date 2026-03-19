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
# Rental Lifecycle