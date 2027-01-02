# Awesome Mac

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-mac?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-897-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-mac?color=blue)](https://github.com/abordage/awesome-mac/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-2,038,454-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-mac)](LICENSE)

**Automated. Curated. Ranked.**

macOS software and tools from the open-source community. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

The list selects live projects by topic and activity. Repository code, dependencies, and behavior are not checked for security or vulnerabilities. Evaluate a project yourself before installing or connecting it.

**Daily process:** Merge community PRs -> Scan repos -> Filter stale projects -> Recalculate scores -> Rebuild list

<details>
<summary>Contents</summary>

- [Audio & Video](#audio--video)
  - [Editors](#audio--video--editors)
  - [Players](#audio--video--players)
  - [Dictation](#audio--video--dictation)
  - [Meetings](#audio--video--meetings)
  - [Utilities](#audio--video--utilities)
- [AI Chat](#ai-chat)
- [Communication](#communication)
- [Design & Graphics](#design--graphics)
  - [Design Tools](#design--graphics--design-tools)
  - [Image Tools](#design--graphics--image-tools)
  - [Screen Capture](#design--graphics--screen-capture)
- [Developer Tools](#developer-tools)
  - [Code Editors](#developer-tools--code-editors)
  - [Databases](#developer-tools--databases)
  - [HTTP](#developer-tools--http)
  - [Developer Utilities](#developer-tools--developer-utilities)
  - [Version Control](#developer-tools--version-control)
  - [Virtualization](#developer-tools--virtualization)
- [File Management](#file-management)
  - [File Managers](#file-management--file-managers)
  - [Finder](#file-management--finder)
  - [File Sharing](#file-management--file-sharing)
  - [File Utilities](#file-management--file-utilities)
  - [Archives](#file-management--archives)
  - [PDF](#file-management--pdf)
- [Gaming](#gaming)
- [Networking](#networking)
  - [Download Tools](#networking--download-tools)
  - [Network Analysis](#networking--network-analysis)
  - [Proxy & VPN](#networking--proxy--vpn)
  - [Remote Access](#networking--remote-access)
- [Productivity](#productivity)
  - [Task Management](#productivity--task-management)
  - [Automation](#productivity--automation)
  - [Mouse](#productivity--mouse)
  - [Clipboard](#productivity--clipboard)
  - [Translation](#productivity--translation)
- [Reading & Writing](#reading--writing)
  - [Ebooks](#reading--writing--ebooks)
  - [Note-taking](#reading--writing--note-taking)
  - [RSS](#reading--writing--rss)
- [Security](#security)
  - [Password Managers](#security--password-managers)
  - [System Security](#security--system-security)
  - [Unlock](#security--unlock)
- [System Tools](#system-tools)
  - [Desktop & System](#system-tools--desktop--system)
  - [Wallpaper](#system-tools--wallpaper)
  - [Input](#system-tools--input)
  - [Awake](#system-tools--awake)
  - [Menu Bar](#system-tools--menu-bar)
  - [Notch](#system-tools--notch)
  - [Package Managers](#system-tools--package-managers)
  - [QuickLook Plugins](#system-tools--quicklook-plugins)
  - [System Utilities](#system-tools--system-utilities)
  - [Cleanup](#system-tools--cleanup)
- [Terminal](#terminal)
  - [Emulators](#terminal--emulators)
- [Window Management](#window-management)
- [Browsers](#browsers)

</details>


## Audio & Video


<a id="audio--video--editors"></a>
**Editors**

- Cuts a long video into captioned vertical clips, on the device [mutonby/shortcast](https://github.com/mutonby/shortcast) ☆`401`
- MP4 editor for subtitles, audio, chapters, and QuickTime tracks [SublerApp/Subler](https://github.com/SublerApp/Subler) ☆`270`
- Edits tags, artwork, and filenames of music files [ChrisLloydME/AudioMator](https://github.com/ChrisLloydME/AudioMator) ☆`51`
- Native FFmpeg front end for converting, trimming, and merging video [ixiehao/MP4Flow](https://github.com/ixiehao/MP4Flow) ☆`19`

<a id="audio--video--players"></a>
**Players**

- Video player based on mpv [iina/iina](https://github.com/iina/iina) ☆`47,796`
- Native YouTube and YouTube Music app [sozercan/kaset](https://github.com/sozercan/kaset) ☆`2,791`
- Offline music player [kushalpandya/Petrichor](https://github.com/kushalpandya/Petrichor) ☆`1,827`
- Native music player that uses no third-party server [missuo/kumone](https://github.com/missuo/kumone) ☆`1,560`
- Plays lossy, lossless, tracker, game, and MIDI audio [losnoco/Cog](https://github.com/losnoco/Cog) ☆`1,074`
- Native TVBox player for Apple TV, iPhone, iPad, and Mac [jo32/tvbox-silicon](https://github.com/jo32/tvbox-silicon) ☆`897`
- Tunes FM with an RTL-SDR stick; the new app is AntennaHead [dsward2/LocalRadio](https://github.com/dsward2/LocalRadio) ☆`415`
- Native macOS audiophile player using BASS and TagLib [rvarunrathod/HiFidelity](https://github.com/rvarunrathod/HiFidelity) ☆`340`
- Native IPTV player for Xtream Codes and M3U playlists [bilipp/Lume](https://github.com/bilipp/Lume) ☆`227`
- Listens to radio through an RTL-SDR stick [getoffmyhack/waveSDR](https://github.com/getoffmyhack/waveSDR) ☆`239`
- Renders Winamp, WMP, and Sonique skins [ad-repo/nullplayer](https://github.com/ad-repo/nullplayer) ☆`200`
- YouTube player with SponsorBlock, 4K, and synced lyrics [shirkeharsh/mooziac](https://github.com/shirkeharsh/mooziac) ☆`184`
- Menu bar music player with no Dock icon [samzong/MacMusicPlayer](https://github.com/samzong/MacMusicPlayer) ☆`107`
- Plays your movies and shows, and marks what is unwatched [photangralenphie/MyMedia](https://github.com/photangralenphie/MyMedia) ☆`105`
- Plays DSD, Atmos, TrueHD, and DTS bit-perfect [vespertineapp/Vespertine](https://github.com/vespertineapp/Vespertine) ☆`89`
- Plays a local music library, with gapless playback and an equalizer [bocan/bocan-music](https://github.com/bocan/bocan-music) ☆`77`
- Plays local FLAC, MP3, WAV, and M4A files [wandercn/fmusic](https://github.com/wandercn/fmusic) ☆`44`
- Spotify client with translated lyrics, 6-band EQ, and local files [qupe/Glidify](https://github.com/qupe/Glidify) ☆`23`
- Gapless player that leaves the audio untouched [ShikiSuen/MadTunes](https://github.com/ShikiSuen/MadTunes) ☆`16`

<a id="audio--video--dictation"></a>
**Dictation**

- Dictates on the device and can use the text on screen [Beingpax/VoiceInk](https://github.com/Beingpax/VoiceInk) ☆`7,487`
- Dictates locally or in the cloud, then edits the text [TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac) ☆`2,016`
- Dictates into the focused app, on the device [marswaveai/TypeNo](https://github.com/marswaveai/TypeNo) ☆`905`
- Dictates into the focused app with an on-device model [opennookorg/betterwispr](https://github.com/opennookorg/betterwispr) ☆`578`
- Dictates with Apple's speech framework, on the device [FrigadeHQ/yap](https://github.com/FrigadeHQ/yap) ☆`496`
- Dictates on the device, and can transcribe a meeting [saurabhav88/EnviousWispr](https://github.com/saurabhav88/EnviousWispr) ☆`292`
- Transcribes a file or dictates, on the device, with Qwen [VladUZH/qwen-scribe](https://github.com/VladUZH/qwen-scribe) ☆`228`
- Native voice-to-text with offline and cloud cleanup [writingmate/aidictation](https://github.com/writingmate/aidictation) ☆`145`
- Dictates through your AssemblyAI key and pastes the text [AssemblyAI/blurt](https://github.com/AssemblyAI/blurt) ☆`92`
- Dictates Thai and English into the focused app, on the device [chayapats/oliv](https://github.com/chayapats/oliv) ☆`90`
- Dictates on the device and pastes the text [kdcokenny/OpenDictation](https://github.com/kdcokenny/OpenDictation) ☆`64`
- Dictates at the cursor, and the audio stays on the Mac [larryxiao/openquack](https://github.com/larryxiao/openquack) ☆`58`
- Pastes speech from Deepgram while Fn is held [evoleinik/fnkey](https://github.com/evoleinik/fnkey) ☆`48`
- Dictates on Mac, Windows, and iPhone [xingbofeng/VoxFlow](https://github.com/xingbofeng/VoxFlow) ☆`49`
- Dictates into the focused app and transcribes media [Berliner187/Golosok](https://github.com/Berliner187/Golosok) ☆`38`
- Dictates at the cursor with Parakeet, and nothing is uploaded [rcourtman/presspeech](https://github.com/rcourtman/presspeech) ☆`37`
- Dictates into any app, with speech and cleanup on the Mac [ryleighnewman/YapToText](https://github.com/ryleighnewman/YapToText) ☆`32`
- Dictates on the device, or through a cloud you pick [DragonKingIO/Cadenza-voice](https://github.com/DragonKingIO/Cadenza-voice) ☆`31`
- Dictates at the cursor with an on-device model [conrader/plainsay](https://github.com/conrader/plainsay) ☆`27`
- Dictates at the cursor and can rewrite the words [shimoverse/openvoiceflow](https://github.com/shimoverse/openvoiceflow) ☆`25`
- Turns speech into text on the device [sonor-studio/Sonor](https://github.com/sonor-studio/Sonor) ☆`35`
- Dictates with your Gemini key, or with Whisper on the Mac [larshurrelb/quicktalk-app](https://github.com/larshurrelb/quicktalk-app) ☆`21`
- Dictates on the device, then applies your own rewrite rules [znat/parrotflow](https://github.com/znat/parrotflow) ☆`16`
- Dictates into any app through your Soniox or Deepgram key [nickustinov/typester-macos](https://github.com/nickustinov/typester-macos) ☆`17`

<a id="audio--video--meetings"></a>
**Meetings**

- Records a call as two tracks and transcribes it on the device [humanitas-labs/quill](https://github.com/humanitas-labs/quill) ☆`3,964`
- Records a meeting and labels the speakers, on the device [scosman/Biscotti](https://github.com/scosman/Biscotti) ☆`665`
- Records Teams, Zoom, or Webex and transcribes it locally [pasrom/meeting-transcriber](https://github.com/pasrom/meeting-transcriber) ☆`307`
- Records a call on its own and transcribes it on Mac or Windows [gsamat/amanu](https://github.com/gsamat/amanu) ☆`272`
- Transcribes audio on the device [Aayush9029/petal](https://github.com/Aayush9029/petal) ☆`279`
- Records Zoom, Meet, and Teams on the Mac and transcribes them there [juinwei7/Shiyin](https://github.com/juinwei7/Shiyin) ☆`265`
- Writes meeting notes from a transcript, on the Mac or in the cloud [ariso-ai/oats](https://github.com/ariso-ai/oats) ☆`115`
- Writes meeting minutes on the device, each line linked to the audio [tancheng33/tingo](https://github.com/tancheng33/tingo) ☆`75`
- Records a call from the mic and system audio, then transcribes it [scaccogatto/nastro](https://github.com/scaccogatto/nastro) ☆`37`
- Call recorder with on-device transcription and speaker labels [GeiserX/akou](https://github.com/GeiserX/akou) ☆`33`
- Transcribes mic, media, and system audio and burns subtitles [maddylaneeee/ShengJi](https://github.com/maddylaneeee/ShengJi) ☆`33`
- Transcribes an app on the device and tells the voices apart [Bouliw/earshot](https://github.com/Bouliw/earshot) ☆`23`
- Records lectures, meetings and calls and writes structured notes [louiskl/Earnote](https://github.com/louiskl/Earnote) ☆`22`
- Records Zoom, Meet, and Teams calls, then names speakers [Digisensus/digisensus-recorder](https://github.com/Digisensus/digisensus-recorder) ☆`20`

<a id="audio--video--utilities"></a>
**Utilities**

- Passes audio between apps with no added latency [ExistentialAudio/BlackHole](https://github.com/ExistentialAudio/BlackHole) ☆`20,253`
- Sets each app's volume and pauses music for other audio [kyleneideck/BackgroundMusic](https://github.com/kyleneideck/BackgroundMusic) ☆`19,446`
- Converts videos to high-quality GIFs [sindresorhus/Gifski](https://github.com/sindresorhus/Gifski) ☆`8,641`
- System-wide audio equalizer and mixer [bitgapp/eqMac](https://github.com/bitgapp/eqMac) ☆`6,865`
- Switches sample rate for Apple Music Lossless playback [vincentneo/LosslessSwitcher](https://github.com/vincentneo/LosslessSwitcher) ☆`2,067`
- GUI front end for yt-dlp [section83/MacYTDL](https://github.com/section83/MacYTDL) ☆`1,106`
- Plays one stream on several Bluetooth devices at once [wozniakpawel/PairPods](https://github.com/wozniakpawel/PairPods) ☆`884`
- Shows live bilingual subtitles for any app, on the device [franklioxygen/v2s](https://github.com/franklioxygen/v2s) ☆`545`
- Equalizes all audio, with no extra driver [andreypudov/core-eq](https://github.com/andreypudov/core-eq) ☆`234`
- Plays one stream on several outputs, and can route each app [BarryBarrywu/tutti](https://github.com/BarryBarrywu/tutti) ☆`123`
- Organizes audio samples from a folder [vincehi/pulp](https://github.com/vincehi/pulp) ☆`117`
- System-wide equalizer for macOS, with AutoEQ profiles [denzam/SystemEQ-for-Mac](https://github.com/denzam/SystemEQ-for-Mac) ☆`80`
- Marker extraction tool for Final Cut Pro [TheAcharya/MarkerData](https://github.com/TheAcharya/MarkerData) ☆`72`
- Switches to the headphones and microphone you ranked [camguillory/Audio-Priority-Bar](https://github.com/camguillory/Audio-Priority-Bar) ☆`69`
- Plays local music, with synced lyrics, on Mac, iPhone, and Android [can4hou6joeng4/Sonar](https://github.com/can4hou6joeng4/Sonar) ☆`59`
- Applies a 10-band equalizer to all system audio [snap-sites/SoundMax](https://github.com/snap-sites/SoundMax) ☆`60`
- Plays 7.1 through any headphones, and follows your head [dortanes/openspatial](https://github.com/dortanes/openspatial) ☆`35`
- Records system audio, one app, or the mic as a WAV [melissa-pereira-deel/home-rec](https://github.com/melissa-pereira-deel/home-rec) ☆`20`
## AI Chat

- Runs local or cloud agents and keeps their memory on the Mac [osaurus-ai/osaurus](https://github.com/osaurus-ai/osaurus) ☆`8,368`
- Runs Gemma 4 on an 8 GB Mac by streaming experts from disk [drumih/turbo-fieldfare](https://github.com/drumih/turbo-fieldfare) ☆`7,515`
- On-device Apple Intelligence chat, with no API key [Arthur-Ficial/apfel](https://github.com/Arthur-Ficial/apfel) ☆`6,685`
- Local-first AI workspace for documents and project tasks. [Orkas-AI/Orkas](https://github.com/Orkas-AI/Orkas) ☆`5,608`
- Chat with a local model that can read files on your Mac [johnbean393/Sidekick](https://github.com/johnbean393/Sidekick) ☆`3,325`
- Moves windows and reads the screen from a voice shortcut [SaarthurR/atticus-mac](https://github.com/SaarthurR/atticus-mac) ☆`1,027`
- Native AI chat client for your own API keys [SidhuK/WardenApp](https://github.com/SidhuK/WardenApp) ☆`350`
- Runs local models for chat, images, voice, and files [off-grid-ai/OGAD](https://github.com/off-grid-ai/OGAD) ☆`231`
- Opens ChatGPT, Claude, and other chats; the repo points to Utilix [bunnysayzz/AppleAI](https://github.com/bunnysayzz/AppleAI) ☆`144`
- Chat client for your own model, server, or OpenRouter [GigaDuckAI/conduck](https://github.com/GigaDuckAI/conduck) ☆`41`
- Chat client with MCP tools and memory on Mac, iPhone, and Watch [sozercan/ayna](https://github.com/sozercan/ayna) ☆`35`
- Asks a model from a hotkey, or sends the selection to a chat [shiquda/SpotAsk](https://github.com/shiquda/SpotAsk) ☆`26`
- Chats through your own API key, in the app or any text field [MindMacApp/MindMac](https://github.com/MindMacApp/MindMac) ☆`24`
## Communication

- Facebook Messenger desktop app [sindresorhus/caprine](https://github.com/sindresorhus/caprine) ☆`7,421`
- Forwards WeChat chats to an AI agent and Obsidian [freestylefly/WeChatBridge](https://github.com/freestylefly/WeChatBridge) ☆`3,053`
- Native IRC client [blendbyte/Textual](https://github.com/blendbyte/Textual) ☆`1,930`
- Chats, posts news, and shares files on a Hotline server [mierau/hotline](https://github.com/mierau/hotline) ☆`778`
- Chat client for XMPP, IRC, and other networks [adium/adium](https://github.com/adium/adium) ☆`403`
- XMPP client for macOS based on TigaseSwift XMPP library [tigase/beagle-im](https://github.com/tigase/beagle-im) ☆`210`
- Native Discord client [SakuraCordApp/SakuraCord](https://github.com/SakuraCordApp/SakuraCord) ☆`189`
- Mail client for Mailflare, Gmail, Outlook, and iCloud [hieunc229/mailflare-macos](https://github.com/hieunc229/mailflare-macos) ☆`144`
- Browses and searches the Messages history [glaurent/MessagesHistoryBrowser](https://github.com/glaurent/MessagesHistoryBrowser) ☆`104`
- Chats on Telegram, and is not an official client [FinchGram/FinchGram](https://github.com/FinchGram/FinchGram) ☆`27`
## Design & Graphics


<a id="design--graphics--design-tools"></a>
**Design Tools**

- Picks on-screen colours and checks their contrast [superhighfives/pika](https://github.com/superhighfives/pika) ☆`2,650`
- Unofficial native Excalidraw client [chocoford/ExcalidrawZ](https://github.com/chocoford/ExcalidrawZ) ☆`2,071`
- Standalone app for the system color picker [sindresorhus/System-Color-Picker](https://github.com/sindresorhus/System-Color-Picker) ☆`1,420`
- Designs HTML5 SVG art and animation with a WebKit view [dsward2/macSVG](https://github.com/dsward2/macSVG) ☆`1,304`
- Builds an app icon set, with banners, from a dropped image [SAP/macOS-icon-generator](https://github.com/SAP/macOS-icon-generator) ☆`650`
- Calculates column widths for a page layout [Slllava/gridfy](https://github.com/Slllava/gridfy) ☆`37`

<a id="design--graphics--image-tools"></a>
**Image Tools**

- Edits images with layers, masks, and blend modes [robbietilton/Compositor](https://github.com/robbietilton/Compositor) ☆`19,568`
- GUI image optimizer for Mac [ImageOptim/ImageOptim](https://github.com/ImageOptim/ImageOptim) ☆`10,072`
- Runs Stable Diffusion natively [MochiDiffusion/MochiDiffusion](https://github.com/MochiDiffusion/MochiDiffusion) ☆`7,983`
- Native TinyPNG client [kyleduo/TinyPNG4Mac](https://github.com/kyleduo/TinyPNG4Mac) ☆`4,005`
- Waterfall-style image viewer for macOS [netdcy/FlowVision](https://github.com/netdcy/FlowVision) ☆`1,511`
- Upscales images with local AI models [okooo5km/HiPixel](https://github.com/okooo5km/HiPixel) ☆`1,183`
- Native RAW photo editor for Mac, iPad, and iPhone [pdcgomes/redlamp](https://github.com/pdcgomes/redlamp) ☆`475`
- Browses, rates, and organizes RAW photos [cristibaluta/Imagin-Raw](https://github.com/cristibaluta/Imagin-Raw) ☆`203`
- Removes personal data from images, on the device [mkbula/HideMyData](https://github.com/mkbula/HideMyData) ☆`195`
- MS Paint for the Mac with screenshot markup and pixel-art tools [joshlin2201/itspaint](https://github.com/joshlin2201/itspaint) ☆`80`
- Compresses images and videos [edinabazi/Kompakt](https://github.com/edinabazi/Kompakt) ☆`60`
- Local image generation and editing on Apple silicon [gwenn-ha-dev/Siliconed](https://github.com/gwenn-ha-dev/Siliconed) ☆`54`
- Spatial photo slideshows that use Apple's Reframe models [elliotttate/SpatialSlideshow](https://github.com/elliotttate/SpatialSlideshow) ☆`43`
- Native image viewer for folders, EXIF, and multipage PDFs [ixiehao/LumaView](https://github.com/ixiehao/LumaView) ☆`34`
- Search local photos and short videos by text or image. [clipseeklab/clipseek](https://github.com/clipseeklab/clipseek) ☆`33`
- Crops images in batches [Xpycode/CropBatch](https://github.com/Xpycode/CropBatch) ☆`29`
- Browses a folder and copies the photos you keep [murlexander/louppe-media-culler](https://github.com/murlexander/louppe-media-culler) ☆`16`
- Native macOS board for arranging local images on a canvas [viktorkpkn/ImageCanvas](https://github.com/viktorkpkn/ImageCanvas) ☆`18`

<a id="design--graphics--screen-capture"></a>
**Screen Capture**

- Lightweight macOS screen recorder [lihaoyun6/QuickRecorder](https://github.com/lihaoyun6/QuickRecorder) ☆`8,889`
- Takes screenshots and records the screen [duongductrong/Snapzy](https://github.com/duongductrong/Snapzy) ☆`3,837`
- Takes screenshots and recordings you host yourself [fayazara/Screendrop](https://github.com/fayazara/Screendrop) ☆`2,674`
- Takes screenshots, records the screen, and edits video [KartikLabhshetwar/better-shot](https://github.com/KartikLabhshetwar/better-shot) ☆`2,510`
- Copies text from a selected area of the screen [amebalabs/TRex](https://github.com/amebalabs/TRex) ☆`1,989`
- Records the screen [jsattler/BetterCapture](https://github.com/jsattler/BetterCapture) ☆`1,775`
- Free native screenshot and screen recorder for macOS [lzhgus/Capso](https://github.com/lzhgus/Capso) ☆`1,654`
- Captures a screen region when Command is tapped twice [realskyrin/capcap](https://github.com/realskyrin/capcap) ☆`1,193`
- Searches text in screenshots and exports them as searchable PDFs [MMFoundation/OhMyShot](https://github.com/MMFoundation/OhMyShot) ☆`1,023`
- Stitches scrolling screenshots [Brkgng/ScrollSnap](https://github.com/Brkgng/ScrollSnap) ☆`952`
- Records the screen and system audio [Mnpn/Azayaka](https://github.com/Mnpn/Azayaka) ☆`770`
- Records the screen with auto-zoom; development is paused [syi0808/screenize](https://github.com/syi0808/screenize) ☆`627`
- Reads text, a code, or a color from a snip of the screen [alienator88/Viz](https://github.com/alienator88/Viz) ☆`533`
- Free, open-source screenshot tool, screen recorder, and video editor [OMARVII/Shotnix](https://github.com/OMARVII/Shotnix) ☆`200`
- Draws on the screen for a screenshot or a presentation [maxchuquimia/quickdraw](https://github.com/maxchuquimia/quickdraw) ☆`176`
- Records the screen and exports the video [jkuri/Reframed](https://github.com/jkuri/Reframed) ☆`178`
- Records the screen and camera [michaelshimeles/rec-rs](https://github.com/michaelshimeles/rec-rs) ☆`147`
- Takes screenshots, records the screen, and reads text in a region [aimen08/shotx](https://github.com/aimen08/shotx) ☆`128`
- Captures the screen and reads the text, from the menu bar [lukebuild/LuxShot](https://github.com/lukebuild/LuxShot) ☆`60`
- Pixel-perfect iPhone screen capture over USB or Wi-Fi [apoorvdarshan/TetherShot](https://github.com/apoorvdarshan/TetherShot) ☆`30`
- Organizes screenshots [m0ztop/Screenshoss](https://github.com/m0ztop/Screenshoss) ☆`21`
- Pins a screenshot on the screen as a floating hint [salemhilal/ScreenHint](https://github.com/salemhilal/ScreenHint) ☆`18`
## Developer Tools


<a id="developer-tools--code-editors"></a>
**Code Editors**

- Native macOS code editor, free and open [CodeEditApp/CodeEdit](https://github.com/CodeEditApp/CodeEdit) ☆`23,170`
- Plain text editor [coteditor/CotEditor](https://github.com/coteditor/CotEditor) ☆`8,837`
- Vim - the text editor - for macOS [macvim-dev/macvim](https://github.com/macvim-dev/macvim) ☆`7,899`
- Neovim GUI written in Swift [qvacua/vimr](https://github.com/qvacua/vimr) ☆`7,023`
- Canvas-based code editor for visual navigation [haystackeditor/haystack-editor](https://github.com/haystackeditor/haystack-editor) ☆`1,292`
- Edits code with completions, tree-sitter, and LSP [ChimeHQ/Chime](https://github.com/ChimeHQ/Chime) ☆`487`
- Lightweight native code editor for macOS [arietan/lite-edit](https://github.com/arietan/lite-edit) ☆`171`
- A fast, minimal native macOS text editor [mikker/Fst](https://github.com/mikker/Fst) ☆`70`
- Edits code on the GPU, with Git and several agents [cresohq/cresoedit](https://github.com/cresohq/cresoedit) ☆`69`
- Runs coding agents in isolated copies of the repo [fwdai/fletch](https://github.com/fwdai/fletch) ☆`40`
- Edits files larger than RAM, with text, hex, and Markdown views [nks-hub/textida](https://github.com/nks-hub/textida) ☆`39`

<a id="developer-tools--databases"></a>
**Databases**

- Runs PostgreSQL on the Mac [PostgresApp/PostgresApp](https://github.com/PostgresApp/PostgresApp) ☆`7,793`
- Manages MySQL and MariaDB databases [Sequel-Ace/Sequel-Ace](https://github.com/Sequel-Ace/Sequel-Ace) ☆`7,571`
- Native database client for Mac, Linux, iPhone, and iPad [TableProApp/TablePro](https://github.com/TableProApp/TablePro) ☆`6,743`
- Runs SQL queries and charts the results [bdash-app/bdash](https://github.com/bdash-app/bdash) ☆`1,519`
- Manages Redis databases [cmushroom/redis-pro](https://github.com/cmushroom/redis-pro) ☆`680`
- Runs MongoDB on the Mac [gcollazo/mongodbapp](https://github.com/gcollazo/mongodbapp) ☆`533`
- Keyboard-driven database client for macOS [reyzai/ramen](https://github.com/reyzai/ramen) ☆`463`
- Database client for macOS, with one Swift plugin per engine [emanuele-em/cove](https://github.com/emanuele-em/cove) ☆`181`
- Database client for SQL, Redis, MongoDB, and search engines [berry-apps/berrydb-desktop](https://github.com/berry-apps/berrydb-desktop) ☆`29`

<a id="developer-tools--http"></a>
**HTTP**

- Captures HTTP traffic and lets an agent read it [teologov/ReqRes](https://github.com/teologov/ReqRes) ☆`324`

<a id="developer-tools--developer-utilities"></a>
**Developer Utilities**

- Tracks token spend across coding agents [getagentseal/codeburn](https://github.com/getagentseal/codeburn) ☆`12,230`
- Installs Homebrew, Git, and other tools for web and mobile work [thoughtbot/laptop](https://github.com/thoughtbot/laptop) ☆`8,550`
- Unofficial app for WWDC videos, notes, and the schedule [insidegui/WWDC](https://github.com/insidegui/WWDC) ☆`8,747`
- Installs and switches Xcode versions [XcodesOrg/XcodesApp](https://github.com/XcodesOrg/XcodesApp) ☆`8,699`
- Xcode extension for Copilot, Codeium, and ChatGPT [intitni/CopilotForXcode](https://github.com/intitni/CopilotForXcode) ☆`8,191`
- Records an app's logs and URLSession traffic on Apple platforms [kean/Pulse](https://github.com/kean/Pulse) ☆`7,290`
- Official GitHub Copilot extension for Xcode [github/CopilotForXcode](https://github.com/github/CopilotForXcode) ☆`6,459`
- Controls the iOS Simulator [twostraws/ControlRoom](https://github.com/twostraws/ControlRoom) ☆`6,122`
- Edits files in hexadecimal [HexFiend/HexFiend](https://github.com/HexFiend/HexFiend) ☆`5,929`
- Builds a disk image for a Mac app [sindresorhus/create-dmg](https://github.com/sindresorhus/create-dmg) ☆`5,398`
- Injects Swift changes into a running iOS app [johnno1962/InjectionIII](https://github.com/johnno1962/InjectionIII) ☆`4,662`
- Serves local models to agents over OpenAI or Anthropic APIs [raullenchai/Rapid-MLX](https://github.com/raullenchai/Rapid-MLX) ☆`4,313`
- Wraps a script as a Mac app, with a window, droplet, or menu [sveinbjornt/Platypus](https://github.com/sveinbjornt/Platypus) ☆`3,470`
- Routes coding tools through a Claude or ChatGPT subscription [automazeio/vibeproxy](https://github.com/automazeio/vibeproxy) ☆`3,414`
- Decompiles Mac and iPhone apps [LaurieWired/Malimite](https://github.com/LaurieWired/Malimite) ☆`3,270`
- Launches iOS and Android simulators from the menu bar [okwasniewski/MiniSim](https://github.com/okwasniewski/MiniSim) ☆`3,222`
- Opens asset catalogs and extracts their images [insidegui/AssetCatalogTinkerer](https://github.com/insidegui/AssetCatalogTinkerer) ☆`2,913`
- Opens Hermes sessions and a terminal, locally or over SSH [dodo-reach/hermes-desktop](https://github.com/dodo-reach/hermes-desktop) ☆`2,044`
- Submits iOS apps to App Store Connect, including from an agent [blitzdotdev/blitz-mac](https://github.com/blitzdotdev/blitz-mac) ☆`1,773`
- Connects teammates and local coding agents in shared channels [alookai/alook](https://github.com/alookai/alook) ☆`1,728`
- Opens Claude, Codex, Copilot, or Gemini from the Dock [ryanstephen/lil-agents](https://github.com/ryanstephen/lil-agents) ☆`1,453`
- Deletes leftover Xcode files to free disk space [waylybaye/XcodeCleaner-SwiftUI](https://github.com/waylybaye/XcodeCleaner-SwiftUI) ☆`1,421`
- Writes Karabiner rules in edn instead of a long JSON file [yqrashawn/GokuRakuJoudo](https://github.com/yqrashawn/GokuRakuJoudo) ☆`1,419`
- Browses and imports skills for Codex and Claude Code [Dimillian/CodexSkillManager](https://github.com/Dimillian/CodexSkillManager) ☆`1,373`
- Suggests the next words in any app, on the device [FuJacob/cotabby](https://github.com/FuJacob/cotabby) ☆`1,175`
- Logs CPU, memory, GPU, battery from the menu bar [Zesty0wl/mac-performance-monitor](https://github.com/Zesty0wl/mac-performance-monitor) ☆`1,091`
- Searches local coding-agent transcripts and resumes one [jazzyalex/agent-sessions](https://github.com/jazzyalex/agent-sessions) ☆`983`
- Multi-window Mac and iOS client for the Hermes agent [awizemann/scarf](https://github.com/awizemann/scarf) ☆`950`
- Shows the system pasteboards [sindresorhus/Pasteboard-Viewer](https://github.com/sindresorhus/Pasteboard-Viewer) ☆`870`
- Runs DeepSeek locally and can open it in a coding tool [notatestuser/ds4-control](https://github.com/notatestuser/ds4-control) ☆`725`
- Deploys iOS builds from Dropbox [getappbox/AppBox-iOSAppsWirelessInstallation](https://github.com/getappbox/AppBox-iOSAppsWirelessInstallation) ☆`700`
- Downloads App Store packages, then re-signs and installs them [bahattinkoc/ipaverse](https://github.com/bahattinkoc/ipaverse) ☆`705`
- Mac AI agent that drives apps through Accessibility [AgentiLoop/Agent](https://github.com/AgentiLoop/Agent) ☆`667`
- Lets an agent tap and type on an iPhone through Mirroring [jfarcand/mirroir-mcp](https://github.com/jfarcand/mirroir-mcp) ☆`628`
- Desktop workspace for AI agents, runtimes, and scheduled tasks [hAcKlyc/MyAgents](https://github.com/hAcKlyc/MyAgents) ☆`620`
- Rotates coding-agent accounts and can race them on one task [razzant/claudexor](https://github.com/razzant/claudexor) ☆`552`
- Swift package that draws panels in the MacBook notch [mrkai77/DynamicNotchKit](https://github.com/mrkai77/DynamicNotchKit) ☆`491`
- Swift view that records a keyboard shortcut inside an app [Clipy/KeyHolder](https://github.com/Clipy/KeyHolder) ☆`428`
- Sends a model through an iOS, Mac, or web app and notes friction [awizemann/harness](https://github.com/awizemann/harness) ☆`369`
- Designs disk images with a live preview [saihgupr/DMGMaker](https://github.com/saihgupr/DMGMaker) ☆`352`
- Builds a small SwiftUI app from a prompt, without Xcode [Jeidoban/Ironsmith](https://github.com/Jeidoban/Ironsmith) ☆`347`
- Runs OpenClaw or Hermes agents in separate Mac user accounts [ThinkInAIXYZ/clawdhome](https://github.com/ThinkInAIXYZ/clawdhome) ☆`311`
- Shows live Claude Code and Cowork sessions [cordwainersmith/Claudoscope](https://github.com/cordwainersmith/Claudoscope) ☆`285`
- Manages SSH keys and the SSH config [Stmol/ssh-keys-manager-macos-app](https://github.com/Stmol/ssh-keys-manager-macos-app) ☆`270`
- Lets an agent drive the Safari you are signed into [achiya-automation/safari-mcp](https://github.com/achiya-automation/safari-mcp) ☆`263`
- Edits shell, Git, and other config files [iHongRen/configEditor](https://github.com/iHongRen/configEditor) ☆`286`
- Searches the GitHub repositories you have starred [starcat-app/Starcat](https://github.com/starcat-app/Starcat) ☆`241`
- Compares two texts and highlights differences as you type [nuance-dev/medio](https://github.com/nuance-dev/medio) ☆`237`
- Installs your apps and applies your Mac setup in one command [mpereira/macbook-playbook](https://github.com/mpereira/macbook-playbook) ☆`227`
- Switches Git identities and SSH keys [yefga/Switzy](https://github.com/yefga/Switzy) ☆`228`
- Turns a JSON file into Swift structs [zadr/j2s](https://github.com/zadr/j2s) ☆`239`
- Controls Xcode simulators for iPhone, Watch, TV, and Vision [lynns-lab/NeoSimulator](https://github.com/lynns-lab/NeoSimulator) ☆`216`
- Manages named Codex homes without copying tokens [Ducksss/codex-profiles](https://github.com/Ducksss/codex-profiles) ☆`209`
- Browses and installs skills for Claude Code and Codex [tddworks/SkillsManager](https://github.com/tddworks/SkillsManager) ☆`209`
- Tests a regular expression and previews the replacement [lexrus/RegExPlus](https://github.com/lexrus/RegExPlus) ☆`210`
- Watches local dev servers and iOS simulators [megootronic/Blink](https://github.com/megootronic/Blink) ☆`197`
- Controls the Android Emulator and inspects layouts [ateymoori/oh-my-android](https://github.com/ateymoori/oh-my-android) ☆`176`
- Runs several coding agents as a graph of hand-offs [scgopi/GraphCode](https://github.com/scgopi/GraphCode) ☆`173`
- Sends a note about the control under the pointer to an agent [britchie4/Loupe](https://github.com/britchie4/Loupe) ☆`142`
- Adds stock prices to coding tools; the menu-bar app is closed source [fatwang2/Pulse](https://github.com/fatwang2/Pulse) ☆`129`
- Compares two hidden coding models on one task in your own repo [bottomless/agent-duel](https://github.com/bottomless/agent-duel) ☆`119`
- Opens Pi, Claude Code, Codex, and other agents you already installed [hieunc229/Pie](https://github.com/hieunc229/Pie) ☆`122`
- Designs and builds custom disk images [kageroumado/rilmazafone](https://github.com/kageroumado/rilmazafone) ☆`119`
- Switches between self-hosted AI gateway consoles in a native window [logicplanes/kaeso](https://github.com/logicplanes/kaeso) ☆`117`
- Runs Claude, Codex, and OpenCode, and keeps memory on the Mac [joexk1/JoeBro](https://github.com/joexk1/JoeBro) ☆`111`
- Shows an agent's skills and MCP servers, and how often they run [migsilva89/loadout](https://github.com/migsilva89/loadout) ☆`111`
- Sends on-screen comments to a coding agent [metedata/Remarc](https://github.com/metedata/Remarc) ☆`91`
- Reviews coding agent memories alongside their source quotes [QuoteMem/QuoteMem](https://github.com/QuoteMem/QuoteMem) ☆`90`
- On-device code graph for Claude Code, with an MCP server [haplollc/Vesalius](https://github.com/haplollc/Vesalius) ☆`85`
- Parses Health exports into local SQLite [BRO3886/healthsync](https://github.com/BRO3886/healthsync) ☆`76`
- Lets an agent read the screen and click, on this Mac [yaroshevych/desktopctl](https://github.com/yaroshevych/desktopctl) ☆`70`
- Lists local Bonjour websites and opens them [plan44/localSites](https://github.com/plan44/localSites) ☆`86`
- Desktop app for parallel agents and triggered multi-step workflows [benord-labs/frink](https://github.com/benord-labs/frink) ☆`61`
- Switches the active Claude-compatible API profile [okooo5km/Prism](https://github.com/okooo5km/Prism) ☆`74`
- Talks with Claude Code by voice, on this machine [nicedreamzapp/NarrateClaude](https://github.com/nicedreamzapp/NarrateClaude) ☆`52`
- Mirrors Jira and Confluence into a local SQLite file [midagedev/gadak](https://github.com/midagedev/gadak) ☆`51`
- Lets an agent search and send Apple Mail on this Mac [parasxos/apple-mail-mcp](https://github.com/parasxos/apple-mail-mcp) ☆`48`
- Runs Claude Code, Codex, and Antigravity beside a browser [pungme/superagent-desktop](https://github.com/pungme/superagent-desktop) ☆`47`
- Browses memory files from Claude Code, Codex, and Cursor [nvwalj/ai-memory-reader](https://github.com/nvwalj/ai-memory-reader) ☆`51`
- ESP32 desk display of AI assistant usage limits [tobymarks/esp32-ai-monitor](https://github.com/tobymarks/esp32-ai-monitor) ☆`35`
- Opens the grok agent in a Mac window, with saved projects [rimusz/grok-build-desktop](https://github.com/rimusz/grok-build-desktop) ☆`34`
- Local agent that snapshots files before a risky command [dotcomjack/grux](https://github.com/dotcomjack/grux) ☆`34`
- Read-only Kafka monitor [Ender-Wang/Swifka](https://github.com/Ender-Wang/Swifka) ☆`46`
- Unofficial Ollama manager for macOS, iOS, iPadOS, and visionOS [taikun114/Mocolamma](https://github.com/taikun114/Mocolamma) ☆`30`
- Switches /etc/hosts profiles from the menu bar [heronapp/hostflip](https://github.com/heronapp/hostflip) ☆`27`
- Runs Claude, Codex, and OpenCode as a tree of workers [butterlatte-zhang/vigil](https://github.com/butterlatte-zhang/vigil) ☆`26`
- Finds and resumes sessions for Claude, Codex, and other agents [yangzichao/JustSessions](https://github.com/yangzichao/JustSessions) ☆`24`
- Desktop coding agent for local models or your own keys [stoyan-stoyanov/wavefunction](https://github.com/stoyan-stoyanov/wavefunction) ☆`24`
- Runs coding agents, one Git worktree to a pane [BetaYao/seahelm](https://github.com/BetaYao/seahelm) ☆`23`
- Points a local domain at localhost or another URL [hieunc229/loco](https://github.com/hieunc229/loco) ☆`23`
- Opens a terminal at a repo with a coding agent already running [sorkila/tintpad](https://github.com/sorkila/tintpad) ☆`20`
- Runs several Claude desktop accounts side by side [QuentinCar0n/multiclaude](https://github.com/QuentinCar0n/multiclaude) ☆`19`
- Lists Docker containers on a Synology NAS and opens one [bryanmanio/ballast](https://github.com/bryanmanio/ballast) ☆`19`
- Move signed-in Chromium sessions to ChatGPT Codex [apoorvdarshan/browser-cookie-bridge](https://github.com/apoorvdarshan/browser-cookie-bridge) ☆`16`
- Reviews rendered Markdown diffs in GitHub pull requests [jedijashwa/pullmark](https://github.com/jedijashwa/pullmark) ☆`18`
- Converts hex, decimal, octal, and binary in the menu bar [improvim/hexa](https://github.com/improvim/hexa) ☆`19`

<a id="developer-tools--version-control"></a>
**Version Control**

- Edits the Git graph, with undo and snapshots [git-up/GitUp](https://github.com/git-up/GitUp) ☆`12,208`
- Tracks pull requests and issues, including Enterprise [ptsochantaris/trailer](https://github.com/ptsochantaris/trailer) ☆`1,220`
- Git client rewritten from GitX [Uncommon/Xit](https://github.com/Uncommon/Xit) ☆`1,201`
- Git client with a commit graph [relagit/relagit](https://github.com/relagit/relagit) ☆`1,126`
- Community-maintained native Git client [gitx/gitx](https://github.com/gitx/gitx) ☆`932`
- Git client that drafts commit messages with Apple Intelligence [maoyama/Changes](https://github.com/maoyama/Changes) ☆`353`
- Native Git client for repositories, diffs, and commits [dufu1991/foldgit](https://github.com/dufu1991/foldgit) ☆`219`
- Compares revisions and applies selected hunks [Commit-Plus/commit-plus](https://github.com/Commit-Plus/commit-plus) ☆`164`
- Reviews Git changes across worktrees and recovers lost commits [mikelgarciaurbina/adar](https://github.com/mikelgarciaurbina/adar) ☆`95`
- Shows Git worktrees and the agent edits in each one [klein-t/teebe](https://github.com/klein-t/teebe) ☆`39`
- Catalogs and clones the repositories you use [aka-kika/reshelf](https://github.com/aka-kika/reshelf) ☆`31`

<a id="developer-tools--virtualization"></a>
**Virtualization**

- Runs virtual machines on Mac and iOS [utmapp/UTM](https://github.com/utmapp/UTM) ☆`37,726`
- Runs Linux virtual machines, mainly for containers [lima-vm/lima](https://github.com/lima-vm/lima) ☆`22,798`
- Runs a virtual iPhone on Apple silicon [Lakr233/vphone-cli](https://github.com/Lakr233/vphone-cli) ☆`17,838`
- Runs macOS virtual machines on Apple silicon [insidegui/VirtualBuddy](https://github.com/insidegui/VirtualBuddy) ☆`9,274`
- Manages Apple's containers and a shell without calling the CLI [wouterdebie/davit](https://github.com/wouterdebie/davit) ☆`1,666`
- Runs Docker, Kubernetes, and Linux virtual machines on Apple Silicon [Augani/dory](https://github.com/Augani/dory) ☆`1,642`
- GUI for Apple's container CLI that previews each command [tdeverx/contained-app](https://github.com/tdeverx/contained-app) ☆`873`
- Runs GitHub Actions jobs in ephemeral virtual machines [framna-dk/tartelet](https://github.com/framna-dk/tartelet) ☆`830`
- Runs Docker commands on Apple's container runtime [us/mocker](https://github.com/us/mocker) ☆`373`
- Runs virtual machines [swiftvm-app/swiftvm](https://github.com/swiftvm-app/swiftvm) ☆`320`
- Manages Apple containers and explains logs on the Mac [nico81/iContainer](https://github.com/nico81/iContainer) ☆`263`
- Docker Desktop-style GUI for Apple's container CLI [sembsa/ContainerDesktop](https://github.com/sembsa/ContainerDesktop) ☆`108`
- Manages local and remote Docker from a Mac app [getgantry/gantry](https://github.com/getgantry/gantry) ☆`99`
- Menu bar app for Apple containers, images, and volumes [erdaltoprak/ContainerUtility](https://github.com/erdaltoprak/ContainerUtility) ☆`92`
- Builds images, runs machines, and reads logs for Apple containers [henrywang/Berthly](https://github.com/henrywang/Berthly) ☆`70`
- Browses Apple containers, with a terminal and local chat [MacHatter1/ContainerDesk](https://github.com/MacHatter1/ContainerDesk) ☆`45`
- Runs coding agents in a local VM so you can review their changes [Kernel-Hunter/mudroom](https://github.com/Kernel-Hunter/mudroom) ☆`28`
- Runs an isolated Mac and opens its desktop [jianliang00/open-box](https://github.com/jianliang00/open-box) ☆`42`
## File Management


<a id="file-management--file-managers"></a>
**File Managers**

- Browses files from the keyboard, with two panes [cristipufu/strata-files](https://github.com/cristipufu/strata-files) ☆`924`
- Dual-pane file manager [mikekazakov/nimble-commander](https://github.com/mikekazakov/nimble-commander) ☆`797`
- Browses files and searches names as you type [zeusinsight/FinderSearch](https://github.com/zeusinsight/FinderSearch) ☆`708`
- Dual-pane file manager for local disks and cloud storage [rana-gmbh/FileFluss](https://github.com/rana-gmbh/FileFluss) ☆`349`
- File manager with a GPU-rendered view [WizenPainter/shuffle](https://github.com/WizenPainter/shuffle) ☆`291`
- Vim-style modal file manager for macOS [raguay/ModalFileManager](https://github.com/raguay/ModalFileManager) ☆`172`
- File manager with tabs, split panes, and a terminal [andronasef/shark](https://github.com/andronasef/shark) ☆`47`

<a id="file-management--finder"></a>
**Finder**

- Opens the Finder selection in a terminal or an editor [Ji4n1ng/OpenInTerminal](https://github.com/Ji4n1ng/OpenInTerminal) ☆`7,088`
- Adds custom actions to the Finder context menu [wflixu/RClick](https://github.com/wflixu/RClick) ☆`1,243`
- Opens the current Finder folder in Visual Studio Code [sozercan/OpenInCode](https://github.com/sozercan/OpenInCode) ☆`920`
- Adds file actions and folder shortcuts to Finder [jaywcjlove/rightmenu-master](https://github.com/jaywcjlove/rightmenu-master) ☆`579`
- Adds folders to the Finder sidebar with custom icons [ivg-design/SidebarFavorites](https://github.com/ivg-design/SidebarFavorites) ☆`300`
- Adds file actions, Quick Look, and screenshots to Finder [funny-dog/FinderRight](https://github.com/funny-dog/FinderRight) ☆`110`
- Creates a symlink for the Finder selection [ololx/quick-symlink](https://github.com/ololx/quick-symlink) ☆`104`
- Adds ready-made actions to the Finder context menu [sane-apps/SaneClick](https://github.com/sane-apps/SaneClick) ☆`51`
- Adds a configurable submenu of file actions to Finder [Funnyrz/ClickMate](https://github.com/Funnyrz/ClickMate) ☆`46`

<a id="file-management--file-sharing"></a>
**File Sharing**

- Transfers files to and from an Android device [ganeshrvel/openmtp](https://github.com/ganeshrvel/openmtp) ☆`7,987`
- Unofficial client for Google Quick Share [grishka/NearDrop](https://github.com/grishka/NearDrop) ☆`6,391`
- Syncs folders with Syncthing from a menu-bar app [syncthing/syncthing-macos](https://github.com/syncthing/syncthing-macos) ☆`4,125`
- Syncs folders with Google Drive [saihgupr/GoogleDriveSync](https://github.com/saihgupr/GoogleDriveSync) ☆`450`
- Uploads a dropped file to Cloudflare R2 and copies the link [dropper-devs/dropper](https://github.com/dropper-devs/dropper) ☆`39`

<a id="file-management--file-utilities"></a>
**File Utilities**

- Shows disk, server, and cloud usage as a sunburst [adileo/squirreldisk](https://github.com/adileo/squirreldisk) ☆`2,920`
- Mounts Linux filesystems read-write through a small VM [nohajc/anylinuxfs](https://github.com/nohajc/anylinuxfs) ☆`1,761`
- Runs saved rsync tasks from a window [rsyncOSX/RsyncUI](https://github.com/rsyncOSX/RsyncUI) ☆`1,526`
- Shows where disk space went and can delete the chosen files [colinvkim/Radix](https://github.com/colinvkim/Radix) ☆`1,245`
- Finds a file by a fuzzy name, from a bar over any app [FuzzyIdeas/Cling](https://github.com/FuzzyIdeas/Cling) ☆`962`
- Exports Apple Notes, including iCloud, keeping folders [kzaremski/apple-notes-exporter](https://github.com/kzaremski/apple-notes-exporter) ☆`820`
- Compresses images, videos, and PDFs [heyderekj/dinky](https://github.com/heyderekj/dinky) ☆`559`
- Sorts a folder into typed folders and can watch it [heyderekj/binky](https://github.com/heyderekj/binky) ☆`390`
- Drops a dragged file onto a wheel of actions [Manan-Santoki/OpenShelf](https://github.com/Manan-Santoki/OpenShelf) ☆`330`
- Converts images into macOS icon files [alptugan/icns-creator](https://github.com/alptugan/icns-creator) ☆`327`
- Analyzes Android storage and transfers files over ADB [VishnuSrivatsava/SocketSweep](https://github.com/VishnuSrivatsava/SocketSweep) ☆`235`
- Disk-usage map for macOS, in the style of WinDirStat [phalladar/MacDirStat](https://github.com/phalladar/MacDirStat) ☆`183`
- Searches files with Spotlight, and can preview them [appledragon/everythingByMdfind](https://github.com/appledragon/everythingByMdfind) ☆`153`
- Restyles folders and their subfolders from presets [KeplSiv/FolderForge](https://github.com/KeplSiv/FolderForge) ☆`125`
- Shows how much space each folder and file uses [RobinNaumann/disko](https://github.com/RobinNaumann/disko) ☆`122`
- Extracts an Apple Health export into CSV files [leecdiang/Apple-Health-Pro](https://github.com/leecdiang/Apple-Health-Pro) ☆`89`
- Views Markdown, JSON, PDF, images, and source together [glimapp/glim](https://github.com/glimapp/glim) ☆`67`
- Turns identical files into clones that share disk space [Himanshu-Sangshetti/twinfold](https://github.com/Himanshu-Sangshetti/twinfold) ☆`67`
- Opens huge text files and edits them in place [MR-TABATA/MrEditor](https://github.com/MR-TABATA/MrEditor) ☆`45`
- Converts, crops, and compresses files from a radial menu [jonathanlotan/Swivel](https://github.com/jonathanlotan/Swivel) ☆`43`
- Copies a camera card to several drives and checks the files [BitmatchApp/Bitmatch](https://github.com/BitmatchApp/Bitmatch) ☆`27`
- Encrypts folders and backs them up to storage you own [shenxianpeng/keelhaven](https://github.com/shenxianpeng/keelhaven) ☆`26`
- Reads each file and proposes a name, applied when you tick it [depthsky2016/filewise](https://github.com/depthsky2016/filewise) ☆`26`
- Hosts-file manager to block ads and trackers [sane-apps/SaneHosts](https://github.com/sane-apps/SaneHosts) ☆`22`
- Converts a dropped file, or prepares an image for the web [davidpraznik/Konverter](https://github.com/davidpraznik/Konverter) ☆`17`

<a id="file-management--archives"></a>
**Archives**

- Packs and unpacks archives, including encrypted ones [aonez/Keka](https://github.com/aonez/Keka) ☆`7,863`
- Previews nested archives and extracts single files [MacPacker/MacPacker](https://github.com/MacPacker/MacPacker) ☆`1,823`
- Browses 7-Zip archives and can preview a file before extracting [idawnlight/ShichiZip](https://github.com/idawnlight/ShichiZip) ☆`1,015`
- Compresses to ZIP and 7z and opens RAR archives [gentpan/LiteZip](https://github.com/gentpan/LiteZip) ☆`109`
- Packs zip and 7z archives, and can encrypt them [kshah00/zipper](https://github.com/kshah00/zipper) ☆`16`

<a id="file-management--pdf"></a>
**PDF**

- Tags scanned documents and files them in an archive [PDF-Archiver/PDF-Archiver](https://github.com/PDF-Archiver/PDF-Archiver) ☆`345`
- Merges, splits, and reorders PDF pages [Brkgng/ZapPDF](https://github.com/Brkgng/ZapPDF) ☆`40`
## Gaming

- Runs iOS apps and games on Apple silicon [PlayCover/PlayCover](https://github.com/PlayCover/PlayCover) ☆`12,352`
- Builds your Switch games into iPhone and iPad apps [LNPANDY/NX2Apple](https://github.com/LNPANDY/NX2Apple) ☆`11,281`
- Real-time strategy game in the style of The Settlers II [widelands/widelands](https://github.com/widelands/widelands) ☆`3,162`
- Runs Windows apps and games with Wine [frankea/Whisky](https://github.com/frankea/Whisky) ☆`1,357`
- Builds your Switch dumps into native Mac apps [azmasm/hermit](https://github.com/azmasm/hermit) ☆`207`
- Launches Roblox, with Discord status and fast flags [AppleBlox/appleblox](https://github.com/AppleBlox/appleblox) ☆`201`
- Installs Windows game launchers under Wine and lists the games [BCD1210/soju](https://github.com/BCD1210/soju) ☆`115`
- Transfers Switch files and installs games over USB and FTP [SSStingg/SWizardNeo](https://github.com/SSStingg/SWizardNeo) ☆`23`
- Export photos and videos from game consoles, cameras, and drives [Luminoid/Tethersnap](https://github.com/Luminoid/Tethersnap) ☆`16`
## Networking


<a id="networking--download-tools"></a>
**Download Tools**

- Downloads macOS installers and firmware [ninxsoft/Mist](https://github.com/ninxsoft/Mist) ☆`5,500`
- Downloads a video and trims it [pixel-point/media-downloader](https://github.com/pixel-point/media-downloader) ☆`1,229`
- Downloads links, magnets, and torrents [thsnkhn/harbor](https://github.com/thsnkhn/harbor) ☆`863`
- Downloads YouTube videos [DenBeke/YouTube-Downloader-for-macOS](https://github.com/DenBeke/YouTube-Downloader-for-macOS) ☆`603`
- Speeds up downloads and can grab a video from a page [mstcvk/mc-download-manager](https://github.com/mstcvk/mc-download-manager) ☆`208`
- Downloads with yt-dlp, including Spotify [Astrofrogger/pluck](https://github.com/Astrofrogger/pluck) ☆`154`
- Downloads videos, cloud files, and magnet links [chenmozhe008/shandian-download](https://github.com/chenmozhe008/shandian-download) ☆`103`
- Downloads files in segments and grabs them from the browser [TheDynamicPunk/Convoy](https://github.com/TheDynamicPunk/Convoy) ☆`78`
- Downloads a pasted link with yt-dlp, also from the phone [eliorpom-cmd/to-be-downloaded](https://github.com/eliorpom-cmd/to-be-downloaded) ☆`67`
- Adds a torrent, runs TorrServer, and opens it in a player [HolyMayhem/TorrServe-Silicon](https://github.com/HolyMayhem/TorrServe-Silicon) ☆`40`
- Controls a remote Transmission daemon [epaxpax/transmission-remote-gui](https://github.com/epaxpax/transmission-remote-gui) ☆`23`
- Downloads online videos [jyps1090013-stack/MediaFetch](https://github.com/jyps1090013-stack/MediaFetch) ☆`24`

<a id="networking--network-analysis"></a>
**Network Analysis**

- Checks the connection path and nearby Wi-Fi channels [ShiinaLabs/wifi-lens](https://github.com/ShiinaLabs/wifi-lens) ☆`140`
- Graphs a live traceroute from the menu bar [tracebar-app/tracebar](https://github.com/tracebar-app/tracebar) ☆`136`

<a id="networking--proxy--vpn"></a>
**Proxy & VPN**

- Shadowsocks proxy client [shadowsocks/ShadowsocksX-NG](https://github.com/shadowsocks/ShadowsocksX-NG) ☆`32,862`
- OpenVPN client for macOS [Tunnelblick/Tunnelblick](https://github.com/Tunnelblick/Tunnelblick) ☆`3,321`
- Menu bar client for the mihomo proxy [Sitoi/ClashBar](https://github.com/Sitoi/ClashBar) ☆`1,788`
- Clash proxy client; the project says to move to ClashFX [ClashX-Pro/ClashX](https://github.com/ClashX-Pro/ClashX) ☆`820`
- Routes chosen domains around a VPN or through it [GeiserX/VPN-Bypass](https://github.com/GeiserX/VPN-Bypass) ☆`145`

<a id="networking--remote-access"></a>
**Remote Access**

- Shows a Mac window live on iPhone or iPad [Saffsanity/sill](https://github.com/Saffsanity/sill) ☆`5,751`
- Opens SSH port forwards, including a SOCKS proxy [0fuz/ssh-tunnel-manager](https://github.com/0fuz/ssh-tunnel-manager) ☆`142`
- Forwards SSH ports and previews remote files from the menu bar [lx2026/RelayBar](https://github.com/lx2026/RelayBar) ☆`84`
- Connects to saved SSH hosts, with SFTP and splits [your-moon/tern](https://github.com/your-moon/tern) ☆`81`
- Shows a USB-connected iPhone on the Mac and controls it [az-13/mirrorcord](https://github.com/az-13/mirrorcord) ☆`47`
- SSH client with jump hosts, SFTP, RDP, and VNC [pkhorenyan/termstead](https://github.com/pkhorenyan/termstead) ☆`37`
## Productivity


<a id="productivity--task-management"></a>
**Task Management**

- Tracks work hours, with no account [WINBIGFOX/TimeScribe](https://github.com/WINBIGFOX/TimeScribe) ☆`957`
- Keeps documents, tasks, and meeting notes on the Mac [bitwize-ai/Logue](https://github.com/bitwize-ai/Logue) ☆`176`
- Plans tasks, a calendar, and notes in one window [caiyuyou1227-glitch/tequila](https://github.com/caiyuyou1227-glitch/tequila) ☆`96`
- Browses GitHub Project boards, up to 30 cards a column [mtgto/GPM](https://github.com/mtgto/GPM) ☆`20`

<a id="productivity--automation"></a>
**Automation**

- Runs hotkeys from a config file [asmvik/skhd](https://github.com/asmvik/skhd) ☆`8,178`
- Adds extra actions to the Shortcuts app [sindresorhus/Actions](https://github.com/sindresorhus/Actions) ☆`3,083`
- Builds keyboard shortcuts that drive other apps [zenangst/KeyboardCowboy](https://github.com/zenangst/KeyboardCowboy) ☆`2,266`
- Vibrates the trackpad when a Touch Bar key is tapped [niw/HapticKey](https://github.com/niw/HapticKey) ☆`1,666`
- Runs a script, shortcut, or model on the text you select [ganeshmshetty/openclip](https://github.com/ganeshmshetty/openclip) ☆`972`
- Runs scheduled tasks and cron scripts [lifedever/TaskTick](https://github.com/lifedever/TaskTick) ☆`501`
- Fixes a wrong keyboard layout, including over Screen Sharing [rashn/RuSwitcher](https://github.com/rashn/RuSwitcher) ☆`441`
- Runs a shell command when its keyboard shortcut is pressed [deseven/iCanHazShortcut](https://github.com/deseven/iCanHazShortcut) ☆`425`
- Finds keyboard shortcuts that clash [Wunderlandmedia/HotkeyClash](https://github.com/Wunderlandmedia/HotkeyClash) ☆`272`
- Maps a game controller or MIDI device to keys and the mouse [ryleighnewman/InputConfig](https://github.com/ryleighnewman/InputConfig) ☆`258`
- Maps a controller to keys, the mouse, and scripts [NSEvent/xbox-controller-mapper](https://github.com/NSEvent/xbox-controller-mapper) ☆`128`
- Shows the front app's keyboard shortcuts [dvdweyer/KeyMinder](https://github.com/dvdweyer/KeyMinder) ☆`48`
- Converts selected text into the right keyboard layout [reg2005/langSwitcher](https://github.com/reg2005/langSwitcher) ☆`37`

<a id="productivity--mouse"></a>
**Mouse**

- Smooths mouse-wheel scrolling and sets its direction [Caldis/Mos](https://github.com/Caldis/Mos) ☆`22,288`
- Improves buttons and scrolling on a cheap mouse [noah-nuebling/mac-mouse-fix](https://github.com/noah-nuebling/mac-mouse-fix) ☆`11,422`
- Tunes the mouse and the trackpad separately [linearmouse/linearmouse](https://github.com/linearmouse/linearmouse) ☆`7,422`
- Uses a mouse's side buttons to go back and forward [archagon/sensible-side-buttons](https://github.com/archagon/sensible-side-buttons) ☆`2,146`
- Runs a shortcut or a script when you draw with the mouse [Licoy/StrokeMouse](https://github.com/Licoy/StrokeMouse) ☆`277`
- Middle-click and drag with three fingers [NullPointerDepressiveDisorder/MiddleDrag](https://github.com/NullPointerDepressiveDisorder/MiddleDrag) ☆`251`
- Ticks a haptic trackpad or mouse when the cursor reaches a control [Mason363/Tactile](https://github.com/Mason363/Tactile) ☆`122`
- Turns the mouse wheel into a zoom gesture [alphaArgon/ScrollToZoom](https://github.com/alphaArgon/ScrollToZoom) ☆`89`
- Adds haptic feedback to trackpad scrolls, pinches, and swipes [aonetimeusername/thrum](https://github.com/aonetimeusername/thrum) ☆`32`
- Stops a Magic Mouse from scrolling when you click [Malik1942/CalmMouse](https://github.com/Malik1942/CalmMouse) ☆`20`

<a id="productivity--clipboard"></a>
**Clipboard**

- Lightweight clipboard manager for macOS [p0deje/Maccy](https://github.com/p0deje/Maccy) ☆`22,852`
- Keeps clipboard history and saved snippets [Clipy/Clipy](https://github.com/Clipy/Clipy) ☆`9,060`
- Clipboard history that stays on the Mac [yuzeguitarist/Deck](https://github.com/yuzeguitarist/Deck) ☆`1,578`
- Clipboard history for macOS, with screenshots and local sync [One-Clip/OneClip](https://github.com/One-Clip/OneClip) ☆`557`
- Searches clipboard history from a hotkey [samirpatil2000/Buffer](https://github.com/samirpatil2000/Buffer) ☆`492`
- Scratchpad that also keeps clipboard history [nickustinov/itsypad-macos](https://github.com/nickustinov/itsypad-macos) ☆`460`
- Clipboard that other apps cannot read [s1ntoneli/Copi](https://github.com/s1ntoneli/Copi) ☆`423`
- Saves what you copy and pastes it into terminals or as files [lifedever/PasteMemo-app](https://github.com/lifedever/PasteMemo-app) ☆`334`
- Keeps clipboard history on Mac and iPhone [mobrava/Clipbara](https://github.com/mobrava/Clipbara) ☆`288`
- Shows clipboard history as a strip and pastes an item [momenbasel/pesty](https://github.com/momenbasel/pesty) ☆`226`
- Clipboard history with search, pins, and local storage [Dhahd/ClipPocket](https://github.com/Dhahd/ClipPocket) ☆`231`
- Searches clipboard history, including images and links [saumsy/Macboard](https://github.com/saumsy/Macboard) ☆`220`
- Keeps clipboard history on the Mac and sends nothing out [hukdoesn/Nimclip](https://github.com/hukdoesn/Nimclip) ☆`76`
- Menu bar clipboard history that can paste as plain text [matthewpick/pesto-clipboard](https://github.com/matthewpick/pesto-clipboard) ☆`73`
- Clipboard history with local AI edits and screenshots [yarasaa/Clippy](https://github.com/yarasaa/Clippy) ☆`71`
- Opens text and image clipboard history from one hotkey [weiykong/ClipHistory](https://github.com/weiykong/ClipHistory) ☆`40`
- Clipboard manager with pins, search operators and rich previews [nathan-poncet/whisk](https://github.com/nathan-poncet/whisk) ☆`39`
- Local clipboard history, snippets, and smart paste [sane-apps/SaneClip](https://github.com/sane-apps/SaneClip) ☆`36`
- Searches clipboard history on Mac and iPhone, with OCR and tags [koksalmehmet/yank](https://github.com/koksalmehmet/yank) ☆`35`
- Rewrites copied text with a local model [dinoki-ai/tweaks](https://github.com/dinoki-ai/tweaks) ☆`58`
- Clipboard history with OCR, tags, and optional encrypted sync [wavever/Clipth](https://github.com/wavever/Clipth) ☆`31`
- Shows a selection bar, clipboard history and a launcher panel [depthsky2016/zapthen](https://github.com/depthsky2016/zapthen) ☆`20`
- Clipboard history with pins, folders, and optional encryption [jolleyDesign/clipfield](https://github.com/jolleyDesign/clipfield) ☆`27`
- Masks secrets on the clipboard; it fails on macOS 27 [tseylerd/MaskThis](https://github.com/tseylerd/MaskThis) ☆`22`
- Sends a copied item to a model from the menu bar [michaelh03/ClipAi](https://github.com/michaelh03/ClipAi) ☆`23`
- Copies several items, then pastes them back in order [jpmhouston/Batch-Clipboard](https://github.com/jpmhouston/Batch-Clipboard) ☆`18`

<a id="productivity--translation"></a>
**Translation**

- Looks up words and translates selected text [tisfeng/Easydict](https://github.com/tisfeng/Easydict) ☆`15,869`
- Translates selected text on the device [cosZone/MoePeek](https://github.com/cosZone/MoePeek) ☆`901`
- Translates text from the menu bar [ThijmenDam/BarTranslate](https://github.com/ThijmenDam/BarTranslate) ☆`241`
- Translates and polishes text in any app [Xuanwo/cida](https://github.com/Xuanwo/cida) ☆`193`
- Translates a selected area of the screen, on the device [hcmhcs/screenTranslate](https://github.com/hcmhcs/screenTranslate) ☆`97`
- Translates live audio and speaks the translation [umutcetinkaya/live-translator](https://github.com/umutcetinkaya/live-translator) ☆`54`
- Translates the selection in place and can replace it [linrol/swapr-trans](https://github.com/linrol/swapr-trans) ☆`23`
- Dictates, rewrites, and translates text in place [wiltodelta/translate-like-me](https://github.com/wiltodelta/translate-like-me) ☆`20`
- Translates selected text from the menu bar [itaober/atst](https://github.com/itaober/atst) ☆`20`
## Reading & Writing


<a id="reading--writing--ebooks"></a>
**Ebooks**

- Reads comics, with selectable text [MaddTheSane/Simple-Comic](https://github.com/MaddTheSane/Simple-Comic) ☆`350`
- Reads EPUB, PDF, DOCX, and web pages one word at a time [Zer0codestuff/Rapid-Reader](https://github.com/Zer0codestuff/Rapid-Reader) ☆`43`
- Reads math PDFs, links references, and checks derivations [fus3r/lemma](https://github.com/fus3r/lemma) ☆`20`
- Reads a PDF and frosts everything except the page [Yvsleyen00941/Rime](https://github.com/Yvsleyen00941/Rime) ☆`16`

<a id="reading--writing--note-taking"></a>
**Note-taking**

- Markdown notebook for Mac, iPhone, and iPad [tw93/MiaoYan](https://github.com/tw93/MiaoYan) ☆`8,946`
- Takes Markdown notes on Mac and iPhone [glushchenko/fsnotes](https://github.com/glushchenko/fsnotes) ☆`7,662`
- Edits Markdown the way TextEdit edits plain text [MarkEdit-app/MarkEdit](https://github.com/MarkEdit-app/MarkEdit) ☆`6,168`
- Takes notes from the keyboard, with no modes [scrod/nv](https://github.com/scrod/nv) ☆`2,141`
- Edits Markdown with highlighting and a preview [Shpigford/clearly](https://github.com/Shpigford/clearly) ☆`1,229`
- Fans sticky notes out from the screen edge [aimen08/noty](https://github.com/aimen08/noty) ☆`543`
- Edits notes, Markdown, and code, including on Vision Pro [h3pdesign/Neon-Vision-Editor](https://github.com/h3pdesign/Neon-Vision-Editor) ☆`480`
- Reviews flashcards with FSRS, plus decks and exams [JuliusBrussee/revu-swift](https://github.com/JuliusBrussee/revu-swift) ☆`394`
- Keeps Markdown notes in a side panel [Ender-Wang/EdgeMark](https://github.com/Ender-Wang/EdgeMark) ☆`304`
- Edits Markdown with the preview in the same view [I7T5/Edmund](https://github.com/I7T5/Edmund) ☆`289`
- Notes workspace with on-device transcription, OCR and cited answers [madebyzan/knovum](https://github.com/madebyzan/knovum) ☆`276`
- Markdown reader that follows saves and stores comments in the file [migsilva89/imark](https://github.com/migsilva89/imark) ☆`161`
- Reads Markdown with a file tree and a rendered preview [davidhoo/MarkdownReader](https://github.com/davidhoo/MarkdownReader) ☆`141`
- Edits Markdown and previews it in Quick Look [ezzy1630/Downright](https://github.com/ezzy1630/Downright) ☆`115`
- Captures pages, notes, and images, then searches them locally [jamiedavenport/capd](https://github.com/jamiedavenport/capd) ☆`96`
- Outlines notes locally and stores them as Markdown [alkalim/Knopo](https://github.com/alkalim/Knopo) ☆`58`
- Edits one local Markdown note at a time, on iPhone and Mac [AlexW00/Zettel](https://github.com/AlexW00/Zettel) ☆`70`
- Notes that ChatGPT, Claude, and Codex can read and edit [pinto-notes/pinto-notes](https://github.com/pinto-notes/pinto-notes) ☆`53`
- Keeps notes, maps, and meetings as Markdown, with plugins [Azilone/Loam.md](https://github.com/Azilone/Loam.md) ☆`35`
- Keeps notes and todos in the menu bar [bastian-js/dropnote](https://github.com/bastian-js/dropnote) ☆`27`
- Edits Markdown with a live preview, 20 themes, and format conversion [gentpan/LiteMD](https://github.com/gentpan/LiteMD) ☆`29`

<a id="reading--writing--rss"></a>
**RSS**

- Reads RSS feeds on Mac and iPhone [Ranchero-Software/NetNewsWire](https://github.com/Ranchero-Software/NetNewsWire) ☆`10,657`
- Reads RSS, Atom, and JSON feeds [ViennaRSS/vienna-rss](https://github.com/ViennaRSS/vienna-rss) ☆`1,986`
- Reads RSS and Atom feeds and opens articles in a browser [relikd/baRSS](https://github.com/relikd/baRSS) ☆`159`
## Security


<a id="security--password-managers"></a>
**Password Managers**

- Opens KeePass databases [MacPass/MacPass](https://github.com/MacPass/MacPass) ☆`6,918`
- Opens KeePass and Password Safe databases [strongbox-password-safe/Strongbox](https://github.com/strongbox-password-safe/Strongbox) ☆`1,481`
- Fills Vaultwarden and Bitwarden logins, including passkeys [sinhong2011/triwarden](https://github.com/sinhong2011/triwarden) ☆`201`
- Copies 2FA codes from Mail, Messages, and its own authenticator [stanczykwyatt/copy-2fa](https://github.com/stanczykwyatt/copy-2fa) ☆`19`

<a id="security--system-security"></a>
**System Security**

- Application firewall [objective-see/LuLu](https://github.com/objective-see/LuLu) ☆`14,006`
- Builds profiles and scripts for Apple security rules [usnistgov/macos_security](https://github.com/usnistgov/macos_security) ☆`2,591`
- Easily configure macOS security settings from the terminal [alichtman/stronghold](https://github.com/alichtman/stronghold) ☆`1,230`
- Extracts forensic artifacts from Mac and iPhone disk images [ydkhatri/mac_apt](https://github.com/ydkhatri/mac_apt) ☆`1,117`
- Blocks programs and file access from a local rules database [northpolesec/santa](https://github.com/northpolesec/santa) ☆`973`
- Watches the locations programs use to persist [objective-see/BlockBlock](https://github.com/objective-see/BlockBlock) ☆`908`
- Builds a profile that sets privacy permissions [jamf/PPPC-Utility](https://github.com/jamf/PPPC-Utility) ☆`886`
- Lists programs set to launch at startup [objective-see/KnockKnock](https://github.com/objective-see/KnockKnock) ☆`878`
- Anti-forensic app monitoring USB ports [Lennolium/swiftGuard](https://github.com/Lennolium/swiftGuard) ☆`596`
- Checks the Mac against a short list of security settings [ParetoSecurity/pareto-mac](https://github.com/ParetoSecurity/pareto-mac) ☆`472`
- Shows a file's code signature from Finder [objective-see/WhatsYourSign](https://github.com/objective-see/WhatsYourSign) ☆`375`
- Records video if the lid, power, or network changes while you are away [Lakr233/Sentry](https://github.com/Lakr233/Sentry) ☆`347`
- Blocks each app's connections and shows them on a map [momenbasel/purefence](https://github.com/momenbasel/purefence) ☆`292`
- Checks the Mac against the CIS benchmark and can fix failures [sametsazak/mergen](https://github.com/sametsazak/mergen) ☆`256`
- Shows process signatures, libraries, and connections [objective-see/TaskExplorer](https://github.com/objective-see/TaskExplorer) ☆`204`
- Shows and blocks network connections for each Mac app [doug-leith/appFirewall](https://github.com/doug-leith/appFirewall) ☆`170`
- Audits Macs, reports the system, and runs checks over SSH [thousandflowers/Raccoon](https://github.com/thousandflowers/Raccoon) ☆`129`
- Stops a process that starts encrypting personal files [objective-see/RansomWhere](https://github.com/objective-see/RansomWhere) ☆`137`
- Finds apps open to dylib hijacking or already changed [objective-see/DylibHijackScanner](https://github.com/objective-see/DylibHijackScanner) ☆`128`
- Runs security checks, fixes what it can, and writes a report [djadmin/fort](https://github.com/djadmin/fort) ☆`84`
- Blocks file access for chosen processes [craigjbass/clearancekit](https://github.com/craigjbass/clearancekit) ☆`63`
- Keeps SSH keys in the Secure Enclave and opens them with a touch [olivierzol/fob](https://github.com/olivierzol/fob) ☆`31`

<a id="security--unlock"></a>
**Unlock**

- Unlocks the Mac with your face [jonnyoo/glance](https://github.com/jonnyoo/glance) ☆`2,289`
- Unlocks chosen apps with your face or Touch ID [dweep-desai/FaceGate-Mac](https://github.com/dweep-desai/FaceGate-Mac) ☆`613`
- Locks apps with Touch ID, Apple Watch, or trusted Wi-Fi [dutkiewiczmaciej/MakLock](https://github.com/dutkiewiczmaciej/MakLock) ☆`184`
- Unlocks the lock screen and chosen apps with your face [iharshitmaurya/HeyMac](https://github.com/iharshitmaurya/HeyMac) ☆`99`
- Unlocks sudo with your face, on the device [Lorenzo-Coslado/macos-faceid](https://github.com/Lorenzo-Coslado/macos-faceid) ☆`91`
## System Tools


<a id="system-tools--desktop--system"></a>
**Desktop & System**

- Controls external display brightness and volume [MonitorControl/MonitorControl](https://github.com/MonitorControl/MonitorControl) ☆`35,140`
- Sets HiDPI scaling, extra brightness, and virtual screens [waydabber/BetterDisplay](https://github.com/waydabber/BetterDisplay) ☆`35,179`
- Remaps keys and can turn one key into several actions [pqrs-org/Karabiner-Elements](https://github.com/pqrs-org/Karabiner-Elements) ☆`23,324`
- Shows keystrokes and clicks on the screen [keycastr/keycastr](https://github.com/keycastr/keycastr) ☆`15,243`
- Launches applications [abue-ammar/tinycast](https://github.com/abue-ammar/tinycast) ☆`11,277`
- Uses a phone, tablet, or another computer as an extra display [peetzweg/opendisplay](https://github.com/peetzweg/opendisplay) ☆`7,275`
- Controls monitor brightness, volume, and input [alin23/Lunar](https://github.com/alin23/Lunar) ☆`5,749`
- Opens each link in the browser a rule picks [johnste/finicky](https://github.com/johnste/finicky) ☆`5,408`
- Shows desktop widgets written in JavaScript [felixhageloh/uebersicht](https://github.com/felixhageloh/uebersicht) ☆`5,038`
- Shows which installed apps have an update [mangerlahn/Latest](https://github.com/mangerlahn/Latest) ☆`4,891`
- Replaces Launchpad on macOS 26, and is based on LaunchNow [RoversX/LaunchNext](https://github.com/RoversX/LaunchNext) ☆`3,330`
- Launches apps and runs commands from the keyboard [quicksilver/Quicksilver](https://github.com/quicksilver/Quicksilver) ☆`2,953`
- Opens a chosen app as soon as its shortcut is pressed [gbammc/Thor](https://github.com/gbammc/Thor) ☆`1,340`
- Replaces Launchpad with a fullscreen grid or a window [AndreaKevinGuo/LaunchNow](https://github.com/AndreaKevinGuo/LaunchNow) ☆`866`
- Types simplified or traditional Chinese in zhuyin or pinyin [vChewing/vChewing-macOS](https://github.com/vChewing/vChewing-macOS) ☆`709`
- Changes an app or folder icon and can restore it later [Bengerthelorf/macIconChanger](https://github.com/Bengerthelorf/macIconChanger) ☆`687`
- Replaces the volume, brightness, and keyboard backlight HUDs [AlexPerathoner/SlimHUD](https://github.com/AlexPerathoner/SlimHUD) ☆`466`
- Quits an idle app, or quits it when the last window closes [BigBerny/magicquit](https://github.com/BigBerny/magicquit) ☆`368`
- Runs an action when the pointer hits a screen edge [daniyalmaster693/SuperCorners](https://github.com/daniyalmaster693/SuperCorners) ☆`309`
- Applies a cursor theme, with shots, translation, and gestures [writronic/MaCursor](https://github.com/writronic/MaCursor) ☆`298`
- Shows the keys and mouse actions you press, for a demo [keytyapp/Keyty](https://github.com/keytyapp/Keyty) ☆`295`
- Screensaver of Conway's Game of Life [amiantos/lifesaver](https://github.com/amiantos/lifesaver) ☆`243`
- Replaces the removed Launchpad with a grid of its own [trey-a-12/LaunchBack](https://github.com/trey-a-12/LaunchBack) ☆`245`
- Replaces Launchpad with a fullscreen grid or a small panel [Punshnut/macos-launchy](https://github.com/Punshnut/macos-launchy) ☆`218`
- Covers the screen while coding agents keep running [sorkila/lockpaw](https://github.com/sorkila/lockpaw) ☆`202`
- Desktop shell with its own dock, launcher, and dashboard [Silvertree2010/ApolloShell](https://github.com/Silvertree2010/ApolloShell) ☆`144`
- Snow piles up on your windows, and a little red plow clears it [Yvsleyen00941/Frostline](https://github.com/Yvsleyen00941/Frostline) ☆`142`
- Inserts an emoji, a symbol, or a GIF from a shortcode [wr/mojito](https://github.com/wr/mojito) ☆`135`
- Screensaver that mimics the Predator movie countdown [vpeschenkov/Predator](https://github.com/vpeschenkov/Predator) ☆`155`
- Routes each link to a browser and syncs bookmarks locally [chentao1006/BrowSync](https://github.com/chentao1006/BrowSync) ☆`128`
- Replaces Launchpad with a glass grid you can rearrange [kristof12345/Launchpad](https://github.com/kristof12345/Launchpad) ☆`149`
- Folds the desktop away as the lid closes [ReffWu/softfold](https://github.com/ReffWu/softfold) ☆`115`
- Turns on HiDPI scaling for an external display [HasBrain/MacOS-DPIManager](https://github.com/HasBrain/MacOS-DPIManager) ☆`121`
- Quits an app when its last window closes [chentao1006/Quitty](https://github.com/chentao1006/Quitty) ☆`88`
- Lists installed applications and opens one [barseghyanartur/app-menu](https://github.com/barseghyanartur/app-menu) ☆`98`
- Shows CPU, memory, disk, and network on the desktop [TadelUnso/mole-widget](https://github.com/TadelUnso/mole-widget) ☆`87`
- Tracks OLED wear and sets brightness on external monitors [Rydersel/Candela](https://github.com/Rydersel/Candela) ☆`69`
- Replaces Launchpad with a simple grid and pinyin search [qzrzz/QLaunch](https://github.com/qzrzz/QLaunch) ☆`64`
- Lays a paper-grain texture over the screen [Kelvanic/deckle](https://github.com/Kelvanic/deckle) ☆`47`
- Warms the displays around local sunset [matthewrball/abendrot](https://github.com/matthewrball/abendrot) ☆`47`
- Brings back the Launchpad grid, with a live preview of windows [firstfu/Liftoff](https://github.com/firstfu/Liftoff) ☆`42`
- Opens an area past the screen edge for apps and widgets [GeckosInk/MakeItHome](https://github.com/GeckosInk/MakeItHome) ☆`40`
- Sets each display's brightness, or blacks it out [Punshnut/macos-dimly](https://github.com/Punshnut/macos-dimly) ☆`31`
- Replaces the volume and brightness HUDs with its own [sonor-studio/VisorPro](https://github.com/sonor-studio/VisorPro) ☆`30`
- Finds apps like Spotlight, and can snap windows or dictate [arjunkomath/trace](https://github.com/arjunkomath/trace) ☆`27`
- Adds Vim modes, motions, and operators to text fields system-wide [celve/uvim](https://github.com/celve/uvim) ☆`25`
- Launches an app or a shortcut from a screen corner [wenujacodes/LaunchCorner](https://github.com/wenujacodes/LaunchCorner) ☆`23`
- Opens a link in the browser you pick [tiagomoraes/browbro](https://github.com/tiagomoraes/browbro) ☆`20`
- Updates, installs and uninstalls apps, with a three-day rollback [depthsky2016/freshen](https://github.com/depthsky2016/freshen) ☆`21`
- Opens each link in the browser and profile a rule picks [andyzasl/browserly](https://github.com/andyzasl/browserly) ☆`19`
- Switches each display's resolution from the menu bar [peaz/displaymodemenu](https://github.com/peaz/displaymodemenu) ☆`16`
- Replaces Launchpad with a searchable grid and folders [defcc/kidox.app](https://github.com/defcc/kidox.app) ☆`33`
- Brings back the Launchpad grid and its folders [netsvetaev/Old-Launchpad](https://github.com/netsvetaev/Old-Launchpad) ☆`35`
- Moves notification banners to the display you are looking at [KJeon10/BannerHither](https://github.com/KJeon10/BannerHither) ☆`21`
- Adds external drives to the Dock while they are connected [willyhay22/AutoDockDrive](https://github.com/willyhay22/AutoDockDrive) ☆`18`
- Searchable, reorderable replacement for Launchpad [rewhex/better-launchpad](https://github.com/rewhex/better-launchpad) ☆`21`

<a id="system-tools--wallpaper"></a>
**Wallpaper**

- Apple TV aerial screensaver; this repo is the old .saver build [JohnCoates/Aerial](https://github.com/JohnCoates/Aerial) ☆`21,379`
- Uses a website as the desktop wallpaper [sindresorhus/Plash](https://github.com/sindresorhus/Plash) ☆`4,049`
- Builds a dynamic wallpaper from the command line [mczachurski/wallpapper](https://github.com/mczachurski/wallpapper) ☆`3,447`
- Builds a solar or time-based dynamic wallpaper [rlxone/Equinox](https://github.com/rlxone/Equinox) ☆`2,207`
- Plays Wallpaper Engine scenes and video on the desktop [MMFoundation/WallpaperMachine](https://github.com/MMFoundation/WallpaperMachine) ☆`2,000`
- Sets still or moving wallpapers and can replace app icons [jipika/WaifuX](https://github.com/jipika/WaifuX) ☆`1,794`
- Plays your videos or Wallpaper Engine scenes on the desktop [kageroumado/phosphene](https://github.com/kageroumado/phosphene) ☆`981`
- Sets a video or a page as the wallpaper; the app is closed source [jaywcjlove/vidwall](https://github.com/jaywcjlove/vidwall) ☆`129`
- Sets a video as the lock-screen wallpaper; the app is closed [jaywcjlove/vidwall-hub](https://github.com/jaywcjlove/vidwall-hub) ☆`60`
- Plays 4K loops and Apple Aerials as the wallpaper [jedbrnth-eng/lucid-live-wallpaper](https://github.com/jedbrnth-eng/lucid-live-wallpaper) ☆`19`
- Plays a video as the desktop wallpaper [yueseqaz/SakuraWallpaper](https://github.com/yueseqaz/SakuraWallpaper) ☆`18`

<a id="system-tools--input"></a>
**Input**

- Types with Rime, including Chinese and other input schemes [rime/squirrel](https://github.com/rime/squirrel) ☆`6,639`
- Switches the keyboard layout for each app or site [runjuu/InputSourcePro](https://github.com/runjuu/InputSourcePro) ☆`3,853`
- Japanese input that converts kana with a neural model [azooKey/azooKey-Desktop](https://github.com/azooKey/azooKey-Desktop) ☆`1,148`
- Plays a sound for each keypress and can load a custom pack [kamillobinski/thock](https://github.com/kamillobinski/thock) ☆`1,145`
- Locks the keyboard layout for the Mac, one app, or one site [oomol-lab/LockIME](https://github.com/oomol-lab/LockIME) ☆`642`
- Types with Cangjie, Quick, Dayi, Array, and kana [openvanilla/openvanilla](https://github.com/openvanilla/openvanilla) ☆`549`
- Japanese SKK input method, sandboxed and free of third-party code [mtgto/macSKK](https://github.com/mtgto/macSKK) ☆`323`
- Chinese input on Rime, with an optional on-device model [zoolapp/aime](https://github.com/zoolapp/aime) ☆`296`
- Korean and English input method for macOS [kiding/SokIM](https://github.com/kiding/SokIM) ☆`262`
- Makes the Globe key step through your input sources [Serpentiel/betterglobekey](https://github.com/Serpentiel/betterglobekey) ☆`114`
- Types Hangul in two-set or the 318 and 390 three-set layouts [navilera/NavilIMEforMac](https://github.com/navilera/NavilIMEforMac) ☆`122`
- Zhuyin input on Rime that still suggests the word after a wrong key [dio7153/AquaType](https://github.com/dio7153/AquaType) ☆`72`
- Jumps to one input source when its key is tapped [ShunmeiCho/cmd-ime](https://github.com/ShunmeiCho/cmd-ime) ☆`38`
- Shows a transparent keyboard for the current layout [zorth64/KeyboardOverlay](https://github.com/zorth64/KeyboardOverlay) ☆`19`

<a id="system-tools--awake"></a>
**Awake**

- Keeps the Mac awake until it is turned off or a timer ends [newmarcel/KeepingYouAwake](https://github.com/newmarcel/KeepingYouAwake) ☆`7,160`
- Keeps a closed-lid Mac awake while coding agents are working [kageroumado/adrafinil](https://github.com/kageroumado/adrafinil) ☆`550`
- Keeps the Mac awake with the lid closed [nghialuong/Lidless](https://github.com/nghialuong/Lidless) ☆`195`
- Keeps the Mac awake with the lid closed, even on battery [Aboudjem/Sleepless](https://github.com/Aboudjem/Sleepless) ☆`155`
- Keeps the Mac awake with the lid closed while agents work [noahelhadedy/double-shot](https://github.com/noahelhadedy/double-shot) ☆`123`
- Keeps the Mac awake only while coding agents are working [s3onghyun/bulchimbeon](https://github.com/s3onghyun/bulchimbeon) ☆`65`
- Keeps the Mac awake for coding agents, including with the lid closed [TY-teo/StayAwake](https://github.com/TY-teo/StayAwake) ☆`80`
- Keeps the Mac awake with the lid closed and can dim the screen [ZimengXiong/aquarium](https://github.com/ZimengXiong/aquarium) ☆`79`
- Keeps the Mac awake with the lid closed and stops when hot [Vladimir-Podgornyi/LidAwake](https://github.com/Vladimir-Podgornyi/LidAwake) ☆`43`
- Keeps the Mac awake while coding agents work, then lets it sleep [PerfectoWeb/Belay](https://github.com/PerfectoWeb/Belay) ☆`44`
- Keeps a closed-lid MacBook running as a headless server [ox01024/MacHead](https://github.com/ox01024/MacHead) ☆`41`
- Keeps the Mac awake for a chosen time, and stops on a low battery [LZhenHong/Americano](https://github.com/LZhenHong/Americano) ☆`17`
- Menu bar app that keeps your Mac awake, even with the lid [PremPoddar/CaffeinateCat](https://github.com/PremPoddar/CaffeinateCat) ☆`16`

<a id="system-tools--menu-bar"></a>
**Menu Bar**

- One menu bar icon for volume, monitoring, and clipboard [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) ☆`40,657`
- Hides menu bar icons and shows them again [jordanbaird/Ice](https://github.com/jordanbaird/Ice) ☆`30,306`
- Hides menu bar icons; the App Store build fails on macOS 27 [consolelabs/hidden](https://github.com/consolelabs/hidden) ☆`16,023`
- Hides menu bar icons and finds one from the keyboard [thaw-app/Thaw](https://github.com/thaw-app/Thaw) ☆`13,502`
- Replaces the status bar with one drawn by shell scripts [FelixKratz/SketchyBar](https://github.com/FelixKratz/SketchyBar) ☆`12,715`
- Sets per-app volume, the output device, and a 10-band EQ [ronitsingh10/FineTune](https://github.com/ronitsingh10/FineTune) ☆`10,649`
- Says what a plugged-in USB-C cable can do [darrylmorley/whatcable](https://github.com/darrylmorley/whatcable) ☆`9,621`
- Caps charge and can discharge [AppHouseKitchen/AlDente-Battery_Care_and_Monitoring](https://github.com/AppHouseKitchen/AlDente-Battery_Care_and_Monitoring) ☆`9,270`
- Puts dark mode, stay-awake, and other switches in one menu [jacklandrin/OnlySwitch](https://github.com/jacklandrin/OnlySwitch) ☆`6,137`
- Shows upcoming meetings in the menu bar [leits/MeetingBar](https://github.com/leits/MeetingBar) ☆`5,440`
- Shows AI coding quota and the provider accounts [nguyenphutrong/quotio](https://github.com/nguyenphutrong/quotio) ☆`4,943`
- Runs BitBar scripts and shows them in the menu bar [swiftbar/SwiftBar](https://github.com/swiftbar/SwiftBar) ☆`4,925`
- Builds a custom Touch Bar layout [Toxblh/MTMR](https://github.com/Toxblh/MTMR) ☆`4,375`
- Shows a tiny calendar in the menu bar [sfsam/Itsycal](https://github.com/sfsam/Itsycal) ☆`4,082`
- Shows Apple Reminders in the menu bar [DamascenoRafael/reminders-menubar](https://github.com/DamascenoRafael/reminders-menubar) ☆`4,043`
- Shows Claude usage limits in the menu bar [hamed-elfayome/Claude-Usage-Tracker](https://github.com/hamed-elfayome/Claude-Usage-Tracker) ☆`3,932`
- Pomodoro timer in the menu bar [ivoronin/TomatoBar](https://github.com/ivoronin/TomatoBar) ☆`3,623`
- Pins Claude Code, Cursor, and Codex limits to the screen edge [vinzdg/codenotch](https://github.com/vinzdg/codenotch) ☆`3,293`
- Controls Spotify and Apple Music from the menu bar [kmikiy/SpotMenu](https://github.com/kmikiy/SpotMenu) ☆`3,140`
- Shows CPU, memory, disk, and network; fork through Big Sur [yujitach/MenuMeters](https://github.com/yujitach/MenuMeters) ☆`3,100`
- Shows nearby Apple device batteries in the Dock or menu bar [lihaoyun6/AirBattery](https://github.com/lihaoyun6/AirBattery) ☆`3,020`
- Adjusts sharpness, brightness, and volume that the system hides [didriksg/Crisp](https://github.com/didriksg/Crisp) ☆`2,880`
- Wi-Fi, battery, and volume in one status icon [lingyired/status-trio](https://github.com/lingyired/status-trio) ☆`2,686`
- Blurs the screen when the camera or AirPods detect a slouch [tldev/dorso](https://github.com/tldev/dorso) ☆`2,674`
- Shows a calendar in the menu bar [pakerwreah/Calendr](https://github.com/pakerwreah/Calendr) ☆`2,496`
- Shows GitHub CI, issues, and pull requests in the menu bar [steipete/RepoBar](https://github.com/steipete/RepoBar) ☆`2,243`
- Publishes a blog over IPFS and follows sites by an Ethereum name [Planetable/Planet](https://github.com/Planetable/Planet) ☆`1,807`
- Shows Claude, Codex, Gemini, and Antigravity quota [tddworks/ClaudeBar](https://github.com/tddworks/ClaudeBar) ☆`1,628`
- Hides menu bar icons until they are needed [fif7y/dimble](https://github.com/fif7y/dimble) ☆`1,605`
- Shows fan speed and temperature, and never changes the fans [DanielStormApps/Fanny](https://github.com/DanielStormApps/Fanny) ☆`1,408`
- Controls smart home devices from the menu bar [nickustinov/itsyhome-macos](https://github.com/nickustinov/itsyhome-macos) ☆`1,029`
- Replaces the menu bar with themes and widgets, without scripts [stablebox/StableBar](https://github.com/stablebox/StableBar) ☆`855`
- Shows remaining quota for Claude, Codex, Cursor, and other coding tools [qunqin24/Pulse](https://github.com/qunqin24/Pulse) ☆`716`
- Shows live upload and download rates, and can switch DNS [rana-gmbh/NetFluss](https://github.com/rana-gmbh/NetFluss) ☆`696`
- Controls an Apple TV from the Mac [nickustinov/itsytv-macos](https://github.com/nickustinov/itsytv-macos) ☆`695`
- Shows synced lyrics for Apple Music, Spotify, and YouTube Music [Yudaotor/lyrimuse](https://github.com/Yudaotor/lyrimuse) ☆`656`
- Shows other time zones in the menu bar [n0shake/clocker](https://github.com/n0shake/clocker) ☆`634`
- Menu bar tracker that turns AI token spend into Pokemon [chattymin/PokeTokenBar](https://github.com/chattymin/PokeTokenBar) ☆`591`
- Unmounts external disks on sleep and remounts on wake [nielsmouthaan/ejectify-macos](https://github.com/nielsmouthaan/ejectify-macos) ☆`603`
- Shows connected USB devices in the menu bar [rafaelSwi/MenuBarUSB](https://github.com/rafaelSwi/MenuBarUSB) ☆`621`
- Shows whether cloud services are up, from the menu bar [inket/stts](https://github.com/inket/stts) ☆`572`
- Mounts and ejects drives and network shares [homielab/mountmate](https://github.com/homielab/mountmate) ☆`551`
- Menu-bar monitor for CPU, memory, GPU, and network [byrencheema/airstats](https://github.com/byrencheema/airstats) ☆`546`
- Shows the weather in the menu bar [inderdhir/DatWeatherDoe](https://github.com/inderdhir/DatWeatherDoe) ☆`533`
- Replaces the menu bar and can show the yabai or AeroSpace space [mocki-toki/barik](https://github.com/mocki-toki/barik) ☆`524`
- Reminds you to move after you have been sitting [lifedever/health-tick-release](https://github.com/lifedever/health-tick-release) ☆`476`
- Shows Claude and Codex limits, including 5-hour and weekly windows [f-is-h/Usage4Claude](https://github.com/f-is-h/Usage4Claude) ☆`427`
- Shows Claude Code, Codex, and Grok CLI quota and the reset time [aqua5230/usage](https://github.com/aqua5230/usage) ☆`408`
- Shows Pi-hole statistics [Bunn/PiStats](https://github.com/Bunn/PiStats) ☆`413`
- Battery, network, and volume in one macOS menu-bar icon [Mikeli7666/DuoBar](https://github.com/Mikeli7666/DuoBar) ☆`402`
- Shows Codex and Claude Code quota in the menu bar [shanggqm/codexU](https://github.com/shanggqm/codexU) ☆`364`
- Shows Claude.ai usage in the menu bar [Artzainnn/ClaudeUsageBar](https://github.com/Artzainnn/ClaudeUsageBar) ☆`357`
- Switches DNS providers from the menu bar [glinford/dns-easy-switcher](https://github.com/glinford/dns-easy-switcher) ☆`368`
- Enables and disables Pi-hole from the menu bar [amiantos/pibar](https://github.com/amiantos/pibar) ☆`344`
- Hides menu bar icons and can be driven by a script [sane-apps/SaneBar](https://github.com/sane-apps/SaneBar) ☆`340`
- Hides other apps' menu bar icons and opens them from a panel [stepn1k/CapyBar](https://github.com/stepn1k/CapyBar) ☆`288`
- Shows Codex quota, token use, and the live task in the menu bar [bob-zebedy/CodexBar](https://github.com/bob-zebedy/CodexBar) ☆`280`
- Controls Spotify, Apple Music, and iTunes from the menu bar [nbolar/PlayStatus](https://github.com/nbolar/PlayStatus) ☆`200`
- Eighteen menu-bar tools in one Mac panel [antonyshakirov/hop](https://github.com/antonyshakirov/hop) ☆`196`
- Shows Codex, Claude Code, Cursor, and Antigravity quota and token cost [nanvon/cc-bar](https://github.com/nanvon/cc-bar) ☆`194`
- Tracks the GitHub contribution streak from the menu bar [jamieweavis/streaker](https://github.com/jamieweavis/streaker) ☆`196`
- Shows command history from your shells in the menu bar [lihaoyun6/xHistory](https://github.com/lihaoyun6/xHistory) ☆`201`
- Limits the charge and shows battery detail from the menu bar [srimanachanta/Stasis](https://github.com/srimanachanta/Stasis) ☆`165`
- Lists AI coding sessions and jumps to one from the keyboard [st0012/cctop](https://github.com/st0012/cctop) ☆`163`
- Sets per-app volume and EQ, and sends audio to more than one device [ljmng7/MacMix](https://github.com/ljmng7/MacMix) ☆`164`
- Pomodoro timer in the menu bar, with iPhone and Watch [stevenselcuk/Pomosh-macOS](https://github.com/stevenselcuk/Pomosh-macOS) ☆`172`
- Shows Mac health as Normal, Elevated, or Critical [nobbbbby/Alertivity](https://github.com/nobbbbby/Alertivity) ☆`151`
- Shows service quotas and balances from plugin scripts [marsmay/UsageBoard](https://github.com/marsmay/UsageBoard) ☆`140`
- Scratchpad in the menu bar that opens with one key [sulemaanhamza/wisp](https://github.com/sulemaanhamza/wisp) ☆`137`
- Shows Pi-hole stats and can pause blocking [pedrovieira/Holeberry](https://github.com/pedrovieira/Holeberry) ☆`128`
- Shows Claude Code and Codex limits as battery icons [dennykim123/claude-codex-battery](https://github.com/dennykim123/claude-codex-battery) ☆`104`
- Sets per-app volume and switches the sound output [pantafive/fader](https://github.com/pantafive/fader) ☆`103`
- Finds a clear night for astrophotography and ranks targets [rsutcliffe/nightwatch](https://github.com/rsutcliffe/nightwatch) ☆`99`
- Shows Claude quota, session cost, and burn rate [Lcharvol/Claude-God](https://github.com/Lcharvol/Claude-God) ☆`94`
- Shows Codex usage left and banked reset credits [jordan-edai/codex-reset-watcher](https://github.com/jordan-edai/codex-reset-watcher) ☆`105`
- Shows CPU, GPU, memory, and temperatures, and can spin the fans [gentpan/OpenStats](https://github.com/gentpan/OpenStats) ☆`88`
- Hides menu bar icons between two separators on macOS 27 [happy666End/MenuBarHider](https://github.com/happy666End/MenuBarHider) ☆`90`
- Shows A-share, Hong Kong, and US stock prices [VGEAREN/Stockbar](https://github.com/VGEAREN/Stockbar) ☆`80`
- Shows coding-tool quotas, reset times, and cost [Carstin520/token-remain](https://github.com/Carstin520/token-remain) ☆`73`
- Tracks stocks, ETFs, and crypto in the menu bar [simonsruggi/StockDock](https://github.com/simonsruggi/StockDock) ☆`68`
- Replaces the Wi-Fi icon with a live internet status [bornexplorer/OnlineIndicator](https://github.com/bornexplorer/OnlineIndicator) ☆`63`
- Shows Claude, ChatGPT, Cursor, and Copilot time left [yagcioglutoprak/AIQuotaBar](https://github.com/yagcioglutoprak/AIQuotaBar) ☆`56`
- Shows Claude.ai usage and when the limit resets [theDanButuc/Claude-Usage-Monitor](https://github.com/theDanButuc/Claude-Usage-Monitor) ☆`56`
- Hides rarely used menu bar icons on macOS 26 and 27 [frostbar/frost](https://github.com/frostbar/frost) ☆`53`
- Shows which Claude Code or Codex session is waiting, plus the limits [lovach/Lunavect](https://github.com/lovach/Lunavect) ☆`51`
- Shows Claude, Codex, and Gemini usage and sessions [sj719045032/claude-statistics](https://github.com/sj719045032/claude-statistics) ☆`49`
- Shows CPU, temperature, memory, fans, and network speed [snail007/macstate](https://github.com/snail007/macstate) ☆`47`
- Menu bar toolkit for capture, windows, and idle app rules [misswell/MacPilot](https://github.com/misswell/MacPilot) ☆`43`
- Moves icons to a second row and opens their original menus [EvanProgramming/OverflowBar](https://github.com/EvanProgramming/OverflowBar) ☆`43`
- Watches open Safari pages for changes and notifies you [ivg-design/web-watcher](https://github.com/ivg-design/web-watcher) ☆`40`
- Sets the spacing between menu bar icons [validatedev/Clamper](https://github.com/validatedev/Clamper) ☆`58`
- Covers the screen with an exercise when a break is due [yagizdo/standlock](https://github.com/yagizdo/standlock) ☆`35`
- Shows coding-tool quota and agent activity in an overlay [DeepanshuMishraa/nootch](https://github.com/DeepanshuMishraa/nootch) ☆`49`
- Shows synced Spotify and Apple Music lyrics, with translation [ateymoori/lyricglow](https://github.com/ateymoori/lyricglow) ☆`50`
- Turns Wi-Fi off when Ethernet connects, and on when it unplugs [roypadina/LanGuard](https://github.com/roypadina/LanGuard) ☆`31`
- Shows a 0-100 health score from CPU, memory, and heat [EvilIrving/light-stats](https://github.com/EvilIrving/light-stats) ☆`31`
- Shows Claude, Codex, and Antigravity limits and the reset time [erayendes/mimir](https://github.com/erayendes/mimir) ☆`30`
- Shows which Claude Code, Codex, or Cursor session needs you [josefchen/muster](https://github.com/josefchen/muster) ☆`30`
- Pauses charging and shows battery detail from the menu bar [az-code-lab/ampere](https://github.com/az-code-lab/ampere) ☆`28`
- Shows the connection type, link quality, and IPv4 addresses [FI-153/QuickNetStats](https://github.com/FI-153/QuickNetStats) ☆`41`
- Covers every display when a meeting starts and offers Join [theshiver/slapss-app](https://github.com/theshiver/slapss-app) ☆`25`
- Blurs, tints, and textures the menu bar background [alexiosus/WandelBar](https://github.com/alexiosus/WandelBar) ☆`26`
- Shows AI coding tool usage limits and reset times in the menu bar [betoxf/Usagebar](https://github.com/betoxf/Usagebar) ☆`25`
- Shows if DeepSeek pricing is peak or off-peak, plus the balance [owenzhao/DeepSeekStatus](https://github.com/owenzhao/DeepSeekStatus) ☆`26`
- Shows CPU, memory, temperature, network, disk, and battery [emgeorrk/pulse](https://github.com/emgeorrk/pulse) ☆`38`
- Reminds you to take a break and tracks how long you focus [ramazanberkozbek/kaskas](https://github.com/ramazanberkozbek/kaskas) ☆`22`
- Shows stock prices, charts, and alerts in the menu bar [TerrifiedBug/tickerbar](https://github.com/TerrifiedBug/tickerbar) ☆`21`
- Shows CPU, memory, network, disk, GPU, and battery [inequitas/performancemonitor](https://github.com/inequitas/performancemonitor) ☆`20`
- Keeps a pixel pet, clipboard, memos, and 2FA codes in the menu bar [huangy7/MeowOut](https://github.com/huangy7/MeowOut) ☆`20`
- A Mac menu bar app that keeps your sound output anchored to the device [wata/AudioAnchor](https://github.com/wata/AudioAnchor) ☆`19`
- Turns an iPad into a control surface for the Mac [Yvsleyen00941/Cockpit](https://github.com/Yvsleyen00941/Cockpit) ☆`18`
- Free & open-source alternative to SoundSource for macOS [hakanotal/FreeAudio](https://github.com/hakanotal/FreeAudio) ☆`17`
- Shows per-core CPU and the busiest processes, in a CRT style [CorvidLabs/MacNTop](https://github.com/CorvidLabs/MacNTop) ☆`17`
- Asks for a break at a pause in the work, not on a timer [Mohamed-Elshesheny/sigstop](https://github.com/Mohamed-Elshesheny/sigstop) ☆`17`
- Opens or hides a group of apps from a Dock popup [ercanatay/cybokron-dock-groups](https://github.com/ercanatay/cybokron-dock-groups) ☆`16`
- Shows Codex and Claude quota from the menu bar [MeowkingCP/QuotaDot](https://github.com/MeowkingCP/QuotaDot) ☆`16`
- Dims the screen for a break, and waits while the mic or camera is on [fikrikarim/repose](https://github.com/fikrikarim/repose) ☆`35`
- Nudges you to sit up and runs a shortcut from a head movement [jaskirat1616/AirPoise](https://github.com/jaskirat1616/AirPoise) ☆`26`
- Shows charging watts and stops the charge at a chosen level [TY-teo/ChargeWatching](https://github.com/TY-teo/ChargeWatching) ☆`25`
- Shows Claude Max usage, with a flame that follows the burn [letsur-dev/claude-peak](https://github.com/letsur-dev/claude-peak) ☆`20`

<a id="system-tools--notch"></a>
**Notch**

- Puts music, a calendar, and a file shelf in the notch [TheBoredTeam/boring.notch](https://github.com/TheBoredTeam/boring.notch) ☆`11,701`
- Puts media, timers, and system HUDs in the notch [Ebullioscopic/Atoll](https://github.com/Ebullioscopic/Atoll) ☆`5,570`
- Shows live coding-agent status in the notch [wxtsky/CodeIsland](https://github.com/wxtsky/CodeIsland) ☆`2,665`
- Shows media, downloads, AirDrop, and timers in the notch [jackson-storm/DynamicNotch](https://github.com/jackson-storm/DynamicNotch) ☆`759`
- Puts now playing, battery, weather, and calendar in the notch [shobhit99/SuperIsland](https://github.com/shobhit99/SuperIsland) ☆`696`
- Shows brightness, volume, and power in the notch [monuk7735/mew-notch](https://github.com/monuk7735/mew-notch) ☆`570`
- Shows AI usage limits in the notch [ericjypark/codex-island](https://github.com/ericjypark/codex-island) ☆`376`
- Shows live sports scores in the menu bar and the notch [daniyalmaster693/MenuScores](https://github.com/daniyalmaster693/MenuScores) ☆`117`
- Puts media, files, notes, and timers in the notch [niyamvora/ILoveNotch](https://github.com/niyamvora/ILoveNotch) ☆`69`
- Puts music controls, battery, and Codex alerts in the notch [Notchly/Notchly](https://github.com/Notchly/Notchly) ☆`65`
- Hides the notch and rounds the screen corners [niklasravnsborg/HideNotch](https://github.com/niklasravnsborg/HideNotch) ☆`57`
- Shows when a coding agent needs you and answers from the notch [asafofer/perch](https://github.com/asafofer/perch) ☆`53`
- Shows Claude, Codex, and DeepSeek usage in the notch [stevemcqueenz/claude-notch-tracker](https://github.com/stevemcqueenz/claude-notch-tracker) ☆`42`
- Asks your own model from the notch and keeps the thread [cyrus-cai/notchi](https://github.com/cyrus-cai/notchi) ☆`43`
- Puts now playing, a timer, and the next meeting in the notch [egemertbalcik/Ledge](https://github.com/egemertbalcik/Ledge) ☆`31`
- Shows Claude Code sessions in the notch, including ones that wait [eyadhammouda/pookify](https://github.com/eyadhammouda/pookify) ☆`39`
- Puts a notch, per-app volume, a clipboard, and cleanup in one menu [BySergiMM/OmniMac](https://github.com/BySergiMM/OmniMac) ☆`24`
- Approves agent prompts from the menu bar or the notch [michalstrnadel/AgentBar](https://github.com/michalstrnadel/AgentBar) ☆`21`
- Puts music, weather, a calendar, and files in the notch [glanceformac/glance](https://github.com/glanceformac/glance) ☆`17`
- Shows Better Stack, Statuspage, and HTTP checks in the notch [jsattler/Pulse](https://github.com/jsattler/Pulse) ☆`25`
- Puts media controls, a clipboard, and window switching in the notch [Codseus/NotchMore](https://github.com/Codseus/NotchMore) ☆`17`

<a id="system-tools--package-managers"></a>
**Package Managers**

- Installs packages on macOS and Linux [Homebrew/brew](https://github.com/Homebrew/brew) ☆`50,722`
- Installs and updates Mac App Store apps from the command line [mas-cli/mas](https://github.com/mas-cli/mas) ☆`12,459`
- Browses Homebrew casks as apps outside the App Store [milanvarady/Applite](https://github.com/milanvarady/Applite) ☆`7,220`
- Installs, updates, and taps Homebrew packages from a native window [buresdv/Cork](https://github.com/buresdv/Cork) ☆`4,744`
- Installs and removes managed software on a fleet of Macs [munki/munki](https://github.com/munki/munki) ☆`3,497`
- Installs Homebrew packages from Homebrew's own app [Homebrew/BrewUI](https://github.com/Homebrew/BrewUI) ☆`3,035`
- Installs and updates Homebrew packages, casks, and services [wickenico/WailBrew](https://github.com/wickenico/WailBrew) ☆`2,899`
- Installs common Mac apps from one shell script [Installomator/Installomator](https://github.com/Installomator/Installomator) ☆`1,539`
- Searches and installs Homebrew casks [alielsokary/CaskHub](https://github.com/alielsokary/CaskHub) ☆`1,610`
- Searches Homebrew packages and can save a snapshot [msitarzewski/brew-browser](https://github.com/msitarzewski/brew-browser) ☆`1,108`
- Shows outdated Homebrew packages and updates them [ihazgithub/TopOff](https://github.com/ihazgithub/TopOff) ☆`109`
- Updates Homebrew in the background and backs up app data [marcelrgberger/auto-brew](https://github.com/marcelrgberger/auto-brew) ☆`103`
- Updates each app through that app's own release channel [jizhi0v0/duo-updater](https://github.com/jizhi0v0/duo-updater) ☆`42`

<a id="system-tools--quicklook-plugins"></a>
**QuickLook Plugins**

- Lists Quick Look plugins for developers [sindresorhus/quick-look-plugins](https://github.com/sindresorhus/quick-look-plugins) ☆`18,845`
- Highlights source code in Quick Look [sbarex/SourceCodeSyntaxHighlight](https://github.com/sbarex/SourceCodeSyntaxHighlight) ☆`4,386`
- Renders Markdown files in Quick Look [sbarex/QLMarkdown](https://github.com/sbarex/QLMarkdown) ☆`3,866`
- Previews audio and video in Finder and Quick Look [Marginal/QuickLookVideo](https://github.com/Marginal/QuickLookVideo) ☆`3,715`
- Shows mobile apps and provisioning profiles in Quick Look [ealeksandrov/ProvisionQL](https://github.com/ealeksandrov/ProvisionQL) ☆`2,474`
- Renders Markdown with diagrams, math, and charts in Quick Look [xykong/flux-markdown](https://github.com/xykong/flux-markdown) ☆`1,409`
- Previews a folder's files, counts, and size in Quick Look [altic-dev/PeekX](https://github.com/altic-dev/PeekX) ☆`272`
- Previews molecules in Quick Look and in a desktop app [SergeiNikolenko/Burette](https://github.com/SergeiNikolenko/Burette) ☆`73`
- Previews 3MF models in Quick Look [cavoco/Preview3MF](https://github.com/cavoco/Preview3MF) ☆`71`
- Shows a folder's size, recent files, and git status [justadityaraj/folderglass](https://github.com/justadityaraj/folderglass) ☆`52`
- Renders Markdown with highlighting and math in Quick Look [armamut/md-quicklook](https://github.com/armamut/md-quicklook) ☆`20`
- Shows CSV and TSV files as a sortable table in Quick Look [adamorad/csv-quick-look](https://github.com/adamorad/csv-quick-look) ☆`18`

<a id="system-tools--system-utilities"></a>
**System Utilities**

- Shows CPU, GPU, memory, network, and sensors in the menu bar [exelban/stats](https://github.com/exelban/stats) ☆`44,404`
- Changes Wi-Fi, the Dock, battery, and other settings from the terminal [rgcr/m-cli](https://github.com/rgcr/m-cli) ☆`9,923`
- Shows each process's open files, sockets, and pipes [sveinbjornt/Sloth](https://github.com/sveinbjornt/Sloth) ☆`9,020`
- Teleprompter that highlights the script as you speak [f/textream](https://github.com/f/textream) ☆`4,626`
- Blocks sites until the timer ends, even after a restart [SelfControlApp/selfcontrol](https://github.com/SelfControlApp/selfcontrol) ☆`4,453`
- Mounts NTFS drives for read and write through Apple's FSKit [ntfstool/ntfstool](https://github.com/ntfstool/ntfstool) ☆`4,350`
- Apple Silicon app compatibility list [ThatGuySam/doesitarm](https://github.com/ThatGuySam/doesitarm) ☆`3,803`
- Sets a countdown by dragging and plays a sound at the end [michaelvillar/timer-app](https://github.com/michaelvillar/timer-app) ☆`2,732`
- Shows what System Data contains and can delete each item [Jarvis322/macos-sysdata](https://github.com/Jarvis322/macos-sysdata) ☆`2,641`
- Mac admin scripts, some of them for Munki [munki/macadmin-scripts](https://github.com/munki/macadmin-scripts) ☆`2,454`
- Moves apps and their data to another drive and leaves a launcher [wzh4869/AppPorts](https://github.com/wzh4869/AppPorts) ☆`2,397`
- Uninstalls apps, cleans caches, and shows CPU and memory [ddlmanus/MacOptimizer](https://github.com/ddlmanus/MacOptimizer) ☆`1,857`
- Automates packaging and software distribution [autopkg/autopkg](https://github.com/autopkg/autopkg) ☆`1,494`
- Creates standard and custom configuration profiles [ProfileCreator/ProfileCreator](https://github.com/ProfileCreator/ProfileCreator) ☆`1,523`
- Asks the user to install macOS updates, and can install them [macadmins/nudge](https://github.com/macadmins/nudge) ☆`1,290`
- Apple Silicon monitor for the ANE, media engine, and bandwidth [kennss/SiliconScope](https://github.com/kennss/SiliconScope) ☆`1,072`
- Blocks apps and sites until an NFC tag or QR is scanned [foqos-community/foqos](https://github.com/foqos-community/foqos) ☆`1,007`
- Downloads a macOS installer, then erases or upgrades [grahampugh/erase-install](https://github.com/grahampugh/erase-install) ☆`969`
- Prompts for macOS updates and can enforce a deadline [Macjutsu/super](https://github.com/Macjutsu/super) ☆`922`
- Shows custom dialogs and collects user input [swiftDialog/swiftDialog](https://github.com/swiftDialog/swiftDialog) ☆`877`
- Cleans caches, uninstalls apps, and shows CPU, fans, and power [jasonwong1991/WonderBox](https://github.com/jasonwong1991/WonderBox) ☆`606`
- Offers a local model's next words in any text field [johnbean393/KeyType](https://github.com/johnbean393/KeyType) ☆`593`
- Removes unused language files from the system [IngmarStein/Monolingual](https://github.com/IngmarStein/Monolingual) ☆`575`
- Installs and configures AutoPkg [lindegroup/autopkgr](https://github.com/lindegroup/autopkgr) ☆`567`
- Mounts NTFS drives for read and write through macFUSE [ixiehao/ezNTFS](https://github.com/ixiehao/ezNTFS) ☆`549`
- Shows cores, memory, GPU, and network in a floating panel [Nongfsq/ftop](https://github.com/Nongfsq/ftop) ☆`473`
- Sets or randomizes the network address on Apple silicon [acrogenesis/macchanger](https://github.com/acrogenesis/macchanger) ☆`384`
- Installs packages and scripts with no MDM required [SecondSonConsulting/Baseline](https://github.com/SecondSonConsulting/Baseline) ☆`363`
- Boosts AWDL so game streams stutter less [burakgon/stop-stutter](https://github.com/burakgon/stop-stutter) ☆`330`
- Spoofs the network address from the command line [shilch/macchanger](https://github.com/shilch/macchanger) ☆`281`
- Runs packages and scripts at boot, login, or on demand [macadmins/outset](https://github.com/macadmins/outset) ☆`256`
- A minimal free macOS local file compressor app [nuance-dev/achico](https://github.com/nuance-dev/achico) ☆`231`
- Shows the app using the disk, then traces one folder [jianyintang/find-disk-killer](https://github.com/jianyintang/find-disk-killer) ☆`228`
- Shows what is using space in a Time Machine backup [kasper9n/time-machine-inspector](https://github.com/kasper9n/time-machine-inspector) ☆`191`
- Locks the Mac into the exam browser until the exam ends [SafeExamBrowser/seb-mac](https://github.com/SafeExamBrowser/seb-mac) ☆`159`
- Sets fan curves, charge limits, and power policy [leaperone/smctl](https://github.com/leaperone/smctl) ☆`162`
- Clones a macOS app with its own name, icon and data directory [tamia6/AppDuo](https://github.com/tamia6/AppDuo) ☆`142`
- Writes a dated report of a used Mac: locks, battery, SSD, and tests [MidZai/aman_check](https://github.com/MidZai/aman_check) ☆`131`
- Monitors CPU, thermals, and fans on Apple silicon [offyotto/Core-Monitor](https://github.com/offyotto/Core-Monitor) ☆`125`
- Builds installer packages from scripts [SAP/script-to-package-tool-for-macos](https://github.com/SAP/script-to-package-tool-for-macos) ☆`125`
- Monitors CPU, GPU, sensors, disks, and processes [slawek19926/Vitals](https://github.com/slawek19926/Vitals) ☆`120`
- Sets DPI, lighting, and buttons on a supported Razer mouse [gh123man/OpenSnek](https://github.com/gh123man/OpenSnek) ☆`104`
- Builds a local family record from Health downloads [notoriouslab/health-workbench](https://github.com/notoriouslab/health-workbench) ☆`100`
- Shows a desktop pet for coding-agent progress [alterhq/openpets](https://github.com/alterhq/openpets) ☆`110`
- Shows each port's watts on an Anker Prime charger [qzz0518/Charker](https://github.com/qzz0518/Charker) ☆`74`
- Quits the running apps you choose [designsbymuzeer/Bye-Mac-App](https://github.com/designsbymuzeer/Bye-Mac-App) ☆`96`
- Suggests the next words in any app, from a model on the Mac [nilava/TabType](https://github.com/nilava/TabType) ☆`69`
- Answers from your docs during a call, hidden from screen sharing [GianlucaBave/murmury](https://github.com/GianlucaBave/murmury) ☆`48`
- Shows what is using power, and which wakes drain the battery [Tuguberk/napwatch](https://github.com/Tuguberk/napwatch) ☆`76`
- Sets the fan curve and shows charger power for a MacBook Pro [Reedtrullz/Vifty](https://github.com/Reedtrullz/Vifty) ☆`47`
- Shows what uses memory, pauses idle apps, and finds large files [Kernel-Hunter/boost](https://github.com/Kernel-Hunter/boost) ☆`40`
- Deletes old Time Machine backups to free space [ricardoleal/TimeMachineTrimmer](https://github.com/ricardoleal/TimeMachineTrimmer) ☆`58`
- Talks you through the screen and points at it, through OpenAI [tryskilly/skilly](https://github.com/tryskilly/skilly) ☆`35`
- Places SIP calls, with transfer, conference, and contacts [HSMM/MacroSIP](https://github.com/HSMM/MacroSIP) ☆`33`
- Shows CPU and memory, limits the charge, and tracks AI quota [Blinks44/monny](https://github.com/Blinks44/monny) ☆`34`
- Shows drive health, temperature, and read and write speed [MidZai/aman_disk](https://github.com/MidZai/aman_disk) ☆`28`
- Remaps the side buttons of a Razer Naga V2 HyperSpeed [Zer0codestuff/OpenNaga](https://github.com/Zer0codestuff/OpenNaga) ☆`26`
- Shows a treemap of the disk and can delete what you pick [Ryware/Headroom](https://github.com/Ryware/Headroom) ☆`24`
- Uses an iPhone as a USB camera for calls and OBS [Kanevry/tethercam](https://github.com/Kanevry/tethercam) ☆`23`
- Decodes EMV card tags from hex or base64 [kaphacius/just-tags](https://github.com/kaphacius/just-tags) ☆`21`
- Every AI coding session on one board, each with its own progress [leeleelee3264/spyhop](https://github.com/leeleelee3264/spyhop) ☆`16`
- Turn any video into a native macOS Aerial wallpaper [mxpalm/AerialSwap](https://github.com/mxpalm/AerialSwap) ☆`16`
- Drives the Mac by voice through the OpenAI Realtime API [cursorvoice/cursor-voice](https://github.com/cursorvoice/cursor-voice) ☆`30`

<a id="system-tools--cleanup"></a>
**Cleanup**

- Cleans, uninstalls, and shows disk use on Mac, Windows, and Linux [tw93/Mole](https://github.com/tw93/Mole) ☆`79,623`
- Uninstalls an app and the files it leaves behind [alienator88/Pearcleaner](https://github.com/alienator88/Pearcleaner) ☆`15,385`
- Cleans caches, reviews storage, and checks the Mac [momenbasel/PureMac](https://github.com/momenbasel/PureMac) ☆`9,095`
- Cleans the Mac and scans it for malware [iliyami/MacSai](https://github.com/iliyami/MacSai) ☆`2,352`
- Moves caches and leftover junk to the Trash [jithin-sabu/purge-app](https://github.com/jithin-sabu/purge-app) ☆`2,317`
- Cleans developer caches and project junk from the terminal [MacPaw/cleanmymac-cli](https://github.com/MacPaw/cleanmymac-cli) ☆`1,086`
- Uninstall Mac apps with every file they leave behind, and see why [TuguiDragos/Peel](https://github.com/TuguiDragos/Peel) ☆`913`
- Shows and deletes developer caches [bysiber/cleardisk](https://github.com/bysiber/cleardisk) ☆`775`
- Removes an app and the files it leaves behind [gostonx/uninstally](https://github.com/gostonx/uninstally) ☆`772`
- Cleans developer files and marks how risky each group is [AlexSergey/fresher](https://github.com/AlexSergey/fresher) ☆`575`
- Cleans caches, clones an app, and can sideload an IPA [iosrxwy/MacAssistant](https://github.com/iosrxwy/MacAssistant) ☆`324`
- Groups files by app and moves them to the Trash [Lcharvol/MacSift](https://github.com/Lcharvol/MacSift) ☆`277`
- Finds large files, duplicates, and developer caches [AlexTkDev/MacOSCleaner](https://github.com/AlexTkDev/MacOSCleaner) ☆`196`
- Shows app usage and storage, and can uninstall an app [jcranokc/app-monitor](https://github.com/jcranokc/app-monitor) ☆`172`
- Cleans and uninstalls through Mole; this app is called Burrow [khan-umirzakoff/Mole-GUI](https://github.com/khan-umirzakoff/Mole-GUI) ☆`141`
- Scans for caches and junk, and deletes what you pick [sanketk2020/MacSpaceCleaner](https://github.com/sanketk2020/MacSpaceCleaner) ☆`139`
- Shows junk by path and size, then moves it to the Trash [yagcioglutoprak/dusty](https://github.com/yagcioglutoprak/dusty) ☆`87`
- Finds leftover system files and can move them to the Trash [prabch/Mac-SysData-Cleaner](https://github.com/prabch/Mac-SysData-Cleaner) ☆`68`
- Clears junk, uninstalls apps, and maps what fills the disk [leoAnimesh/OpenClean](https://github.com/leoAnimesh/OpenClean) ☆`48`
- Moves caches and unused files to the Trash [DreamOfXM/diskwise](https://github.com/DreamOfXM/diskwise) ☆`38`
- Finds leftover Docker data, node_modules, and old IDE files [cypgoat/depflush](https://github.com/cypgoat/depflush) ☆`32`
- Finds developer caches and build folders and can delete them [carloshpdoc/Harbofly](https://github.com/carloshpdoc/Harbofly) ☆`29`
- Cleans junk, removes apps with leftovers, and monitors the system [YORDINDIA/tidybyte](https://github.com/YORDINDIA/tidybyte) ☆`26`
- Uninstalls an app you drop on the window [kamjin3086/AppUninstaller](https://github.com/kamjin3086/AppUninstaller) ☆`37`
## Terminal


<a id="terminal--emulators"></a>
**Emulators**

- Fast, feature-rich terminal emulator with native macOS UI [ghostty-org/ghostty](https://github.com/ghostty-org/ghostty) ☆`65,653`
- Ghostty terminal with vertical tabs and agent notifications [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) ☆`29,370`
- Terminal with splits, tmux windows, and shell integration [gnachman/iTerm2](https://github.com/gnachman/iTerm2) ☆`18,414`
- Multiplexes terminal sessions, with splits and remote sessions [muxy-app/muxy](https://github.com/muxy-app/muxy) ☆`2,430`
- Runs coding agents side by side, on this Mac or over SSH [onevcat/Prowl](https://github.com/onevcat/Prowl) ☆`726`
- Runs coding agents side by side and collects their approvals [yuuichieguchi/Calyx](https://github.com/yuuichieguchi/Calyx) ☆`375`
- Runs Claude, Codex, OpenCode, and Pi in real terminals [novadeck-org/novadeck](https://github.com/novadeck-org/novadeck) ☆`107`
- Names each terminal tab by the process running in it [enso-hq/enso](https://github.com/enso-hq/enso) ☆`42`
- Runs coding agents in a terminal, with voice and a panel [AwalTerminal/Awal-terminal](https://github.com/AwalTerminal/Awal-terminal) ☆`38`
- Shows which coding agent is working, finished, or waiting [snowztech/farol](https://github.com/snowztech/farol) ☆`24`
- Runs coding agents in parallel, on Ghostty, with a CLI [vestaterm/Vesta](https://github.com/vestaterm/Vesta) ☆`25`
- Runs agents and shells beside the project files [OpenFabrica/aster](https://github.com/OpenFabrica/aster) ☆`22`
## Window Management

- Moves and resizes windows from the keyboard or by dragging [rxhanson/Rectangle](https://github.com/rxhanson/Rectangle) ☆`30,605`
- Tiles windows by binary space partitioning [asmvik/yabai](https://github.com/asmvik/yabai) ☆`29,932`
- Tiles windows like i3, and switches workspaces without SIP [nikitabobko/AeroSpace](https://github.com/nikitabobko/AeroSpace) ☆`24,246`
- Shows every window, including several from the same app [lwouis/alt-tab-macos](https://github.com/lwouis/alt-tab-macos) ☆`16,719`
- Tiles windows on its own, in the style of xmonad [ianyh/Amethyst](https://github.com/ianyh/Amethyst) ☆`16,374`
- Places a window from a radial menu [mrkai77/Loop](https://github.com/mrkai77/Loop) ☆`12,176`
- Previews a Dock app's windows, and switches among them [ejbills/DockDoor](https://github.com/ejbills/DockDoor) ☆`6,753`
- Scripts windows and apps in JavaScript [kasper/phoenix](https://github.com/kasper/phoenix) ☆`4,539`
- Tiles by scrolling or by dwindle, on Apple silicon [OmniNull/OmniWM](https://github.com/OmniNull/OmniWM) ☆`4,252`
- Draws a colored border on the focused window [FelixKratz/JankyBorders](https://github.com/FelixKratz/JankyBorders) ☆`3,947`
- Tiles windows, and keeps the layout responsive [acsandmann/rift](https://github.com/acsandmann/rift) ☆`2,908`
- Tiles windows on a strip that scrolls, without resizing the rest [karinushka/paneru](https://github.com/karinushka/paneru) ☆`2,575`
- Moves or resizes a window by dragging with a modifier key [dmarcotte/easy-move-resize](https://github.com/dmarcotte/easy-move-resize) ☆`1,356`
- Puts every window on a taskbar, one click away [moonbai-studio/tungsten-edge](https://github.com/moonbai-studio/tungsten-edge) ☆`740`
- Shows every window, including other Spaces, and filters by typing [Sanyam-G/switch](https://github.com/Sanyam-G/switch) ☆`691`
- Focuses a window and snaps it into a quadrant [pablopunk/SwiftShift](https://github.com/pablopunk/SwiftShift) ☆`690`
- Lines windows up as columns on a strip that scrolls, like Niri [qeude/Defi](https://github.com/qeude/Defi) ☆`507`
- Switches windows from the notch and shows notifications [celve/Peninsula](https://github.com/celve/Peninsula) ☆`457`
- Docks a window on a screen edge and peeks it on hover [XiCheng148/Dockit](https://github.com/XiCheng148/Dockit) ☆`278`
- Switches individual windows, with search and saved groups [zshnb/open-contexts](https://github.com/zshnb/open-contexts) ☆`85`
- Switches windows inside an app and between apps [vaspike/DevSwitcher2](https://github.com/vaspike/DevSwitcher2) ☆`83`
- Pins a live view of a window or screen region above other apps [yuxino/Fuwa](https://github.com/yuxino/Fuwa) ☆`76`
- Restores window positions when an external display reconnects [tumingke0/LayoutKeeper](https://github.com/tumingke0/LayoutKeeper) ☆`46`
- Dims every window except the one in front [nshi/dimsum](https://github.com/nshi/dimsum) ☆`36`
- Finds any window on any desktop, with live previews and search [dorukyksl/riffle](https://github.com/dorukyksl/riffle) ☆`33`
- Saves a window layout and restores it when a display connects [hunterphillips/realign](https://github.com/hunterphillips/realign) ☆`18`
- Snaps windows from the keyboard or by dragging to an edge [mikusnuz/nudge](https://github.com/mikusnuz/nudge) ☆`28`
## Browsers

- Browses with WebKit, tabs, and a single address field [driceroland/Search](https://github.com/driceroland/Search) ☆`4,966`
- Browses the web and can ask a local model about the page [nuance-dev/Web](https://github.com/nuance-dev/Web) ☆`666`
- Browses with WebKit, and keeps tabs in sidebar spaces [ZigaoWang/zigzag](https://github.com/ZigaoWang/zigzag) ☆`486`
- Borderless browser for screenshots and fullscreen video [antiwork/chromeless](https://github.com/antiwork/chromeless) ☆`285`
- Browses with WebKit and can run Chrome extensions [athasdev/browser](https://github.com/athasdev/browser) ☆`106`
- Browses with WebKit, Chrome extensions, and a terminal tab [Alexays/Lilo](https://github.com/Alexays/Lilo) ☆`68`
- Browses with sidebar tabs, spaces, and a split view [notnaki/vane](https://github.com/notnaki/vane) ☆`59`
- One window for web apps, with a separate session per account [nicojan/Chorus](https://github.com/nicojan/Chorus) ☆`51`
- Switches Chrome tabs by recent use, and searches them [lifedever/TabFlick](https://github.com/lifedever/TabFlick) ☆`39`


---

## 🏆 Top 50 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. Cleans, uninstalls, and shows disk use on Mac, Windows, and Linux [tw93/Mole](https://github.com/tw93/Mole) ☆`79,623`
1. Fast, feature-rich terminal emulator with native macOS UI [ghostty-org/ghostty](https://github.com/ghostty-org/ghostty) ☆`65,653`
1. Installs packages on macOS and Linux [Homebrew/brew](https://github.com/Homebrew/brew) ☆`50,722`
1. Video player based on mpv [iina/iina](https://github.com/iina/iina) ☆`47,796`
1. Shows CPU, GPU, memory, network, and sensors in the menu bar [exelban/stats](https://github.com/exelban/stats) ☆`44,404`
1. One menu bar icon for volume, monitoring, and clipboard [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) ☆`40,657`
1. Runs virtual machines on Mac and iOS [utmapp/UTM](https://github.com/utmapp/UTM) ☆`37,726`
1. Sets HiDPI scaling, extra brightness, and virtual screens [waydabber/BetterDisplay](https://github.com/waydabber/BetterDisplay) ☆`35,179`
1. Controls external display brightness and volume [MonitorControl/MonitorControl](https://github.com/MonitorControl/MonitorControl) ☆`35,140`
1. Shadowsocks proxy client [shadowsocks/ShadowsocksX-NG](https://github.com/shadowsocks/ShadowsocksX-NG) ☆`32,862`
1. Moves and resizes windows from the keyboard or by dragging [rxhanson/Rectangle](https://github.com/rxhanson/Rectangle) ☆`30,605`
1. Hides menu bar icons and shows them again [jordanbaird/Ice](https://github.com/jordanbaird/Ice) ☆`30,306`
1. Tiles windows by binary space partitioning [asmvik/yabai](https://github.com/asmvik/yabai) ☆`29,932`
1. Ghostty terminal with vertical tabs and agent notifications [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) ☆`29,370`
1. Tiles windows like i3, and switches workspaces without SIP [nikitabobko/AeroSpace](https://github.com/nikitabobko/AeroSpace) ☆`24,246`
1. Remaps keys and can turn one key into several actions [pqrs-org/Karabiner-Elements](https://github.com/pqrs-org/Karabiner-Elements) ☆`23,324`
1. Native macOS code editor, free and open [CodeEditApp/CodeEdit](https://github.com/CodeEditApp/CodeEdit) ☆`23,170`
1. Lightweight clipboard manager for macOS [p0deje/Maccy](https://github.com/p0deje/Maccy) ☆`22,852`
1. Runs Linux virtual machines, mainly for containers [lima-vm/lima](https://github.com/lima-vm/lima) ☆`22,798`
1. Smooths mouse-wheel scrolling and sets its direction [Caldis/Mos](https://github.com/Caldis/Mos) ☆`22,288`
1. Apple TV aerial screensaver; this repo is the old .saver build [JohnCoates/Aerial](https://github.com/JohnCoates/Aerial) ☆`21,379`
1. Passes audio between apps with no added latency [ExistentialAudio/BlackHole](https://github.com/ExistentialAudio/BlackHole) ☆`20,253`
1. Edits images with layers, masks, and blend modes [robbietilton/Compositor](https://github.com/robbietilton/Compositor) ☆`19,568`
1. Sets each app's volume and pauses music for other audio [kyleneideck/BackgroundMusic](https://github.com/kyleneideck/BackgroundMusic) ☆`19,446`
1. Lists Quick Look plugins for developers [sindresorhus/quick-look-plugins](https://github.com/sindresorhus/quick-look-plugins) ☆`18,845`
1. Terminal with splits, tmux windows, and shell integration [gnachman/iTerm2](https://github.com/gnachman/iTerm2) ☆`18,414`
1. Runs a virtual iPhone on Apple silicon [Lakr233/vphone-cli](https://github.com/Lakr233/vphone-cli) ☆`17,838`
1. Shows every window, including several from the same app [lwouis/alt-tab-macos](https://github.com/lwouis/alt-tab-macos) ☆`16,719`
1. Tiles windows on its own, in the style of xmonad [ianyh/Amethyst](https://github.com/ianyh/Amethyst) ☆`16,374`
1. Hides menu bar icons; the App Store build fails on macOS 27 [consolelabs/hidden](https://github.com/consolelabs/hidden) ☆`16,023`
1. Looks up words and translates selected text [tisfeng/Easydict](https://github.com/tisfeng/Easydict) ☆`15,869`
1. Uninstalls an app and the files it leaves behind [alienator88/Pearcleaner](https://github.com/alienator88/Pearcleaner) ☆`15,385`
1. Shows keystrokes and clicks on the screen [keycastr/keycastr](https://github.com/keycastr/keycastr) ☆`15,243`
1. Application firewall [objective-see/LuLu](https://github.com/objective-see/LuLu) ☆`14,006`
1. Hides menu bar icons and finds one from the keyboard [thaw-app/Thaw](https://github.com/thaw-app/Thaw) ☆`13,502`
1. Replaces the status bar with one drawn by shell scripts [FelixKratz/SketchyBar](https://github.com/FelixKratz/SketchyBar) ☆`12,715`
1. Installs and updates Mac App Store apps from the command line [mas-cli/mas](https://github.com/mas-cli/mas) ☆`12,459`
1. Runs iOS apps and games on Apple silicon [PlayCover/PlayCover](https://github.com/PlayCover/PlayCover) ☆`12,352`
1. Tracks token spend across coding agents [getagentseal/codeburn](https://github.com/getagentseal/codeburn) ☆`12,230`
1. Edits the Git graph, with undo and snapshots [git-up/GitUp](https://github.com/git-up/GitUp) ☆`12,208`
1. Places a window from a radial menu [mrkai77/Loop](https://github.com/mrkai77/Loop) ☆`12,176`
1. Puts music, a calendar, and a file shelf in the notch [TheBoredTeam/boring.notch](https://github.com/TheBoredTeam/boring.notch) ☆`11,701`
1. Improves buttons and scrolling on a cheap mouse [noah-nuebling/mac-mouse-fix](https://github.com/noah-nuebling/mac-mouse-fix) ☆`11,422`
1. Builds your Switch games into iPhone and iPad apps [LNPANDY/NX2Apple](https://github.com/LNPANDY/NX2Apple) ☆`11,281`
1. Launches applications [abue-ammar/tinycast](https://github.com/abue-ammar/tinycast) ☆`11,277`
1. Reads RSS feeds on Mac and iPhone [Ranchero-Software/NetNewsWire](https://github.com/Ranchero-Software/NetNewsWire) ☆`10,657`
1. Sets per-app volume, the output device, and a 10-band EQ [ronitsingh10/FineTune](https://github.com/ronitsingh10/FineTune) ☆`10,649`
1. GUI image optimizer for Mac [ImageOptim/ImageOptim](https://github.com/ImageOptim/ImageOptim) ☆`10,072`
1. Changes Wi-Fi, the Dock, battery, and other settings from the terminal [rgcr/m-cli](https://github.com/rgcr/m-cli) ☆`9,923`
1. Says what a plugged-in USB-C cable can do [darrylmorley/whatcable](https://github.com/darrylmorley/whatcable) ☆`9,621`


---

## 🌱 50 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. Connects coding agents across apps in shared MCP rooms [swswordholy-tech/AgentsChat](https://github.com/swswordholy-tech/AgentsChat) ☆`5`
1. Searches and pastes cloud snippets from Alfred [founden-bot/alfred-slashtype](https://github.com/founden-bot/alfred-slashtype) ☆`2`
1. Reattaches to live local and SSH terminal sessions [defai-digital/akitty](https://github.com/defai-digital/akitty) ☆`8`
1. Shows the album cover and title beside the Dock [Yvsleyen00941/Needle](https://github.com/Yvsleyen00941/Needle) ☆`7`
1. Freezes the whole screen except the one or two apps in use [Yvsleyen00941/Veil](https://github.com/Yvsleyen00941/Veil) ☆`10`
1. Stock ticker in the empty corner beside the Dock [Yvsleyen00941/Tape](https://github.com/Yvsleyen00941/Tape) ☆`7`
1. Screensaver that draws scenes or a camera feed as characters [CodesWhat/idlescreen](https://github.com/CodesWhat/idlescreen) ☆`4`
1. Turns a video into a grid of frames you can adjust [ixiehao/ClipArray](https://github.com/ixiehao/ClipArray) ☆`12`
1. Takes screenshots and scrolling captures, and records the screen [ModaInnovation/modashot](https://github.com/ModaInnovation/modashot) ☆`9`
1. Keyboard-driven pointer grids (experimental macOS). [smresponsibilities/clickless](https://github.com/smresponsibilities/clickless) ☆`4`
1. Batch-convert images to WebP or GIF and animate stills or clips [ixiehao/Any2WebP](https://github.com/ixiehao/Any2WebP) ☆`8`
1. Opens a panel at the top for media, files, and AI work [wzz6423/zisla](https://github.com/wzz6423/zisla) ☆`14`
1. Saves the posts, chats and videos you open into a searchable library [shiyue1250/nuttle](https://github.com/shiyue1250/nuttle) ☆`15`
1. Talks you through the screen, and can draw the answer [UmarSiddiqui/heymate](https://github.com/UmarSiddiqui/heymate) ☆`13`
1. Audits Claude Code and Codex session logs for secrets and risky commands [whereisdw/ward](https://github.com/whereisdw/ward) ☆`2`
1. Runs chat, voice, and a knowledge graph on the Mac [Round-Tower/M1K3](https://github.com/Round-Tower/M1K3) ☆`7`
1. Dictates German and English on the Mac, with no rewrite [tobymarks/inlaut](https://github.com/tobymarks/inlaut) ☆`7`
1. Dictates on the device while Fn is held and pastes at release [CodesWhat/mouthtype](https://github.com/CodesWhat/mouthtype) ☆`5`
1. Podcast app that also plays YouTube channels and videos [listenjar/app](https://github.com/listenjar/app) ☆`14`
1. A free, open-source Dynamic Island for the MacBook notch: music [JoshuaT1105/FunNotch](https://github.com/JoshuaT1105/FunNotch) ☆`12`
1. Smooth mouse-wheel scrolling with adjustable speed [AntonMazur/SmoothWheel](https://github.com/AntonMazur/SmoothWheel) ☆`7`
1. Lets an agent pay in USDC after the owner approves [nuanu-ai/agent-payment-node](https://github.com/nuanu-ai/agent-payment-node) ☆`6`
1. Hides menu bar icons and opens one without showing the rest [roypadina/SmartHiddenBar](https://github.com/roypadina/SmartHiddenBar) ☆`9`
1. Hold a key and dictate locally into the cursor [Thesimpleex/steno](https://github.com/Thesimpleex/steno) ☆`13`
1. Shows synced lyrics for many music players [Xiye88/NotchMuse](https://github.com/Xiye88/NotchMuse) ☆`13`
1. Lights up the window of the app that heats the Mac or fills memory [Yvsleyen00941/Ember](https://github.com/Yvsleyen00941/Ember) ☆`1`
1. Previews ZIP, 7z, and RAR archives and edits ZIPs in place [ModaInnovation/modazip](https://github.com/ModaInnovation/modazip) ☆`2`
1. Backs up folders as plain files and indexes unplugged drives [uttam-gelot/nodh](https://github.com/uttam-gelot/nodh) ☆`12`
1. Cleans AI agent worktrees, caches, and app leftovers with backup [ModaInnovation/modaclean](https://github.com/ModaInnovation/modaclean) ☆`4`
1. Menu-bar panel for local LLM engines on macOS: run Splash or llama.cpp [kotuke/syntha](https://github.com/kotuke/syntha) ☆`13`
1. Captures menu bar tasks and keeps one task on a floating strip [ModaInnovation/modatodo](https://github.com/ModaInnovation/modatodo) ☆`0`
1. A native macOS menu bar app for controlling fan curves on Apple [fexxdev/Mystral](https://github.com/fexxdev/Mystral) ☆`11`
1. Encrypted API keys for coding agents, with approval on each use [sudoHG/AskKey](https://github.com/sudoHG/AskKey) ☆`11`
1. Mac cleaner that only moves files to the Trash [HaiTrung-Workspace/tidymint](https://github.com/HaiTrung-Workspace/tidymint) ☆`10`
1. Menu bar app to switch the Claude desktop app between accounts [jomonkj/claude-accounts](https://github.com/jomonkj/claude-accounts) ☆`13`
1. On-device sales tracker for Lemon Squeezy, Gumroad, and Stripe [sane-apps/SaneSales](https://github.com/sane-apps/SaneSales) ☆`5`
1. macOS virtual workspace manager organizing project folders with real [SSBun/Shark](https://github.com/SSBun/Shark) ☆`8`
1. Snaps windows by drag or shortcut, with custom layouts [ModaInnovation/modatile](https://github.com/ModaInnovation/modatile) ☆`9`
1. Keeps local clipboard history with search, pins, and Paste Stack [ModaInnovation/modapaste](https://github.com/ModaInnovation/modapaste) ☆`1`
1. Keeps the Mac awake on timers, triggers, or a CLI command [CodesWhat/dilated](https://github.com/CodesWhat/dilated) ☆`4`
1. Keep a MacBook running AI agents with the lid closed [apoorvdarshan/macbook-24x7-agents](https://github.com/apoorvdarshan/macbook-24x7-agents) ☆`3`
1. Native macOS menu-bar app for Sony headphones. Switch Noise [htsecurity/sbtfix](https://github.com/htsecurity/sbtfix) ☆`10`
1. Secure, age-encrypted ENV-secret manager with a native macOS GUI [jackofshadowz/envkeep](https://github.com/jackofshadowz/envkeep) ☆`9`
1. The world's smallest coworker lives in your Mac's notch [deepshal99/notch-so-good](https://github.com/deepshal99/notch-so-good) ☆`10`
1. Shows desktop pets, and an agent can drive them [smresponsibilities/diypets](https://github.com/smresponsibilities/diypets) ☆`14`
1. Opens a book in its own window, with no library [chengffei/leaf](https://github.com/chengffei/leaf) ☆`12`
1. Menu-bar status for Claude Code and Codex sessions [kushalBanda/OpusBar](https://github.com/kushalBanda/OpusBar) ☆`13`
1. Snips an area or latest screenshot in SnapApp [founden-bot/snapapp-alfred](https://github.com/founden-bot/snapapp-alfred) ☆`0`
1. Runs Apache, PHP, MySQL, SSL and .test domains for local sites [nks-hub/webdev-console](https://github.com/nks-hub/webdev-console) ☆`4`
1. Hides, searches, and organizes menu bar icons [ModaInnovation/modabar](https://github.com/ModaInnovation/modabar) ☆`7`



## Related

- [awesome-mcp](https://github.com/abordage/awesome-mcp) - MCP servers, clients, and frameworks worth wiring up

## Contributing

Please see [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request - contributions are welcome!

## Credits

- [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac)
- [All Contributors](https://github.com/abordage/awesome-mac/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.