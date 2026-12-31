# Firefly FM

**Who calls a radio station after the city falls asleep?**

![A red panda leans toward a brass microphone. A tiny golden caller flies in under the moon.](preview.gif)

[Watch the 12-second film with sound](demo.mp4) · [中文](README.zh-CN.md) · [Recording and shot prompts](prompts.md)

## Take the night shift

Download the [source ZIP](https://github.com/Haihe2026/pocket-avatar-firefly-fm/archive/refs/heads/main.zip), unzip it and open **index.html** in a browser with Canvas and Web Audio. Press **Play**. The red panda speaks in low, squishy vowels. The high whistles belong to the visitor. Watch what the row of lights does when the visitor answers.

1. Record yourself on your phone. Try “Little light, are you there?” Leave a long pause. Whisper “I see you.” Use a clip you have permission to use.
2. Tap **Use my audio**, select a short WAV or MP3 and press **Play**. Leave the page open. No account, microphone permission or upload is needed.
3. Drag the slider through the pause. The mouth relaxes and the level lights go dark. **Mute** lets you judge the movement alone. **Replay** keeps your clip. **Original calls** clears it and restores the duet.

Use a browser-decodable file up to 8 MB. The shot lasts 12 seconds. Shorter files leave a quiet tail and longer ones are cut at 12 seconds. With your file, any loud sound can open the mouth, including background noise. The listener’s tilt and the firefly’s flight stay on their original schedule.

## How the trick works

The built-in voices are invented calls synthesized here. Each host sound has an envelope and a wide, round or open mouth cue. The visitor has a separate channel of animation, so a reply never moves the host’s lips. A custom clip replaces both sounds. The page measures level and sample-to-sample changes in short windows, then smooths the result. That gives a rough mouth shape without identifying words.

**Before** and **After** jump to 0 and 11.8 seconds. Press **Save frame · PNG** at each stop, or download [Waiting](before.png) and [Found you](after.png). Open [Teruns Before & After](https://teruns.com/before-after-studio?utm_source=github&utm_medium=firefly_fm&utm_campaign=before-after-studio), select both images, choose **Side by side**, and fit both under **Adjust individual images**. Export a PNG. This editor compares stills. Use the local page for audio playback. The included MP4 is the original duet, and the page exports still frames only.

## About Pocket Avatar

[Steve Darlow’s model card](https://huggingface.co/darlow/pocket-avatar) describes small networks for animating a face in a browser. See the [upstream code](https://github.com/kerpopule/pocket-avatar), [first release](https://github.com/kerpopule/pocket-avatar/releases/tag/v1.0.1), [voice selection update](https://github.com/kerpopule/pocket-avatar/releases/tag/v1.3.0) and [author’s demo](https://darlow.me/avatar). The upstream project requires compatible WebGPU hardware with 16-bit float support. Use only faces and voices you have permission to use.

Firefly FM is an independent hand-drawn listening exercise inspired by Pocket Avatar. It runs entirely in a local HTML file and does not process photos, clone voices or run the upstream model. No upstream assets, weights or code are included.

[More motion exercises](https://github.com/Haihe2026/awesome-ai-motion-examples) · The original drawings, code, synthesized effects and film are available under [MIT](LICENSE).
