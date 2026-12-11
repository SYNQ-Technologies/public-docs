---
sidebar_position: 10
---

# Troubleshooting

This section documents some common issues and solutions.

## General
Check whether the radio kit is reachable.
1. Sign into __MyStore__ as a Location Administrator or a user with the __Radio Admin__ permission.
2. Select __Radio__.
3. [Check the device status](./settings.md#checking-device-status). If the device reports its version and network information it is online.

Check whether the radio kit has power.
1. Verify that the radio kit is plugged in to power.
2. Open the radio kit.
3. Verify that the blue power indicator is lit on the PC.
4. Verify that the red power indicator is lit on the adapter.

Check whether the radio kit has internet.
1. Verify that the radio kit is plugged in to Ethernet.
2. Open the radio kit.
3. Verify that the Ethernet activity indicator lights are flashing on the Ethernet port of the PC.

Check cables for any loose connections.
1. Open the radio kit.
2. Verify that the audio cable connections to the donor radio are properly seated.
3. Verify that all other cable connections are properly seated.

Check donor radio.
1. Open the radio kit.
2. Verify that the donor radio is turned on.
3. Verify that the volume of the donor radio is set to approximately 50%.
4. Verify that the channel the donor radio is tuned to matches your other radios.
   1. If necessary, disconnect the donor radio and test that it can communicate with your other radios.

Power cycle the radio kit.
1. Unplug the radio kit from wall power. 
2. Wait 20 seconds.
3. Plug it back in again.
4. The kit should come online after about 20 seconds. This will announce "SYNQ Radio (Channel #) is online" over the radios.
   :::note 
   In some deployments this announcement feature may be disabled.
   :::

## Battery is dead on donor radio
If the donor radio is not properly seated in the charging dock it will not charge, and the battery will die after approximately 1 day. 

If your donor radio's battery is dead:
1. Open the kit.
2. Take note of the color and blink pattern of the indicator LED on the charging dock (if applicable).
3. Power off the donor radio.
4. Ensure the radio is properly seated in the charging dock.
5. Wait at least 15 minutes for the radio to charge up a bit.
6. Power on the radio (to ~50% volume).

## Call buttons are not announced
1. Check that Call for Help webhooks are enabled for your store location and that the URL is correct.
2. Check whether the webhook validation secret is set.
3. Check whether call buttons notifications are being delivered to Microsoft Teams or your notification provider.

## Transcriptions are "Inaudible"
When the speech to text model is not able to transcribe the captured audio it reports in the transaction log a message like "Inaudible (2000ms)" that indicates there was an inaudible message with the specified duration (in milliseconds).
1. Check that the volume on the donor radio is set to approximately 50%.
   :::note
   Every donor radio model is different, so the ideal volume setting varies from one radio to the next. Treat 50% as a starting point and adjust in small increments, testing a phrase after each change.

   The goal is audio that is loud enough for SYNQ Radio to hear clearly, but not so loud that it distorts. When audio is too loud it becomes "clipped", meaning the loudest parts of the sound are cut off flat because they are louder than the equipment can carry. It sounds much like a car stereo turned up past its limit: harsh and muddy rather than clearer, with words becoming harder to make out.

   Clipped audio is more difficult to transcribe than audio that is slightly too quiet, so if you are unsure, err on the quieter side.
   :::
2. Use [Audio Analysis](./settings.md#audio-analysis) to hear and see exactly what SYNQ Radio captured. This takes the guesswork out of setting volume levels: you can play back the capture and look at its waveform to confirm whether the audio is clipped, too quiet, or clean.
3. Check that the __Microphone Volume__ on the __Audio__ tab is appropriate. See [Adjusting Volume](./settings.md#adjusting-volume).
4. If the levels look right but transcriptions are still poor, the problem may be how the audio reaches the donor radio. See [Transcriptions are inaccurate or incomplete](#transcriptions-are-inaccurate-or-incomplete).

## Transcriptions are inaccurate or incomplete
If the donor radio volume is set correctly but transcriptions are still missing words, garbled or "Inaudible", check how people are using their radios and whether there is static on the channel.

### Radio technique
Poor radio technique is very common, especially with people who don't use radios every day on the job. Recommended technique varies somewhat between radio makes and models, so check your radio's manual for specifics, but in most cases make sure your team:
- Waits a moment after pressing the push-to-talk button before speaking. Otherwise the start of the message may not be transmitted.
- Finishes speaking before releasing the push-to-talk button. Otherwise the end of the message may be cut off.
- Holds the radio upright, with the microphone about 1 to 2 inches from their mouth. Too close distorts the audio; too far makes it quiet.
- Keeps the microphone uncovered and pointed toward their mouth.
- Speaks in a normal voice. Shouting distorts the audio, just like a donor radio volume set too high.
- Speaks clearly and at a normal pace.

### Interference
Static on the radio channel makes speech harder to transcribe. Use [Audio Analysis](./settings.md#audio-analysis) to listen for static in the captured audio.
- __Electrical noise near the kit.__ Equipment such as motors, compressors, fluorescent lighting and network gear can introduce static. Move the kit away from these sources.
- __Users at the edge of range.__ Transmissions from far away, or from places like coolers, back rooms or behind metal racking, may arrive with static or break up. Test by transmitting from that location to another radio placed next to the kit.

## Agent doesn't respond
If you ask a question of an agent and you don't get a response:
1. First, check the transcript to confirm what was actually transcribed. If nothing was transcribed, then it is a transcription issue, rather than an agent issue. See [Transcriptions are "Inaudible"](#transcriptions-are-inaudible) and [Transcriptions are inaccurate or incomplete](#transcriptions-are-inaccurate-or-incomplete).
2. Does the transcription contain the name or alias of the agent within the first few words of the transcription?
   - You typically need to wake up an agent using its name or alias. For example, "Hey Toby, how many...". If the agent's name is missing from the transcription it may not be responding because it didn't think the message was intended for it.
   - If the transcription starts partway through the message, the user may have started speaking too soon after pressing the push-to-talk button, cutting off the agent's name. See [Radio technique](#radio-technique).
   - Once awake, an agent typically stays active for a configured Session Timeout interval. For example, 30 seconds. During this _awake_ interval you can carry on a conversation with the agent without addressing it by name each time. However, once that interval elapses, you'll need to wake it up again. Check the times of the transcript entries to determine whether the agent isn't responding because the session timeout has elapsed.
