---
sidebar_position: 10
---

# Settings

## Request Expiry
If a call for help request goes unanswered for an extended period of time it is unlikely that the customer is still waiting. These requests represent a failure to help a customer. They should be archived, because they contribute to important metrics, but we want to remove them from the list of active notifications so they don't create a bunch of noise for associates. How long a call for help request can remain active is up to you.

To set the request expiry timeout:
1. Sign into __MyStore__.
2. Select __Call for Help__.
3. Select __Settings__.
4. Scroll down to __Request Expiry__.
5. Select the number of minutes to allow a call for help request to remain active.
6. Click __Save__.

## Escalations
Escalations allow managers and supervisors to receive notifications when call for help requests are not handled in a timely manner by associates.

To enable escalations:
1. Sign into __MyStore__.
2. Select __Call for Help__.
3. Select __Settings__.
4. Scroll down to __Escalation Notifications__.
5. Check the __Send escalation notifications__ checkbox.
6. Select the number of minutes to wait before escalating a call for help request.
7. Set __Escalate until the request is__ to the status a request must reach to avoid an escalation:
    - __Claimed__ (default): escalate requests that haven't been claimed.
    - __On the Way__: escalate requests that haven't been marked as on the way.
    - __Closed__: escalate requests that haven't been completed.
8. Click __Save__.

When an escalated request reaches the selected status, the escalation is cleared and the escalation message is marked as resolved.

:::note
Prompts with the `Staff Action` set to `Done` or `Acknowledge` have no separate claim or on the way step, so they escalate until they are completed, whichever status is selected.
:::

## Repeating Alerts
Repeating alerts send recurring reminders while a call for help request is waiting to be resolved. There are two kinds:
- __Standard alerts__ are sent as replies to the original request message.
- __Escalation alerts__ are sent as replies to the escalation message while the escalation is open. They require [escalation notifications](#escalations).

A request moves through stages based on the `Staff Action` of its prompt. Each stage has its own number of alerts. Alerts for a stage stop as soon as the request moves to the next stage, and the next stage's alerts begin.

| Staff Action | Stages |
| --- | --- |
| Claim & On the Way | Unclaimed → Not yet On the Way → Not yet completed |
| On the Way | Not yet On the Way → Not yet completed |
| Done, Acknowledge | Not yet completed |
| None | No repeating alerts |

To configure repeating alerts:
1. Sign into __MyStore__.
2. Select __Call for Help__.
3. Select __Settings__.
4. Scroll down to __Repeating Alerts__.
5. Under __Standard alerts__, set the __Interval (seconds)__ to how often to send alerts (at least 20 seconds).
6. Set the number of alerts to send while a request is __Unclaimed__, __Not yet On the Way__, and __Not yet completed__ (up to 100 each). Enter 0 to turn off alerts for a stage.
7. Repeat steps 5 and 6 under __Escalation alerts__.
8. Click __Save__.

## Channels
Channels determine where call for help requests are routed. 

Defaults:
- Default Call for Help Channel: The default channel for all call for help requests.
- Default Management Channel: The default channel for all call for help escalations.

Each call button or display you create can override these default channels.

## Prompts
Prompts are simple sentences that provide context to a call for help request. These prompts assist both the customer and the associate.

For call buttons, the a prompt is only a message to the associate. It provides a sentence describing what the call for help request is related to. This message appears in the Microsoft Teams channel (or selected notification channel).

For digital call buttons, where the customer interacts with a web interface, the prompts provide choices for the customer so that they can communicate what type of help they are looking for. The customer's choice appears in the Microsoft Teams channel.

A prompt can be saved to an individual store location, or it can be saved to the organization for use in all store locations.
For example, the following prompts are general and can apply to many stores:
- I would like to speak to a manager.
- I need help with a locking showcase.
- I need help finding a size.
- I would like to report a cleanliness issue.
The following prompts may be quite specific and only apply to one store location:
- Need assistance with live bait.

### Staff Actions
Prompts also define the action buttons presented to your staff. There are several options and which one you select depends on how your Call for Help Call Button or Display is deployed.
    - __Claim & On the Way__
      - Staff see separate __Claim__ and __On the Way__ buttons. 
      - The customer receives status updates when each of these buttons are pressed. 
      - This is the default option.
    - __On the Way__
      - Staff see a single __On the Way__ button.
      - The customer receives a status update when this button is pressed.
    - __Acknowledge__
      - Staff see a single __Acknowledge__ button.
      - This option is often useful for IoT sensor use cases, like a door sensor, where staff don't need to claim or go to the location, but someone does need to acknowledge that they have seen the alert.
    - __Done__
      - Staff see a single __Done__ button. 
      - This option is often useful in staff-facing scenarios where the request represents a task, like collecting shopping carts.
    - __None__
      - Staff do not see any buttons. 
      - This option is often useful for IoT sensor use cases, like a door sensor, where staff don't need to take any actions, but you do want the event recorded.

### Create Prompts
To create a new prompt:
1. Sign into __MyStore__.
2. Select __Call for Help__.
3. Select __Settings__.
4. Scroll down to __Call for Help Prompts__.
5. Click the __＋__ button
6. Check the __Save Option to Organization__ checkbox if you want to make this prompt available to all stores in your organization, otherwise it will only be available to the current store location.
7. Provide the text (__Customer Text__) that will appear for the customer on digital call buttons.
8. Provide the text (__Staff Prompt__) that will appear on the notification presented to staff.
9. Select the buttons (__Staff Actions__) that you want to appear on the notification presented to staff.
10. Click __Create Display Option__.

## Displays
See [Digital Call Buttons](./digital-call-buttons.md).

## Call Buttons
See [Call Buttons](./call-buttons.md).

## Dispatch Boards
See [Dispatch Boards](./dispatch-boards.md).

## Outcomes
Outcomes are simple options presented to store associates to have them indicate how a call for help request was completed.

After the associate indicates they are on the way to help a customer the interface updates to show radio buttons listing the configured outcome options.

If no outcomes are configured, the associate will still have the option to mark a call for help as __Complete__, but they won't be prompted to select an outcome.

### Create Outcomes
To create a new outcome:
1. Sign into __MyStore__.
2. Select __Call for Help__.
3. Select __Settings__.
4. Scroll down to __Call for Help Outcomes__.
5. Click the __＋__ button
7. Provide the text that will appear for the associate.
8. Click __Create Outcome__.
9. Repeat as needed to create the desired list of outcomes.

:::tip
You can click and drag to update the presentation order of the outcomes.
:::

## Scan to Complete
Scan to Complete is an optional flow that replaces explicitly defined outcomes. Instead it prompts the user to scan a barcode on the button that call for help request came from.
Scanning the button requires the associate to visit the physical location of the call button.

Scan to complete also improves the overall data captured for help requests because it provides accurate times of arrival of associates.

### Associate Experience
The following images show the associate experience of scan to complete in Microsoft Teams:
<img src="/img/call-for-help/scan-to-complete-1.jpg" alt="Teams adaptive card showing scan to complete" style={{width: 300}} />
<img src="/img/call-for-help/scan-to-complete-2.jpg" alt="Scan to complete - I've arrived" style={{width: 300}} />
<img src="/img/call-for-help/scan-to-complete-3.jpg" alt="Scan to complete - Did you fnd the customer?" style={{width: 300}} />
<img src="/img/call-for-help/scan-to-complete-4.jpg" alt="Scan to complete - Waiting for scan..." style={{width: 300}} />
<img src="/img/call-for-help/scan-to-complete-5.jpg" alt="Scan to complete - Is the customer buying a product?" style={{width: 300}} />
<img src="/img/call-for-help/scan-to-complete-6.jpg" alt="Scan to complete - Scan complete" style={{width: 300}} />


In the event that the associate responding does not possess a scanner enabled device, there is the option for them to manually enter an alphanumeric code printed below the barcode rather than scanning.
<img src="/img/call-for-help/scan-to-complete-manual.jpg" alt="Scan to complete - Manual entry" style={{width: 300}} />

### Configuration

To enable scan to complete:
1. Sign into __MyStore__.
2. Select __Call for Help__.
3. Select __Settings__.
4. Scroll down to __Call for Help Displays__, __Call for Help Buttons__, or __Call for Help Dispatch Boards__.
5. Click the __⋮__ menu on the desired button or display and select __Edit__
6. Check the __Require Scan to Complete__ checkbox to enable scan to complete.
7. Click __Update__.

:::note
When enabled, scan to complete replaces outcomes.
:::

:::note
Scan to complete is only supported for call buttons and displays that have prompts with the `Staff Action` set to `Claim & On the Way` or `On the Way`.
:::

:::note
Scan to complete is only supported on Microsoft Teams and Zebra Workcloud Sync.
:::
