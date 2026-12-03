---
sidebar_position: 5
---

# Dispatch Boards
Dispatch boards are staff-facing web pages that show a configurable grid of digital call buttons. They give staff a quick way to send common tasks to the right team, such as requesting cashier backup at the front end or calling for help at the receiving dock. Each button press is delivered to staff in the same way as any other Call for Help request.

Dispatch boards are set up much like [digital call buttons](./digital-call-buttons.md).

## Create a Dispatch Board
To create a new dispatch board:
1. Sign into __MyStore__.
2. Select __Call for Help__.
3. Select __Settings__.
4. Scroll down to __Call for Help Dispatch Boards__.
5. Click the __＋__ button.
6. Enter the following information:
   - __Board Name__: The name of the dispatch board.
   - __Default Notification Channel__: Optional. The channel that receives requests from the board's buttons. If not set, the [default Call for Help channel](./settings.md#channels) is used.
   - __Default Escalation Channel__: Optional. The channel that receives escalations for the board's buttons. If not set, the [default management channel](./settings.md#channels) is used.
7. Click __+ Add Button__ to add a button to the board, then enter:
   - __Icon__: The icon shown on the button. Choose one from the list.
   - __Location Name__: Where the task is needed. Staff see this in the request notification.
   - __Prompt__: The [prompt](./settings.md#prompts) that describes the task, and sets the [staff actions](./settings.md#staff-actions) for the request.
   - __Notification Channel__: Optional. Overrides the board's default notification channel for this button.
   - __Escalation Channel__: Optional. Overrides the board's default escalation channel for this button.
   - __Require Scan to Complete__: Requires staff to scan this button's barcode to complete the request. See [Scan to Complete](#scan-to-complete).
8. Repeat step 7 for each button you want on the board.
9. Click __Create Board__.

:::tip
Use the __Notification Channel__ and __Escalation Channel__ of a button to send that task to a different team from the rest of the board. For example, send a "Receiving dock" button to a Receiving channel.
:::

## Edit or Delete a Dispatch Board
1. Sign into __MyStore__.
2. Select __Call for Help__.
3. Select __Settings__.
4. Scroll down to __Call for Help Dispatch Boards__.
5. Click the __⋮__ menu on the desired dispatch board and select __Edit__ or __Delete__.

## Opening a Dispatch Board
To open a dispatch board's web page, click the __⋮__ menu on the dispatch board in __Call for Help Dispatch Boards__ and select __Open__. Share the link to this page with the staff who will use the board.

In Microsoft Teams, staff can also open dispatch boards from the __SYNQ Apps__ tab.

Only staff can open a dispatch board. They must sign in with an [Employee](../mystore/user-management.md#user-types) account or a higher role, so customers can't use the page even if they get the link.

## Scan to Complete
Each dispatch board button has its own barcode. When __Require Scan to Complete__ is checked for a button, staff must scan that barcode to complete the request, which confirms that someone went to where the task was needed.

To get the barcodes to print and post, click the __⋮__ menu on the dispatch board and select __Scan To Complete Barcode__. This option only appears when at least one button requires scan to complete. See [Scan to Complete](./settings.md#scan-to-complete).

## Radio Announcements
Requests from dispatch board buttons can be announced over two-way radios with SYNQ Radio. See [Radio Air Traffic Control](../radio/radio-atc.md).
