---
sidebar_position: 3
---

# Radio Air Traffic Control

Turn your existing analog radios into modern devices that enable bidirectional communication, allowing digital inputs to trigger voice notifications and vice versa - supporting real-time notifications and task management. 

## Key Features
Convert digital help requests into audio notifications for associates, who can update request statuses with voice commands.
- Turn digital inputs into voice notifications.
- Manage tasks with voice prompts.
- Push real-time updates to customer devices.
- Integration with Call for Help, Curbside and Order Up.

Before you turn on any of these integrations, complete the [Frontline Hero Initial Configuration](./settings.md#frontline-hero-initial-configuration). This sets up MyStore to send requests to SYNQ Radio and connects SYNQ Radio to MyStore.

## Call for Help Integration

To turn on Call for Help over the radio and choose what gets announced, see [Call for Help Announcements](./settings.md#call-for-help-announcements).

By default the following Call for Help events get announced over the radio:
- `created` New request
- `escalated` Escalated request
- `cancelled` Customer cancelled request

The full list of available Call for Help events that can be announced are:
- `created` New request
- `escalated` Escalated request
- `claimed` An associate claimed the request
- `on_the_way` An associate is on the way to service the request
- `completed` An associate completed the request
- `cancelled` Customer cancelled request
- `timed_out` A request was not serviced and has timed out

You can also announce repeat alerts for requests that are still waiting. See [Call for Help Announcements](./settings.md#call-for-help-announcements).

### Associate Voice Actions
An associate can claim a Call for Help request by speaking numerous variations of the following into their radio:
- I'm on it
- I've got it
- I'll do it

An associate can indicate that they are on their way to service a Call for Help request by speaking numerous variations of the following into their radio:
- I'm on my way
- I'm on my way to `<button-name>`
  - Where `<button-name>` is the name of the call button.
- I'm heading there now

When an associate says they are on their way, the request is automatically completed after 60 seconds by default. To change or turn off this delay, see [Call for Help Announcements](./settings.md#call-for-help-announcements).

## Curbside Integration

To turn on Curbside over the radio and choose what gets announced, see [Curbside Announcements](./settings.md#curbside-announcements).

By default the following Curbside events get announced over the radio:
- `created` New request
- `unreviewed_escalation` A request has not been reviewed and was escalated

The full list of available Curbside events that can be announced are:
- `created` New request
- `claimed` An associate claimed the request
- `completed` An associate completed the request
- `unreviewed_escalation` A request has not been reviewed and was escalated
- `undelivered_escalation` A request has not been delivered and was escalated

## Order Up Integration

To turn on Order Up over the radio, see [Order Up Announcements](./settings.md#order-up-announcements).

Order Up announces when new orders are created.

## Twilio Webhook Integration
You can use Twilio webhooks to relay text messages to a Twilio number to SYNQ Radio and announce the message over the radio.

1. Sign into the [Twilio Console](https://console.twilio.com/)
2. Select an existing number or create a new one
    - The number must have the `SMS` capability
3. Select the __Configure__ tab
4. Scroll down to __Messaging Configuration__
5. Configure:
   - __A call comes in__: `Webhook`
   - __URL__: `your-synq-radio-instance.domain.com/webhooks/incoming/twilio/<edge-id>`
     - Where `<edge-id>` is the unique ID of your edge device
   - __HTTP__: `HTTP Post`

:::tip
Alternatively you can define these settings in a reusable __Messaging Service__ and assign it to the number.
:::
