---
sidebar_position: 9
---

# Settings

Configuration of your SYNQ radio device is managed through the transcript viewer application.

## Signing In
To access the transcript viewer:
1. Sign into __MyStore__ as a Location Administrator or a user with the __Radio Admin__ permission.
2. Select __Radio__.

## Making Changes
1. Select the __Settings__ tab from the sidebar. 
2. Select the desired device. 
3. This loads a read only view of the current settings.
4. Click the __Edit__ button.
5. The settings are now editable.
6. Make the desired changes.
7. Click the __Save__ button to commit your changes.

## Checking Device Status
The __Check Status__ button sends a message to the edge device and displays the response. It is the most direct way to confirm that a device is online and reachable.

To check the status of a device:
1. Select the __Settings__ tab from the sidebar.
2. Select the desired device.
3. Select the __General__ tab.
4. Click the __Check Status__ button.

The device reports:
- __Version__: The software version currently running on the edge device.
- __MAC Address__: The hardware address of the device's network interface.
- __IP Address__: The addresses assigned to the device. Where a device has more than one, the address currently in use is shown in **bold**.

:::note
If the device does not respond it is not reachable. See [Troubleshooting](./troubleshooting.md).
:::

## Adjusting Volume
Setting appropriate volume levels is critical to a well performing system. You want levels to be loud enough to hear, but no so loud that it causes distortion or clipping of the audio signal.

To make volume adjustments:
1. Select the __Audio__ tab.
2. __Speaker Volume__ controls the output volume of the audio played over the donor radio.
3. __Microphone Volume__ controls the capture volume of the audio received by the donor radio.
:::note
The donor radio also has physical volume controls (knobs or buttons). In most cases the volume of the donor radio should be set to 50% or lower.
:::

### Audio Analysis
Audio Analysis is the most reliable way to tune volume levels. It shows you what SYNQ Radio actually heard, rather than leaving you to guess from the quality of the transcriptions.

When Audio Analysis is enabled, entries in the transcript view include an audio player and a waveform visualization of the captured audio. You can play back the capture, inspect its waveform, and download it as a `.wav` file.

To enable Audio Analysis:
1. Sign into __MyStore__ as a Location Administrator or a user with the __Radio Admin__ permission.
2. Select __Radio__.
3. Select the desired channel and date.
4. Click the __⋮__ menu and select __Enable Audio Analysis__.

:::note
Depending on your configured [speech provider](#speech-providers), captured audio is not necessarily a one-to-one match with transcript entries. A single capture may be split across several transcript entries, or a transcript entry may have no capture of its own.
:::

#### Tuning the Volume
The rule of thumb is simple: if the audio sounds bad to you, the speech provider will have a hard time with it too.

1. Enable Audio Analysis as described above.
2. Speak a test phrase, such as "testing-testing 1-2-3", into a second radio.
3. Find the new entry in the transcript view.
   - The transcription may be correct, incorrect, or reported as "Inaudible".
4. Play back the captured audio and look at its waveform.
   - __Good audio__: speech is clearly audible, and the waveform has visible peaks and valleys that stay within the top and bottom of the display.
   - __Too quiet__: speech is faint, and the waveform is a thin band near the centre line.
   - __Clipped__: speech sounds harsh, muddy, or distorted, and the peaks of the waveform are squared off flat against the top and bottom of the display.
5. If the audio is clipped, lower the volume on the donor radio a small amount.
6. Repeat from step 2 until the audio sounds clean and the waveform is no longer flat-topped.
7. Once the donor radio is no longer clipping, use __Microphone Volume__ on the __Audio__ tab to fine tune the level that the radio kit captures.

:::important
Always correct clipping at the donor radio first. Clipping most commonly happens before the radio kit receives the audio, so lowering __Microphone Volume__ only produces quieter clipped audio.
:::

:::note
Clipped audio is harder to transcribe than audio that is slightly too quiet. If you are unsure, err on the quieter side.
:::

Audio Analysis turns itself off automatically after five minutes. If you need more time, enable it again from the __⋮__ menu.

## Setting the Language
The default language is English. Running SYNQ Radio in another language is a matter of setting the language in two places: the system language on the __General__ tab, and the language settings of your [speech provider](#speech-providers) on the __Speech__ tab.

### System Language
The system language controls the language of any messages that SYNQ Radio itself produces, such as a call button announcement.

To set the system language:
1. Select the __General__ tab.
2. Select the desired __Language__.
3. Click __Save__.

### Speech Provider Language
The system language tells SYNQ Radio what to say. The speech provider settings tell the speech-to-text and text-to-speech services how to listen and how to speak. Each provider has its own flavour of configuration, but they all cover the same two things:
- __Speech-to-text language__: A hint to the transcription service about the language you expect to hear on the radio. Without it the service has to guess, and short radio transmissions rarely give it enough to guess well.
- __Text-to-speech language and voice__: The language, and a voice in that language, used for any message read aloud over the radio. The voice determines the accent and dialect of what staff hear, so choose one that matches your region.

To set the speech provider language:
1. Select the __Speech__ tab.
2. Set the language settings for your selected provider __Type__:
   - __Azure__: Set __Language__ and choose a matching __Voice Name__.
   - __Azure OpenAI__: Set __Language__ for speech-to-text and choose a __Voice Name__ for text-to-speech.
   - __Groq__: Set __Language__ for speech-to-text and choose a __TTS Model__ and __Voice__ that support your language.
   - __Composite__: Set the speech-to-text language on the provider selected for speech-to-text, and the text-to-speech language and voice on the provider selected for text-to-speech.
3. Click __Save__.

:::important
Set the language for both speech-to-text and text-to-speech even if your provider uses multilingual models. A multilingual model can recognize and speak many languages, but the language setting is still what tells it which one to expect on the radio and which accent and dialect to use when it responds.
:::

:::note
Keep the system language and the speech provider language aligned. If the system language is French but the text-to-speech voice is English, French announcements are read aloud by an English voice.
:::

## Speech Providers
SYNQ Radio allows you to select your preferred cloud provider for speech-to-text and text-to-speech services.

To change speech provider settings:
1. Select the __Speech__ tab.
2. Select the desired speech provider __Type__.
   - The `Default` provider type is `Azure`
3. Depending on the selected type different provider specific configuration settings appear. 
4. Typically you will need to configure settings such as:
   - Connection information like a URL and API Key.
   - The LLM models to use when transcribing and generating speech.
   - The language to use when transcribing and generating speech.
   - The voice to use when generating speech.
5. Click __Save__.

### Azure
- __Subscription Key__: The Azure subscription key for the speech service.
- __Region__: The Azure [region name](https://aka.ms/csspeech/region). For example, `eastus`.
- __Voice Name__: The [voice name](https://aka.ms/speech/tts-languages). For example, `en-US-JennyNeural`.
- __Language__: The [language](https://aka.ms/speech/tts-languages) of the speech synthesizer. For example, `en-US`.
- __Phrase List__: Words and phrases to help the service recognize terms specific to your stores, such as callsigns, staff names, and place names. Type a phrase and press __Enter__ to add it. Not shown when Azure is used only for text-to-speech in a [Composite](#composite) provider.

### Azure MAI
Azure MAI provides Microsoft's MAI-Transcribe speech-to-text models. It supports speech-to-text only, so it is available as the speech-to-text provider of a [Composite](#composite) provider type, paired with another provider for text-to-speech.
- __Endpoint__: The custom subdomain endpoint of your Azure resource. For example, `https://example-resource.cognitiveservices.azure.com`.
- __Subscription Key__: The Azure subscription key for the resource.
- __Model__: ID of the speech-to-text model to use. One of `mai-transcribe-1.5`, `mai-transcribe-2`, `mai-transcribe-2-streaming` or `mai-transcribe-2.5`. Defaults to `mai-transcribe-1.5`.
- __Language__: The language of the input audio. For example, `en-US`.
- __Phrase List__: Words and phrases to help the service recognize terms specific to your stores, such as callsigns, staff names, and place names. Type a phrase and press __Enter__ to add it.

### Azure OpenAI
- __API Key__: The Azure OpenAI API Key.
- __Endpoint__: The Azure URL endpoint where your OpenAI service is hosted. For example `https://example-resource.cognitiveservices.azure.com`
- __API Version__: The API version to use when communicating with the service.
- __STT Deployment__: ID of the speech-to-text model to use. For example, `gpt-4o-transcribe`.
- __Language__: The ISO-639-1 language of the input audio. For example, `en`.
- __Prompt__: The prompt to provide to the speech service. Write the prompt in the same language as the configured __Language__. A prompt written in a different language can cause the service to transcribe in that language instead.
- __Phrase List__: Words and phrases to help the service recognize terms specific to your stores, such as callsigns, staff names, and place names. Type a phrase and press __Enter__ to add it.
- __TTS Deployment__: ID of the text-to-speech model to use. For example, `gpt-4o-mini-tts`.
- __Voice Name__: The voice name. For example, `alloy`.
- __Instructions__: Additional instructions to control the voice of your generated audio.
- __Speed__: The speed of the generated audio. Select a value from `0.25` to `4.0`. `1.0` is the default.

### Groq
- __API Version__: The API version to use when communicating with the service.
- __Language__: The ISO-639-1 language of the input audio. For example, `en`.
- __STT Model__: ID of the speech-to-text model to use. For example, `whisper-large-v3`.
- __STT Prompt__: Additional instruction to provide to the speech-to-text model. Write the prompt in the same language as the configured __Language__. A prompt written in a different language can cause the model to transcribe in that language instead.
- __TTS Model__: ID of the text-to-speech model to use. For example, `canopylabs/orpheus-v1-english`.
- __Voice__: The voice to use when generating the audio. For example, `troy`.
- __Speed__: The speed of the generated audio.

### Composite
Most speech providers offer both speech-to-text and text-to-speech capabilities. The __Composite__ provider type allows you to select one provider type for speech-to-text and a different type for text-to-speech.

## Frontline Hero
SYNQ Radio can announce requests from Frontline Hero applications like Call for Help, Curbside and Order Up. See [Radio Air Traffic Control](./radio-atc.md) for an overview of how these integrations work over the radio. Complete the [initial configuration](#frontline-hero-initial-configuration) first, then turn on announcements for each application you use.

### Frontline Hero Initial Configuration
First, configure MyStore to send webhooks to SYNQ Radio:
1. Sign into __MyStore__ as Location Administrator.
2. Select __Configure Store__ from the sidebar.
3. Scroll down to the __Webhooks__ section.
4. Provide the __Webhook URL__ with your SYNQ Radio instance URL. For example, 
   - `https://synq-voice.lemonhill-4dfb2d3c.canadacentral.azurecontainerapps.io/webhooks/incoming/frontline-hero`
5. Provide a secret random value for the __Webhook Secret__.
6. Check the desired checkboxes to enable sending webhook requests for the following applications:
   - Call for Help
   - Curbside
   - Picking Utility/Order Up
7. Click __Update Location Settings__ at the bottom of the page.

Next, create a user that SYNQ Radio acts as when it updates requests:
1. Select __Manage Users__ from the sidebar.
2. Follow the instructions to [create a service account](../mystore/user-management.md#service-accounts) and generate a [Personal Access Token](../mystore/user-management.md#personal-access-tokens).

Finally, connect SYNQ Radio to MyStore:
1. Select __Radio__ from the sidebar.
2. Select __Settings__.
3. Select the desired edge device.
4. Click the __Edit__ button.
5. Select the __Frontline Hero__ tab.
6. Enter the __Personal Access Token__ from above as the __User Access Token__.
7. Enter the __Webhook Secret__ from above as the __Webhook Validation Secret__.
8. Click __Save__.

### Call for Help Announcements
To configure Call for Help announcements:
1. Open the __Frontline Hero__ tab of the edge device, as described in [Frontline Hero Initial Configuration](#frontline-hero-initial-configuration).
2. Toggle on announcements for Call for Help.
3. Optionally check the desired __States to Announce__.
   - By default it announces when Call for Help requests are created, escalated, and cancelled.
4. Optionally check the desired __Repeat Alerts to Announce__.
   - By default no repeat alerts are announced.
5. Optionally set __Auto-complete after (seconds)__.
   - When an associate says they are on the way to a Call for Help request, the request is automatically completed after this many seconds. Enter a value from `0` to `600`, where `0` turns off auto-completion. The default is `60` seconds.
6. Click __Save__.

### Curbside Announcements
To configure Curbside announcements:
1. Open the __Frontline Hero__ tab of the edge device, as described in [Frontline Hero Initial Configuration](#frontline-hero-initial-configuration).
2. Toggle on announcements for Curbside.
3. Optionally check the desired __States to Announce__.
   - By default it announces when Curbside requests are created, and unreviewed.
4. Click __Save__.

### Order Up Announcements
To configure Order Up announcements:
1. Open the __Frontline Hero__ tab of the edge device, as described in [Frontline Hero Initial Configuration](#frontline-hero-initial-configuration).
2. Toggle on announcements for Order Up.
   - Order Up only announces when new Order Up orders are created.
3. Click __Save__.

## Agents
SYNQ Radio can talk to a variety of off-the-shelf and custom agents. See [Radio Agent](./radio-agent.md) for an overview of what agents can do and which types are supported. Agent configuration typically requires:
- Name that identifies the agent and acts as a wake word.
- Connection settings like a URL and API Key.
- Model setting that define what type of LLM model to use.
- Messages that represents prompts to to provide to LLM-based models.

### Agent Configuration
To configure an agent:
1. Select the __Agents__ tab.
2. Click the __Add Agent__ button.
3. Select the desired agent __Type__.
   - `Azure OpenAI`
   - `Generic`
   - `OpenAI`
   - `Watson`
4. Configure the settings for the selected type:
   - [Azure OpenAI Agent](#azure-openai-agent)
   - [Generic Agent](#generic-agent)
   - [OpenAI Agent](#openai-agent)
   - [Watson Agent](#watson-agent)
5. Click the __OK__ button on the dialog.
6. Click the __Save__ button on the form to commit your changes.

#### Azure OpenAI Agent
- __Name__: The name of your agent.
- __Aliases__: Alternate names or name spellings of your agent.
- __Endpoint__: The Azure URL endpoint where your agent is hosted. For example `https://example-resource.azure.openai.com/`
- __API Key__: The Azure OpenAI API Key.
- __Deployment__: The name of your Azure OpenAI deployment.
- __Version__: The API version to use when communicating with your agent. For example, `2024-10-21`.
- __Model__: The Model ID used to generate responses. For example, `gpt-4o-mini`.
- __Session Timeout__: The time in seconds that the agent remains active after it is awoken. Once awake, you can continue a conversation with the agent without saying the agent's name or alias each time you address it. The default is 30 seconds.
- Click __Add Message__.
  - Add messages that represent the system prompts for your agent.

Azure OpenAI agents can also use [MCP servers](#mcp-servers).

#### Generic Agent
- __Name__: The name of your agent.
- __Aliases__: Alternate names or name spellings of your agent.
- __Endpoint__: The URL endpoint where your agent is hosted.
- __Secret__: The secret used to apply HMAC signatures to requests from SYNQ Radio to the agent endpoint.

The endpoint must be a service you build to SYNQ Radio's specification. See [Implementing a Generic Agent](#implementing-a-generic-agent).

#### OpenAI Agent
- __Name__: The name of your agent.
- __Aliases__: Alternate names or name spellings of your agent.
- __Endpoint__: The URL endpoint where your agent is hosted.
- __API Key__: The OpenAI API Key.
- __Model__: The Model ID used to generate responses. For example, `gpt-4o-mini`.
- __API Mode__: The OpenAI API used to communicate with your agent.
  - `Chat Completions`: The Chat Completions API. Choose this for services that offer an OpenAI-compatible API, as most support Chat Completions.
  - `Responses`: OpenAI's newer Responses API.
- __Session Timeout__: The time in seconds that the agent remains active after it is awoken. Once awake, you can continue a conversation with the agent without saying the agent's name or alias each time you address it. The default is 30 seconds.
- Click __Add Message__.
  - Add messages that represent the system prompts for your agent.

OpenAI agents can also use [MCP servers](#mcp-servers).

#### Watson Agent
- __Name__: The name of your agent.
- __Service URL__: The base URL for the Watson service where your Watson agent is hosted.
- __Assistant ID__: The ID of your Watson assistant.
- __Environment ID__: The environment ID of the environment where the assistant is deployed.
- __Version__: The API version date to use with the service, in "YYYY-MM-DD" format.

### MCP Servers
Azure OpenAI and OpenAI agents support extensibility with [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers. An MCP server gives an agent tools it can use to look up information or take actions in other systems, such as checking a schedule, searching a parts catalog, or querying inventory.

#### MCP Presets
Presets connect an agent to SYNQ's own MCP servers without any further configuration.
- __MyStore__: Connects the agent to MyStore for your location. This preset uses the __User Access Token__ configured on the [Frontline Hero](#frontline-hero) tab, so set that up first. If no token is configured, the preset is skipped.

#### Adding an MCP Server
To add an MCP server to an agent:
1. Select the __Agents__ tab.
2. Click __Add Agent__ to create an `Azure OpenAI` or `OpenAI` agent, or click the __Edit__ button of an existing one.
3. To use a preset, check it under __MCP Presets__.
4. To use any other MCP server, click __Add MCP Server__ under __MCP Servers__ and configure the following settings:
   - __Name__: A name that identifies the server. It must start with a letter and contain only letters, numbers, hyphens (`-`) and underscores (`_`). For example, `inventory`.
   - __URL__: The URL of the MCP server. It must use `https://`.
   - __Auth Type__: How SYNQ Radio authenticates with the server:
     - `None`: The server doesn't require authentication.
     - `Bearer`: Enter the __Token__. It is sent as an `Authorization: Bearer <token>` header.
     - `API Key`: Enter the __Header__ name and its __Value__. For example, a header of `x-api-key` and a value of your API key.
5. Add more servers if needed. Click the delete button next to a server to remove it.
6. Click the __OK__ button on the dialog.
7. Click the __Save__ button on the form to commit your changes.

Ask the agent a question that needs the new server to confirm it works, and check the response in the [Transcript Viewer](./intro.md#transcript-viewer).

:::note
MCP servers must use the Streamable HTTP transport, and must be reachable over HTTPS from the internet. SYNQ Radio and your AI provider connect to them from the cloud, not from your store's network.
:::

:::warning
Agents use MCP tools without asking for confirmation. Only connect MCP servers you trust, and use credentials that allow only what the agent needs. For example, prefer read-only access unless the agent must make changes. Remember that anyone on the radio channel can ask the agent to use these tools.
:::

### Implementing a Generic Agent
To implement a generic agent all you need is a service that accepts a `POST` to a `/chat` endpoint with the following `application/json` payload:
```json
{ 
   text: string,      // The transcribed text from the user.
   sessionId: string, // The current session ID if your agent supports multi-turn sessions, and session ID was provided on a previous turn.
   edgeId: string     // The ID of the edge device the request originated from.
}
``` 
The endpoint should provide an  `application/json` response matching:
```json
{ 
   text: string,      // The optional response text to real aloud over the radio.
   sessionId: string  // The optional session ID generated by your agent if it supports multi-turn conversations.
}
``` 

See [Validate Signed Webhook Requests](../apis/webhooks.md#validate-signed-webhook-requests) for details on how to validate the signature of the request.

:::note
The SYNQ Radio application can only make requests to services that support HTTPS and are exposed to the internet. For example, it can't make a request to an agent you are building in a development environment hosted on `http://localhost:3000`. You can use services like Ngrok, or `cloudflared tunnel --url http://localhost:3000` to expose services in development publicly over HTTPS.
:::

## Code Words
Code Words define phrases that, when heard on the radio and transcribed, trigger an action. A code word can read a spoken response aloud over the radio, post a message to a Microsoft Teams channel, or both. For example, a code word named "Code Red" with the phrase "code red" could announce an acknowledgement over the radio and notify a Teams channel of the transcription that triggered it.

### Code Word Configuration
To configure a code word:
1. Select the __Code Words__ tab.
2. Click the __Add Code Word__ button.
3. Configure the following settings:
   - __Name__: The name of the code word.
   - __Phrases__: The phrases that trigger the code word. Type a phrase and press __Enter__ to add it. Add as many phrases as you like, including alternate wordings and common mistranscriptions. Click the __x__ on a phrase to remove it.
   - __Spoken Response__: An optional message to read aloud over the radio when the code word is detected.
   - __Cancel Window__: The number of seconds after a detection in which a radio user can speak a cancel phrase to cancel the action. Set to `0` to disable cancellation, or select a value from `5` to `30` seconds.
      :::note
      The __Cancel Phrases__, __Cancel Instructions__, and __Cancel Response__ settings only apply when the __Cancel Window__ is greater than `0`. When cancellation is disabled the action runs immediately after detection.
      :::
   - __Cancel Phrases__: The phrases a radio user speaks to cancel the code word action. Type a phrase and press __Enter__ to add it.
   - __Cancel Instructions__: Optional instructions, read aloud following the __Spoken Response__, that tell radio users what to say to cancel the action.
   - __Cancel Response__: An optional message to read aloud over the radio when the action is cancelled.
   - __Completed Response__: An optional message to read aloud over the radio once the code word action has completed.
   - __Teams Webhook URL__: An optional URL of a Microsoft Teams incoming webhook. When specified, a message is posted to the Teams channel as the action following a code word detection. See [Create an Incoming Webhook](https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook) in the Microsoft Teams documentation for instructions on setting up a webhook for your channel.
   - __Teams Message__: The formatted message to post to Microsoft Teams. The text you enter will be rendered as the text content of an adaptive card `TextBlock`. Teams supports basic Markdown formatting, so you can use bold, italics, lists, and quotes to make the message easier to read. The message can also include the following placeholders, which are replaced when the message is posted:
      - `{{message}}`: The entire transcription that triggered the code word.
      - `{{code_word}}`: The __Name__ of the code word.
      - `{{edge_name}}`: The name of the edge device that heard the code word.
      - `{{edge_id}}`: The unique ID of the edge device, encoded so it can be used in a URL.
      - `{{timestamp}}`: The time of the transcription that triggered the code word, in ISO 8601 format, in UTC. For example, `2026-12-03T14:05:00.000Z`.

      Markdown characters in the `{{message}}`, `{{code_word}}` and `{{edge_name}}` values are escaped, so they appear as typed rather than changing the formatting of your message.

      For example, the following posts the name of the code word in bold and the edge device that heard it, followed by the transcription that triggered it as a quote on its own line, and a link that opens the transcript at the time of the transcription:
      ```md
      __{{code_word}}__ code word received by radio ({{edge_name}}).
      >{{message}}

      [Open transcript](https://synq-voice.lemonhill-4dfb2d3c.canadacentral.azurecontainerapps.io/#/transcripts/{{edge_id}}/{{timestamp}})
      ```
      Replace the base URL in the link with your SYNQ Radio instance URL.
4. Click the __OK__ button on the dialog.
5. Click the __Save__ button on the form to commit your changes.

## Push-to-talk
Integration with push-to-talk systems is managed via the __Transports__ tab. A "transport" defines the connection to a secondary audio stream and the settings that control how your radio channel joins a channel on a PTT system.

### ESChat PTT
Connecting your SYNQ Radio to an ESChat PTT channel requires configuration of:
- An RTP Gateway in the ESChat Management Portal
- A SYNQ transport that matches the ESChat RTP Gateway

:::note
The SYNQ Radio device communicates with the ESChat RTP Gateway via UDP. The SYNQ Radio device is typically able to initiate outbound connections to the gateway, but you will need to configure appropriate firewall rules and port forwarding so that the ESChat gateway can reach the device. You will also need to provide ESChat with a public IP address for the device.
:::

To enable ESChat PTT:
1. Select the __General__ tab.
2. Click the __Check Status__ button.
3. Note the active (**bold**) IP Address of the SYNQ Radio device.
   :::note
   This is often an internal IP address. You will need to provide ESChat with the public IP address of the device instead.
   ::: 
4. Following ESCHat's [RTP Gateway Setup](https://kb.eschat.com/hc/en-us/articles/8836244209819-RTP-Gateway-Setup) documentation add and configure an RTP Gateway.
   1. Note the **Assigned Server IP Address** and **Assigned Server UDP Port**.
   2. Set the **Remote IP Address** to the IP Address of the SYNQ Radio device.
   3. Set the **Remote UDP Port** to the desired port you want to expose from the SYNQ Radio device. For example `45015`.
   4. Set the **Internal Data Payload Format** to `G.711, mu-Law`.
5. Select the __Transports__ tab. 
6. Click the __Add Transport__ button.
7. Configure the following settings:
   - __Type__: `RTP`
   - __ID__: A unique ID to identify this RTP gateway.
   - __Remote Host__: The remote ESChat Assigned Server IP Address.
   - __Remote Port__: The remote ESChat Assigned Server UDP Port.
   - __Local Host__: The local IP Address to listen for incoming RTP packets from the ESChat RTP Gateway. Optional: defaults to `0.0.0.0`. Alternatively you can explicitly set it to match the active IP Address of the device.
   - __Local Port__: The local port to listen for incoming RTP packets from the ESChat RTP Gateway. Optional: defaults to `45015`.
   - __Encoder Codec__: `PCMU (G.711 μ-law)`
8.  Click the __OK__ button on the dialog.
9.  Click the __Save__ button on the form to commit your changes.
10. Click the __⋮__ menu and select __Restart Edge Audio__.
11. Wait two minutes for the SBC and SYNQ Radio device to reload.
12. Test communication between the radios and Zebra Workcloud Sync PTT users.

### Kenwood Boundless PTT
Follow [ESChat PTT](#eschat-ptt) procedure.

### Zebra PTT
Connecting your SYNQ Radio to a Zebra Workcloud Sync PTT channel requires a Zebra Session Border Controller (SBC) appliance. The SBC securely relays audio between the two applications. Configuration of the SBC is covered by Zebra's documentation. At a high level it needs:
- A Zebra Workcloud Sync "group" that represents the PTT channel where communication between radios and Workcloud Sync users will happen.
- A Zebra Workcloud Sync "radio user" that is a member of that group. This is the Workcloud Sync user that the SYNQ Radio acts as.
- The IP Address and port of the of the SYNQ radio kit.

To enable Zebra PTT:
1. Select the __General__ tab.
2. Click the __Check Status__ button.
3. Note the active (**bold**) IP Address of the SYNQ Radio device.
4. Select the __Transports__ tab. 
5. Click the __Add Transport__ button.
6. Configure the following settings:
   - __Type__: `RTP`
   - __ID__: A unique ID to identify this Zebra SBC.
   - __Remote Host__: The remote IP Address of the Zebra SBC.
   - __Remote Port__: The remote port of the Zebra SBC. Optional: defaults to `45015`.
   - __Local Host__: The local IP Address to listen for incoming RTP packets from the Zebra SBC. Optional: defaults to `0.0.0.0`. Alternatively you can explicitly set it to match the active IP Address of the device.
   - __Local Port__: The local port to listen for incoming RTP packets from the Zebra SBC. Optional: defaults to `45015`.
   - __Encoder Codec__: `Opus`
7. Click the __OK__ button on the dialog.
8. Click the __Save__ button on the form to commit your changes.
9. Following Zebra's documentation, update the SBC radio user configuration to use the IP Address of the SYNQ Radio device and the Local Port (or its default value of `45015`).
10. Click the __⋮__ menu and select __Restart Edge Audio__.
11. Wait two minutes for the SBC and SYNQ Radio device to reload.
12. Test communication between the radios and Zebra Workcloud Sync PTT users.

### Zello PTT
To enable Zello PTT:
1. Select the __Transports__ tab.
2. Click the __Add Transport__ button.
3. Configure the following settings:
   - __Type__: `Zello`
   - __Endpoint__: The Zello API entry point. One of:
     - Zello Friends and Family: `wss://zello.io/ws`
     - Zello Work: `wss://zellowork.io/ws/<network-name>`
     - Zello Enterprise Server: `wss://<your-server-domain>/ws/mesh`
   - __Username__: The username of the Zello user to logon with.
   - __Password__: The password of the Zello user to logon with.
   - __Auth Token__: The Zello API authentication token to authenticate with. This is an alternative to providing Username and Password that is only used with "Zello Friends and Family".
4. Click __Add Channel__
5. Configure the following settings:
   - __ID__: A unique ID to identify this channel.
   - __Channel Name__: The name of the Zello channel to connect to.
6. If desired, configure additional channels.
7. Click the __OK__ button on the dialog.
8. Click the __Save__ button on the form to commit your changes.
9. Click the __⋮__ menu and select __Restart Edge Audio__.
11. Wait two minutes for the SYNQ Radio device to reload.
12. Test communication between the radios and Zello PTT users.

For more detail on Zello connection properties see the [Zello Channel API specification](https://github.com/zelloptt/zello-channel-api/blob/main/API.md).

### PTT Wake Phrases
Conversations initiated from the PTT application in the radio channel are always delivered immediately to the radios. However, not all radio traffic warrants delivery to the same PTT channel. Wake phrases allow you to configure a required phrase, like "Call supervisor channel", to initiate the connection to the PTT channel.

To enable a wake phrase for a PTT channel:
1. Select the __Transports__ tab. 
2. Click the __Edit__ button of the desired PTT transport.
3. Configure the following settings:
   - __Wake Phrase__: The phrase a radio user must say to initiate a call to the PTT application.
   - __Wake Response__: The system's response to the wake phrase indicating that the PTT call can begin.
   - __Wake Timeout (ms)__: The time in milliseconds after the last transmission that radio-to-PTT calling will return to sleep mode.

## Webhooks
Webhooks provide a way to deliver transcriptions to external applications. An external application could simply log the transcripts, or it could interpret what is said and make decisions and even API calls back to SYNQ radio.

To enable a webhook to send radio transcriptions to an external application:
1. Select the __Webhooks__ tab.
2. Click __Add Webhook__.
3. Specify the __URL__ of webhook endpoint to send to.
   - The URL must use `https://` with a valid certificate and must be reachable from SYNQ's cloud hosted servers. 
4. Specify a __Secret__ value that will be used to cryptographically sign all webhook requests. Your application can use this same secret to verify that incoming webhook requests came from SYNQ Radio. See [Validate Signed Webhook Requests](../apis/webhooks.md#validate-signed-webhook-requests) for more details.
5. Select the desired webhook events to subscribe to. For example, `Transcript appended`.
6. Click __Save__.
7. See [Radio Webhooks API](../apis/webhooks.md#radio) for more details on the webhook payload.

## API Keys
API keys give external systems access to an edge device's public API, such as the [transcript API and AI tools](./transcript-access.md). Each key only has the scopes you grant it.

### Scopes
| Scope | Allows |
| --- | --- |
| __View transcripts__ (`transcripts:view`) | Reading transcripts through the [transcript API and MCP server](./transcript-access.md). |
| __Edit transcripts__ (`transcripts:edit`) | Adding entries to transcripts, including playing text over the radio with the [Radio API](../apis/radio.md). |

Grant only the scopes a key needs. For example, a key used by an AI tool to read transcripts needs only __View transcripts__.

### Creating an API Key
1. Select the __Settings__ tab from the sidebar.
2. Select the desired device.
3. Select the __API Keys__ tab.
4. Click __Create API Key__.
5. Enter a __Label__ that identifies who or what will use the key. For example, `Claude Code - Jordan`.
6. Select the __Scopes__ the key needs.
7. Click __Create API Key__.
8. Copy the key and store it somewhere secure, such as a password manager.

:::warning
The key is shown only once. If you lose it, revoke it and create a new one.
:::

:::tip
Create a separate key for each person or system. You can then revoke one without affecting the others.
:::

### Editing an API Key
You can change a key's label and scopes. The key itself does not change, so anything already using it keeps working with the new scopes.
1. Select the __API Keys__ tab.
2. Click the __Edit__ button next to the key.
3. Change the __Label__ or __Scopes__.
4. Click __Save__.

### Revoking an API Key
Revoke a key when it is no longer needed or may have been exposed. Anything using the key loses access immediately. This cannot be undone.
1. Select the __API Keys__ tab.
2. Click the __Revoke__ button next to the key.
3. Click __Revoke__ to confirm.

:::note
Keys labeled __Edge device__ are used by the radio kit itself to connect to SYNQ. They cannot be edited or revoked.
:::
