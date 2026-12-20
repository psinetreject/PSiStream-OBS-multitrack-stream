# Second audio track for OBS Studio

Keep music in your live stream while sending a second mix with just your voice, game audio, and alerts. This Lua script adds a second AAC audio track to compatible OBS streaming outputs, including setups where OBS hides the **Twitch VOD Track** option.

[Download the Lua script](https://raw.githubusercontent.com/psinetreject/PSiStream-OBS-multitrack-stream/master/src/psistream-second-audio-track.lua) · [View the source](https://github.com/psinetreject/PSiStream-OBS-multitrack-stream/blob/master/src/psistream-second-audio-track.lua) · [Check your setup](#check-your-setup)

## Do you need the script?

- **OBS already shows Twitch VOD Track.** Use the built-in option. If you installed this script, stop streaming and remove it from **Tools → Scripts** before using the built-in track. Leaving the script loaded with **Enabled** unchecked can clear the second audio slot when you start streaming.
- **Your selected service hides the option.** Use this script if your streaming output and destination support a second audio track. Check with your relay or platform to see what it does with that track.
- **You use Enhanced Broadcasting or Multitrack Video.** Support is unconfirmed. OBS uses a different output for this mode, which may replace the audio configuration during startup.

The script works independently of PSiStream. You need an OBS Studio build with Lua scripting support. It was written against OBS Studio 32.2.

## Install the script

1. Stop streaming before changing your setup.
2. Right-click [psistream-second-audio-track.lua](https://raw.githubusercontent.com/psinetreject/PSiStream-OBS-multitrack-stream/master/src/psistream-second-audio-track.lua) and choose **Save link as**. Keep the `.lua` extension and save the file somewhere permanent.
3. In OBS Studio, open **Tools → Scripts**, click **+**, and select the file.
4. Select the script in the list. On the right, leave **Enabled** checked and choose the OBS track that carries your second mix. The default is **Track 2**.

OBS loads the file from the location you selected. If you move or rename it, add it again.

![PSiStream second audio track settings in OBS Studio](images/obs-script-settings.png)

## Set up a music-free mix

This example uses **Track 1** for live viewers and **Track 2** for the mix you want saved in a Twitch VOD.

In OBS, open **Edit → Advanced Audio Properties**. Clear **Active Sources Only** to include sources from other scenes. Set the track checkboxes like this.

| Audio source | Track 1 · Live | Track 2 · VOD |
| --- | :---: | :---: |
| Microphone | ✓ | ✓ |
| Game audio | ✓ | ✓ |
| Alerts | ✓ | ✓ |
| Music | ✓ | Leave unchecked |

![OBS Advanced Audio Properties showing which sources feed each audio track](images/obs-audio-routing.png)

**Music needs its own audio source.** If Desktop Audio captures both the game and your music player, OBS cannot separate them with track checkboxes. Capture them separately and check that Desktop Audio isn't adding the music back into Track 2.

For examples using Voicemeeter, GoXLR, or a two-PC setup with NDI, see the [original project's audio routing guide](https://github.com/ratwithacompiler/OBS-multitrack-stream#readme).

## Check your setup

Starting a stream can send it to your audience. Use a private test destination if you want to rehearse. On PSiStream, use **Pre-flight check → Test privately** and confirm all destinations are disabled before starting OBS.

1. Open **Tools → Scripts → Script Log**.
2. Start streaming to your test destination. Look for these lines with the default settings.

   ```text
   created encoder on OBS track 2 at 160 kbps
   attached: index 1 now holds PSISTREAM_SECOND_AUDIO_V1
   ```

3. Check the receiving end. The log confirms that OBS attached the encoder at startup. Your relay or platform determines whether it receives and uses the second mix. A private PSiStream rehearsal checks the incoming stream only.
4. Stop the test stream before re-enabling any public destinations. To verify Twitch playback, check a new VOD after your next broadcast. Listen for a moment where both music and speech were audible live. You should hear the speech alone if those were the only two sources.

![OBS Script Log showing the second audio track setup](images/obs-script-log.png)

## Multistreaming with PSiStream

[PSiStream](https://psistream.com/) can relay one OBS stream to Twitch, YouTube, Kick, and custom RTMP destinations. For example, you can send Twitch both mixes and select **Use Audio Track 2** for a YouTube destination that should receive only the music-free mix.

If you follow the standard PSiStream setup and OBS shows the built-in Twitch VOD Track option, you can skip this script.

- [Set up your first multistream and run a private rehearsal](https://psistream.com/docs#first-multistream)
- [Configure Twitch VOD audio in OBS with screenshots](https://psistream.com/guides/keep-twitch-vods-unmuted)

## Script settings

| Setting | Default | What it controls |
| --- | --- | --- |
| Enabled | On | Attaches the second encoder at startup. When off, the loaded script clears the second audio slot at startup. |
| Clean-mix audio track (1-6) | 2 | Selects which OBS mixer track feeds the second encoder. |
| Bitrate (kbps) | 160 | Sets the AAC bitrate for the second mix, from 60 to 320 kbps. |

Changes to these settings take effect the next time you start streaming.

## Troubleshooting

### Why does the log say index 1 when I selected Track 2?

OBS numbers output slots from zero. Index 1 is the second audio slot. The track you select in the script determines which mix feeds that slot.

### What does “index 1 reads back EMPTY” mean?

OBS returned an empty slot immediately after the script tried to attach the encoder. Check the preceding `streaming output id` line. If you're using Enhanced Broadcasting, try a private test with standard RTMP output to isolate the issue. If you report a problem, include your OBS version, output ID, and relevant script warnings. Remove any stream keys or private URLs first.

### Why do both mixes sound the same?

Confirm that the script's **Clean-mix audio track** matches the column you edited in **Advanced Audio Properties**. Check for duplicate audio capture, especially music picked up by both an application source and Desktop Audio.

### Can this restore audio in an existing VOD?

No. The script changes the audio you send on future broadcasts. It cannot restore past audio or guarantee that a platform will leave a recording unmuted.

## How it works

OBS controls VOD track visibility in `UpdateVodTrackSetting` in `frontend/settings/OBSBasicSettings_Stream.cpp`. The built-in control can also appear for a Custom service when the hidden `EnableCustomServerVodTrack` flag is set.

On `OBS_FRONTEND_EVENT_STREAMING_STARTING`, the script creates an `ffmpeg_aac` encoder for the selected mixer track, attaches it using `obs_output_set_audio_encoder`, and reads back the second output slot for diagnostics. It keeps a reference to the encoder until the stream stops, then detaches and releases it.

## Credits and license

Fork of [OBS-multitrack-stream](https://github.com/ratwithacompiler/OBS-multitrack-stream) by RatWithAShotgun.

Original work © 2020 RatWithAShotgun. Modified in 2026 by PSiStream LLC. The script header lists the changes.

Licensed under [GPL-2.0-or-later](https://github.com/psinetreject/PSiStream-OBS-multitrack-stream/blob/master/LICENSE).
