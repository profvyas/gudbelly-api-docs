# External partner event stream (Server-Sent Events)

Partners can open a **long-lived HTTP connection** that receives **push notifications** when certain backend actions occur. The API uses **Server-Sent Events (SSE)** with `Content-Type: text/event-stream`.

## Endpoint

| Item | Value |
|------|--------|
| **Method / path** | `GET /api/v1/external/events` |
| **Base URL** | Your deployed API host (e.g. `https://api.example.com`) |
| **Authentication** | Same **`WEBHOOK_API_KEY`** as other external APIs (`process.env.WEBHOOK_API_KEY` on the server) |

## Authentication

The middleware accepts the API key in this order:

1. Header **`x-api-key`**
2. Header **`api-key`**
3. Header **`Authorization`** (value compared as-is to the configured key)
4. **GET only:** query parameter **`api_key`** (required for browser `EventSource`, which cannot set custom headers)

Invalid or missing key returns **401 JSON** (not an SSE stream).

## SSE wire format

Each pushed message uses the standard SSE shape:

```text
event: <event_name>
data: <json_payload>

```

- **`event:`** - logical event name (see below). Omit parsing as generic `message` only if you subscribe to the default channel; prefer listening by `event` name.
- **`data:`** - single-line JSON object (stringified).
- Blank line - message terminator.

**Comment lines** (ignored by clients, used for keepalive):

```text
: keepalive

```

## Connection lifecycle

1. Client opens `GET /api/v1/external/events` with a valid API key.
2. Server responds with `text/event-stream` and immediately sends **`event: connected`** once.
3. Approximately every **30 seconds**, the server may send **`: keepalive`** so intermediaries (proxies, load balancers) do not close idle connections.
4. When the server emits a business event, all **currently connected** clients receive it (broadcast fan-out).
5. When the client disconnects, the server closes the response.

## Event reference

### `connected`

Sent once when the subscription is registered.

**`data` JSON:**

| Field | Type | Description |
|-------|------|-------------|
| `message` | string | e.g. `"subscribed"` |
| `timestamp` | string | ISO-8601 |

### `order_status_changed`

Emitted each time an order moves to one of the statuses below, whether the change comes from the normal order flow or is made by hand by the Gudbelly team. Use this event to keep the order status shown to your customers up to date.

**`data` JSON:**

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | string | Business order id (e.g. `GUD-ORD-0058`). |
| `partnerStatus` | string | New status, one of the values below. |
| `timestamp` | string | ISO-8601, UTC. When the event was sent. |

**`partnerStatus` values:**

| Value | Meaning |
|-------|---------|
| `approved` | The order is accepted and being made, or has resumed after a hold. |
| `on_hold` | The order is paused. |
| `packed` | Everything is packed. |
| `ready` | Waiting for the rider. A rider may not be assigned yet. |
| `out_for_delivery` | The rider has left with the order. |
| `delivered` | Handed to the customer. |
| `cancelled` | The order won't be delivered. |

**Example:**

```text
event: order_status_changed
data: {"orderId":"GUD-ORD-0058","partnerStatus":"out_for_delivery","timestamp":"2026-12-29T07:42:57.762Z"}

```

**Handling notes:**

- **`packed` and `ready` usually arrive together.** Both are sent, in that order, when the warehouse finishes scanning the order.
- **Statuses can be skipped.** Show the latest status received and do not wait for every step.
- **Holds send `on_hold`, then `approved` when the order resumes.** That second `approved` is not a new order or a second approval, so do not repeat one-time actions such as customer notifications.
- **Statuses can repeat or go back.** For example, an order held after `ready` sends `on_hold` and `approved`, and may then send `packed` and `ready` again.
- **New orders send no event** until they are approved.
- **Missed events are not resent.** Changes made while you are disconnected are not delivered after you reconnect. See [Recover missed events](#recover-missed-events).
- **Related events are still sent.** `order_fulfilled` accompanies `ready` when an order is fully fulfilled in the warehouse, and `order_delivered` accompanies `delivered` when a rider completes the delivery. Their `orderStatus` field can use different names (e.g. `rider_assigned` instead of `ready`), so use `partnerStatus` from `order_status_changed` for the status you display.

### `order_fulfilled`

Emitted when an order is **fully** warehouse-fulfilled (`POST /api/v1/fulfillOrder` completes with all lines satisfied, after the order is saved). Includes the full order document.

**`data` JSON:**

| Field | Type | Description |
|-------|------|-------------|
| `orderStatus` | string | Order status after save (e.g. `rider_assigned` when fully fulfilled). |
| `order` | object | Full order as plain JSON (`toObject`-style). |
| `orderId` | string | Business order id (e.g. `GUD-ORD-0001`). |
| `riderId` | string \| null | Assigned rider Mongo id string, if nearest-rider assignment succeeded. |
| `distanceKm` | number \| null | Haversine distance used for assignment, if a rider was assigned. |
| `timestamp` | string | ISO-8601 |

### `order_delivered`

Emitted when a rider marks delivery complete and the order is updated to **delivered**, either in FilFlo or through a [rider tracking](RIDER-TRACKING.md) update from your delivery app.

**`data` JSON:**

| Field | Type | Description |
|-------|------|-------------|
| `orderStatus` | string | e.g. `delivered` |
| `order` | object | Full order after update. |
| `orderId` | string | Business order id. |
| `riderId` | string | Rider id from the request: the FilFlo rider id, or your own rider id for [rider tracking](RIDER-TRACKING.md) updates. |
| `timestamp` | string | ISO-8601 |

### `inventory_inward`

Emitted when a batch **inventory inward** (QR/EAN scan inward) succeeds, **before** the inventory activity log row is written. Aligns with the same product lines and notes used for logging.

**`data` JSON:**

| Field | Type | Description |
|-------|------|-------------|
| `activity_type` | string | `INVENTORY_INWARD` |
| `destination_location` | string | `INVENTORY` |
| `productDetails` | array | Line items: `product_id`, `sku_code`, `quantity`, `unit_of_measure`, `qr_codes`, `scanned_codes_breakdown`. |
| `notes` | string | Human-readable summary (QR/EAN scan counts). |
| `timestamp` | string | ISO-8601 |

> **Note:** Additional fields may be added later; clients should tolerate unknown properties.

## Recover missed events

> **Not live yet.** FilFlo will confirm when the status endpoint is available.

After a disconnect, look up the current status of your open orders:

1. Reconnect to the event stream and wait for `connected`. Do this first, so no change is lost while you catch up.
2. For each order that you have not yet recorded as `delivered` or `cancelled`, call the status endpoint.
3. For each order, keep the status with the latest `timestamp`, whether it came from an event or from the endpoint.

Do the same when your app starts. You get the current status only, not the steps in between.

This covers order status. The endpoint does not return the other details in `order_fulfilled` and `order_delivered`. After missing `inventory_inward` events, get the current stock from `GET /api/v1/external/products/availability`.

### Get order status

```http
GET /api/v1/external/orders/{orderId}/status
x-api-key: YOUR_API_KEY
```

```bash
curl "https://backend.gudbelly.filflo.in/api/v1/external/orders/GUD-ORD-0058/status" \
  -H "x-api-key: YOUR_API_KEY"
```

**Response (`200`):**

```json
{
  "success": true,
  "message": "Order status fetched successfully.",
  "timestamp": "2026-12-29T07:45:10.120Z",
  "data": {
    "orderId": "GUD-ORD-0058",
    "partnerStatus": "out_for_delivery",
    "timestamp": "2026-12-29T07:45:10.120Z"
  }
}
```

`data` has the same fields as [`order_status_changed`](#order_status_changed):

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | string | Business order id |
| `partnerStatus` | string \| null | Current status, with the same values as in the event. `null` means the order is waiting for approval. |
| `timestamp` | string | ISO-8601, UTC. When the status was looked up, not when it changed. |

**Errors:**

| HTTP status | Code | Meaning | What to do |
|-------------|------|---------|------------|
| 401 | None | The API key is missing or wrong | Check the `x-api-key` header |
| 404 | `ORDER_NOT_FOUND` | FilFlo has no order with this ID | Check the order ID |
| 500 | `SERVER_ERROR` | Something failed in FilFlo | Retry after a few seconds |

## Client examples

### curl (manual testing)

Use **`curl.exe`** on Windows so you get real curl (not PowerShell aliases). **`-N`** disables buffering so events print as they arrive:

```bash
curl.exe -N -H "x-api-key: YOUR_WEBHOOK_API_KEY" "https://YOUR_HOST/api/v1/external/events"
```

### Browser (`EventSource` + query key)

```javascript
const base = "https://YOUR_HOST";
const key = encodeURIComponent("YOUR_WEBHOOK_API_KEY");
const es = new EventSource(`${base}/api/v1/external/events?api_key=${key}`);

es.addEventListener("connected", (e) => {
  console.log("connected", JSON.parse(e.data));
});

es.addEventListener("order_status_changed", (e) => {
  const { orderId, partnerStatus, timestamp } = JSON.parse(e.data);
  console.log("order_status_changed", orderId, partnerStatus, timestamp);
});

es.addEventListener("order_fulfilled", (e) => {
  console.log("order_fulfilled", JSON.parse(e.data));
});

es.addEventListener("order_delivered", (e) => {
  console.log("order_delivered", JSON.parse(e.data));
});

es.addEventListener("inventory_inward", (e) => {
  console.log("inventory_inward", JSON.parse(e.data));
});

es.onerror = (err) => {
  console.error("SSE error", err);
};
```
