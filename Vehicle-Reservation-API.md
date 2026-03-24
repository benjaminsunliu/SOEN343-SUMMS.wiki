# Vehicle Reservation API

## 1. Create a Vehicle Reservation
**Method:** `POST`  
**Endpoint:** `/api/vehicles/{vehicleId}/reserve`

### Path Parameters
- `vehicleId` – ID of the vehicle to reserve  

### Request Body Example
```json
{
  "city": "Montreal",
  "startLocation": { "latitude": 45.5017, "longitude": -73.5673 },
  "endLocation": { "latitude": 45.5088, "longitude": -73.554 },
  "startDate": "2026-03-24T10:00:00",
  "endDate": "2026-03-24T12:00:00"
}
```

### Response Body Example
```json
{
  "reservationId": 1,
  "userId": 101,
  "vehicleId": 1,
  "city": "Montreal",
  "startLocation": { "latitude": 45.5017, "longitude": -73.5673 },
  "endLocation": { "latitude": 45.5088, "longitude": -73.554 },
  "startDate": "2026-03-24T10:00:00",
  "endDate": "2026-03-24T12:00:00",
  "status": "CONFIRMED"
}
```

## 2. Cancel a Vehicle Reservation
**Method:** `POST`  
**Endpoint:** `/api/vehicle-reservations/{reservationId}/cancel`

### Path Parameters
- `reservationId` – ID of the reservation to cancel
### Response Body Example
```json
{
  "reservationId": 1,
  "userId": 101,
  "vehicleId": 1,
  "city": "Montreal",
  "startLocation": { "latitude": 45.5017, "longitude": -73.5673 },
  "endLocation": { "latitude": 45.5088, "longitude": -73.554 },
  "startDate": "2026-03-24T10:00:00",
  "endDate": "2026-03-24T12:00:00",
  "status": "CANCELLED"
}
```

## 3. Get Current User Vehicle Reservations
**Method:** `GET`  
**Endpoint:** ` /api/users/me/vehicle-reservations`

### Response Body Example
```json
[
  {
    "reservationId": 1,
    "userId": 101,
    "vehicleId": 1,
    "city": "Montreal",
    "startLocation": { "latitude": 45.5017, "longitude": -73.5673 },
    "endLocation": { "latitude": 45.5088, "longitude": -73.554 },
    "startDate": "2026-03-24T10:00:00",
    "endDate": "2026-03-24T12:00:00",
    "status": "CONFIRMED"
  },
  {
    "reservationId": 2,
    "userId": 101,
    "vehicleId": 2,
    "city": "Montreal",
    "startLocation": { "latitude": 45.5010, "longitude": -73.5600 },
    "endLocation": { "latitude": 45.5060, "longitude": -73.5500 },
    "startDate": "2026-03-25T09:00:00",
    "endDate": "2026-03-25T11:00:00",
    "status": "CONFIRMED"
  }
]
```

## 4. Get Vehicle Reservation by ID
**Method:** `GET`  
**Endpoint:** ` /api/vehicle-reservations/{reservationId}`
### Path Parameters
- `reservationId` – ID of the reservation
### Response Body Example
```json
{
  "reservationId": 1,
  "userId": 101,
  "vehicleId": 1,
  "city": "Montreal",
  "startLocation": { "latitude": 45.5017, "longitude": -73.5673 },
  "endLocation": { "latitude": 45.5088, "longitude": -73.554 },
  "startDate": "2026-03-24T10:00:00",
  "endDate": "2026-03-24T12:00:00",
  "status": "CONFIRMED"
}
```
