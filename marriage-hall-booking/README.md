# Marriage Hall Booking Management System (Mini Project 7)

Spring Boot 3 REST API + Bootstrap 5 / Vanilla JS frontend, H2 database, Spring Data JPA.

## Layers
| Layer | Package / File |
|-------|----------------|
| 4 - Database (H2) | table `MarriageHallBookings` (see `docs/schema.sql`) |
| 3 - Persistence | `entity.MarriageHallBooking`, `repository.MarriageHallRepository` |
| 2 - Business logic | `service.MarriageHallService`, `service.MarriageHallServiceImpl` |
| 1 - Presentation | `controller.MarriageHallController`, `static/index.html`, `static/js/app.js` |

## Run (Eclipse)
1. Install JDK 17+. No database installation needed (H2 is embedded).
2. (Optional) H2 console: http://localhost:8080/h2-console -> JDBC URL `jdbc:h2:file:./data/hallbookingdb`, user `sa`, empty password.
3. Eclipse: File > Import > Maven > Existing Maven Projects > select this folder > Finish.
4. Right click project > Maven > Update Project (Alt+F5), tick "Force Update".
5. Right click `MarriageHallBookingApplication.java` > Run As > Java Application.
6. Open http://localhost:8080

## Endpoints
| Operation | Method | Path | Status |
|-----------|--------|------|--------|
| HallBookAdd | POST | /api/v1/hall-bookings | 201 |
| HallBookDisplay | GET | /api/v1/hall-bookings | 200 |
| HallBookGetId | GET | /api/v1/hall-bookings/{id} | 200 |
| HallBookUpdate | PUT | /api/v1/hall-bookings/{id} | 200 |
| HallBookCancel | DELETE | /api/v1/hall-bookings/{id} | 204 |
| Rep: Dates | GET | /api/v1/hall-bookings/reports/dates?start=&end= | 200 |
| Rep: Capacity | GET | /api/v1/hall-bookings/reports/capacity?minCapacity= | 200 |
| Rep: Status | GET | /api/v1/hall-bookings/reports/status?status= | 200 |

Errors: 400 (validation), 404 (not found), 409 (double booking) with JSON `{timestamp,status,error,message,errors}`.

## Sample POST body
```json
{
  "customerName": "Ravi Kumar",
  "hallName": "Grand Royal Hall",
  "eventDate": "2027-02-14",
  "hallCapacity": 300,
  "rentAmount": 150000.00,
  "bookingStatus": "CONFIRMED"
}
```

## Troubleshooting: "Failed to fetch"
That message means the browser could not reach the Spring Boot server. Check:
1. The app is running (Eclipse console shows `Started MarriageHallBookingApplication`) and no other program is using port 8080.
2. Open the UI at **http://localhost:8080** (not by double-clicking index.html). The frontend also works from file:// because CORS is enabled and the JS falls back to http://localhost:8080.

## API guide & Postman
- In the app, open the **API guide** tab (http://localhost:8080/#api) - every endpoint has a live "Send request" button.
- Import `postman/Marriage_Hall_Booking_API.postman_collection.json` into Postman (Import > File). Variable `baseUrl` = http://localhost:8080.
  Run the collection with the Collection Runner: CRUD -> Reports -> Negative tests -> Cleanup (each request has tests).
