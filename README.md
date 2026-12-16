# Scratch Now
Scratch any sound from Spotify, Apple Music, or Youtube!

<img src="https://github.com/kyab/Scratch-Now/blob/main/Scratch%20Now/Assets.xcassets/AppIcon.appiconset/iconfinder_2378480_dj_mixer_music_player_icon_512px-1.png?raw=true" width="150px">

## Demo
https://www.youtube.com/watch?v=ywexuLjjwkQ

## Install
1. Download latest installer from https://github.com/kyab/Scratch-Now/releases  
2. Run installer.  

## Troubleshooting

### Recording / streaming: both the original and the scratched sound are recorded
When Scratch Now is running and you record or stream with system audio — using macOS screen recording or OBS (Open Broadcaster Software) — the recording contains both the original sound (Safari playing YouTube, Spotify, etc.) and the scratched sound from Scratch Now, so it sounds doubled. You only hear the scratched sound yourself.

**Why:** ScreenCaptureKit (Apple's screen and audio capture framework) captures audio per app, so the original sound that Scratch Now mutes is still captured. Apple's API has no option to avoid this.

**Workaround:** Use the virtual audio driver [Background Music](https://github.com/kyleneideck/BackgroundMusic).

1. Install Background Music. See https://github.com/kyleneideck/BackgroundMusic for download and install instructions.
2. Set the system default output device to Background Music.
3. In your screen recording settings, set the audio input to Background Music.

Only the scratched sound is recorded. This was verified with macOS screen recording. The same idea applies when you record with other capture apps or stream with OBS: set the virtual driver as the default output and as the audio input of the capture app.

To keep hearing the sound yourself, choose the final output device (speakers or headphones) in the virtual driver's routing app. When you use Background Music, its app runs in the menu bar and lets you select the output device. Some other virtual drivers also let you choose where their output is routed.

## トラブルシューティング

### 録画・配信: 元の音と Scratch Now の加工音の両方が録られる
Scratch Now の起動中に、macOS 標準のスクリーン収録や OBS（Open Broadcaster Software）でシステム音声込みで録画・配信すると、元の音（Safari の YouTube、Spotify など）と Scratch Now の加工音の両方が録られ、二重に聞こえます。本人の耳には加工音しか聞こえません。

**理由:** ScreenCaptureKit（Apple の画面・音声キャプチャ用フレームワーク）はアプリごとに音を取るため、Scratch Now がミュートした元の音も録画に入ります。Apple の API には、これを避けるオプションがありません。

**回避策:** 仮想オーディオドライバの [Background Music](https://github.com/kyleneideck/BackgroundMusic) を使います。

1. Background Music をインストールします。入手・インストール方法は https://github.com/kyleneideck/BackgroundMusic を参照してください。
2. システムのデフォルト出力を Background Music にします。
3. スクリーン収録側の音声入力を Background Music にします。

これで加工音だけが録れます。macOS 標準のスクリーン収録で確認しています。ほかのキャプチャアプリで録画する場合や OBS で配信する場合も考え方は同じで、仮想ドライバを既定の出力と、キャプチャアプリの音声入力にしてください。

自分でも音を聞くには、仮想ドライバのルーティングアプリで最終的な出力デバイス（スピーカーやヘッドフォン）を選びます。Background Music を使う場合は、メニューバーで動くアプリから出力デバイスを選べます。ほかの仮想ドライバにも、出力のルーティング先を選べるものがあります。

## License
MIT
