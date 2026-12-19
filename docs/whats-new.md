---
sidebar_position: 19
---

# What's New
### 2026-12-18
#### Features
- Support delivery of multi-part Curbside orders on the same day with matching Order # and PIN.
### 2026-12-17
#### Features
- The steps of the Call for Help scan to complete process are now configurable, so you can ask staff only for the information you need. You can turn each of these steps on or off. See [Scan to Complete](call-for-help/settings.md#scan-to-complete).
  - I've arrived
  - Did you find the customer?
  - Is the customer buying a product?
  - Scan products
- When you turn off the mascot images, each scan to complete step now shows a simple icon instead.
#### Fixes
- Patched PHP vulnerabilities:
  - [CVE-2026-128988](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)
  - [CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r)
  - [CVE-2026-150691](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m)
  - [CVE-2026-151070](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph)
  - [CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q)
- 2034 - Teams reports "Unable to reach app" when claiming a request.

### 2026-12-16
#### Fixes
- 1944: Scan to complete final page can show incorrect wording about the window auto-closing.
- 2022: OrderUp picking order page white screen.

### 2026-12-14
#### Features
- You can now give each call button and call button hub an optional __Number__, a positive whole number such as `1`, `2` or `3`. Use the number as an easy-to-read label on the hardware, so it's quicker to match buttons and hubs to their settings during installation, or when moving a button or giving it a new purpose. See [Modify Call Button Properties](call-for-help/call-buttons.md#modify-call-button-properties).
- The Call for Help and Text for Help request lists in MyStore now load faster and open on the last 24 hours of activity. To see an earlier day, pick it from the new date picker instead of paging through your entire history.

### 2026-12-11
#### Features
- You can now grant the __Dashboard Viewer__ permission to any user in MyStore. __Dashboard Viewer__ can see the [Call for Help Dashboard](call-for-help/reporting.md) but can't see or edit any settings, so staff can review Call for Help metrics without being made a Location or Organization Administrator. See [Permissions](mystore/user-management.md#permissions).

### 2026-12-10
#### Features
- Radio edge status reporting now reports on OS boot time, serial port, and radio charging state.

### 2026-12-09
#### Features
- You can now explicitly grant the __Radio Viewer__ and __Radio Admin__ permissions to any user in MyStore. __Radio Viewer__ can view transcripts, and __Radio Admin__ can also change radio settings, so staff can get radio access without being made a Location or Organization Administrator. See [Permissions](mystore/user-management.md#permissions).
- Radio now supports the Microsoft MAI-Transcribe-2.5 speech-to-text model on the Azure MAI speech provider. See [Azure MAI](radio/settings.md#azure-mai).
#### Fixes
- 1747: Survey dashboard does not load.
- 1894: Show Location Administrators a read-only view of organization-level Call for Help prompts, rather than an edit form that failed on save.
- 1896: Improve performance of Call for Help web UI request list.

### 2026-12-03
#### Features
- Radio users can now create and manage their own API keys for an edge device. Grant each key only the scopes it needs, such as __View transcripts__ for an AI tool that reads transcripts, and edit or revoke keys at any time. See [API Keys](radio/settings.md#api-keys).
#### Fixes
- 1864: Ensure code word adaptive cards posted to Teams wrap long text rather than truncate it.
#### Documentation
- New [Call for Help FAQ](call-for-help/faq.md) answering common questions about the customer experience, call button hardware, how staff are notified and respond, escalations and reporting.
- New [Dispatch Boards](call-for-help/dispatch-boards.md) guide explaining how to create staff-facing boards of buttons for common tasks, share them with staff, and require scan to complete for each button.

### 2026-12-02
#### Documentation
- New [Radio FAQ](radio/faq.md) answering common questions about what SYNQ Radio can do, from transcription and keyword alerts to push-to-talk, AI agents and integrations.
- New [Transcript Access](radio/transcript-access.md) guide covering every way to get at radio transcripts: the Transcript Viewer, daily and weekly downloads, the transcript API, webhooks, and AI tools such as Claude, Microsoft 365 Copilot, Claude Code and Codex.
- New [API Keys](radio/settings.md#api-keys) section explaining how to create, edit and revoke API keys for an edge device.
- [Radio webhook payloads](apis/webhooks.md#radio) now document the `code-word-triggered`, `tone-detected` and `online` events.

### 2026-11-26
#### Features
- Call for Help now provides more flexibility for escalations and repeating alerts.
   - Configure what status a request must reach to stop escalating with the new __Escalate until the request is__ setting: __Claimed__ (default), __On the Way__, or __Closed__. Requests that haven't reached that status by the escalation time are escalated, and the escalation clears once they reach it. See [Escalations](call-for-help/settings.md#escalations).
   - [Repeating alerts](call-for-help/settings.md#repeating-alerts) are now configured by stage. For both standard and escalation alerts, set an interval and the number of alerts to send while a request is __Unclaimed__, __Not yet On the Way__, or __Not yet completed__. Enter 0 to turn off alerts for a stage. Alerts stop as soon as the request moves to the next stage.
   - The new __Not yet completed__ stage sends reminders for requests that staff are on the way to but haven't completed. Repeating alerts are now also available for prompts with the __Done__ or __Acknowledge__ staff action.
   - Escalation messages in Teams now also reflect the request's status.

### 2026-11-23
#### Features
- Radio now exposes a configurable phrase list on the Azure OpenAI speech provider.
#### Fixes
- 1780: Improve performance of Call for Help dispatch boards.
- 1781: Allow configuration of repeating Call for Help alerts for all notification provider types.
- 1782: Scan-to-complete does not complete when using BlueFletch notifications.

### 2026-11-20
#### Features
- The scan-to-complete user interface now provides French and Spanish translations.
- The scan-to-complete user interface now supports the organization's configured brand color when loaded outside Microsoft Teams. When launched from within Teams, it retains the Teams theme for a consistent experience.
- By default, Call for Help requests claimed as "on the way" over the radio are automatically completed after 60 seconds. Administrators can now change this interval or turn it off.

### 2026-11-19
#### Fixes
- Patched phpAfterShell vulnerabilities:
  - [CVE-2026-115560](https://github.com/php/php-src/security/advisories/GHSA-658j-r8rw-q6mx)
  - [CVE-2026-126714](https://github.com/php/php-src/security/advisories/GHSA-fm2m-fjf5-v3cp)
  - [CVE-2026-129182](https://github.com/php/php-src/security/advisories/GHSA-2fjv-p558-g82m)
  - [CVE-2026-129289](https://github.com/php/php-src/security/advisories/GHSA-qc49-hpvq-g2w6)
  - [CVE-2026-129291](https://github.com/php/php-src/security/advisories/GHSA-jm4m-qfqx-967m)
  - [CVE-2026-129474](https://github.com/php/php-src/security/advisories/GHSA-8mjj-2r7p-4hg2)
  - [CVE-2026-129481](https://github.com/php/php-src/security/advisories/GHSA-g3vh-838c-65v7)
  - [CVE-2026-129496](https://github.com/php/php-src/security/advisories/GHSA-gr4f-wgx5-jpfv)

### 2026-11-18
#### Features
- The radio transcript viewer now has two new features to help you find entries:
  - **Find bar**: Press `Ctrl + F` to search transcript entries and jump to matches.
  - **Time rail**: A histogram of activity throughout the day. Click a time to jump to it. Not shown on small screens.

### 2026-11-16
#### Features
- Call for Help staff-facing UI now supports the organization's configured brand color.
- Call for Help staff-facing UI is now more responsive and fits better on mobile devices.

### 2026-11-10
#### Fixes
- 189: Replace all legacy Material UI v4 components in MyStore.
- 1727: Remove legacy CKEditor component from MyStore.
- 1732: Call for Help web UI is missing cache-busting parameter on list page.

### 2026-11-05
#### Fixes
- 1710: Call for Help web UI shows additional built-in outcomes when completing requests.

### 2026-11-03
#### Features
- Radio transcripts are now exposed via a Model Context Protocol (MCP) server. This allows you to query and analyze radio transcripts directly from agentic applications like Claude, Codex, or Copilot.
- Radio now exposes a configurable phrase list on the Azure speech provider. 
#### Fixes
- 1684: Radio does not correctly apply configured prompt to Azure OpenAI speech provider.
- 1694: Radio transcript viewer does not render newlines within individual transcript entries.
- 1706: Radio power scheduler does not calculate correct power-on time at daylight saving time boundaries.

### 2026-10-24
#### Fixes
- Patches for Node2Shell vulnerability [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/cve-2026-111497).

### 2026-10-22
#### Features
- Radio allows users to manage API keys of edge devices.

### 2026-10-21
#### Fixes
- Patches for PHP2Shell vulnerabilities [CVE-2026-109618](https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w) and [CVE-2026-109619](https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp).

### 2026-10-20
#### Features
- Radio allows you to opt out of transcript storage.
- Radio supports configuration of Microsoft MAI-Transcribe-1.5, MAI-Transcribe-2 and MAI-Transcribe-2-Streaming speech-to-text services.
- Radio supports an adaptive silence threshold.
- Text for Help dashboard improvements:
  - Show number of sessions per day
  - Show number of sessions handled by each user
  - Export raw data to CSV
#### Fixes
- 1635: Radio no longer reports a stalled mic error when mic volume is zero.

### 2026-10-06
#### Features
- Support `@Tag` mentions in Microsoft Teams channels to [force notifications](getting-started/microsoft-teams.md#force-enable-notifications-with-tags) for users in the tag.

### 2026-10-02
#### Features
- Support deep linking to specific radio transcript entries.
- Code word variable replacements now include tokens that allow you to assemble deep links to the transcript entries that triggered them.
- Webhooks now support configuration options to select which specific events you want to subscribe to.
#### Fixes
- 1571: Improve support for locations with no default notification provider.
- 1573: Improve detection accuracy of claiming call for help requests over the radio.

### 2026-09-22
#### Features
- Support for decoding various tones received by radios:
  - DTMF
  - Kenwood PKT300 Call Alert
  - Motorola CLS Call Alert
- Support configurable toggles to allow you to easily enable/disable radio agents and webhooks.
#### Fixes
- 1549: Suppress Azure OpenAI transcription hallucinations like `"..."` and `"。"` that correspond to silence.

### 2026-09-16
#### Features
- Configurable code words and actions for radio transcriptions. For example, if someone says specific words/phrases like "gun", "violence", "fight", etc. over the radio it can trigger an action, like posting to a Microsoft Teams channel to immediately notify others in your organization. You can configure the code words and what action to take.
- Radio webhooks now expose a `transcript-appended` event that fires for every entry added to the transcript. This includes call button announcements, and agent responses. This new event supersedes the `speech-detected` event that only fired for transcribed speech.
#### Fixes
- 1459: Improve editing of agent messages and add example prompts.
- 1535: Improve display of dates on Call for Help and Text for Help web admin tools.
- 1539: Radio online announcement is now localized.

### 2026-09-09
#### Features
- Call button LEDs and QR tracking page now transition through each step even when staff skip the claiming step.
#### Fixes
- 1489: QR tracking page shows incorrect text when the configured staff action is "Acknowledge" or "Done".

### 2026-09-01
#### Features
- Run weekly reports on demand.

### 2026-08-28
#### Features
- Show call button name on Teams activity page and notifications.
- Include call button name on escalation adaptive cards.
#### Fixes
- 1475: Call for Help QR tracking page font legibility issues.

### 2026-08-27
#### Features
- Support for Microsoft MAI-Transcribe speech-to-text service.

### 2026-08-19
#### Fixes
- 1470: Intermittent failures when call button hub checks button status for buttons with long names. 

### 2026-08-14
#### Features
- Digital call buttons (QRs) now include translations for Chinese, Japanese, and Korean. Additionally, you can configure the customer facing prompts for those languages.
#### Fixes
- 1439: Organization logo missing in MyStore.
- 1456: Escalation image misaligned on digital call buttons.

### 2026-08-13
#### Features
- Radio now supports announcing and claiming Call for Help requests in French.

### 2026-08-10
#### Fixes
- 1351: Call button simulator does not load.

### 2026-08-06
#### Fixes
- 1402: QR code download should validate hex colors.

### 2026-07-23
#### Fixes
- 1385: Deduplicate pub sub messages caused by Azure API reconnect.

### 2026-07-22
#### Features
- Configurable delay before restoring power to radio following audio playback.

### 2026-07-09
#### Features
- Ability to configure repeated announcements from Frontline Hero.
#### Fixes
- 1356: Ignore PTT-originated speech when evaluating PTT wake phrase handler.
- 1357: Audio player overlaps statistics on Chrome.

### 2026-07-03
#### Features
- Add paging to various MyStore settings sections, like Call for Help prompts and call buttons.
- Improve Call for Help hub error reporting.
#### Fixes
- 1228: Fix Workcloud Sync settings typo.
- 1253: Improve migration of locations between organizations.
- 1335: Twilio token update does not work.
- 1355: Radio settings tabs do not scroll on mobile.

### 2026-07-01
#### Features
- Support for SRTP protocol for RTP gateways.
- Support for Advanced Wireless AWR-4000 radios.
- Support for Motorola RMU2040 radios.
- Simplify editing radio settings.

### 2026-06-30
#### Fixes
- 1337: Improve microphone diagnostic logging.
- 1338: Consolidate RTP implementations.

### 2026-06-26
#### Features
- Improve PTT wake phrase match recognition.
#### Fixes
- 1317: Automatically restart audio capture if microphone stops.

### 2026-06-25
#### Features
- Link to documentation from Radio transcript viewer.
#### Fixes
- 1331: Audio file uploads from secondary transport can hang radio transmit.

### 2026-06-22
#### Features
- Easily download audio `.wav` files from audio analysis player/visualizer.
- Easily restart the Radio edge audio layer without needing to restart the entire service.
#### Fixes
- 1310: Improve logging on Radio edge application shutdown.
- 1314: Reuse Azure OpenAI connections to avoid reconnect exhaustion.

### 2026-06-17
#### Features
- Export CSV radio transcripts for the selected week.
#### Fixes
- 1284: Improve validation of MCP server names.
- 1303: Radio does not apply configured high pass and noise gate filters.

### 2026-06-10
#### Features
- Support [Retail Zipline](https://getzipline.com) as a communication platform provider.

### 2026-06-05
#### Features
- Add support for configuring MCP servers for your Radio agents.
- Radio agents can now respond directly to a PTT channel if the query originated there.
#### Fixes
- 1262: RTP wake phrases only work when using legacy ID format.

### 2026-05-30
#### Features
- Support for Kenwood Boundless PTT.
#### Fixes
- 1223: Call for Help fails when no notification selected.

### 2026-05-29
#### Fixes
- 1229: Fix logo spacing on Call for Help tracker page.
- 1246: Scan-to-complete link not appearing in Workcloud Sync To-dos.

### 2026-05-27
#### Fixes
- 1231: Remove unnecessary Media Manager sub menu.
- 1245: Location Administrators should be able to change the notification method on the Location Settings page.

### 2026-05-20
#### Fixes
- 1230: MyStore sidebar translations missing on some pages.
- 1243: Curbside arrival form data decoding error.

### 2026-05-18
#### Features
- Support Radio deployments that use an OIDC provider for authentication.
- Support delivering Call for Help and Radio announcements to SIP enabled system.
#### Fixes
- 1233: Call button announcements can queue up and be delayed under certain conditions.

### 2026-05-14
#### Features
- Support for [ESChat Push-to-Talk](https://eschat.com/).
- Radio agents can now continue an ongoing conversation without the user needing to address the agent by name on each interaction.
- Radio edge device can be configured with High Pass and Noise gate audio filters.
#### Fixes
- 1201: Improve modal dialog buttons in radio configuration.
- 1209: Update `axios` library to address [CVE-2026-42035](https://github.com/advisories/GHSA-6chq-wfr3-2hj9).
- 1227: Improve contrast in dark mode for radio.

### 2026-05-09
#### Features
- Configurable call button cool down time that determines the minimum time between call button presses.

### 2026-04-27
#### Fixes
- 1189: Add configuration for Groq STT Prompt and Voice Name.

### 2026-04-17
#### Fixes
- 1182: Radio check status button does not appear for location administrators.

### 2026-04-15
#### Features
- Claim Curbside arrivals over the radio.
- Radio general configuration tab now provides a Check Status button that returns the current edge device software version and IP address. 
#### Fixes
- 1165: Organization administrators are unable to edit radio configuration settings.

### 2026-04-10
#### Features
- Introducing [Scan Log](./scan-log/intro.md). A set of tools to help digitize manual pencil and paper based logs like restroom cleaning, aisle sweeps, and inspections.
- Location administrators can now control all configuration settings of SYNQ Radio.
- Push-to-talk integrations (Zebra and Zello) now support optional wake phrases.
- Call for help repeating alerts can now be announced over the radio.

### 2026-04-08
#### Features
- Location administrators can now create Service Account users and generate Personal Access Tokens that allow other applications to perform scoped authenticated actions.
- Support for Kenwood PKT-300 radios.
#### Fixes
- 1123: Modal dialogs in MyStore can be behind application banner.

### 2026-04-01
#### Features
- Improve load times of Radio transcript viewer.

### 2026-03-23
#### Features
- Access dispatch boards via the SYNQ Apps tab in Microsoft Teams.
#### Fixes
- 1094: Fix intermittent transcript glitch when changing dates/channels.

### 2026-03-17
#### Features
- Radio OpenAI voice agents now support aliases.
- Curbside radio announcements are now configurable and include unclaimed and undelivered escalations by default. 

### 2026-03-16
#### Fixes
- 1077: Improve performance of long radio transcripts.
- 1078: Call for Help states to announce over the radio can default to none after editing.
- 1080: Exclude unnecessary source field from radio transcript CSV exports.
- 1086: Deep linking to Teams tab can be enabled when making unrelated changes to location configuration.

### 2026-03-10
#### Features
- New application header bar in MyStore. This includes location switching and a consolidated user menu for accessing your user profile, email preferences, and language selection.
- New Generic Agent that provides a simple, standard interface for integrating any external agent with SYNQ Radio. Implementers only need to expose a single `POST /chat` endpoint that accepts `{ text: string, sessionId?: string, edgeId?: string }` and returns `{ text: string, sessionId: string }`. SYNQ Radio handles wake/stop phrase detection, session continuity, and request signing automatically.
- Dispatch boards support 20 additional icon types.
- The SYNQ Apps tab in Microsoft Teams respects the user's current theme.
#### Fixes
- 1051: Improve validation of Call for Help prompts.
- 1063: Each dispatch board button now has a unique barcode for scan-to-complete.

### 2026-03-05
#### Features
- New layout for Radio Transcript Viewer.
- French translation of Radio Transcript Viewer.
- Improve radio announcement of dispatch board buttons.
#### Fixes
- 1066: Transcription can stop on default speech-to-text service.

### 2026-03-04
#### Fixes
- 1068: OrderUp QR codes for individual products open the showcase rather than the product.

### 2026-02-27
#### Features
- Radio can now distinguish between call button when there are multiple active requests. Simply include the button name in your claim response. For example: "I've got Aisle 7", or "On my way to auto parts".

### 2026-02-25
#### Features
- Radio
  - Support for Kenwood NX-1000 Series radios.
  - Support for Zebra Workcloud Sync push-to-talk.
  - Support for [Zello Push-to-talk](https://zello.com/).
  - Outbound webhooks are configurable and support request signing.
- Call for Help
  - You can now enable scan-to-complete on each call button, digital call button (QR), or dispatch board button.
  - The scan-to-complete user interface now supports small format devices like the wearable Zebra WS301.
  - Bar codes required for scan-to-complete enabled buttons are now available from the Call for Help settings page in MyStore.
  - Improve consistency of Call for Help settings page.

### 2026-02-09
#### Features
- Radio transcripts are now available to location and organization administrators through MyStore.
#### Fixes
- 1003: Apply maximum duration to speech-to-text transcriptions.

### 2026-02-05
#### Features
- Radio now supports **Azure OpenAI** as a speech-to-text and text-to-speech provider.
- Radio now supports a configurable delay following PTT release before it begins capturing new incoming audio.

### 2026-02-03
#### Fixes
- 990: MyStore account lockout page fails to render.

### 2026-01-29
#### Features
- Support [Groq Open AI](https://console.groq.com/docs/openai) agents.
- Support fine-tuned Whisper models for speech-to-text.
- Support composite speech configuration to allow mixing speech-to-text and text-to-speech services from different providers.
#### Fixes
- 977: Error when trying to restart a completed curbside arrival.
- 987: Fix styling of OrderUp/Picking dashboard.

### 2026-01-27
#### Features
- Radio now supports [Groq](https://console.groq.com/docs/speech-to-text) as a speech-to-text and text-to-speech provider.
#### Fixes
- 973: Weekly store report times out.

### 2026-01-23
#### Fixes
- 945: MyStore onboarding page style fixes.

### 2026-01-10
#### Features
- Support Zebra Workcloud Sync as a communication platform provider.
- Scan-to-complete flow for call buttons.
#### Fixes
- 935: Call for help webhook signature validation fails if the button/display name contains a forward slash.
- 958: Add fallback to OrderUp when a product exists but has no location-specific mapping.
- 962: Fix inefficient creation of OrderUp drop zones.

### 2025-12-19
#### Features
- Modernize MyStore login and password reset pages.
- Enable webhooks for OrderUp.
- Show last connection time for call buttons and hubs.
#### Fixes
- 931: Standardize call button name and location label shown on Teams adaptive cards.

### 2025-12-17
#### Features
- Add call button name and location label to summary of Teams adaptive cards.
- Radio now supports [Google Gemini](https://ai.google.dev/gemini-api/docs/speech-generation) and [Cartesia](https://cartesia.ai/) as speech-to-text and text-to-speech providers.
- Radio now supports Cognizant voice agents.
- Radio transcript viewer supports up arrow to send last user supplied text.
#### Fixes
- 829: OrderUp picking UI is difficult to see in Teams dark mode.
- 922: Add "EZ Find" numbers to OrderUp showcases.
- 938: Improve fuzzy matching of call button claim phrases over the radio.

### 2025-11-05
#### Features
- New staff-facing dispatch boards that provide web pages with a configurable grid of digital call buttons.
- Include correlation IDs in error messages presented in Microsoft Teams.

### 2025-11-04
#### Features
- Digital call buttons now allow you to specify the notification channel to use for each display option.

### 2025-10-30
#### Fixes
- 860: Call for Help requests marked as "on the way" by radio should be automatically resolved.
- 865: Missing Call for Help settings for Mascot Image and Custom Input.
- 864: Missing Organization setting for auto-linking Microsoft accounts.
- 862: OrderUp product search fails.

### 2025-10-23
#### Features
- Expand list of claim phrases for answering call for help requests over the radio.
- Allow explicit configuration of microphone capture volume for radios.

### 2025-10-20
#### Features
- Support for ongoing "nag" alerts for unanswered Call for Help requests and escalations.

### 2025-10-19
#### Fixes
- 843: Applications should gracefully degrade when third party cloud providers like Pusher are offline.

### 2025-10-18
#### Fixes
- 844: OrderUp links from Teams adaptive card do not select the preferred worker role.

### 2025-10-13
#### Features
- MyStore user interface update and modernization.
- Radio now supports [Deepgram](https://deepgram.com/) as a speech-to-text and text-to-speech provider.

### 2025-10-07
#### Features
- Support for Motorola Curve radios.
#### Fixes
- 812: Support BlueFletch browser variants.

### 2025-09-29
#### Features
- Administrators can now export the QR code URLs for all QR code enabled Call for Help displays.
- Administrators can now see dashboards of Locker activity in MyStore.
#### Fixes
- 768: Prevent selection of private Teams channels that are not bot-enabled.
- 798: Prevent error when staff reply to the customer before claiming the Text for Help request.

### 2025-09-25
#### Features
- Support for configurable header background and text colors on web-based Call for Help user interface.

### 2025-09-19
#### Fixes
- 774: Customer facing call for help progress indicator is misaligned when mascot is not enabled.
- 765: Ensure sufficient delay between last radio capture before sending transmission.
- 711: Adaptive card should distinguish between resolved and expired escalations.

### 2025-09-10
#### Features
- Preserve selected signage color for QR Code displays.

### 2025-08-21
#### Features
- Support for Motorola CLS radios. [Learn more](/docs/radio/intro.md#supported-radio-models).

### 2025-08-13
#### Fixes
- 713: When a Call for Help request comes from a OrderUp tablet the Adaptive Card is missing the staff action buttons.

### 2025-07-10
#### Features
- The user management page in MyStore now shows the last logged in time of each user.
- Weekly report now includes a link to the detailed Call for Help report.
- Weekly report now only shows metrics for the apps enabled for your location.

### 2025-06-24
#### Features
- Updated documentation to include resources and videos for each product.

### 2025-06-18
#### Features
- Support for Retevis radios. [Learn more](/docs/radio/intro.md#supported-radio-models).
- Radios are now able to receive webhook requests from Twilio.
#### Fixes
- 640: Radio transcript viewer action buttons overflow on small devices.

### 2025-06-04
#### Features
- Configurable staff actions on Call for Help prompts. 
   - Now when you create a Call for Help prompt you can determine the action buttons presented to your staff. See [Staff Actions](./call-for-help/settings#staff-actions) for more information.
#### Fixes
- 575: Intermittent refresh issues on Curbside pickup control.
- 617: Standardize on helpdesk@synqtech.com email address.

### 2025-05-30
#### Features
- Improved radio latency. 
- Automatic updates of radio edge devices.
- Configure which Call for Help events get announced over the radios.
#### Fixes
- 612/613: Call for Help escalations cannot be claimed over the radio.

### 2025-05-15
#### Features
- Expose Call for Help escalation events via webhooks. [Learn more](/docs/apis/webhooks.md#call-for-help).
- Announce the following events over radios:
  - Call for Help escalations
  - Curbside arrivals

### 2025-05-13
#### Features
- Show escalations to customer on digital call buttons. [Learn more](/docs/call-for-help/digital-call-buttons.md#customer-facing-escalations).

### 2025-05-12
#### Features
- Tabular Call for Help report.

### 2025-05-01
#### Features
- Support for IBM Watson with SYNQ Radio.
- Support for Dewalt DXFRS300/800 radios.

### 2025-04-25
#### Features
- Improve sign in flow for new users when using Microsoft accounts.
  - You can add users to a store in advance using their Microsoft email addresses so that then don't need to request to join the store the first time they sign in.
  - You can configure a list of email domains that a user must belong to for them to be able to request to join a store.
- Administrator configurable verification tokens for webhooks. 
  - When configured, all webhook requests will be signed using a verification token. Your application that receives the webhook request is then able to validate the signature of the request and know that the request is from SYNQ.

### 2025-04-16

#### Features
- Customer facing user interface updates for digital call buttons.
- Customer supplied voice and text prompts for digital call buttons.
- Spanish translations for digital call buttons.

### 2025-04-07

#### Fixes
- 118: Unable to add new locker in MyStore.
- 483: Error when editing OrderUp drop zones.

### 2025-03-11

#### Fixes
- 28: Clicking "Delivered" on a Curbside order before clicking "Claim" does not set the `reviewed_at` time and alerts can continue.

### 2025-03-05

#### Features
- The Call for Help dashboard now allows you to export the raw data to CSV.
- The Call for Help dashboard now includes the following additional charts:
  - Outcomes
  - User Performance
- A new __Weekly Store Report__ that includes the store's performance metrics with links to detailed dashboards for Call for Help, Curbside, and OrderUp.

#### Fixes
- SSD-371: Unable to clear Twilio phone number in location settings.
- SSD-407: Fix chart when Call for Help call buttons and displays share the same name.

### 2025-01-28

#### Features
- Configuration of Call for Help outcomes. 
   - Each store location can now configure their own list of Call for Help outcomes to present to the associate to allow them to indicate how each help request was handled. 
   - These outcomes are only visible to staff, so the customer experience remains unchanged.
   - If you don't configure any outcomes, the associate will still have the option to mark a call for help as __Complete__, but they won't be prompted to select an outcome.
   - __Configuration in Mystore__ \
  ![Call for Help Outcomes MyStore Configuration](/img/whats-new/2025-01-28-cfh-outcomes-mystore.png)
   - __Associate view in Microsoft Teams__ \
  ![Call for Help Outcomes Staff View](/img/whats-new/2025-01-28-cfh-outcomes-teams.png)


### 2025-01-23

#### Features
- Show the battery level for each call button in MyStore.
  ![Call Button Battery Level](/img/whats-new/2025-01-23-battery-level.png)

### 2025-01-22

#### Features
- Configuration of staff display name format.
  - On the Call for Help settings page you can now configure how staff names will appear in adaptive cards.
  ![Staff Display Name Format](/img/whats-new/2025-01-22-cfh-display-name-format.png)

#### Fixes
- SSD-318: Location Administrators are unable to see Call for Help dashboard for current store.

### 2025-01-09

#### Fixes
- SSD-363: BlueFletch notifications should use `useHeadsUp: true`.

### 2024-12-05

#### Features
- Call for Help Outcomes
   - After an associate selects __On the Way__ for a Call for Help request they are prompted to record how the request was resolved. Did they find the customer? Were they able to help the customer? Did the assistance result in a positive sales outcome? These are valuable metrics. If no outcome is specified the request automatically completes after a short interval as having "no associate feedback".
- Support for BlueFletch messaging for Curbside and OrderUp.

#### Fixes
- SSD-213: Call For Help Web Admin does not show display name of call buttons.

### 2024-09-17

#### Features
- Support for BlueFletch messaging for Call For Help.
- Add webhooks support to Call for Help.