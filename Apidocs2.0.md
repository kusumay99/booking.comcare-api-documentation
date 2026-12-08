# BookingCare API reference

Base URL for local development is `http://localhost:5000`. The server uses `PORT` when configured. All paths below are relative to the server origin.

## Authentication and request format

- Send `Authorization: Bearer <token>` for endpoints marked with a role or **Bearer**. **Public** means the route has no bearer middleware. Role and ownership checks vary by endpoint.
- Users and providers sign in with `POST /api/auth/login`. Admins request an OTP with `POST /api/admin/login` and exchange it for an `accessToken` with `POST /api/admin/verify-otp`. Login tokens expire after one day.
- Send JSON with `Content-Type: application/json` for standard request bodies. Use `multipart/form-data` for file uploads and let your HTTP client supply the multipart boundary.
- Fields marked (required) must be supplied. When an endpoint accepts alternatives, its request section describes which fields to send.
- Numeric IDs such as `bookingId` and `chatId` are distinct from MongoDB ObjectIds. Push notification user IDs, admin deletion-request IDs, web notification IDs, and Quick Chat message IDs are MongoDB ObjectIds.
- The response examples use fictional records. Nested records may contain additional fields. A JSON error table lists the status and response body, with dependency error text shown as an example. Malformed JSON and upload errors handled by Express can return HTML before the endpoint runs.

For Bearer endpoints, a JWT that lacks a role can return HTTP `401` with `{"success":false,"message":"Invalid token payload"}`. A token that lacks its role-specific ID can return HTTP `401` with `Invalid token: userId missing`, `Invalid token: providerId missing`, or `Invalid token: adminId missing` in the same response shape.

**Care types** `Domiciliary Care`, `Respite Care`, `Dementia Care`, `Post-Hospital Care`, `Elderly Care`, `Palliative Care`, `Disability Care`, `Companionship Care`, `Live-in Care`, `Night Care`, `Child Care`, `Nursing Home Care/ Care Home Stay`, `Nursing Care`, `Hospital Stay Companion`, `others`

## Server and API tooling

| Method and path | Access | Request body | Success | Failure |
| --- | --- | --- | --- | --- |
| `GET /` | Public | None | `200` text `Backend is running` | No application error response defined |
| `GET /health` | Public | None | `200` text `OK` | No application error response defined |
| `GET /api-docs` | Public | None | Redirects to `/api-docs/` when the trailing slash is omitted. `200` HTML renders the Swagger UI. | No application error response defined |
| `GET /api-docs.json` | Public | None | `200` OpenAPI 3.1 JSON with `openapi`, `info`, `paths`, and `components`. | No application error response defined |

These endpoints take no path or query parameters. The health endpoint reports that the HTTP server responded.

## Example requests

Sign in and copy the response's `token` into `$TOKEN` in a shell. The examples use curl with Bash-style quoting.

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"your-password"}'

curl 'http://localhost:5000/api/chat?page=1&limit=30' \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:5000/api/chat/42/messages \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"text":"Is this appointment still available?","clientMessageId":"message-001"}'
```

Use a chat ID from the signed-in account's inbox in place of `42`. To update a user profile with a photo, send multipart form data.

```bash
curl -X PUT http://localhost:5000/api/user/profile \
  -H "Authorization: Bearer $TOKEN" \
  -F 'bio=Prefers morning visits' \
  -F 'languagesPreferred=["English"]' \
  -F 'photo=@profile.jpg'
```

## Endpoints

- [Provider profiles and discovery](#provider-profiles-and-discovery)
- [Authentication and account lifecycle](#authentication-and-account-lifecycle)
- [Bookings](#bookings)
- [Reviews](#reviews)
- [Administration](#administration)
- [User profiles](#user-profiles)
- [Shared reference data](#shared-reference-data)
- [Quick Chat](#quick-chat)
- [Care posts](#care-posts)
- [BookingCare assistant and support](#bookingcare-assistant-and-support)
- [Push notifications](#push-notifications)
- [Web notifications](#web-notifications)

### Provider profiles and discovery

- [`POST /api/provider/create`](#post-apiprovidercreate)
- [`GET /api/provider/providers`](#get-apiproviderproviders)
- [`POST /api/provider/profile/providerid`](#post-apiproviderprofileproviderid)
- [`PUT /api/provider/profile`](#put-apiproviderprofile)
- [`DELETE /api/provider/profile`](#delete-apiproviderprofile)
- [`POST /api/provider/search`](#post-apiprovidersearch)

#### POST /api/provider/create

Complete an existing provider record. Multipart accepts the same JSON fields and `avatar` (one file), `pictures` (up to 5 files). Send `typeOfCare`, `services`, `pricing`, `availability`, `credentials` as JSON-encoded text in multipart requests. Supply both coordinates or a location the server can geocode from the postal code, address, or city. If supplied, country must be UK.

**Access** · Bearer

**Request body**

- `providerId` (required) integer
- `latitude` number
- `longitude` number
- `postalCode` string
- `address` string
- `city` string
- `name` string
- `phone` string
- `state` string
- `country` string
- `serviceRadiusKm` number
- `typeOfCare` array of care type (see list above)
- `services` array of string
- `pricing` object (`hourly` number, `daily` number, `monthly` number)
- `availability` object
- `credentials` array of string

```json
{
  "providerId": 12,
  "name": "Example Care",
  "latitude": 51.501,
  "longitude": -0.141,
  "country": "UK",
  "typeOfCare": [
    "Domiciliary Care"
  ],
  "pricing": {
    "hourly": 25
  },
  "availability": {
    "monday": "9AM-6PM"
  }
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Provider profile created successfully",
  "provider": {
    "providerId": 12,
    "name": "Example Care",
    "typeOfCare": [
      "Domiciliary Care"
    ],
    "city": "London"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"providerId is required"}` |
| `400` | `{"success":false,"message":"typeOfCare must be an array"}` |
| `400` | `{"success":false,"message":"Invalid care types: Unsupported care"}` |
| `400` | `{"success":false,"message":"Only UK is allowed in country field"}` |
| `400` | `{"success":false,"message":"services must be an array (example: [\"Bathing\",\"Feeding\"])"}` |
| `400` | `{"success":false,"message":"credentials must be an array (example: [\"CPR\",\"Nursing\"])"}` |
| `400` | `{"success":false,"message":"pricing must be an object (example: {\"hourly\":300})"}` |
| `400` | `{"success":false,"message":"availability must be an object (example: {\"monday\":\"9AM-6PM\"})"}` |
| `400` | `{"success":false,"message":"Unable to detect coordinates. Provide latitude/longitude OR postCode/address/city"}` |
| `400` | `{"success":false,"message":"latitude and longitude must be valid numbers"}` |
| `400` | `{"success":false,"message":"Invalid latitude/longitude range"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `404` | `{"success":false,"message":"Provider not found with this providerId"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/provider/providers

**Access** · Public

**Path and query parameters**

- `typeOfCare` care type (see list above) (query)
- `page` integer (query), default `1`
- `limit` integer (query), default `10`
- `search` string (query)

**Example URL** · `/api/provider/providers?page=1&limit=10`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Providers fetched successfully",
  "totalProviders": 0,
  "currentPage": 1,
  "totalPages": 0,
  "providers": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/provider/profile/providerid

Retrieve a provider profile by numeric ID.

**Access** · Bearer

**Request body**

- `providerId` (required) integer

```json
{
  "providerId": 12
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "provider": {
    "providerId": 12,
    "name": "Example Care",
    "typeOfCare": [
      "Domiciliary Care"
    ],
    "city": "London"
  },
  "reviewsSummary": {
    "averageRating": 0,
    "totalReviews": 0,
    "ratingDistribution": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 0
    },
    "recentReviews": []
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"providerId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `404` | `{"success":false,"message":"Provider profile not found with this providerId"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### PUT /api/provider/profile

Multipart accepts the same JSON fields and `avatar` (one file), `pictures` (up to 5 files). Send `typeOfCare`, `services`, `pricing`, `availability`, `credentials` as JSON-encoded text in multipart requests. The country field accepts UK. This endpoint updates an existing provider record.

**Access** · Bearer

**Request body**

- `providerId` (required) integer
- `latitude` number
- `longitude` number
- `postalCode` string
- `address` string
- `city` string
- `name` string
- `phone` string
- `state` string
- `country` string
- `serviceRadiusKm` number
- `typeOfCare` array of care type (see list above)
- `services` array of string
- `pricing` object (`hourly` number, `daily` number, `monthly` number)
- `availability` object
- `credentials` array of string

```json
{
  "providerId": 12,
  "pricing": {
    "hourly": 30
  }
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Provider profile updated successfully",
  "provider": {
    "providerId": 12,
    "name": "Example Care",
    "typeOfCare": [
      "Domiciliary Care"
    ],
    "city": "London"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"providerId is required"}` |
| `400` | `{"success":false,"message":"typeOfCare must be an array"}` |
| `400` | `{"success":false,"message":"Invalid care types: Unsupported care"}` |
| `400` | `{"success":false,"message":"Only UK is allowed in country field"}` |
| `400` | `{"success":false,"message":"services must be an array"}` |
| `400` | `{"success":false,"message":"credentials must be an array"}` |
| `400` | `{"success":false,"message":"pricing must be an object"}` |
| `400` | `{"success":false,"message":"availability must be an object"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `404` | `{"success":false,"message":"Provider profile not found with this providerId"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### DELETE /api/provider/profile

**Access** · Bearer

**Request body**

- `providerId` (required) integer

```json
{
  "providerId": 12
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Provider profile deleted successfully",
  "deletedProviderId": 12
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"providerId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `404` | `{"success":false,"message":"Provider profile not found with this providerId"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/provider/search

Provide latitude and longitude or a postal code, address, or city. Use a positive radius in miles. A search with zero matches still returns HTTP 200 and an empty providers array.

**Access** · Public

**Request body**

- `latitude` number
- `longitude` number
- `postalCode` string
- `address` string
- `city` string
- `radiusMiles` number, default `20`
- `typeOfCare` care type (see list above)

```json
{
  "postalCode": "SW1A 1AA",
  "radiusMiles": 20
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "No providers found within radius",
  "searchCenter": {
    "latitude": 51.501,
    "longitude": -0.141
  },
  "radiusMiles": 20,
  "totalFound": 0,
  "providers": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"radiusMiles must be a valid number greater than 0"}` |
| `400` | `{"success":false,"message":"Unable to detect location. Provide latitude/longitude OR postalCode/address/city"}` |
| `400` | `{"success":false,"message":"latitude and longitude must be valid numbers"}` |
| `400` | `{"success":false,"message":"Invalid latitude/longitude range"}` |
| `500` | `{"success":false,"message":"MongoDB 2dsphere index missing for locationGeo. Run: db.providers.createIndex({ locationGeo: '2dsphere' })"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

### Authentication and account lifecycle

Register, verify the email OTP, and then sign in. Password recovery uses the OTP from the forgot-password route and the new password in the reset-password request.

- [`POST /api/auth/register`](#post-apiauthregister)
- [`POST /api/auth/resend-otp`](#post-apiauthresend-otp)
- [`POST /api/auth/verify-otp`](#post-apiauthverify-otp)
- [`POST /api/auth/login`](#post-apiauthlogin)
- [`POST /api/auth/forgot-password`](#post-apiauthforgot-password)
- [`POST /api/auth/reset-password`](#post-apiauthreset-password)
- [`POST /api/auth/delete`](#post-apiauthdelete)

#### POST /api/auth/register

**Access** · Public

**Request body**

- `name` (required) string
- `email` (required) email
- `password` (required) string
- `role` (required) `user`, `provider`
- `phone` string

```json
{
  "name": "Alex Example",
  "email": "user@example.com",
  "password": "example-password",
  "role": "user"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "OTP sent to email"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"name, email, password, role are required"}` |
| `400` | `{"success":false,"error":"Invalid role. Allowed: user, provider"}` |
| `400` | `{"success":false,"error":"Email already registered"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/auth/resend-otp

**Access** · Public

**Request body**

- `email` (required) email

```json
{
  "email": "user@example.com"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "OTP resent successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"Email is required"}` |
| `404` | `{"success":false,"error":"OTP request not found. Please register again."}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/auth/verify-otp

The example shows a user account. For provider registration, the account contains providerId in place of userId and role is provider.

**Access** · Public

**Request body**

- `email` (required) email
- `otp` (required) string

```json
{
  "email": "user@example.com",
  "otp": "123456"
}
```

**Success response · HTTP 201**

```json
{
  "success": true,
  "message": "User account created successfully",
  "account": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Alex Example",
    "email": "user@example.com",
    "userId": 7,
    "role": "user"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"Email and OTP required"}` |
| `400` | `{"success":false,"error":"OTP not found. Please register again."}` |
| `400` | `{"success":false,"error":"Invalid OTP purpose"}` |
| `400` | `{"success":false,"error":"OTP expired"}` |
| `400` | `{"success":false,"error":"Invalid OTP"}` |
| `400` | `{"success":false,"error":"Account already exists with this email"}` |
| `400` | `{"success":false,"error":"Invalid role data"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/auth/login

Log in and get a bearer token. The example shows a user account. For providers, the user object contains providerId in place of userId and role is provider.

**Access** · Public

**Request body**

- `email` (required) email
- `password` (required) string

```json
{
  "email": "user@example.com",
  "password": "example-password"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Login successful",
  "token": "example.jwt.token",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Alex Example",
    "email": "user@example.com",
    "userId": 7,
    "role": "user"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"Email is required"}` |
| `400` | `{"success":false,"error":"Invalid email address"}` |
| `400` | `{"success":false,"error":"Password is required"}` |
| `401` | `{"success":false,"error":"No account found with this email. Please create an account."}` |
| `401` | `{"success":false,"error":"Incorrect password"}` |
| `403` | `{"success":false,"error":"Account not verified"}` |
| `403` | `{"success":false,"error":"Account is deactivated. Contact support."}` |
| `404` | `{"success":false,"error":"Account no longer exists"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/auth/forgot-password

Request a password reset code by email.

**Access** · Public

**Request body**

- `email` (required) email

```json
{
  "email": "user@example.com"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "OTP sent to email"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"Email is required"}` |
| `404` | `{"success":false,"error":"Account not found"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/auth/reset-password

Reset a password using the emailed code.

**Access** · Public

**Request body**

- `email` (required) email
- `otp` (required) string
- `password` (required) string

```json
{
  "email": "user@example.com",
  "otp": "123456",
  "password": "example-password"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Password reset successful. You can login now."
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"Email, OTP, and password are required"}` |
| `400` | `{"success":false,"error":"OTP not found. Please request OTP again."}` |
| `400` | `{"success":false,"error":"Invalid OTP request type"}` |
| `400` | `{"success":false,"error":"OTP expired. Please request a new OTP."}` |
| `400` | `{"success":false,"error":"Invalid OTP"}` |
| `404` | `{"success":false,"error":"Account not found"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/auth/delete

Submit an account deletion request. Supply either a numeric `userId` or a numeric `providerId`.

**Access** · Public

**Request body**

- `userId` integer
- `providerId` integer
- `reason` string

```json
{
  "userId": 7,
  "reason": "No longer needed"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Delete request sent to admin",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "type": "user",
    "userId": 7,
    "status": "pending",
    "reason": "No longer needed"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"userId or providerId required"}` |
| `400` | `{"success":false,"error":"Delete request already pending"}` |
| `404` | `{"success":false,"error":"user not found"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

### Bookings

- [`POST /api/booking/create`](#post-apibookingcreate)
- [`PUT /api/booking/accept`](#put-apibookingaccept)
- [`GET /api/booking/my-bookings`](#get-apibookingmy-bookings)
- [`GET /api/booking/user-requests`](#get-apibookinguser-requests)
- [`PUT /api/booking/reject`](#put-apibookingreject)
- [`POST /api/booking/upcoming`](#post-apibookingupcoming)
- [`PUT /api/booking/cancel`](#put-apibookingcancel)
- [`PUT /api/booking/complete`](#put-apibookingcomplete)
- [`GET /api/booking/history`](#get-apibookinghistory)
- [`POST /api/booking/details`](#post-apibookingdetails)

#### POST /api/booking/create

The appointment date must be in the future. Replace the sample date as needed. The signed-in user must complete their profile first.

**Access** · User

**Request body**

- `providerId` (required) integer
- `serviceType` (required) care type (see list above)
- `appointmentDate` (required) date (YYYY-MM-DD)
- `notes` string

```json
{
  "providerId": 12,
  "serviceType": "Domiciliary Care",
  "appointmentDate": "2026-12-31"
}
```

**Success response · HTTP 201**

```json
{
  "success": true,
  "message": "Booking created successfully",
  "booking": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Pending",
    "notes": "Morning visit preferred"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"providerId, serviceType, appointmentDate are required"}` |
| `400` | `{"success":false,"message":"Invalid serviceType"}` |
| `400` | `{"success":false,"message":"Invalid appointmentDate format"}` |
| `400` | `{"success":false,"message":"Appointment date must be in the future"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only user can create booking"}` |
| `403` | `{"success":false,"message":"Complete profile before booking"}` |
| `404` | `{"success":false,"message":"User not found"}` |
| `404` | `{"success":false,"message":"Provider not found"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### PUT /api/booking/accept

Only the assigned provider can accept a pending booking.

**Access** · Provider

**Request body**

- `bookingId` (required) integer

```json
{
  "bookingId": 21
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Booking approved successfully",
  "booking": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Accepted",
    "notes": "Morning visit preferred"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"bookingId is required"}` |
| `400` | `{"success":false,"message":"Only pending bookings can be accepted"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only provider can accept booking"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Booking not found"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### GET /api/booking/my-bookings

List bookings assigned to the signed-in provider.

**Access** · Provider

**Path and query parameters**

- `status` `Pending`, `Accepted`, `Rejected`, `Cancelled`, `Completed` (query)
- `from` string (query)
- `to` string (query)

**Example URL** · `/api/booking/my-bookings?status=Accepted`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "total": 0,
  "bookings": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Provider access only"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/booking/user-requests

List requests created by the signed-in user.

**Access** · User

**Path and query parameters**

- `status` `Pending`, `Accepted`, `Rejected`, `Cancelled`, `Completed` (query)

**Example URL** · `/api/booking/user-requests?status=Accepted`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "totalRequests": 0,
  "bookings": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"User access only"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### PUT /api/booking/reject

Only the assigned provider can reject a pending booking.

**Access** · Provider

**Request body**

- `bookingId` (required) integer
- `reason` string

```json
{
  "bookingId": 21
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Booking not approved successfully",
  "booking": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Rejected",
    "notes": "Morning visit preferred",
    "rejectionReason": "Unavailable"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"bookingId is required"}` |
| `400` | `{"success":false,"message":"Only pending bookings can be rejected"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only provider can reject booking"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Booking not found"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### POST /api/booking/upcoming

List upcoming bookings for the signed-in user or provider.

**Access** · User or provider

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "count": 0,
  "bookings": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### PUT /api/booking/cancel

Only the owning user can cancel. Completed and already-cancelled bookings are rejected.

**Access** · User

**Request body**

- `bookingId` (required) integer

```json
{
  "bookingId": 21
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Booking cancelled successfully and email sent",
  "booking": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Cancelled",
    "notes": "Morning visit preferred"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"bookingId is required"}` |
| `400` | `{"success":false,"message":"Already cancelled"}` |
| `400` | `{"success":false,"message":"Completed booking cannot be cancelled"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only user can cancel booking"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Booking not found"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### PUT /api/booking/complete

Only the assigned provider can complete an accepted booking.

**Access** · Provider

**Request body**

- `bookingId` (required) integer

```json
{
  "bookingId": 21
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Booking marked as completed",
  "booking": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Completed",
    "notes": "Morning visit preferred"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"bookingId is required"}` |
| `400` | `{"success":false,"message":"Only accepted booking can be completed"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only provider can complete booking"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Booking not found"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### GET /api/booking/history

List booking history for the signed-in user or provider.

**Access** · User or provider

**Path and query parameters**

- `page` integer (query), default `1`
- `limit` integer (max 50) (query), default `10`

**Example URL** · `/api/booking/history?page=1&limit=10`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "pagination": {
    "totalCount": 0,
    "currentPage": 1,
    "totalPages": 0,
    "limit": 10
  },
  "data": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"error":"Invalid role"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/booking/details

**Access** · Bearer

**Request body**

- `bookingId` (required) integer

```json
{
  "bookingId": 21
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "data": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Pending",
    "notes": "Morning visit preferred",
    "userDetails": {
      "_id": "507f1f77bcf86cd799439011",
      "name": "Alex Example",
      "email": "user@example.com",
      "userId": 7,
      "role": "user",
      "recipientName": "Alex Example",
      "recipientAge": 67,
      "address": "10 Example Street",
      "city": "London",
      "profile": {
        "phone": "+447700900123"
      },
      "preferredCareTypes": [
        "Domiciliary Care"
      ],
      "isProfileCompleted": true
    },
    "providerDetails": {
      "providerId": 12,
      "name": "Example Care",
      "typeOfCare": [
        "Domiciliary Care"
      ],
      "city": "London"
    }
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"bookingId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"error":"Unauthorized access"}` |
| `404` | `{"success":false,"error":"Booking not found"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

### Reviews

- [`POST /api/review/add`](#post-apireviewadd)
- [`POST /api/review/provider`](#post-apireviewprovider)
- [`PUT /api/review/flag`](#put-apireviewflag)
- [`PUT /api/review/admin/hide`](#put-apireviewadminhide)
- [`POST /api/review/admin/flagged`](#post-apireviewadminflagged)
- [`PUT /api/review/update`](#put-apireviewupdate)
- [`POST /api/review/provider-reviews`](#post-apireviewprovider-reviews)
- [`DELETE /api/review/delete`](#delete-apireviewdelete)

#### POST /api/review/add

Only the booking owner can review a completed booking. Each booking can have one review.

**Access** · User

**Request body**

- `bookingId` (required) integer
- `rating` (required) number (1 to 5)
- `comment` (required) string

```json
{
  "bookingId": 21,
  "rating": 5,
  "comment": "Care team arrived on time."
}
```

**Success response · HTTP 201**

```json
{
  "success": true,
  "message": "Review submitted successfully",
  "review": {
    "reviewId": 36,
    "bookingId": 21,
    "userId": 7,
    "providerId": 12,
    "rating": 5,
    "comment": "Care team arrived on time.",
    "isFlagged": false,
    "isHidden": false
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"bookingId, rating, comment are required"}` |
| `400` | `{"success":false,"message":"rating must be a number between 1 and 5"}` |
| `400` | `{"success":false,"message":"Review allowed only after booking is completed"}` |
| `400` | `{"success":false,"message":"Review already submitted for this booking"}` |
| `400` | `{"success":false,"message":"Review contains abusive language"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only user can add review"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Booking not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/review/provider

List reviews for the signed-in provider.

**Access** · Provider

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "count": 0,
  "reviews": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### PUT /api/review/flag

**Access** · Provider

**Request body**

- `reviewId` (required) integer
- `reason` string

```json
{
  "reviewId": 36
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Review flagged successfully",
  "review": {
    "reviewId": 36,
    "bookingId": 21,
    "userId": 7,
    "providerId": 12,
    "rating": 5,
    "comment": "Care team arrived on time.",
    "isFlagged": true,
    "isHidden": false,
    "flagReason": "Needs review"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"reviewId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `403` | `{"success":false,"message":"Not your review"}` |
| `404` | `{"success":false,"message":"Review not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### PUT /api/review/admin/hide

**Access** · Admin

**Request body**

- `reviewId` (required) integer

```json
{
  "reviewId": 36
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Review hidden successfully",
  "review": {
    "reviewId": 36,
    "bookingId": 21,
    "userId": 7,
    "providerId": 12,
    "rating": 5,
    "comment": "Care team arrived on time.",
    "isFlagged": false,
    "isHidden": true
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"reviewId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Review not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/review/admin/flagged

**Access** · Admin

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "count": 0,
  "reviews": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### PUT /api/review/update

**Access** · User

**Request body**

- `reviewId` (required) integer
- `rating` number (1 to 5)
- `comment` string

```json
{
  "reviewId": 36,
  "rating": 4
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Review updated successfully",
  "review": {
    "reviewId": 36,
    "bookingId": 21,
    "userId": 7,
    "providerId": 12,
    "rating": 4,
    "comment": "Care team arrived on time.",
    "isFlagged": false,
    "isHidden": false
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"reviewId is required"}` |
| `400` | `{"success":false,"message":"Cannot update hidden review"}` |
| `400` | `{"success":false,"message":"rating must be between 1 and 5"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only user can update review"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Review not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/review/provider-reviews

List a provider's public reviews for a signed-in user.

**Access** · User

**Request body**

- `providerId` (required) integer
- `page` integer, default `1`
- `limit` integer, default `10`

```json
{
  "providerId": 12
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "summary": {
    "averageRating": 0,
    "totalReviews": 0,
    "ratingDistribution": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 0
    }
  },
  "pagination": {
    "page": 1,
    "limit": 10,
    "totalPages": 0
  },
  "reviews": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"providerId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### DELETE /api/review/delete

**Access** · User

**Request body**

- `reviewId` (required) integer

```json
{
  "reviewId": 36
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Review deleted successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"reviewId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only user can delete review"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Review not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

### Administration

- [`POST /api/admin/login`](#post-apiadminlogin)
- [`POST /api/admin/verify-otp`](#post-apiadminverify-otp)
- [`POST /api/admin/providers/list`](#post-apiadminproviderslist)
- [`POST /api/admin/providers/details`](#post-apiadminprovidersdetails)
- [`POST /api/admin/providers/reject`](#post-apiadminprovidersreject)
- [`POST /api/admin/providers/block`](#post-apiadminprovidersblock)
- [`POST /api/admin/reviews/list`](#post-apiadminreviewslist)
- [`POST /api/admin/reviews/low-rating`](#post-apiadminreviewslow-rating)
- [`POST /api/admin/reviews/approve`](#post-apiadminreviewsapprove)
- [`POST /api/admin/reviews/reject`](#post-apiadminreviewsreject)
- [`POST /api/admin/reviews/delete`](#post-apiadminreviewsdelete)
- [`POST /api/admin/bookings/list`](#post-apiadminbookingslist)
- [`POST /api/admin/bookings/details`](#post-apiadminbookingsdetails)
- [`POST /api/admin/bookings/update-status`](#post-apiadminbookingsupdate-status)
- [`POST /api/admin/bookings/cancel`](#post-apiadminbookingscancel)
- [`GET /api/admin/delete-requests`](#get-apiadmindelete-requests)
- [`POST /api/admin/delete/approve`](#post-apiadmindeleteapprove)
- [`POST /api/admin/delete/reject`](#post-apiadmindeletereject)
- [`GET /api/admin/delete-requests/search`](#get-apiadmindelete-requestssearch)
- [`GET /api/admin/delete-requests/dashboard`](#get-apiadmindelete-requestsdashboard)
- [`POST /api/admin/delete/bulk-approve`](#post-apiadmindeletebulk-approve)
- [`POST /api/admin/delete/bulk-reject`](#post-apiadmindeletebulk-reject)
- [`POST /api/admin/reactivate-account`](#post-apiadminreactivate-account)
- [`GET /api/admin/dashboard/stats`](#get-apiadmindashboardstats)
- [`GET /api/admin/dashboard-summary`](#get-apiadmindashboard-summary)
- [`GET /api/admin/dashboard/advanced-stats`](#get-apiadmindashboardadvanced-stats)

#### POST /api/admin/login

**Access** · Public

**Request body**

- `email` (required) email

```json
{
  "email": "user@example.com"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "OTP sent to email successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Email is required"}` |
| `403` | `{"success":false,"message":"Access denied. Not authorized admin."}` |
| `500` | `{"success":false,"message":"Failed to send OTP"}` |

#### POST /api/admin/verify-otp

**Access** · Public

**Request body**

- `email` (required) email
- `otp` (required) string

```json
{
  "email": "user@example.com",
  "otp": "123456"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Login successful",
  "adminId": 1,
  "accessToken": "example.jwt.token"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Invalid OTP"}` |
| `400` | `{"success":false,"message":"OTP expired"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/providers/list

**Access** · Admin

**Request body**

- `status` `pending`, `verified`, `rejected`
- `search` string

```json
{
  "status": "pending"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "providers": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/providers/details

**Access** · Admin

**Request body**

- `providerId` (required) integer

```json
{
  "providerId": 12
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "provider": {
    "providerId": 12,
    "name": "Example Care",
    "typeOfCare": [
      "Domiciliary Care"
    ],
    "city": "London"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"message":"Provider not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/providers/reject

**Access** · Admin

**Request body**

- `providerId` (required) integer
- `note` string

```json
{
  "providerId": 12
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Provider rejected",
  "provider": {
    "providerId": 12,
    "name": "Example Care",
    "typeOfCare": [
      "Domiciliary Care"
    ],
    "city": "London"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"message":"Provider not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/providers/block

**Access** · Admin

**Request body**

- `providerId` (required) integer
- `blocked` (required) boolean
- `note` string

```json
{
  "providerId": 12,
  "blocked": true
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Provider blocked",
  "provider": {
    "providerId": 12,
    "name": "Example Care",
    "typeOfCare": [
      "Domiciliary Care"
    ],
    "city": "London"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"message":"Provider not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/reviews/list

**Access** · Admin

**Request body**

- `filterType` `all`, `flagged`, `low-rating`, `pending`, `approved`, `rejected`
- `providerId` integer
- `userId` integer
- `search` string
- `page` integer, default `1`
- `limit` integer, default `10`

```json
{
  "filterType": "flagged",
  "page": 1,
  "limit": 10
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "page": 1,
  "total": 0,
  "reviews": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"message":"Example database error"}` |

#### POST /api/admin/reviews/low-rating

List low-rated reviews for moderation.

**Access** · Admin

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "total": 0,
  "reviews": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"message":"Example database error"}` |

#### POST /api/admin/reviews/approve

**Access** · Admin

**Request body**

- `reviewId` (required) integer

```json
{
  "reviewId": 36
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Review approved",
  "review": {
    "reviewId": 36,
    "bookingId": 21,
    "userId": 7,
    "providerId": 12,
    "rating": 5,
    "comment": "Care team arrived on time.",
    "isFlagged": false,
    "isHidden": false
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"message":"Review not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/reviews/reject

**Access** · Admin

**Request body**

- `reviewId` (required) integer
- `reason` string

```json
{
  "reviewId": 36
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Review rejected",
  "review": {
    "reviewId": 36,
    "bookingId": 21,
    "userId": 7,
    "providerId": 12,
    "rating": 5,
    "comment": "Care team arrived on time.",
    "isFlagged": false,
    "isHidden": false
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"message":"Review not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/reviews/delete

**Access** · Admin

**Request body**

- `reviewId` (required) integer

```json
{
  "reviewId": 36
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Review deleted"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"message":"Review not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/bookings/list

**Access** · Admin

**Request body**

- `status` `Pending`, `Accepted`, `Rejected`, `Cancelled`, `Completed`
- `dateFrom` string
- `dateTo` string
- `search` string
- `page` integer, default `1`
- `limit` integer, default `10`

```json
{
  "status": "Accepted",
  "page": 1,
  "limit": 10
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "page": 1,
  "total": 0,
  "bookings": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/bookings/details

**Access** · Admin

**Request body**

- `bookingId` (required) integer

```json
{
  "bookingId": 21
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "data": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Pending",
    "notes": "Morning visit preferred",
    "userName": "Alex Example",
    "userEmail": "user@example.com",
    "userPhone": null,
    "providerName": "Example Care",
    "providerEmail": null,
    "providerPhone": null,
    "providerTypeOfCare": [
      "Domiciliary Care"
    ],
    "providerLocation": null
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"bookingId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"error":"Booking not found"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/admin/bookings/update-status

**Access** · Admin

**Request body**

- `bookingId` (required) integer
- `status` (required) `Pending`, `Accepted`, `Rejected`, `Cancelled`, `Completed`

```json
{
  "bookingId": 21,
  "status": "Accepted"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Booking updated",
  "booking": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Accepted",
    "notes": "Morning visit preferred"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"message":"Booking not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/admin/bookings/cancel

**Access** · Admin

**Request body**

- `bookingId` (required) integer
- `reason` string

```json
{
  "bookingId": 21
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Booking cancelled",
  "booking": {
    "bookingId": 21,
    "providerId": 12,
    "userId": 7,
    "serviceType": "Domiciliary Care",
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Cancelled",
    "notes": "Morning visit preferred"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"message":"Booking not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/admin/delete-requests

**Access** · Admin

**Path and query parameters**

- `status` `pending`, `approved`, `rejected` (query)

**Example URL** · `/api/admin/delete-requests?status=pending`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "data": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/admin/delete/approve

**Access** · Admin

**Request body**

- `requestId` (required) ObjectId

```json
{
  "requestId": "507f1f77bcf86cd799439011"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Account soft deleted successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"Invalid request"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/admin/delete/reject

**Access** · Admin

**Request body**

- `requestId` (required) ObjectId
- `reason` string

```json
{
  "requestId": "507f1f77bcf86cd799439011"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Delete request rejected & account restored"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"Invalid request"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### GET /api/admin/delete-requests/search

**Access** · Admin

**Path and query parameters**

- `userId` integer (query)
- `providerId` integer (query)
- `name` string (query)
- `status` `pending`, `approved`, `rejected` (query)
- `type` `user`, `provider` (query)
- `page` integer (query), default `1`
- `limit` integer (query), default `10`

**Example URL** · `/api/admin/delete-requests/search?status=pending&page=1&limit=10`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "page": 1,
  "total": 0,
  "data": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### GET /api/admin/delete-requests/dashboard

**Access** · Admin

**Path and query parameters**

- `startDate` string (query)
- `endDate` string (query)
- `status` `pending`, `approved`, `rejected` (query)
- `type` `user`, `provider` (query)
- `page` integer (query), default `1`
- `limit` integer (query), default `10`

**Example URL** · `/api/admin/delete-requests/dashboard?status=pending&page=1&limit=10`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "page": 1,
  "total": 0,
  "stats": {
    "totalRequests": 0,
    "pending": 0,
    "approved": 0,
    "rejected": 0
  },
  "data": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/admin/delete/bulk-approve

**Access** · Admin

**Request body**

- `requestIds` (required) array of ObjectId

```json
{
  "requestIds": [
    "507f1f77bcf86cd799439011"
  ]
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Bulk approval completed",
  "count": 1
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"requestIds array required"}` |
| `400` | `{"success":false,"error":"No valid pending requests found"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/admin/delete/bulk-reject

Send an array of deletion request ObjectIds. The response count is the number of pending requests processed and can be zero.

**Access** · Admin

**Request body**

- `requestIds` (required) array of ObjectId
- `reason` string

```json
{
  "requestIds": [
    "507f1f77bcf86cd799439011"
  ]
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Bulk rejection completed",
  "count": 1
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### POST /api/admin/reactivate-account

Supply either a numeric `userId` or a numeric `providerId`.

**Access** · Admin

**Request body**

- `userId` integer
- `providerId` integer

```json
{
  "userId": 7
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "user account reactivated successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"error":"userId or providerId is required"}` |
| `400` | `{"success":false,"error":"Account is already active"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `404` | `{"success":false,"error":"user not found"}` |
| `500` | `{"success":false,"error":"Example database error"}` |

#### GET /api/admin/dashboard/stats

**Access** · Admin

**Path and query parameters**

- `startDate` string (query)
- `endDate` string (query)

**Example URL** · `/api/admin/dashboard/stats?startDate=2026-12-01&endDate=2026-12-31`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "stats": {
    "totalUsers": 0,
    "totalProviders": 0,
    "pendingProviders": 0,
    "totalBookings": 0,
    "pendingBookings": 0,
    "totalPayments": 0,
    "paidPayments": 0,
    "totalRevenue": 0,
    "revenueTrend": [],
    "bookingStatusStats": [],
    "topProviders": [],
    "failedPayments": 0,
    "cancelledBookings": 0
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/admin/dashboard-summary

Get administrative dashboard totals.

**Access** · Admin

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "data": {
    "providers": {
      "total": 0,
      "verified": 0,
      "pending": 0,
      "blocked": 0
    },
    "bookings": {
      "total": 0,
      "pending": 0,
      "accepted": 0,
      "completed": 0,
      "cancelled": 0
    },
    "reviews": {
      "flagged": 0,
      "lowRating": 0
    },
    "deleteRequests": {
      "pending": 0,
      "approvedThisMonth": 0,
      "rejectedThisMonth": 0
    }
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/admin/dashboard/advanced-stats

**Access** · Admin

**Path and query parameters**

- `startDate` string (query)
- `endDate` string (query)

**Example URL** · `/api/admin/dashboard/advanced-stats?startDate=2026-12-01&endDate=2026-12-31`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "stats": {
    "totalUsers": 0,
    "totalProviders": 0,
    "pendingProviders": 0,
    "totalBookings": 0,
    "pendingBookings": 0,
    "cancelledBookings": 0,
    "totalPayments": 0,
    "paidPayments": 0,
    "failedPayments": 0,
    "totalRevenue": 0,
    "revenueTrend": [],
    "bookingStatusStats": [],
    "locationStats": [],
    "avgCompletionTime": 0,
    "avgRating": 0,
    "totalReviews": 0,
    "ratingDistribution": [],
    "topRatedProviders": []
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Admin access only"}` |
| `500` | `{"success":false,"message":"Example database error"}` |

### User profiles

The same handlers are also mounted at `/user`. The aliases are `GET /user/profile`, `POST /user/profile`, `PUT /user/profile`, and `GET /user/profile/check`.

- [`POST /api/user/profile`](#post-apiuserprofile)
- [`PUT /api/user/profile`](#put-apiuserprofile)
- [`GET /api/user/profile`](#get-apiuserprofile)
- [`GET /api/user/profile/check`](#get-apiuserprofilecheck)

#### POST /api/user/profile

Save required profile details. Multipart accepts the same JSON fields and `photo` (one file). Send `preferredCareTypes`, `languagesPreferred`, `medicalConditions` as JSON-encoded text in multipart requests. Recipient age must be positive. The server can attempt geocoding when coordinates are omitted.

**Access** · User

**Request body**

- `phone` (required) string
- `address` (required) string
- `city` (required) string
- `postalCode` (required) string
- `houseType` (required) string
- `bookingFor` (required) string
- `recipientName` (required) string
- `recipientAge` (required) number
- `recipientGender` (required) string
- `mobilityStatus` (required) string
- `preferredCareTypes` (required) array of care type (see list above)
- `careShift` (required) string
- `careFrequency` (required) string
- `languagesPreferred` (required) array of string
- `emergencyContactName` (required) string
- `emergencyContactPhone` (required) string
- `relationship` (required) string
- `name` string
- `bio` string
- `floorNumber` string
- `height` string
- `weight` string
- `allergies` string
- `currentMedications` string
- `equipmentDetails` string
- `mentalCondition` string
- `specialInstructions` string
- `preferredCaregiverGender` string
- `hasLift` boolean
- `petsAtHome` boolean
- `requiresMedicalEquipment` boolean
- `latitude` number
- `longitude` number
- `medicalConditions` array of string

```json
{
  "phone": "+447700900123",
  "address": "10 Example Street",
  "city": "London",
  "postalCode": "SW1A 1AA",
  "houseType": "House",
  "bookingFor": "Self",
  "recipientName": "Alex Example",
  "recipientAge": 67,
  "recipientGender": "Other",
  "mobilityStatus": "Independent",
  "preferredCareTypes": [
    "Domiciliary Care"
  ],
  "careShift": "Morning",
  "careFrequency": "Weekly",
  "languagesPreferred": [
    "English"
  ],
  "emergencyContactName": "Sam Example",
  "emergencyContactPhone": "+447700900124",
  "relationship": "Sibling"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Profile saved successfully",
  "profile": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "Alex Example",
    "email": "user@example.com",
    "userId": 7,
    "role": "user",
    "recipientName": "Alex Example",
    "recipientAge": 67,
    "address": "10 Example Street",
    "city": "London",
    "profile": {
      "phone": "+447700900123"
    },
    "preferredCareTypes": [
      "Domiciliary Care"
    ],
    "isProfileCompleted": true
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"phone is required"}` |
| `400` | `{"success":false,"message":"Example database error"}` |
| `400` | `{"success":false,"message":"Unexpected field"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users allowed"}` |
| `404` | `{"success":false,"message":"User not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |
| `500` | `{"success":false,"message":"Photo upload failed"}` |

#### PUT /api/user/profile

Update selected profile fields. Multipart accepts the same JSON fields and `photo` (one file). Send `preferredCareTypes`, `languagesPreferred`, `medicalConditions` as JSON-encoded text in multipart requests. Send the fields you want to change. If included, recipient age must be non-negative.

**Access** · User

**Request body**

- `phone` string
- `address` string
- `city` string
- `postalCode` string
- `houseType` string
- `bookingFor` string
- `recipientName` string
- `recipientAge` number
- `recipientGender` string
- `mobilityStatus` string
- `preferredCareTypes` array of care type (see list above)
- `careShift` string
- `careFrequency` string
- `languagesPreferred` array of string
- `emergencyContactName` string
- `emergencyContactPhone` string
- `relationship` string
- `name` string
- `bio` string
- `floorNumber` string
- `height` string
- `weight` string
- `allergies` string
- `currentMedications` string
- `equipmentDetails` string
- `mentalCondition` string
- `specialInstructions` string
- `preferredCaregiverGender` string
- `hasLift` boolean
- `petsAtHome` boolean
- `requiresMedicalEquipment` boolean
- `latitude` number
- `longitude` number
- `medicalConditions` array of string

```json
{
  "bio": "Prefers morning visits",
  "phone": "+447700900123"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Profile updated successfully",
  "profile": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "Alex Example",
    "email": "user@example.com",
    "userId": 7,
    "role": "user",
    "recipientName": "Alex Example",
    "recipientAge": 67,
    "address": "10 Example Street",
    "city": "London",
    "profile": {
      "phone": "+447700900123"
    },
    "preferredCareTypes": [
      "Domiciliary Care"
    ],
    "isProfileCompleted": true
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"recipientAge must be a valid non-negative number"}` |
| `400` | `{"success":false,"message":"Example database error"}` |
| `400` | `{"success":false,"message":"Unexpected field"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users allowed"}` |
| `404` | `{"success":false,"message":"User not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |
| `500` | `{"success":false,"message":"Photo upload failed"}` |

#### GET /api/user/profile

Get your profile.

**Access** · User

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "profile": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "Alex Example",
    "email": "user@example.com",
    "userId": 7,
    "role": "user",
    "recipientName": "Alex Example",
    "recipientAge": 67,
    "address": "10 Example Street",
    "city": "London",
    "profile": {
      "phone": "+447700900123"
    },
    "preferredCareTypes": [
      "Domiciliary Care"
    ],
    "isProfileCompleted": true
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users allowed"}` |
| `404` | `{"success":false,"message":"User not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/user/profile/check

Check whether your profile is complete.

**Access** · User

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "isProfileCompleted": true
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users allowed"}` |
| `404` | `{"success":false,"message":"User not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

### Shared reference data

- [`GET /api/common/care-types`](#get-apicommoncare-types)

#### GET /api/common/care-types

Get the supported care types.

**Access** · Public

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "count": 15,
  "careTypes": [
    "Domiciliary Care",
    "Respite Care",
    "Dementia Care",
    "Post-Hospital Care",
    "Elderly Care",
    "Palliative Care",
    "Disability Care",
    "Companionship Care",
    "Live-in Care",
    "Night Care",
    "Child Care",
    "Nursing Home Care/ Care Home Stay",
    "Nursing Care",
    "Hospital Stay Companion",
    "others"
  ]
}
```

**Failure responses**

No application error response defined.

### Quick Chat

Use the inbox to find a `chatId`. Load the latest page first, use the first message's `_id` as `before` for older history, and poll with the last seen `_id` as `after` for new messages. Use only one cursor per request. Messages are returned in conversation order.

The inbox returns summaries with `messageCount` and `unreadCount`. History returns `offset`, `hasOlder`, `hasNewer`, `userReadCount`, and `providerReadCount`. A message's zero-based index is the page offset plus its index within the returned page. A participant has read a message when that index is below their read count.

Send a stable `clientMessageId` when retrying a text send. The ID accepts letters, digits, underscores, and hyphens. Reusing it with a different text returns `409`. Text is trimmed and must be 1 to 2,000 characters. Unknown conversations, conversations belonging to other accounts, and missing message cursors return `404`.

Mark a conversation as read after displaying its messages. Send the most recent visible message's `_id` as `messageId`. Older read acknowledgments preserve the newer read position.

Message types are `template`, `reply`, `text`, `action`. Browser and mobile clients can refresh the inbox and open thread by polling.

- [`GET /api/chat/templates/provider`](#get-apichattemplatesprovider)
- [`GET /api/chat/templates/user`](#get-apichattemplatesuser)
- [`POST /api/chat/provider/start`](#post-apichatproviderstart)
- [`POST /api/chat/user/reply`](#post-apichatuserreply)
- [`POST /api/chat/provider/booknow`](#post-apichatproviderbooknow)
- [`POST /api/chat/{chatId}/messages`](#post-apichatchatidmessages)
- [`GET /api/chat`](#get-apichat)
- [`GET /api/chat/user`](#get-apichatuser)
- [`GET /api/chat/provider`](#get-apichatprovider)
- [`GET /api/chat/{chatId}/messages`](#get-apichatchatidmessages)
- [`POST /api/chat/{chatId}/read`](#post-apichatchatidread)

#### GET /api/chat/templates/provider

**Access** · Bearer

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "templates": [
    "👋 Hi, We are interested in providing care for you.",
    "We are available for your requested care service.",
    "We match your care requirements."
  ]
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |

#### GET /api/chat/templates/user

**Access** · Bearer

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "templates": [
    "Yes, I'm interested",
    "Tell me more",
    "Not interested"
  ]
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |

#### POST /api/chat/provider/start

Start a conversation or return the existing conversation for this provider and user.

**Access** · Provider

**Request body**

- `userId` (required) integer
- `text` (required) string

```json
{
  "userId": 7,
  "text": "👋 Hi, We are interested in providing care for you."
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "chat": {
    "chatId": 42,
    "providerId": 12,
    "userId": 7,
    "lastMessage": "👋 Hi, We are interested in providing care for you.",
    "userReadCount": 0,
    "providerReadCount": 0,
    "updatedAt": "2026-12-08T10:30:00.000Z",
    "messages": [
      {
        "_id": "507f1f77bcf86cd799439011",
        "sender": "provider",
        "type": "template",
        "text": "👋 Hi, We are interested in providing care for you.",
        "createdAt": "2026-12-08T10:30:00.000Z"
      }
    ]
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Invalid userId"}` |
| `400` | `{"success":false,"message":"Message must contain 1 to 2000 characters"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `404` | `{"success":false,"message":"User not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/chat/user/reply

Append a quick reply to an owned conversation.

**Access** · User

**Request body**

- `chatId` (required) integer
- `text` (required) string

```json
{
  "chatId": 42,
  "text": "Yes, I'm interested"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "chat": {
    "chatId": 42,
    "providerId": 12,
    "userId": 7,
    "lastMessage": "Yes, I'm interested",
    "userReadCount": 0,
    "providerReadCount": 0,
    "updatedAt": "2026-12-08T10:30:00.000Z",
    "messages": [
      {
        "_id": "507f1f77bcf86cd799439011",
        "sender": "user",
        "type": "reply",
        "text": "Yes, I'm interested",
        "createdAt": "2026-12-08T10:30:00.000Z"
      }
    ]
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Invalid chatId"}` |
| `400` | `{"success":false,"message":"Message must contain 1 to 2000 characters"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `404` | `{"success":false,"message":"Chat not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/chat/provider/booknow

Append a message with the BOOK_NOW action. Booking creation uses the booking API.

**Access** · Provider

**Request body**

- `chatId` (required) integer

```json
{
  "chatId": 42
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "chat": {
    "chatId": 42,
    "providerId": 12,
    "userId": 7,
    "lastMessage": "Book Now",
    "userReadCount": 0,
    "providerReadCount": 0,
    "updatedAt": "2026-12-08T10:30:00.000Z",
    "messages": [
      {
        "_id": "507f1f77bcf86cd799439011",
        "sender": "provider",
        "type": "action",
        "text": "Book Now",
        "createdAt": "2026-12-08T10:30:00.000Z",
        "action": "BOOK_NOW"
      }
    ]
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Invalid chatId"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `404` | `{"success":false,"message":"Chat not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/chat/{chatId}/messages

Send a text message.

**Access** · Chat participant

**Path and query parameters**

- `chatId` (required) integer (path)

**Example URL** · `/api/chat/42/messages`

**Request body**

- `text` (required) string (max 2000 characters)
- `clientMessageId` string (max 100 characters)

```json
{
  "text": "Is this appointment still available?",
  "clientMessageId": "message-001"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": {
    "_id": "507f1f77bcf86cd799439011",
    "sender": "user",
    "type": "text",
    "text": "Is this appointment still available?",
    "createdAt": "2026-12-08T10:30:00.000Z",
    "clientMessageId": "message-001"
  },
  "chatId": 42
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Invalid clientMessageId"}` |
| `400` | `{"success":false,"message":"Invalid chatId"}` |
| `400` | `{"success":false,"message":"Message must contain 1 to 2000 characters"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `404` | `{"success":false,"message":"Chat not found"}` |
| `409` | `{"success":false,"message":"Message ID already used with different text"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/chat

Returns conversation summaries ordered by the most recent message.

**Access** · User or provider

**Path and query parameters**

- `page` integer (min 1) (query), default `1`
- `limit` integer (1 to 100) (query), default `30`

**Example URL** · `/api/chat?page=1&limit=10`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "chats": [
    {
      "chatId": 42,
      "providerId": 12,
      "userId": 7,
      "lastMessage": "Is this appointment still available?",
      "userReadCount": 0,
      "providerReadCount": 0,
      "updatedAt": "2026-12-08T10:30:00.000Z",
      "providerName": "Example Care",
      "messageCount": 1,
      "unreadCount": 0
    }
  ],
  "hasMore": false
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Invalid pagination"}` |
| `400` | `{"success":false,"message":"Invalid page"}` |
| `400` | `{"success":false,"message":"Invalid limit"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/chat/user

Return the user's conversations with embedded message history. This legacy endpoint returns embedded message history.

**Access** · User

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "chats": [
    {
      "chatId": 42,
      "providerId": 12,
      "userId": 7,
      "lastMessage": "Is this appointment still available?",
      "userReadCount": 0,
      "providerReadCount": 0,
      "updatedAt": "2026-12-08T10:30:00.000Z",
      "providerName": "Example Care",
      "messageCount": 1,
      "unreadCount": 0,
      "messages": [
        {
          "_id": "507f1f77bcf86cd799439011",
          "sender": "user",
          "type": "text",
          "text": "Is this appointment still available?",
          "createdAt": "2026-12-08T10:30:00.000Z",
          "clientMessageId": "message-001"
        }
      ]
    }
  ]
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/chat/provider

Return the provider's conversations with embedded message history. This legacy endpoint returns embedded message history.

**Access** · Provider

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "chats": [
    {
      "chatId": 42,
      "providerId": 12,
      "userId": 7,
      "lastMessage": "Is this appointment still available?",
      "userReadCount": 0,
      "providerReadCount": 0,
      "updatedAt": "2026-12-08T10:30:00.000Z",
      "userName": "Alex Example",
      "messageCount": 1,
      "unreadCount": 0,
      "messages": [
        {
          "_id": "507f1f77bcf86cd799439011",
          "sender": "user",
          "type": "text",
          "text": "Is this appointment still available?",
          "createdAt": "2026-12-08T10:30:00.000Z",
          "clientMessageId": "message-001"
        }
      ]
    }
  ]
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/chat/{chatId}/messages

Returns messages in conversation order. Omit the cursors for the latest page. Pass the first message ID as before for older history or the last message ID as after for new messages. The offset is the zero-based index of this page. Each participant's read count covers every message whose index is below that count.

**Access** · Chat participant

**Path and query parameters**

- `chatId` (required) integer (path)
- `before` message ObjectId (query)
- `after` message ObjectId (query)
- `limit` integer (1 to 100) (query), default `30`

**Example URLs**

- Latest page · `/api/chat/42/messages?limit=30`
- Older messages · `/api/chat/42/messages?before=507f1f77bcf86cd799439011&limit=30`
- Newer messages · `/api/chat/42/messages?after=507f1f77bcf86cd799439011&limit=30`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "chatId": 42,
  "messages": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "sender": "user",
      "type": "text",
      "text": "Is this appointment still available?",
      "createdAt": "2026-12-08T10:30:00.000Z",
      "clientMessageId": "message-001"
    }
  ],
  "offset": 0,
  "userReadCount": 0,
  "providerReadCount": 0,
  "hasOlder": false,
  "hasNewer": false
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Use one cursor and a limit of at most 100"}` |
| `400` | `{"success":false,"message":"Invalid chatId"}` |
| `400` | `{"success":false,"message":"Invalid message ID"}` |
| `400` | `{"success":false,"message":"Invalid limit"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `404` | `{"success":false,"message":"Chat not found"}` |
| `404` | `{"success":false,"message":"Message cursor not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/chat/{chatId}/read

Mark the conversation as read through a message.

**Access** · Chat participant

**Path and query parameters**

- `chatId` (required) integer (path)

**Example URL** · `/api/chat/42/read`

**Request body**

- `messageId` (required) ObjectId

```json
{
  "messageId": "507f1f77bcf86cd799439011"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "readCount": 1
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Invalid chatId"}` |
| `400` | `{"success":false,"message":"Invalid message ID"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"This role cannot access the chat endpoint"}` |
| `404` | `{"success":false,"message":"Chat not found"}` |
| `404` | `{"success":false,"message":"Message not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

### Care posts

- [`POST /api/post/create`](#post-apipostcreate)
- [`PUT /api/post/update`](#put-apipostupdate)
- [`DELETE /api/post/delete`](#delete-apipostdelete)
- [`GET /api/post/all`](#get-apipostall)
- [`GET /api/post/my-posts`](#get-apipostmy-posts)

#### POST /api/post/create

Multipart accepts the same JSON fields and `photo` (one file).

**Access** · User

**Request body**

- `title` (required) string
- `description` (required) string
- `careType` (required) care type (see list above)
- `city` (required) string
- `postalCode` (required) string
- `budget` (required) number
- `appointmentDate` (required) date (YYYY-MM-DD)

```json
{
  "title": "Home care visit",
  "description": "Weekly home care visit",
  "careType": "Domiciliary Care",
  "city": "London",
  "postalCode": "SW1A 1AA",
  "budget": 40,
  "appointmentDate": "2026-12-31"
}
```

**Success response · HTTP 201**

```json
{
  "success": true,
  "message": "Post created successfully",
  "post": {
    "postId": 31,
    "userId": 7,
    "title": "Home care visit",
    "description": "Weekly home care visit",
    "careType": "Domiciliary Care",
    "city": "London",
    "postalCode": "SW1A 1AA",
    "budget": 40,
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Active"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"title, description, careType, city, postalCode, appointmentDate and budget are required"}` |
| `400` | `{"success":false,"message":"Invalid careType"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users can create posts"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### PUT /api/post/update

Multipart accepts the same JSON fields and `photo` (one file).

**Access** · User

**Request body**

- `postId` (required) integer
- `title` string
- `description` string
- `careType` care type (see list above)
- `city` string
- `postalCode` string
- `budget` number
- `appointmentDate` date (YYYY-MM-DD)
- `status` `Active`, `Closed`

```json
{
  "postId": 31,
  "status": "Closed"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Post updated successfully",
  "post": {
    "postId": 31,
    "userId": 7,
    "title": "Home care visit",
    "description": "Weekly home care visit",
    "careType": "Domiciliary Care",
    "city": "London",
    "postalCode": "SW1A 1AA",
    "budget": 40,
    "appointmentDate": "2026-12-31T00:00:00.000Z",
    "status": "Closed"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"postId is required"}` |
| `400` | `{"success":false,"message":"Invalid careType"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users can update posts"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Post not found"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### DELETE /api/post/delete

**Access** · User

**Request body**

- `postId` (required) integer

```json
{
  "postId": 31
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Post deleted successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"postId is required"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users can delete posts"}` |
| `403` | `{"success":false,"message":"Access denied"}` |
| `404` | `{"success":false,"message":"Post not found"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### GET /api/post/all

**Access** · Bearer

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "count": 0,
  "posts": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

#### GET /api/post/my-posts

**Access** · User

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "count": 0,
  "posts": []
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users can view their posts"}` |
| `500` | `{"success":false,"message":"Server error","error":"Example database error"}` |

### BookingCare assistant and support

- [`POST /api/chatbot/send`](#post-apichatbotsend)
- [`POST /api/chatbot/send-reason`](#post-apichatbotsend-reason)
- [`GET /api/chatbot/history`](#get-apichatbothistory)

#### POST /api/chatbot/send

Ask general BookingCare questions. When AI is enabled, the message and up to four recent assistant turns are sent to OpenAI. Keep personal and medical details out of the chat. The source field is ai for an AI-generated reply or help for the built-in fallback.

**Access** · Bearer

**Request body**

- `message` (required) string (max 1000 characters)

```json
{
  "message": "How do I book care?"
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "chat": {
    "chatId": 53,
    "userId": 7,
    "role": "user",
    "kind": "assistant",
    "message": "How do I book care?",
    "reply": "Open the provider profile to request a booking.",
    "createdAt": "2026-12-08T10:30:00.000Z"
  },
  "source": "help"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"Message must be between 1 and 1000 characters"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"A valid account is required"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### POST /api/chatbot/send-reason

Submit a support message and store it in assistant history. Available to users. The support message is saved before the server attempts a confirmation email.

**Access** · Bearer

**Request body**

- `message` (required) string (max 1000 characters)

```json
{
  "message": "I need help updating my booking."
}
```

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Reason submitted successfully",
  "chat": {
    "chatId": 53,
    "userId": 7,
    "role": "user",
    "kind": "support",
    "message": "I need help updating my booking.",
    "reply": "Your request has been submitted successfully.",
    "createdAt": "2026-12-08T10:30:00.000Z"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"success":false,"message":"User email not found"}` |
| `400` | `{"success":false,"message":"Message must be between 1 and 1000 characters"}` |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Only users can send support requests"}` |
| `403` | `{"success":false,"message":"A valid account is required"}` |
| `404` | `{"success":false,"message":"User not found"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### GET /api/chatbot/history

Get your chatbot and support history.

**Access** · Bearer

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "chats": [
    {
      "chatId": 53,
      "userId": 7,
      "role": "user",
      "kind": "assistant",
      "message": "How do I book care?",
      "reply": "Open the provider profile to request a booking.",
      "createdAt": "2026-12-08T10:30:00.000Z"
    }
  ]
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"A valid account is required"}` |
| `500` | `{"success":false,"message":"Server error"}` |

### Push notifications

- [`POST /api/notification/save-token`](#post-apinotificationsave-token)
- [`POST /api/notification/send-user`](#post-apinotificationsend-user)
- [`POST /api/notification/send-multiple`](#post-apinotificationsend-multiple)
- [`POST /api/notification/broadcast`](#post-apinotificationbroadcast)

#### POST /api/notification/save-token

**Access** · Public

**Request body**

- `userId` (required) ObjectId
- `token` (required) string

```json
{
  "userId": "507f1f77bcf86cd799439011",
  "token": "example-fcm-registration-token"
}
```

**Success response · HTTP 200**

```json
{
  "message": "FCM token saved successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `400` | `{"message":"Missing data"}` |
| `500` | `{"message":"Server error"}` |

#### POST /api/notification/send-user

**Access** · Public

**Request body**

- `userId` (required) ObjectId
- `title` (required) string
- `body` (required) string

```json
{
  "userId": "507f1f77bcf86cd799439011",
  "title": "Booking updated",
  "body": "Check your booking status."
}
```

**Success response · HTTP 200**

```json
{
  "message": "Notification sent to user"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `404` | `{"message":"User or token not found"}` |
| `500` | `{"message":"Notification failed"}` |

#### POST /api/notification/send-multiple

**Access** · Public

**Request body**

- `userIds` (required) array of ObjectId
- `title` (required) string
- `body` (required) string

```json
{
  "userIds": [
    "507f1f77bcf86cd799439011"
  ],
  "title": "Booking updated",
  "body": "Check your booking status."
}
```

**Success response · HTTP 200**

```json
{
  "message": "Notifications sent"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `404` | `{"message":"No valid tokens found"}` |
| `500` | `{"message":"Failed to send notifications"}` |

#### POST /api/notification/broadcast

**Access** · Public

**Request body**

- `title` (required) string
- `body` (required) string

```json
{
  "title": "Service update",
  "body": "New appointment slots are available."
}
```

**Success response · HTTP 200**

```json
{
  "message": "Broadcast sent successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `404` | `{"message":"No users with tokens"}` |
| `500` | `{"message":"Broadcast failed"}` |

### Web notifications

- [`GET /api/web-notification`](#get-apiweb-notification)
- [`PUT /api/web-notification/read/{id}`](#put-apiweb-notificationreadid)
- [`PUT /api/web-notification/read-all`](#put-apiweb-notificationread-all)
- [`DELETE /api/web-notification/{id}`](#delete-apiweb-notificationid)

#### GET /api/web-notification

**Access** · User or provider

**Path and query parameters**

- `page` integer (query), default `1`
- `limit` integer (query), default `10`

**Example URL** · `/api/web-notification?page=1&limit=10`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "role": "user",
  "recipientId": 7,
  "notifications": [],
  "unreadCount": 0
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `403` | `{"success":false,"message":"Invalid role"}` |
| `500` | `{"success":false,"message":"Server error"}` |

#### PUT /api/web-notification/read/{id}

**Access** · User or provider

**Path and query parameters**

- `id` (required) ObjectId (path)

**Example URL** · `/api/web-notification/read/507f1f77bcf86cd799439011`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Notification marked as read",
  "notification": {
    "_id": "507f1f77bcf86cd799439011",
    "notificationId": 18,
    "recipient": 7,
    "sender": 12,
    "type": "BOOKING_APPROVED",
    "title": "Booking updated",
    "message": "Check your booking status.",
    "isRead": true,
    "createdAt": "2026-12-08T10:30:00.000Z"
  }
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `404` | `{"success":false,"message":"Notification not found or not authorized"}` |
| `500` | `{"success":false,"message":"Error updating notification"}` |

#### PUT /api/web-notification/read-all

**Access** · User or provider

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "All notifications marked as read"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `500` | `{"success":false,"message":"Error updating notifications"}` |

#### DELETE /api/web-notification/{id}

**Access** · User or provider

**Path and query parameters**

- `id` (required) ObjectId (path)

**Example URL** · `/api/web-notification/507f1f77bcf86cd799439011`

**Request body**

No request body.

**Success response · HTTP 200**

```json
{
  "success": true,
  "message": "Notification deleted successfully"
}
```

**Failure responses**

| HTTP status | JSON response |
| --- | --- |
| `401` | `{"success":false,"message":"Authorization token missing or invalid"}` |
| `401` | `{"success":false,"message":"Token is invalid or expired"}` |
| `404` | `{"success":false,"message":"Notification not found or not authorized"}` |
| `500` | `{"success":false,"message":"Delete failed"}` |
