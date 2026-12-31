# UltraGrab — 4K Video Downloader (audio ke saath)

UltraGrab ek personal iOS app hai jo **direct video links** aur **HLS streams**
se video download karta hai — 4K tak, **audio ke saath, mute nahi**.

Premium dark-glass UI, SmoothClip wali family. SwiftUI, iOS 26, koi third-party
dependency nahi.

## Features

- Link paste karo ya **Clipboard se lo** button dabao — link auto validate hota hai
- Video ki jaankari pehle dikhti hai: resolution (4K/1080p badge), duration, size
- **Audio info pehle se saaf**: `Audio: Yes · AAC · Stereo` ya `Audio: No`
  - Source mein audio hi nahi hai to download se pehle **warning** milti hai
- HLS master playlist ke saare quality variants (4K/1440p/1080p/720p…) chips mein,
  andazan size ke saath — jo quality chuno wahi download hogi
- Background download (app band ho to bhi chalta hai), live progress,
  speed + ETA, **pause / resume / cancel**
- Download history: thumbnail, naam, size, resolution, audio badge
- Tap karke app mein play, **Photos mein save**, ya share sheet se Files mein rakho
- Delete history se (menu ya long-press)

## Audio kaise handle hota hai (mute video nahi aayega)

Ye app ki sabse important design choice hai:

1. **HLS (.m3u8)** mein aksar video aur audio **alag renditions** hote hain.
   Agar sirf video variant playlist download karo to video **mute** aata hai.
   Isliye UltraGrab hamesha **master playlist** se `AVAssetDownloadTask`
   (Apple ka official offline HLS tareeka) se download karta hai — ye chuni
   hui quality ke saath **matching audio rendition bhi ek saath** download
   karke ek hi package (`.movpkg`) mein rakhta hai.
   Quality targeting minimum bitrate + presentation size se hota hai.
2. Inspect karte waqt master playlist ke `EXT-X-MEDIA TYPE=AUDIO` renditions
   aur variant ke `CODECS` dono parse hote hain, aur `AVAsset` se bhi audio
   track confirm hota hai — isliye UI ka Audio badge bharosemand hai.
3. **Direct MP4/MOV/M4V** links mein audio file ke andar hi hota hai;
   inspect par audio track, codec (AAC/Dolby/Opus…) aur channels
   (Mono/Stereo/5.1) padh kar dikhaye jate hain.
4. Download khatm hone par asal file mein audio track **verify** hota hai aur
   history mein `Audio` / `Mute` badge lagta hai. Agar source mein audio tha
   lekin file mein nahi aaya, app saaf bata deta hai.

## Kya support hai, kya nahi

| Link type | Support |
|---|---|
| Direct `.mp4` / `.mov` / `.m4v` | ✅ Download + play + Photos save |
| Direct `.mkv` / `.webm` | ✅ Download + share (iOS player/Photos inhe nahi samajhte) |
| HLS `.m3u8` (khuli stream) | ✅ Quality chun kar, audio ke saath, app mein offline play |
| YouTube / Instagram / TikTok page links | ❌ Protected streams — friendly error milta hai |
| DRM / encrypted streams (Netflix, Hotstar…) | ❌ Bilkul support nahi, koi bypass nahi |

Sirf wahi content download karo jise download karne ka tumhe haq ho.

### Limitations

- HLS download `.movpkg` package mein save hota hai — ye app ke andar play
  hota hai, Photos mein save nahi hota (Apple ki limitation). Direct MP4/MOV
  Photos mein save ho jate hain.
- HLS quality minimum-bitrate targeting se chuni jati hai; kuch streams par
  system usse ek step upar wali quality bhi le sakta hai.
- Live streams (bina end wali) download ke liye nahi hain.
- Kuch server resume support nahi karte — wahan pause ke baad download
  shuru se chalega.

## Build (Codemagic)

Repo mein source unpacked hai. Codemagic workflow **Build IPA**:

1. `xcodegen` se `UltraGrab.xcodeproj` banta hai (`project.yml` se)
2. `xcodebuild` Release build, signing off
3. Unsigned `UltraGrab.ipa` artifact — sideload ke liye

`main` par push hote hi build auto-trigger hota hai.

Local build ke liye: `brew install xcodegen && xcodegen`, phir Xcode mein
`UltraGrab.xcodeproj` kholo.

## Project structure

```
Sources/
  UltraGrabApp.swift    App entry + background session handler
  ContentView.swift     Saari screens (link, quality, downloads, history, player)
  Theme.swift           Premium dark-glass design system
  Models.swift          VideoInfo, HLSVariant, AudioInfo, history models
  LinkInspector.swift   Link validation, metadata, HLS playlist + audio parsing
  DownloadManager.swift Background downloads, pause/resume, history, Photos save
  Assets.xcassets/      App icon
project.yml             XcodeGen project definition
codemagic.yaml          CI: unsigned IPA build
```

Bundle ID: `com.personal.ultragrab` · Deployment target: iOS 26.0

## "Har app/site support" — asal mein kya chalta hai

1. **Kisi bhi app se share/paste kiya text** — share text mein chhupa link
   app khud nikaal leta hai.
2. **Clipboard suggestion** — app khulte hi clipboard mein link ho to
   "use karo" wala button dikhta hai.
3. **og:video pages** — page link paste karo, page ke public meta tags
   (`og:video`, `twitter:player:stream`) mein direct media URL ho to
   app wahi download karta hai.
4. **In-app browser** — koi bhi site kholo, video play karo; app page ke
   `<video>` elements aur media resources se direct `.mp4`/`.m3u8` URL
   detect karke download button deta hai. Yehi sabse practical
   "har site support" hai.
5. **Protected platforms** (YouTube, Netflix, Hotstar, Instagram…) —
   inki streams DRM/protected hoti hain, direct media URL page mein
   hota hi nahi. Wahan saaf error milta hai; koi DRM bypass, token
   extraction ya stream cracking nahi hota.
