# Rider tracking integration guide

## How it works

Your delivery app sends one type of request to FilFlo each time a rider is assigned, changes status or moves. FilFlo matches it to the order by order ID and shows the rider on the Orders page.

1. A rider is assigned in your app. Your server sends the rider's details to FilFlo.
2. The rider picks up the order. Your server sends the new status, and the FilFlo order changes to In Transit.
3. While the rider travels, your server sends their location about every 15 seconds.
4. The rider hands over the order. Your server sends the final status, and the FilFlo order changes to Delivered.

FilFlo users open **Track Delivery** on an order to see the rider's name, phone, vehicle, delivery status, expected arrival time and position on a map. The page refreshes every 15 seconds.

## Which orders you can deliver

Send `disallowRiderAssignment: true` when you create every order that your app will deliver. FilFlo then never assigns its own rider, and accepts rider updates from your app.

Without it, FilFlo riders deliver the order and your updates are rejected with `PARTNER_RIDER_NOT_ALLOWED`. If it was left out by mistake, ask your FilFlo contact to disallow rider assignment on the order. They can do this only before a FilFlo rider is assigned and before the order is In Transit.

Once a FilFlo rider is assigned, your updates do not replace them.

## Access

Use the same API key as the other FilFlo external APIs, in the `x-api-key` header. If your team does not have it, ask your FilFlo contact.

Send requests from your server, not from the rider's phone. The key also gives access to products and orders, so it must not be stored in a mobile app.

## Send a rider update

```http
POST https://backend.gudbelly.filflo.in/api/v1/external/orders/{orderId}/rider-tracking
Content-Type: application/json
x-api-key: YOUR_API_KEY
```

`orderId` is the FilFlo order ID, for example `GUD-ORD-0058`. It is `data.orderId` in the response when you create an order, and `orderId` in the [event stream](EXTERNAL-PARTNER-EVENTS-SSE.md).

### Request fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `status` | string | Yes | `assigned`, `pickedup`, `in_transit` or `dropped` |
| `rider.id` | string | Yes | The rider's ID in your app. Always use the same ID for the same rider. |
| `rider.name` | string | First update for a rider | Name shown in FilFlo |
| `rider.phone` | string | First update for a rider | Phone number with country code |
| `rider.vehicleNumber` | string | No | Vehicle registration number |
| `location.latitude` | number | When `status` is `in_transit` | From -90 to 90, sent as a number and not as text |
| `location.longitude` | number | When `status` is `in_transit` | From -180 to 180, sent as a number and not as text |
| `recordedAt` | string | Yes | When this happened on the rider's device, with a timezone: `2026-12-29T10:15:00Z` or `2026-12-29T15:45:00+05:30` |
| `estimatedArrivalAt` | string | No | Expected delivery time, in the same format as `recordedAt` |

### Example: rider assigned

```bash
curl -X POST "https://backend.gudbelly.filflo.in/api/v1/external/orders/GUD-ORD-0058/rider-tracking" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "status": "assigned",
    "rider": {
      "id": "RIDER-17",
      "name": "Ravi Kumar",
      "phone": "+919876543210",
      "vehicleNumber": "GA01AB1234"
    },
    "recordedAt": "2026-12-29T10:00:00Z"
  }'
```

### Example: location update

```json
{
  "status": "in_transit",
  "rider": { "id": "RIDER-17" },
  "location": { "latitude": 15.5312, "longitude": 73.8124 },
  "recordedAt": "2026-12-29T10:15:00Z",
  "estimatedArrivalAt": "2026-12-29T10:40:00Z"
}
```

### Response (200)

```json
{
  "success": true,
  "message": "Rider tracking updated successfully.",
  "timestamp": "2026-12-29T10:15:01.204Z",
  "data": {
    "trackingId": "674a1b2c3d4e5f6789abcdef",
    "orderId": "GUD-ORD-0058",
    "status": "in_transit",
    "orderStatus": "in_transit",
    "locationUpdated": true
  }
}
```

`status` is the delivery status FilFlo now holds, and `orderStatus` is the order's status in FilFlo. `locationUpdated` is `false` when you sent no location, or when FilFlo already has the same or a newer one.

## When to send each status

| Status | Send it when | Effect on the FilFlo order |
|--------|--------------|----------------------------|
| `assigned` | A rider is given the order, or a different rider takes over | None. The rider's details are shown. |
| `pickedup` | The rider collects the order | Changes to In Transit |
| `in_transit` | About every 15 seconds while the rider is travelling | Changes to In Transit, if it was not already |
| `dropped` | The customer has the order | Changes to Delivered |

- **Several orders on one trip:** send a separate request for each order.
- **Changing rider:** send `assigned` with the new rider's full details. After that, updates from the previous rider are rejected.
- **Delivering again:** if FilFlo reopens a delivered order, send `assigned` again to start a new delivery.
- **Skipped steps:** you can skip a status. For example, `dropped` works without an earlier `pickedup`.
- **Late updates:** a delivery status never moves backwards, and an older location never replaces a newer one.
- **Pickup OTP:** FilFlo does not check its pickup OTP for these updates, so your app needs to confirm the pickup.

If you listen to the [event stream](EXTERNAL-PARTNER-EVENTS-SSE.md), you will also receive `order_status_changed` and `order_delivered` for changes your app makes. In `order_delivered`, `riderId` is the rider ID from your app.

## Errors and retries

A rejected update changes nothing in FilFlo. Except for 401, every error from this endpoint has a `code` your app can check:

```json
{
  "success": false,
  "code": "ORDER_NOT_PACKED",
  "message": "This order is not packed in FilFlo yet, so it can't be picked up or delivered.",
  "timestamp": "2026-12-29T10:15:01.204Z"
}
```

| HTTP status | Code | Meaning | What to do |
|-------------|------|---------|------------|
| 400 | `INVALID_REQUEST` | A field is missing or wrong. `message` names it. | Fix the request. Do not retry it unchanged. |
| 401 | None | The API key is missing or wrong | Check the `x-api-key` header |
| 404 | `ORDER_NOT_FOUND` | FilFlo has no order with this ID | Check the order ID |
| 409 | `ORDER_NOT_PACKED` | The warehouse has not finished packing the order in FilFlo, or the order is on hold | Try again later. `assigned` is still accepted. |
| 409 | `PARTNER_RIDER_NOT_ALLOWED` | The order was not created with `disallowRiderAssignment: true`, so FilFlo riders deliver it | Stop sending updates for it, or ask your FilFlo contact to disallow rider assignment |
| 409 | `FILFLO_RIDER_ASSIGNED` | A FilFlo rider already has the order | Stop sending updates for it and contact FilFlo |
| 409 | `RIDER_MISMATCH` | The order belongs to another rider | Send `assigned` for the new rider first |
| 409 | `ORDER_CANCELLED` | The order was cancelled | Stop sending updates for it |
| 409 | `ORDER_DELIVERED` | The order is already delivered | Stop sending updates for it |
| 500 | `SERVER_ERROR` | Something failed in FilFlo | Retry after a few seconds |
| 503 | `TRY_AGAIN` | Several updates for the order arrived together | Retry after a few seconds |

It is safe to send the same update again, so retry after a timeout or a 5xx error. Keep the original `recordedAt` when you retry.

- **Location updates:** do not queue failed ones. Send the next location instead.
- **`assigned`, `pickedup` and `dropped`:** after a timeout, a 5xx error or `ORDER_NOT_PACKED`, keep retrying until FilFlo accepts them. For other errors, follow the table above. A lost `dropped` leaves the order In Transit in FilFlo.

## Test and go live

Agree on a test order with your FilFlo contact. These requests change real orders.

- [ ] Create an order without `disallowRiderAssignment` and check that `assigned` is rejected with `PARTNER_RIDER_NOT_ALLOWED`
- [ ] Create an order with `disallowRiderAssignment: true` and use it for the remaining checks
- [ ] Send `assigned` and check that the rider's details appear under Track Delivery
- [ ] Send `pickedup` and check that the order shows In Transit
- [ ] Send several `in_transit` updates and check that the rider moves on the map
- [ ] Assign a second rider and check that updates from the first are rejected with `RIDER_MISMATCH`
- [ ] Send `dropped` and check that the order shows Delivered
- [ ] Turn off the network on a rider's phone, deliver an order, reconnect, and check that `dropped` still reaches FilFlo
- [ ] Confirm that the API key is stored only on your server
