---
sidebar_position: 2
---

# FAQ

Common questions about what Call for Help can do, with links to the details.

## Customer Experience

### Do customers need an app to ask for help?
No. Customers press a [call button](./call-buttons.md), or scan a [digital call button](./digital-call-buttons.md) QR code with their own phone. The QR code opens a web page in the phone's browser, so there's nothing to install. See [Customer Experience](./intro.md#customer-experience).

### Can we create a QR code that customers scan to request help?
Yes. That's exactly what a [digital call button](./digital-call-buttons.md) is. Create one in MyStore, choose the options customers can pick from, then download the QR code to print on signage. See [Create a Digital Call Button display](./digital-call-buttons.md#create-a-digital-call-button-display).

### What's the difference between call buttons and digital call buttons?
A [call button](./call-buttons.md) is a physical, battery-powered button the customer presses. It sends a single, preset request, and its lights show the customer the request's progress. A [digital call button](./digital-call-buttons.md) is a QR code that opens a web page where the customer chooses from up to four types of help, or types their own request if you allow [custom input](./digital-call-buttons.md#custom-input). Both deliver requests to staff in the same way.

### Can we use call buttons and QR codes in the same store?
Yes. You can use physical [call buttons](./call-buttons.md) in some areas and [digital call buttons](./digital-call-buttons.md) in others. Requests from both reach staff the same way, follow the same escalation settings and appear together in [reporting](./reporting.md).

### Can customers see the progress of their request?
Yes. On a digital call button, a tracking page shows when the request is received, claimed and when an associate is on the way. You can also show customers when their request has been escalated. See [Customer Experience](./digital-call-buttons.md#customer-experience) and [Customer Facing Escalations](./digital-call-buttons.md#customer-facing-escalations). On a call button, the button's lights show the request's progress.

### Can we brand the customer page and choose the options customers see?
Yes. Add your logo and brand colors to the digital call button pages, and adjust the styling further if needed. See [Branding](./digital-call-buttons.md#branding). The options customers choose from are [prompts](./settings.md#prompts) that you write, either for one store or for your whole organization.

## Hardware and Setup

### Can the physical call buttons be branded?
Yes. The label on the front of each call button gives customers instructions and can include your store's branding. You can also place signage near buttons to draw customers to them. See [Button Label](./call-buttons.md#button-label) and [Button Signage](./call-buttons.md#button-signage).

### How many call buttons do we need, and where should they go?
It depends on your store. Place buttons where customers most often need help, such as service desks and specialized departments, and put them in the same spot in each aisle so customers know where to look. See [Common Deployments](./call-buttons.md#common-deployments) and [Example button deployments](./call-buttons.md#example-button-deployments) for layouts of 5 and 10 buttons in hardware and grocery stores.

### What do call buttons need for power and network?
Call buttons run on 4 AA batteries, and each button's last reported battery level is shown in MyStore. The buttons talk wirelessly to a Call Button Hub, which needs an Ethernet connection with Power over Ethernet (PoE) and outbound access to SYNQ's cloud services. Very large stores, or stores with wireless interference, may need more than one hub. See [Requirements](./call-buttons.md#requirements), [Hardware Networking](./call-buttons.md#hardware-networking) and [Battery Level](./call-buttons.md#battery-level).

### Can sensors or other devices create requests?
Yes. [Pulse IoT devices](./pulse-iot-devices.md) use the same hardware as call buttons to alert staff when a sensor is triggered, such as a door opening, a temperature change or a shopping basket stack running low. Staff can acknowledge these alerts, or you can simply record them without asking staff to act. See [Staff Actions](./settings.md#staff-actions).

## Staff and Notifications

### How are associates notified of a request?
Requests are delivered to the communication platform your staff already use, such as Microsoft Teams or Zebra Workcloud Sync, and can also be announced over two-way radios with [SYNQ Radio](../radio/radio-atc.md). Associates learn which button the request came from, where the customer is and what they need, then claim it so the rest of the team knows it's handled. See [Associate Experience](./intro.md#associate-experience) and [Communication Platform](../requirements.md#communication-platform).

### Do staff need a SYNQ app to respond to requests?
No. Staff respond from the communication platform they already use. For example, they claim a request from an interactive adaptive card in Microsoft Teams, from a To-Do in Zebra Workcloud Sync, or by voice over a two-way radio with [SYNQ Radio](../radio/radio-atc.md). See [Communication Platform](../requirements.md#communication-platform).

### Can requests be announced over our two-way radios?
Yes. SYNQ Radio reads requests aloud over the radio, and associates can claim them by voice, for example by saying "I've got it". See [Radio Air Traffic Control](../radio/radio-atc.md).

### Can different requests go to different teams?
Yes. Each call button and digital call button can send requests to its own channel, such as Automotive, Deli or Paint, and its escalations to a separate management channel. Anything without its own channel goes to your default channels. See [Channels](./settings.md#channels).

### Can staff send common tasks to each other?
Yes. A [dispatch board](./dispatch-boards.md) is a staff-facing page with a grid of buttons for common tasks, such as requesting cashier backup or calling for help at the receiving dock. Pressing a button sends the task to the right team, just like a customer request. Share a link to the board with your staff, or have them open it from the __SYNQ Apps__ tab in Microsoft Teams. Only signed-in staff can open a dispatch board, so customers can't use it.

### How do we know an associate actually reached the customer?
Turn on [Scan to Complete](./settings.md#scan-to-complete). The associate must scan the barcode on the call button or display the request came from before they can complete it, which they can only do by going there. Associates without a scanner can type the code printed below the barcode instead. This also records accurate arrival times for reporting. Scan to Complete is available on Microsoft Teams and Zebra Workcloud Sync.

## Escalations and Reporting

### What happens if no one responds?
You can [escalate](./settings.md#escalations) the request to managers or supervisors after a set number of minutes, and send [repeating alerts](./settings.md#repeating-alerts) to staff and managers until it's handled. Requests that go unanswered for too long are archived after the [request expiry](./settings.md#request-expiry) time, so they stop cluttering active notifications but still count in your reports.

### Can we track response times and how requests were resolved?
Yes. The Call for Help dashboard shows request counts, average response time, escalations, the most active buttons and which staff handled each request. Associates can record how each request ended, such as whether the customer made a purchase, by choosing an [outcome](./settings.md#outcomes). You can export the data to CSV. See [Reporting and Analytics](./reporting.md).
