# Nudge API Documentation

## Overview
The Nudge API allows users to create, manage, and send reminder notifications (nudges) for events. A nudge serves as a promotional or reminder notification that can be scheduled and associated with specific events or articles.

---

## Data Model

### Nudge Object

```json
{
  "id": "string (UUID)",
  "taggedEventId": "string (UUID)",
  "title": "string (max 60 characters)",
  "coverImage": {
    "url": "string (URL)",
    "filename": "string",
    "size": "number (bytes)",
    "mimeType": "string"
  },
  "scheduledOn": {
    "date": "string (ISO 8601 format: YYYY-MM-DD)",
    "timeFrom": "string (24-hour format: HH:mm)",
    "timeTo": "string (24-hour format: HH:mm)"
  },
  "description": "string (rich text/markdown supported)",
  "minimizedView": {
    "icon": "string (URL or icon identifier)",
    "invitationText": "string (one-line invitation)"
  },
  "status": "string (draft, scheduled, published, expired)",
  "createdAt": "string (ISO 8601 datetime)",
  "updatedAt": "string (ISO 8601 datetime)",
  "createdBy": "string (user ID)"
}
```

### Field Descriptions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String (UUID) | Auto-generated | Unique identifier for the nudge |
| `taggedEventId` | String (UUID) | Yes | ID of the event or article this nudge is associated with |
| `title` | String | Yes | Title of the nudge (max 60 characters) |
| `coverImage` | Object | Yes | Cover image details for the nudge |
| `coverImage.url` | String | Yes | URL where the image is stored |
| `coverImage.filename` | String | Yes | Original filename of the uploaded image |
| `coverImage.size` | Number | Yes | File size in bytes |
| `coverImage.mimeType` | String | Yes | MIME type (e.g., image/jpeg, image/png) |
| `scheduledOn` | Object | Yes | Scheduling information for the nudge |
| `scheduledOn.date` | String | Yes | Date when nudge should be sent (YYYY-MM-DD) |
| `scheduledOn.timeFrom` | String | Yes | Start time for nudge delivery window (HH:mm) |
| `scheduledOn.timeTo` | String | Yes | End time for nudge delivery window (HH:mm) |
| `description` | String | Yes | Detailed description of the nudge |
| `minimizedView` | Object | Yes | Display information when nudge is minimized |
| `minimizedView.icon` | String | Yes | Icon URL or identifier for the nudge |
| `minimizedView.invitationText` | String | Yes | One-line invitation text |
| `status` | String | Auto-managed | Current status of the nudge |
| `createdAt` | String | Auto-generated | Timestamp when nudge was created |
| `updatedAt` | String | Auto-generated | Timestamp when nudge was last updated |
| `createdBy` | String | Auto-set | User ID of the creator |

---

## API Base URL

```
https://api.example.com/v1
```

---

## Authentication

All API requests require authentication using Bearer token:

```
Authorization: Bearer {access_token}
```

---

## API Endpoints

### 1. Create Nudge

**Endpoint:** `POST /nudges`

**Description:** Creates a new nudge for an event or article.

**Request Headers:**
```
Content-Type: application/json
Authorization: Bearer {access_token}
```

**Request Body:**
```json
{
  "taggedEventId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "Join our upcoming workshop!",
  "coverImage": {
    "url": "https://cdn.example.com/images/workshop-cover.jpg",
    "filename": "workshop-cover.jpg",
    "size": 245678,
    "mimeType": "image/jpeg"
  },
  "scheduledOn": {
    "date": "2026-01-15",
    "timeFrom": "09:00",
    "timeTo": "10:00"
  },
  "description": "There's a great workshop on Reflections that's about to happen. Don't miss out on this amazing opportunity!",
  "minimizedView": {
    "icon": "https://cdn.example.com/icons/workshop.png",
    "invitationText": "Ex: There's a great workshop on Reflections that's about to happen. Swipe right to check it out."
  }
}
```

**Success Response:**
- **Code:** `201 Created`
- **Content:**
```json
{
  "success": true,
  "message": "Nudge created successfully",
  "data": {
    "id": "n1u2d3g4-e5f6-7890-abcd-ef1234567890",
    "taggedEventId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Join our upcoming workshop!",
    "coverImage": {
      "url": "https://cdn.example.com/images/workshop-cover.jpg",
      "filename": "workshop-cover.jpg",
      "size": 245678,
      "mimeType": "image/jpeg"
    },
    "scheduledOn": {
      "date": "2026-01-15",
      "timeFrom": "09:00",
      "timeTo": "10:00"
    },
    "description": "There's a great workshop on Reflections that's about to happen. Don't miss out on this amazing opportunity!",
    "minimizedView": {
      "icon": "https://cdn.example.com/icons/workshop.png",
      "invitationText": "Ex: There's a great workshop on Reflections that's about to happen. Swipe right to check it out."
    },
    "status": "scheduled",
    "createdAt": "2026-01-03T10:30:00Z",
    "updatedAt": "2026-01-03T10:30:00Z",
    "createdBy": "user123"
  }
}
```

**Error Responses:**
- **Code:** `400 Bad Request`
```json
{
  "success": false,
  "message": "Validation error",
  "errors": [
    {
      "field": "title",
      "message": "Title exceeds maximum length of 60 characters"
    }
  ]
}
```

- **Code:** `401 Unauthorized`
```json
{
  "success": false,
  "message": "Authentication required"
}
```

- **Code:** `404 Not Found`
```json
{
  "success": false,
  "message": "Tagged event not found"
}
```

---

### 2. Get All Nudges

**Endpoint:** `GET /nudges`

**Description:** Retrieves a list of all nudges with optional filtering and pagination.

**Request Headers:**
```
Authorization: Bearer {access_token}
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `page` | Number | No | Page number (default: 1) |
| `limit` | Number | No | Items per page (default: 10, max: 100) |
| `status` | String | No | Filter by status (draft, scheduled, published, expired) |
| `taggedEventId` | String | No | Filter by event ID |
| `startDate` | String | No | Filter nudges scheduled from this date (YYYY-MM-DD) |
| `endDate` | String | No | Filter nudges scheduled until this date (YYYY-MM-DD) |
| `sortBy` | String | No | Sort field (createdAt, scheduledOn, title) |
| `sortOrder` | String | No | Sort order (asc, desc) |

**Example Request:**
```
GET /nudges?page=1&limit=20&status=scheduled&sortBy=scheduledOn&sortOrder=asc
```

**Success Response:**
- **Code:** `200 OK`
- **Content:**
```json
{
  "success": true,
  "message": "Nudges retrieved successfully",
  "data": {
    "nudges": [
      {
        "id": "n1u2d3g4-e5f6-7890-abcd-ef1234567890",
        "taggedEventId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "title": "Join our upcoming workshop!",
        "coverImage": {
          "url": "https://cdn.example.com/images/workshop-cover.jpg",
          "filename": "workshop-cover.jpg",
          "size": 245678,
          "mimeType": "image/jpeg"
        },
        "scheduledOn": {
          "date": "2026-01-15",
          "timeFrom": "09:00",
          "timeTo": "10:00"
        },
        "description": "There's a great workshop on Reflections...",
        "minimizedView": {
          "icon": "https://cdn.example.com/icons/workshop.png",
          "invitationText": "Ex: There's a great workshop..."
        },
        "status": "scheduled",
        "createdAt": "2026-01-03T10:30:00Z",
        "updatedAt": "2026-01-03T10:30:00Z",
        "createdBy": "user123"
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 5,
      "totalItems": 47,
      "itemsPerPage": 10,
      "hasNextPage": true,
      "hasPreviousPage": false
    }
  }
}
```

**Error Responses:**
- **Code:** `401 Unauthorized`
```json
{
  "success": false,
  "message": "Authentication required"
}
```

---

### 3. Get Nudge by ID

**Endpoint:** `GET /nudges/{nudgeId}`

**Description:** Retrieves a specific nudge by its ID.

**Request Headers:**
```
Authorization: Bearer {access_token}
```

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `nudgeId` | String (UUID) | Yes | The ID of the nudge to retrieve |

**Example Request:**
```
GET /nudges/n1u2d3g4-e5f6-7890-abcd-ef1234567890
```

**Success Response:**
- **Code:** `200 OK`
- **Content:**
```json
{
  "success": true,
  "message": "Nudge retrieved successfully",
  "data": {
    "id": "n1u2d3g4-e5f6-7890-abcd-ef1234567890",
    "taggedEventId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Join our upcoming workshop!",
    "coverImage": {
      "url": "https://cdn.example.com/images/workshop-cover.jpg",
      "filename": "workshop-cover.jpg",
      "size": 245678,
      "mimeType": "image/jpeg"
    },
    "scheduledOn": {
      "date": "2026-01-15",
      "timeFrom": "09:00",
      "timeTo": "10:00"
    },
    "description": "There's a great workshop on Reflections that's about to happen. Don't miss out on this amazing opportunity!",
    "minimizedView": {
      "icon": "https://cdn.example.com/icons/workshop.png",
      "invitationText": "Ex: There's a great workshop on Reflections that's about to happen. Swipe right to check it out."
    },
    "status": "scheduled",
    "createdAt": "2026-01-03T10:30:00Z",
    "updatedAt": "2026-01-03T10:30:00Z",
    "createdBy": "user123"
  }
}
```

**Error Responses:**
- **Code:** `404 Not Found`
```json
{
  "success": false,
  "message": "Nudge not found"
}
```

- **Code:** `401 Unauthorized`
```json
{
  "success": false,
  "message": "Authentication required"
}
```

---

### 4. Update Nudge

**Endpoint:** `PUT /nudges/{nudgeId}`

**Description:** Updates an existing nudge. All fields are optional, only provided fields will be updated.

**Request Headers:**
```
Content-Type: application/json
Authorization: Bearer {access_token}
```

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `nudgeId` | String (UUID) | Yes | The ID of the nudge to update |

**Request Body:**
```json
{
  "title": "Updated: Join our workshop on Reflections!",
  "scheduledOn": {
    "date": "2026-01-16",
    "timeFrom": "10:00",
    "timeTo": "11:00"
  },
  "description": "Updated description with more details about the workshop."
}
```

**Success Response:**
- **Code:** `200 OK`
- **Content:**
```json
{
  "success": true,
  "message": "Nudge updated successfully",
  "data": {
    "id": "n1u2d3g4-e5f6-7890-abcd-ef1234567890",
    "taggedEventId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Updated: Join our workshop on Reflections!",
    "coverImage": {
      "url": "https://cdn.example.com/images/workshop-cover.jpg",
      "filename": "workshop-cover.jpg",
      "size": 245678,
      "mimeType": "image/jpeg"
    },
    "scheduledOn": {
      "date": "2026-01-16",
      "timeFrom": "10:00",
      "timeTo": "11:00"
    },
    "description": "Updated description with more details about the workshop.",
    "minimizedView": {
      "icon": "https://cdn.example.com/icons/workshop.png",
      "invitationText": "Ex: There's a great workshop on Reflections that's about to happen. Swipe right to check it out."
    },
    "status": "scheduled",
    "createdAt": "2026-01-03T10:30:00Z",
    "updatedAt": "2026-01-03T14:45:00Z",
    "createdBy": "user123"
  }
}
```

**Error Responses:**
- **Code:** `400 Bad Request`
```json
{
  "success": false,
  "message": "Validation error",
  "errors": [
    {
      "field": "scheduledOn.date",
      "message": "Scheduled date cannot be in the past"
    }
  ]
}
```

- **Code:** `404 Not Found`
```json
{
  "success": false,
  "message": "Nudge not found"
}
```

- **Code:** `401 Unauthorized`
```json
{
  "success": false,
  "message": "Authentication required"
}
```

- **Code:** `403 Forbidden`
```json
{
  "success": false,
  "message": "You don't have permission to update this nudge"
}
```

---

### 5. Partial Update Nudge

**Endpoint:** `PATCH /nudges/{nudgeId}`

**Description:** Partially updates specific fields of a nudge.

**Request Headers:**
```
Content-Type: application/json
Authorization: Bearer {access_token}
```

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `nudgeId` | String (UUID) | Yes | The ID of the nudge to update |

**Request Body:**
```json
{
  "status": "published"
}
```

**Success Response:**
- **Code:** `200 OK`
- **Content:** (Same structure as Update Nudge response)

**Error Responses:** (Same as Update Nudge)

---

### 6. Delete Nudge

**Endpoint:** `DELETE /nudges/{nudgeId}`

**Description:** Deletes a specific nudge by its ID.

**Request Headers:**
```
Authorization: Bearer {access_token}
```

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `nudgeId` | String (UUID) | Yes | The ID of the nudge to delete |

**Example Request:**
```
DELETE /nudges/n1u2d3g4-e5f6-7890-abcd-ef1234567890
```

**Success Response:**
- **Code:** `200 OK`
- **Content:**
```json
{
  "success": true,
  "message": "Nudge deleted successfully",
  "data": {
    "id": "n1u2d3g4-e5f6-7890-abcd-ef1234567890",
    "deletedAt": "2026-01-03T15:20:00Z"
  }
}
```

**Error Responses:**
- **Code:** `404 Not Found`
```json
{
  "success": false,
  "message": "Nudge not found"
}
```

- **Code:** `401 Unauthorized`
```json
{
  "success": false,
  "message": "Authentication required"
}
```

- **Code:** `403 Forbidden`
```json
{
  "success": false,
  "message": "You don't have permission to delete this nudge"
}
```

---

### 7. Upload Cover Image

**Endpoint:** `POST /nudges/upload-image`

**Description:** Uploads a cover image for a nudge and returns the image URL and metadata.

**Request Headers:**
```
Content-Type: multipart/form-data
Authorization: Bearer {access_token}
```

**Request Body (Form Data):**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | File | Yes | Image file (JPEG, PNG, GIF, max 5MB) |

**Success Response:**
- **Code:** `201 Created`
- **Content:**
```json
{
  "success": true,
  "message": "Image uploaded successfully",
  "data": {
    "url": "https://cdn.example.com/images/abc123-workshop-cover.jpg",
    "filename": "workshop-cover.jpg",
    "size": 245678,
    "mimeType": "image/jpeg",
    "dimensions": {
      "width": 1200,
      "height": 630
    }
  }
}
```

**Error Responses:**
- **Code:** `400 Bad Request`
```json
{
  "success": false,
  "message": "Invalid file type. Only JPEG, PNG, and GIF are allowed"
}
```

- **Code:** `413 Payload Too Large`
```json
{
  "success": false,
  "message": "File size exceeds maximum limit of 5MB"
}
```

---

### 8. Get Nudges by Event

**Endpoint:** `GET /events/{eventId}/nudges`

**Description:** Retrieves all nudges associated with a specific event or article.

**Request Headers:**
```
Authorization: Bearer {access_token}
```

**URL Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `eventId` | String (UUID) | Yes | The ID of the event |

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `status` | String | No | Filter by status |
| `sortBy` | String | No | Sort field (default: scheduledOn) |
| `sortOrder` | String | No | Sort order (asc, desc) |

**Success Response:**
- **Code:** `200 OK`
- **Content:**
```json
{
  "success": true,
  "message": "Event nudges retrieved successfully",
  "data": {
    "eventId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "nudges": [
      {
        "id": "n1u2d3g4-e5f6-7890-abcd-ef1234567890",
        "title": "Join our upcoming workshop!",
        "scheduledOn": {
          "date": "2026-01-15",
          "timeFrom": "09:00",
          "timeTo": "10:00"
        },
        "status": "scheduled"
      }
    ],
    "totalCount": 3
  }
}
```

---

## Status Codes

| Code | Description |
|------|-------------|
| `200` | OK - Request successful |
| `201` | Created - Resource created successfully |
| `400` | Bad Request - Invalid request parameters or body |
| `401` | Unauthorized - Authentication required or failed |
| `403` | Forbidden - Insufficient permissions |
| `404` | Not Found - Resource not found |
| `413` | Payload Too Large - File size exceeds limit |
| `422` | Unprocessable Entity - Validation error |
| `500` | Internal Server Error - Server error |

---

## Validation Rules

### Title
- Required field
- Maximum length: 60 characters
- Cannot be empty or contain only whitespace

### Tagged Event ID
- Required field
- Must be a valid UUID
- Event must exist in the system

### Cover Image
- Required field
- Supported formats: JPEG, PNG, GIF
- Maximum file size: 5MB
- Recommended dimensions: 1200x630 pixels

### Scheduled Date
- Required field
- Must be in ISO 8601 format (YYYY-MM-DD)
- Cannot be in the past (must be today or future date)

### Scheduled Time
- Required fields (timeFrom and timeTo)
- Must be in 24-hour format (HH:mm)
- `timeTo` must be after `timeFrom`
- Time difference must be at least 15 minutes

### Description
- Required field
- Maximum length: 2000 characters
- Supports markdown formatting

### Invitation Text
- Required field
- Maximum length: 150 characters
- One-line text only

---

## Rate Limiting

The API implements rate limiting to ensure fair usage:

- **Standard Users:** 100 requests per minute
- **Premium Users:** 500 requests per minute

Rate limit headers are included in all responses:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1641218400
```

---

## Webhooks (Optional)

Subscribe to webhook events for nudge status changes:

### Available Events
- `nudge.created` - When a new nudge is created
- `nudge.updated` - When a nudge is updated
- `nudge.deleted` - When a nudge is deleted
- `nudge.published` - When a nudge is published
- `nudge.delivered` - When a nudge is delivered to users

### Webhook Payload Example
```json
{
  "event": "nudge.published",
  "timestamp": "2026-01-15T09:00:00Z",
  "data": {
    "nudgeId": "n1u2d3g4-e5f6-7890-abcd-ef1234567890",
    "title": "Join our upcoming workshop!",
    "status": "published"
  }
}
```

---

## Error Handling

All error responses follow a consistent format:

```json
{
  "success": false,
  "message": "Human-readable error message",
  "errorCode": "ERROR_CODE_IDENTIFIER",
  "errors": [
    {
      "field": "fieldName",
      "message": "Specific field error message"
    }
  ],
  "timestamp": "2026-01-03T10:30:00Z"
}
```

---

## Best Practices

1. **Image Upload:** Always upload images first using the `/nudges/upload-image` endpoint before creating a nudge
2. **Date Validation:** Ensure scheduled dates are in the future before submitting
3. **Title Length:** Keep titles concise (under 60 characters) for better display
4. **Error Handling:** Implement proper error handling for all API responses
5. **Authentication:** Store and refresh authentication tokens securely
6. **Rate Limiting:** Implement exponential backoff when rate limits are reached
7. **Caching:** Cache GET responses appropriately to reduce API calls

---

## Example Usage Flow

### Creating a Complete Nudge

```javascript
// Step 1: Upload cover image
const formData = new FormData();
formData.append('image', imageFile);

const uploadResponse = await fetch('https://api.example.com/v1/nudges/upload-image', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN'
  },
  body: formData
});

const imageData = await uploadResponse.json();

// Step 2: Create the nudge
const nudgeData = {
  taggedEventId: 'event-uuid',
  title: 'Join our workshop!',
  coverImage: imageData.data,
  scheduledOn: {
    date: '2026-01-15',
    timeFrom: '09:00',
    timeTo: '10:00'
  },
  description: 'Workshop description...',
  minimizedView: {
    icon: 'icon-url',
    invitationText: 'Join us for an amazing workshop!'
  }
};

const createResponse = await fetch('https://api.example.com/v1/nudges', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_TOKEN'
  },
  body: JSON.stringify(nudgeData)
});

const result = await createResponse.json();
console.log('Nudge created:', result.data.id);
```

---

