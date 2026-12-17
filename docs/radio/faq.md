---
sidebar_position: 2
---

# FAQ

Common questions about what SYNQ Radio can do, with links to the details.

## General

### Will SYNQ Radio work with the radios we already have?
Most likely. SYNQ Radio connects to one of your existing radios, called the donor radio, through a headset jack adapter. There's no need to replace your fleet. See [Supported Radio Models](./intro.md#supported-radio-models). If your model isn't on the list, contact us at contact@synqtech.com. Any radio with an external headset jack can usually be supported.

### What do we need on site?
You need the SYNQ Radio kit, a donor radio, 110V power and an Ethernet connection with outbound internet access. No inbound network access is required. See [Requirements](./intro.md#requirements) and [Installation](./installation.md).

### Can SYNQ Radio connect to our public address system?
Yes. The radio kit can play announcements over the PA and listen to PA pages. See [Public Address Systems](./intro.md#public-address-systems).

### Does SYNQ use our radio data to train AI models?
No. Your data is not used to train AI models, is not sold and is not shared with third parties. See [AI and Data Flows](./ai-data-flows.md#our-commitments).

### Can we use our own AI and speech services?
Yes. Each speech and AI service SYNQ Radio uses can be set to a service your organization operates. See [Using Your Own Services](./ai-data-flows.md#using-your-own-services).

## Transcription and Records

### Can we transcribe our radio traffic for training, audit, HR or future AI projects?
Yes. SYNQ Radio transcribes all traffic heard on the channel, as well as every message it plays over the radio. Administrators and users granted radio permissions can browse transcripts by channel and date in the [Transcript Viewer](./intro.md#transcript-viewer). Transcripts are kept for 1 year by default, and this period can be adjusted.

To send transcripts into your own systems as they happen, such as a data warehouse, HR platform or AI dataset, subscribe to [transcription webhooks](./settings.md#webhooks). You can also download a day or week of transcripts as a CSV file, or retrieve them with the transcript API. See [Transcript Access](./transcript-access.md) for all the options.

### Can we ask questions about our transcripts, or get a regular summary of what happened?
Yes. Radio transcripts are available through a Model Context Protocol (MCP) server. This lets you query them from AI tools such as Claude, Copilot or Codex. See [AI Tools](./transcript-access.md#ai-tools). For example, you could ask "What security incidents came up at the Main Street store last week?"

The same tools can produce a recurring briefing, such as a weekly summary of HR, site security, inventory, conflict and vendor issues across your sites. Many of them can run on a schedule and deliver the result as a document or slide deck.

### Can we keep recordings of radio audio?
Yes, if you opt in. By default, SYNQ Radio converts audio to text and then discards it. You can opt in to storing radio audio for a variety of purposes, for example:
- System diagnostics, to investigate audio quality, transcription accuracy and hardware issues.
- Building a speech-to-text model fine-tuned to your stores' vocabulary and accents.
- Your own use cases, such as training, audits, incident review or civil liability records.

Stored audio is kept for 2 weeks by default, and this period can be adjusted. See [Radio Audio](./ai-data-flows.md#radio-audio).

### Who can see transcripts?
Only Location Administrators, Organization Administrators, and any user explicitly granted the __Radio Viewer__ or __Radio Admin__ permission. You decide who holds those roles and permissions. See [Assign Additional Permissions](../mystore/user-management.md#assign-additional-permissions) and [Access Controls](./ai-data-flows.md#access-controls).

## Keyword Alerts

### Can we be notified immediately when certain words or phrases are said on the radio?
Yes. [Code Words](./settings.md#code-words) watch the transcripts for phrases you define, such as "code red" or "spill". When one is heard, SYNQ Radio can read a response aloud over the radio, post the transcription to a Microsoft Teams channel, or both. The Teams message can include a link to the transcript entry that triggered it. Code words are a good fit for worker safety, site security, loss prevention and other time-sensitive situations. They can include a cancel window in case of a false alarm.

### Can a keyword trigger something other than a Teams message?
Yes, through an integration. [Transcription webhooks](./settings.md#webhooks) send every transcript to an application you control. That application can watch for any phrase and take any action, such as opening a ticket, paging a manager or calling another system's API.

## Sending Messages to Radios

### Can our systems send automated announcements to radios?
Yes. Any system that can make an HTTPS request can use the [Radio API](../apis/radio.md) to have text read aloud over the radio. Examples include corporate notifications, daily safety briefs, task reminders, and weather, transportation or public safety alerts. Scheduled announcements, like a morning safety brief, need a scheduler on your side, such as a workflow tool or scheduled job, that calls the API at the right time.

### Can alerts and escalations from our existing software be announced over the radio?
Yes. SYNQ's own applications connect out of the box. [Call for Help](../call-for-help/intro.md), [Curbside](../curbside/intro.md) and [Order Up](../orderup/intro.md) events can be announced, including Call for Help [escalations](../call-for-help/settings.md#escalations) and [repeating alerts](../call-for-help/settings.md#repeating-alerts). See [Frontline Hero Initial Configuration](./settings.md#frontline-hero-initial-configuration) for setup. Other software can send its alerts through the [Radio API](../apis/radio.md).

### Can a customer or vendor send an alert to our radios and get a response?
Yes. With [Call for Help](./radio-atc.md#call-for-help-integration), a customer presses a call button or scans a code, and the request is announced over the radio. An associate claims it by voice, for example by saying "I've got it", and the customer's device shows that help is on the way. [Curbside](./radio-atc.md#curbside-integration) works the same way for pickup arrivals.

Text messages sent to a Twilio number can also be announced over the radio. See [Twilio Webhook Integration](./radio-atc.md#twilio-webhook-integration).

## Teams and Other Communication Platforms

### Can alerts go to radios and to our other communication tools at the same time?
Yes. Alerts from Call for Help, Curbside and Order Up can be delivered to your communication platform and also announced over the radio. For example, a request can appear in Microsoft Teams as an interactive adaptive card, or in Zebra Workcloud Sync as a To-Do, while it is read aloud to radio users. This suits stores with a mix of devices, such as smartphones, mobile computers, desktops and radios, so everyone gets the alert on the device they carry. See [Communication Platform](../requirements.md#communication-platform) and [Radio Air Traffic Control](./radio-atc.md).

### Which communication platforms does SYNQ work with besides radio?
SYNQ delivers alerts to [Microsoft Teams](../getting-started/microsoft-teams.md), [BlueFletch Messaging](../getting-started/bluefletch.md), [Retail Zipline](../getting-started/retail-zipline.md), [RingCentral](../getting-started/ringcentral.md) and [Zebra Workcloud Sync](../getting-started/zebra-workcloud-sync.md). See [Communication Platform](../requirements.md#communication-platform).

### If an alert goes to several places, does claiming it in one update the others?
Yes. Radio users claim a request by voice, for example by saying "I've got it", and app users claim it on their device. Either way, the request's status is updated everywhere it was delivered, and the customer's device shows that help is on the way. See [Associate Voice Actions](./radio-atc.md#associate-voice-actions).

By default, a claim made in an app is not announced over the radio. To have radio users hear when someone claims a Call for Help request, add the claimed state to the __States to Announce__. See [Call for Help Announcements](./settings.md#call-for-help-announcements).

### Can something said on the radio post a message to Teams?
Yes. A [code word](./settings.md#code-words) can post a message to a Microsoft Teams channel when a phrase is heard. The message can include the transcription, the code word, the radio that heard it and a link that opens the transcript at that moment. See [Code Word Configuration](./settings.md#code-word-configuration).

## Push-to-Talk

### Does SYNQ Radio support push-to-talk over cellular (POC)?
Yes. SYNQ Radio joins your radio channel to a channel on a push-to-talk app, so users on phones, tablets and computers can talk directly with your radio users. See [Push-to-Talk Systems](./intro.md#push-to-talk-systems) and [Push-to-talk configuration](./settings.md#push-to-talk).

### Which push-to-talk platforms can we connect?
SYNQ Radio supports ESChat, Kenwood Boundless PTT, Zebra Workcloud Sync and Zello. See [Push-to-Talk Systems](./intro.md#push-to-talk-systems). If you use another platform, contact us at contact@synqtech.com.

### Do SYNQ Radio's AI features work for push-to-talk users too?
Yes. A connected push-to-talk channel is part of the same conversation as the radio channel. App users can hear the same announcements and agent responses that radio users hear, and their speech is transcribed alongside radio traffic. See [Push-to-Talk Systems](./intro.md#push-to-talk-systems).

### Our app users hear all radio traffic and are turning off notifications. Can they hear only what's relevant to them?
Yes. A [PTT wake phrase](./settings.md#ptt-wake-phrases) opens the connection from the radio to the app only when a radio user says a phrase such as "call supervisor channel". Everything else stays on the radio channel, so app users hear only the traffic meant for them. Messages started from the app are always delivered to the radios.

## AI Assistant and Data Lookups

### Can our staff use a ChatGPT-style assistant over the radio?
Yes. You set up an [AI agent](./settings.md#agents) with a name that acts as its wake word. A radio user says the name, asks a question, and hears the answer read back over the radio. Only speech that follows the wake word is sent to the agent. See [Radio Agent](./radio-agent.md) for an overview, and [AI Agents](./ai-data-flows.md#ai-agents) for how agent data is handled.

### Can we limit what the assistant answers?
Yes. You write the agent's system prompts, which control what topics it handles, how it refuses off-topic questions and how short its answers are. You also choose which data and systems it can reach. Short, direct answers work best over the radio. See [Agent Configuration](./settings.md#agent-configuration) for setting system prompts, and [MCP Servers](./settings.md#mcp-servers) for connecting data and systems.

### Can radio users look up information in our systems of record?
Yes. Agents can connect to your systems through [Model Context Protocol (MCP) servers](./settings.md#mcp-servers), or you can [build your own agent](./settings.md#implementing-a-generic-agent) for full control. This lets associates ask questions like:
- "When is Jordan in next?" (scheduling)
- "Who on shift is forklift certified?" (HR or training records)
- "What's the SOP for a freezer alarm?" (document library)
- "Do we have this part in stock, and where is it?" (inventory, location or parts catalogs)

## Smart Infrastructure

### Can radio commands control smart locks, cameras or other building systems?
Yes, through an integration with the system you want to control. There are two ways to set this up:
- An [AI agent](./settings.md#agents) with an [MCP server](./settings.md#mcp-servers) that can act on the system. Associates speak naturally, for example "lock the back door".
- A [transcription webhook](./settings.md#webhooks) that sends transcripts to your application, which listens for specific phrases and calls the system's API.

There is no out-of-the-box connector for specific lock or camera brands. Contact us at contact@synqtech.com to discuss your systems.

## Languages and Translation

### Can SYNQ Radio run in languages other than English?
Yes. Set the system language and the speech provider language, and choose a voice that matches your region's accent and dialect. See [Setting the Language](./settings.md#setting-the-language).

### Can SYNQ Radio translate between languages in real time?
Yes. Set up an [AI agent](./settings.md#agents) and instruct it to translate in its system prompt. The agent's settings include an example translation prompt to start from. The agent's name and aliases act as wake words, so you can use a word like "translate", or a person's name so that anything said to that person is translated automatically. The [text-to-speech language and voice](./settings.md#setting-the-language) together set the accent and dialect of the spoken translation.
