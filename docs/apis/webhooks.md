---
sidebar_position: 10
---

# Webhooks
Webhooks provide a way for notifications to be delivered to an external web server whenever certain events occur in SYNQ.

SYNQ supports webhooks for a variety of events.

## Enable Webhooks
To enable webhooks:
1. Sign into __MyStore__ as a Location Administrator
1. Select __Location Config__
1. Scroll down to __Webhooks__
1. Set the __Webhook URL__ setting to the URL of your application that will receive the webhook request
1. Enable webhooks for the desired applications:
    - [x] Call for Help
    - [x] Curbside
1. Click __Update Location Settings__

## Event Payloads
SYNQ provides the following webhook event payloads as `application/json` data.
### Call for Help
```json
{
    "type": "callforhelp",
    "created_at": "2024-11-13T17:42:44Z",
    "status": "created|escalated|claimed|on_the_way|completed|timed_out|cancelled",
    "repeat_info": null,
    "details": {
        "type": "display|call_button",
        "name": "Call button 1",
        "option_text": "Request to speak to a manager",
        "option_prompt": "A customer would like to speak with a manager",
    },
    "internal_location_id": 1,
    "internal_id": 999,
    "store_number": "001",
    "message": "A new Call for Help Request has been created.",
    "uuid": "00000000-0000-0000-0000-000000000000"
}
```

#### Repeating Alerts
When a [repeating alert](../call-for-help/settings.md#repeating-alerts) is sent, the Call for Help event includes `repeat_info`. For all other events it is `null`.
```json
"repeat_info": {
    "reason": "unclaimed|pending_ontheway|pending_completed",
    "level": "standard_alert|escalation_alert",
    "count": 1
}
```
- `reason`: the stage the request is in.
- `level`: whether this is a standard or an escalation alert.
- `count`: the number of this alert within the stage, starting at 1.

`status` is the request's current status: `created`, `escalated`, `claimed` or `on_the_way`.

### Curbside
```json
{
    "type": "curbside",
    "created_at": "2024-11-13T17:42:44Z",
    "status": "created|claimed|completed|unreviewed_escalation|undelivered_escalation",
    "details": {
        "order_number": "1234",
        "order_pin": "4321",
    },
    "internal_location_id": 1,
    "internal_id": 999,
    "store_number": "001",
    "message": "A Curbside Customer has arrived to pick up Order <order_number> at <pickup_zone>"
}
```

### OrderUp
```json
{
    "type": "orderup",
    "created_at": "2024-11-13T17:42:44Z",
    "status": "created|reviewed|claimed|picking|fulfilled|completed|cancelled",
    "details": {
        "order_number": "1234",
        "order_uid": "4321",
        "customer_number": "9876",
    },
    "internal_location_id": 1,
    "internal_id": 999,
    "store_number": "001",
    "message": "A Picking Utility Order has been created (Order#: <order_number>)",
    "uuid": "00000000-0000-0000-0000-000000000000"
}
```

### Radio
Radio webhooks are configured per edge device in [Radio Settings](../radio/settings.md#webhooks), where you choose which events each webhook receives. Every Radio payload has the same envelope. The `status` field identifies the event, and `details` always includes the `edge_id` of the device.

#### Transcript Appended
Sent for every entry added to the transcript. This includes speech heard on the radio, as well as messages SYNQ Radio plays over it, such as call button announcements and agent responses.
```json
{
    "type": "radio",
    "created_at": "2024-11-13T17:42:44Z",
    "status": "transcript-appended",
    "details": {
        "edge_id": "6803a571-8904-441d-b2ec-6886e9307635",
        "text": "Cleanup on aisle 4.",
        "actor": "SYNQ Radio (Channel 2)",
        "timestamp": "2024-11-13T17:42:16Z"
    }
}
```
- `text`: The transcript entry.
- `actor`: Who or what the entry came from.
- `timestamp`: When the entry was added to the transcript.

#### Code Word Triggered
Sent when a [code word](../radio/settings.md#code-words) is heard, once its cancel window (if any) has passed without being cancelled.
```json
{
    "type": "radio",
    "created_at": "2024-11-13T17:42:44Z",
    "status": "code-word-triggered",
    "details": {
        "edge_id": "6803a571-8904-441d-b2ec-6886e9307635",
        "name": "Code Red",
        "text": "We have a code red in the parking lot.",
        "actor": "SYNQ Radio Agent (Code Word Module)"
    }
}
```
- `name`: The name of the code word.
- `text`: The transcription that triggered the code word.
- `actor`: Always `SYNQ Radio Agent (Code Word Module)`.

#### Tone Detected
Sent when the edge device hears signalling tones, such as DTMF digits or a radio call alert.
```json
{
    "type": "radio",
    "created_at": "2024-11-13T17:42:44Z",
    "status": "tone-detected",
    "details": {
        "edge_id": "6803a571-8904-441d-b2ec-6886e9307635",
        "toneType": "dtmf",
        "value": "911",
        "tones": [
            { "type": "dtmf", "value": "9", "durationMs": 80, "timestampMs": 1000 },
            { "type": "dtmf", "value": "1", "durationMs": 80, "timestampMs": 1200 },
            { "type": "dtmf", "value": "1", "durationMs": 80, "timestampMs": 1400 }
        ],
        "timestamp": "2024-11-13T17:42:16Z"
    }
}
```
- `toneType`: The type of tone detected. One of:
  - `dtmf`: DTMF digits.
  - `motorola-cls`: A Motorola CLS call alert.
  - `kenwood-pkt300`: A Kenwood PKT-300 call alert.
- `value`: The values of all the tones joined together. For DTMF this is the digits, like `911`. For call alerts it is the call alert code, like `CA-01`.
- `tones`: Each individual tone:
  - `type`: The type of tone.
  - `value`: The digit or call alert code.
  - `durationMs`: How long the tone lasted, in milliseconds.
  - `timestampMs`: When the tone started, in milliseconds since the start of the edge device's audio stream.
- `timestamp`: When the tones were heard.
- `sourceId`: Optional. Present when the tones were heard on an audio source other than the donor radio, such as a [push-to-talk](../radio/settings.md#push-to-talk) channel. It is the ID of that source's transport. Not present for tones heard on the donor radio.

#### Online
Sent when the edge device comes online, for example after a restart or a network outage.
```json
{
    "type": "radio",
    "created_at": "2024-11-13T17:42:44Z",
    "status": "online",
    "details": {
        "edge_id": "6803a571-8904-441d-b2ec-6886e9307635"
    }
}
```

## Validating webhook deliveries
You can use a webhook Verification Token to verify that a webhook delivery came from SYNQ and has not been tampered with.

When enabled, each webhook request is signed with your secret verification token. The server that receives the webhook request can then use the same secret verification token to confirm the authenticity of the request.

### Enable Signed Webhook Requests
To enable signed webhook requests:
1. Sign into __MyStore__ as a Location Administrator
2. Select __Location Config__
3. Scroll down to __Webhooks__
4. Provide a strong secret value for the the __Verification Token__
5. Click __Update Location Settings__

### Validate Signed Webhook Requests
To verify the signature of a webhook request received by your application:
1. Securely make the __Verification Token__ secret value available to your server application.
   - For example, using a environment variable or a key vault.
2. In your request pipeline extract the `x-signature` and `x-timestamp` headers.
   - `x-timestamp` represents the time of the request in the number of seconds since the Unix Epoch (January 1, 1970 GMT) .
   - `x-signature` represents the SHA256 HMAC of the `x-timestamp` value + the raw request body.
3. Verify that the `x-timestamp` matches the current time (within an acceptable tolerance).
4. Verify that the SHA256 HMAC of the `x-timestamp` combined with the received raw request body matches the `x-signature`.

The following is an example implementation that validates a signed request in a NodeJS Express application.
```javascript
import { createHmac, timingSafeEqual } from "crypto";
import express, { json } from "express";

const app = express();
app.use(json({
    verify: (req, res, buf, encoding) => {
        const currentTime = Date.now() / 1000;
        const maxTimeDifference = 60;
        const secretKey = process.env.secretKey;
        if (!secretKey) {
            throw new Error("Missing secretKey");
        }
        const signature = req.headers["x-signature"] as string;
        if (!signature) {
            throw new Error("Missing signature");
        }
        const timestamp = req.headers["x-timestamp"];
        if (!timestamp) {
            throw new Error("Missing timestamp");
        }
        if (Math.abs(currentTime - parseInt(timestamp)) > maxTimeDifference) {
            throw new Error("Expired timestamp");
        }
        const body = buf.toString();
        const message = timestamp + body;
        const serverSignature = createHmac("sha256", secretKey)
            .update(message)
            .digest("hex");
        if (timingSafeEqual(
            Buffer.from(signature, "hex"), 
            Buffer.from(serverSignature, "hex"))
        ) {
            console.log("Valid signature");
        } else {
            throw new Error("Invalid signature");
        }
    },
}));
```