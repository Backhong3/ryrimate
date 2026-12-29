# Ryrimate — Floating Lyrics for YouTube Music, Spotify and Apple Music

**Ryrimate = Read Your Lyrics + mate** — a friend beside your music that helps you read the lyrics while you do other things.

**[English](#english) · [한국어](#한국어) · [日本語](#日本語) · [简体中文](#简体中文)**

**[⬇ Ryrimate.apk](https://github.com/Backhong3/ryrimate/releases/latest/download/Ryrimate.apk)** (Android 8.0+) · [Website](https://backhong3.github.io/ryrimate/) · [Releases](https://github.com/Backhong3/ryrimate/releases) · [Privacy policy](https://backhong3.github.io/ryrimate/privacy.html) · Contact: bcodeh3@gmail.com · [Issues](https://github.com/Backhong3/ryrimate/issues)

<p>
<img src="images/overlay.png" width="420" alt="Lyrics window: original, pronunciation and translation in four display languages">
<img src="images/onboarding.png" width="210" alt="First-run guide: choose a language">
<img src="images/player.png" width="210" alt="First screen: lyrics preview on top, text settings, and a playback bar with cover, title and play button at the bottom">
<img src="images/settings_about.png" width="210" alt="Settings: usage data, version, privacy policy, contact">
</p>

---

## English

Ryrimate shows synced lyrics in a small floating window while you play songs in YouTube Music, Spotify or Apple Music — the original line, its pronunciation in your own script, and a translation into your language.

### Features
- **Display language** — English, 한국어, 日本語, 简体中文. App text, pronunciation and translations follow the language you pick.
- **Three lines per lyric** — original · pronunciation (romaji / romanized Korean, Hangul, or Katakana) · translation.
- **Songs in your own language** — only the original is shown (with the next line as a preview), without repeating it as pronunciation or translation. Mixed lines are handled per line.
- **Album-art colors** — the lyric colors are picked from the album art. Size, font and opacity are adjustable.
- **Playback bar** — cover, title and a play button at the bottom of every tab. Tap it or drag it up for the full-screen player with a large cover, lyrics and playback buttons. When nothing is playing it keeps the last song you listened to. A lyrics preview stays at the top of the Style tab while you change the text settings. The floating window can also switch to an album-cover shape. The home-screen widget has a cover shape too, but it does not show lyrics.
- **Sync correction** — double-tap the lyrics the moment a new line starts (floating window or full-screen player), or nudge by 0.1 s with Earlier / Later in the notification. The correction is remembered per song and per output device.
- **Report** — the Report button in the notification lets you choose what is wrong (out of sync, wrong lyrics, pronunciation, translation, missing song …) and add a note.

### Install
1. Download **[Ryrimate.apk](https://github.com/Backhong3/ryrimate/releases/latest/download/Ryrimate.apk)** on your phone. This is the only file you need.
2. Open the downloaded file. When Android asks, allow **Install unknown apps** for your browser or file app.
3. Open Ryrimate. The first-run guide walks you through language, permissions, optional usage data sharing, and how to use it.
4. Play a song in YouTube Music, Spotify or Apple Music. Settings › Music apps lets you turn each app on or off.

**Language packs** (translations) are downloaded automatically from this page after you choose a language. **Updates**: the app checks once a day and shows a notification when a new version is out. Tap it to download, then open the file to install over the old version — your settings are kept.

### Permissions
| Permission | Why |
|---|---|
| Appear on top | Shows the lyrics window over your music app |
| Notification access | Reads only the now-playing information (title, artist, position) of YouTube Music, Spotify and Apple Music. Other notifications are never read, stored or sent |
| Notifications | One silent notification with Earlier / Later / Report / Off buttons, and update notices |
| Internet | Lyrics for songs not in the built-in database (LRCLIB), language packs and updates (GitHub), usage data only if you turn it on |

### Privacy
Usage data sharing is **off by default**. What is sent when you turn it on, and how to delete it, is in the [privacy policy](https://backhong3.github.io/ryrimate/privacy.html#en). The link is also in the app (first-run guide, Settings › About, Report screen).

### Known limitations
- Android only. Works with YouTube Music, Spotify and Apple Music. Spotify and Apple Music support is new in v121. Spotify has been checked on a real phone with a free account (lyrics window, timing, pause, track changes). Apple Music has not been checked with the real app yet because it needs a paid subscription — please report anything that does not work. Spotify ads are skipped.
- Translation packs are available for English, Japanese and Simplified Chinese (Japanese and Chinese since v125). They do not cover every song yet: songs without a translation show the original and pronunciation. Translations are made by machine and may read unnaturally in places. New packs are released here as they grow.
- Translations are machine-generated and then checked automatically, so some lines may read unnaturally. Please report them.
- Songs not in the built-in database (about 3,200 songs) are looked up on LRCLIB and may have no translation, or no lyrics at all.
- With Bluetooth audio, lyrics can run slightly ahead or behind. Double-tap to correct; it is remembered for that device.
- Not available on Google Play. Not affiliated with YouTube, Google, Spotify or Apple.

### Contact
bcodeh3@gmail.com · [GitHub Issues](https://github.com/Backhong3/ryrimate/issues) (public — please do not post personal information).

---

## 한국어

Ryrimate 는 YouTube Music · Spotify · Apple Music 으로 노래를 틀면 화면 위 작은 창에 싱크 가사를 띄운다 — 원문, 내 언어 글자로 적은 발음, 내 언어로 옮긴 번역.

**Ryrimate = Read Your Lyrics + mate** — 노래를 틀어 놓고 다른 일을 하는 동안 옆에서 가사를 읽어 주는 친구.

### 주요 기능
- **표시 언어** — 한국어 · English · 日本語 · 简体中文. 앱 문구·발음·번역이 고른 언어를 따른다.
- **가사 세 줄** — 원문 · 발음(한글 독음 / 로마자 / 가타카나) · 번역.
- **내 언어 곡** — 고른 언어와 같은 언어의 곡은 원문만 보여 주고 다음 줄을 미리 보여 준다. 발음·번역 칸에 같은 글을 되풀이하지 않는다. 한 곡 안에 섞인 다른 언어 줄은 줄마다 따로 처리한다.
- **앨범아트 색** — 가사 색을 앨범아트에서 고른다. 글자 크기·글꼴·투명도 조절.
- **재생 바** — 모든 탭의 맨 아래에 커버·곡명·재생 버튼이 있다. 누르거나 위로 끌면 큰 커버와 가사, 재생 버튼이 있는 전체 화면이 열린다. 재생 중이 아니면 마지막으로 들은 곡이 남아 있다. 스타일 탭 위에는 가사 미리보기가 고정돼 바꾼 글자 설정이 바로 보인다. 떠 있는 창도 앨범 커버 모양으로 바꿀 수 있다. 홈 위젯에도 커버 모양이 있지만 가사는 나오지 않는다.
- **싱크 보정** — 새 줄이 시작되는 순간 가사를 두 번 탭하거나(떠 있는 창·전체 화면 모두), 알림의 「빨리」·「늦게」로 0.1초씩 옮긴다. 보정값은 곡마다, 출력 기기마다 기억한다.
- **신고** — 알림의 「신고」에서 무엇이 틀렸는지(싱크, 가사, 발음, 번역, 곡 없음 등) 고르고 메모를 붙인다.

### 설치
1. 폰에서 **[Ryrimate.apk](https://github.com/Backhong3/ryrimate/releases/latest/download/Ryrimate.apk)** 를 받는다. 받을 파일은 이것 하나다.
2. 받은 파일을 연다. 안드로이드가 물으면 브라우저(또는 파일 앱)에 **출처를 알 수 없는 앱 설치**를 허용한다.
3. Ryrimate 를 연다. 첫 실행 안내가 언어 · 권한 · 사용 기록 공유(선택) · 사용법을 차례로 보여 준다.
4. YouTube Music · Spotify · Apple Music 에서 노래를 튼다. 설정 › 재생 앱에서 앱마다 켜고 끌 수 있다.

**언어 팩**(번역)은 언어를 고르면 앱이 이 페이지에서 자동으로 받는다. **업데이트**: 앱이 하루 한 번 확인해 새 버전이 나오면 알림을 띄운다. 눌러서 받은 파일을 열면 기존 앱 위에 설치되고 설정은 그대로 남는다.

### 필요한 권한
| 권한 | 이유 |
|---|---|
| 다른 앱 위에 표시 | 음악 앱 위에 가사 창을 띄운다 |
| 알림 접근 | YouTube Music · Spotify · Apple Music 의 재생 정보(제목·가수·재생 위치)만 읽는다. 다른 알림은 읽지도 저장하지도 보내지도 않는다 |
| 알림 | 빨리·늦게·신고·끄기 버튼이 있는 조용한 알림 1개, 업데이트 안내 |
| 인터넷 | 내장 DB 에 없는 곡의 가사(LRCLIB), 언어 팩·업데이트(GitHub), 사용 기록(켠 경우에만) |

### 개인정보
사용 기록 공유는 **기본 꺼짐**이다. 켜면 무엇을 보내는지, 어떻게 지우는지는 [개인정보처리방침](https://backhong3.github.io/ryrimate/privacy.html#ko)에 있다. 앱 안에서도 첫 실행 안내 · 설정 › 앱 정보 · 신고 창에서 열 수 있다.

### 알려진 한계
- 안드로이드 전용. YouTube Music · Spotify · Apple Music 에서 동작한다. Spotify · Apple Music 지원은 v121 에 새로 넣었다. Spotify 는 실제 폰에서 무료 계정으로 확인했다(가사 창·싱크·일시정지·곡 넘김). Apple Music 은 유료 구독이 필요해 실제 앱으로는 아직 확인하지 못했다 — 안 되는 점은 신고해 주기 바란다. Spotify 광고는 건너뛴다.
- 번역 팩은 영어 · 일본어 · 중국어(간체)가 있다(일본어 · 중국어는 v125 부터). 아직 모든 곡을 담지 않았고, 번역이 없는 곡은 원문과 발음만 보인다. 기계 번역이라 어색한 줄이 있을 수 있다. 늘어나는 대로 여기에 새로 올린다.
- 번역은 기계 번역 뒤 자동 검사를 거친 것이라 어색한 줄이 있을 수 있다. 신고해 주면 고친다.
- 내장 DB(약 3,200곡)에 없는 곡은 LRCLIB 에서 찾으며, 번역이 없거나 가사를 못 찾을 수 있다.
- 블루투스 출력에서는 가사가 조금 빠르거나 늦을 수 있다. 두 번 탭해 맞추면 그 기기에 기억된다.
- Google Play 에는 없다. YouTube · Google · Spotify · Apple 과 관계없는 개인 제작 앱이다.

### 문의
bcodeh3@gmail.com · [GitHub Issues](https://github.com/Backhong3/ryrimate/issues)(공개 게시판이므로 개인정보는 적지 않는다).

---

## 日本語

Ryrimate は、YouTube Music・Spotify・Apple Music で曲を再生すると、画面上の小さなウィンドウに同期歌詞を表示します。原文、あなたの文字で書いた読み方、あなたの言語への翻訳の3行です。

**Ryrimate = Read Your Lyrics + mate** — 曲を流しながら別のことをしている間、そばで歌詞を読ませてくれる仲間。

### 主な機能
- **表示言語** — 日本語・English・한국어・简体中文。アプリの文言・読み方・翻訳が選んだ言語に合わせて変わります。
- **歌詞3行** — 原文・読み方(カタカナ / ローマ字 / ハングル)・翻訳。
- **自分の言語の曲** — 選んだ言語と同じ言語の曲は原文だけを表示し、次の行をプレビューします。読み方・翻訳に同じ文を繰り返しません。1曲の中に混ざった別の言語の行は行ごとに処理します。
- **アルバムアートの色** — 歌詞の色をアルバムアートから選びます。文字サイズ・フォント・透明度も調整できます。
- **再生バー** — すべてのタブの一番下にジャケット・曲名・再生ボタンを表示します。タップするか上に引くと、大きなジャケットと歌詞、再生ボタンのある全画面が開きます。再生していないときは、最後に聴いた曲が残ります。スタイルタブの上部には歌詞プレビューが固定され、変えた文字設定をすぐ確認できます。フローティング画面もジャケット表示に切り替えられます。ホーム画面のウィジェットにもジャケット表示がありますが、歌詞は出ません。
- **同期の補正** — 新しい行が始まる瞬間に歌詞をダブルタップするか(フローティング画面・全画面とも)、通知の「早く」「遅く」で0.1秒ずつずらします。補正は曲ごと・出力機器ごとに記憶されます。
- **報告** — 通知の「報告」から、何が違うか(同期・歌詞・読み方・翻訳・曲がない など)を選び、メモを付けられます。

### インストール
1. スマートフォンで **[Ryrimate.apk](https://github.com/Backhong3/ryrimate/releases/latest/download/Ryrimate.apk)** をダウンロードします。必要なファイルはこれだけです。
2. ダウンロードしたファイルを開きます。Android に聞かれたら、ブラウザ(またはファイルアプリ)に **不明なアプリのインストール** を許可します。
3. Ryrimate を開きます。初回ガイドが言語・権限・利用データの共有(任意)・使い方を順に案内します。
4. YouTube Music・Spotify・Apple Music で曲を再生します。設定 › 再生アプリでアプリごとにオン・オフできます。

**言語パック**(翻訳)は、言語を選ぶとアプリがこのページから自動でダウンロードします。**アップデート**: アプリが1日1回確認し、新しいバージョンがあると通知します。タップしてダウンロードしたファイルを開くと上書きインストールされ、設定はそのまま残ります。

### 必要な権限
| 権限 | 理由 |
|---|---|
| 他のアプリの上に表示 | 音楽アプリの上に歌詞ウィンドウを表示します |
| 通知へのアクセス | YouTube Music・Spotify・Apple Music の再生情報(曲名・アーティスト・再生位置)だけを読み取ります。ほかの通知は読み取り・保存・送信しません |
| 通知 | 「早く・遅く・報告・オフ」ボタン付きの静かな通知1件と、アップデートのお知らせ |
| インターネット | 内蔵データベースにない曲の歌詞(LRCLIB)、言語パック・アップデート(GitHub)、利用データ(オンにした場合のみ) |

### プライバシー
利用データの共有は **初期設定でオフ** です。オンにしたときに送る内容と削除方法は [プライバシーポリシー](https://backhong3.github.io/ryrimate/privacy.html#ja) にあります。アプリ内でも初回ガイド・設定 › アプリ情報・報告画面から開けます。

### 既知の制限
- Android 専用です。YouTube Music・Spotify・Apple Music で動作します。Spotify・Apple Music への対応は v121 で追加しました。Spotify は実機の無料アカウントで確認済みです(歌詞ウィンドウ・タイミング・一時停止・曲送り)。Apple Music は有料サブスクリプションが必要なため、実際のアプリではまだ確認していません。うまく動かない場合は報告してください。Spotify の広告はスキップします。
- 翻訳パックは英語・日本語・中国語(簡体字)があります(日本語・中国語は v125 から)。まだすべての曲を含んでおらず、翻訳のない曲は原文と読み方だけが表示されます。機械翻訳のため不自然な行があるかもしれません。増えしだいここで公開します。
- 翻訳は機械翻訳のあと自動チェックを通したもので、不自然な行があるかもしれません。報告していただければ直します。
- 内蔵データベース(約3,200曲)にない曲は LRCLIB で検索するため、翻訳がない、または歌詞が見つからないことがあります。
- Bluetooth 出力では歌詞が少し早い・遅いことがあります。ダブルタップして合わせると、その機器に記憶されます。
- Google Play では配布していません。YouTube・Google・Spotify・Apple とは関係のない個人制作アプリです。

### お問い合わせ
bcodeh3@gmail.com · [GitHub Issues](https://github.com/Backhong3/ryrimate/issues)(公開の掲示板のため、個人情報は書かないでください)。

---

## 简体中文

在 YouTube Music、Spotify 或 Apple Music 中播放歌曲时，Ryrimate 会在屏幕上方的小窗口中显示同步歌词：原文、用你熟悉的文字写出的发音，以及翻译成你的语言的译文。

**Ryrimate = Read Your Lyrics + mate** — 边听歌边做别的事时，在一旁陪你读歌词的伙伴。

### 主要功能
- **显示语言** — 简体中文 · English · 한국어 · 日本語。应用文字、发音和翻译都跟随所选语言。
- **每句三行** — 原文 · 发音（罗马音 / 韩文 / 片假名）· 翻译。
- **母语歌曲** — 与所选语言相同的歌曲只显示原文，并预览下一句，不会在发音和翻译栏重复同样的文字。同一首歌里混入的其他语言歌词逐句处理。
- **专辑封面配色** — 歌词颜色取自专辑封面。可调整字号、字体和透明度。
- **播放栏** — 每个标签页底部都有封面、歌名和播放按钮。点一下或向上拖动即可打开带大封面、歌词和播放按钮的全屏界面。没有播放时会保留上次听的歌曲。样式页顶部固定显示歌词预览，修改文字设置后可立即看到效果。悬浮窗也可以切换为专辑封面样式。桌面小组件也有封面样式，但不显示歌词。
- **同步校准** — 在新一句开始的瞬间双击歌词（悬浮窗和全屏界面均可），或用通知里的「提前」「推迟」每次调整 0.1 秒。校准值按歌曲、按输出设备分别记住。
- **反馈** — 通过通知里的「反馈」选择问题类型（不同步、歌词、发音、翻译、没有这首歌等）并附上备注。

### 安装
1. 在手机上下载 **[Ryrimate.apk](https://github.com/Backhong3/ryrimate/releases/latest/download/Ryrimate.apk)**。只需要这一个文件。
2. 打开下载的文件。Android 询问时，为浏览器（或文件应用）允许 **安装未知应用**。
3. 打开 Ryrimate。首次使用引导会依次说明语言、权限、使用记录共享（可选）和使用方法。
4. 在 YouTube Music、Spotify 或 Apple Music 中播放歌曲。可在 设置 › 播放应用 中分别开关各应用。

**语言包**（翻译）会在你选择语言后由应用从本页面自动下载。**更新**：应用每天检查一次，有新版本时发出通知。点击下载后打开文件即可覆盖安装，设置会保留。

### 所需权限
| 权限 | 原因 |
|---|---|
| 显示在其他应用上层 | 在音乐应用上方显示歌词窗口 |
| 通知使用权 | 只读取 YouTube Music、Spotify、Apple Music 的播放信息（歌名、歌手、播放位置）。不读取、保存或发送其他通知 |
| 通知 | 一条带「提前・推迟・反馈・关闭」按钮的静音通知，以及更新提示 |
| 网络 | 内置数据库中没有的歌曲歌词（LRCLIB）、语言包与更新（GitHub）、使用记录（仅在开启时） |

### 隐私
使用记录共享 **默认关闭**。开启后发送哪些内容、如何删除，请见 [隐私政策](https://backhong3.github.io/ryrimate/privacy.html#zh)。在应用内也可从首次使用引导、设置 › 关于应用、反馈页面打开。

### 已知限制
- 仅支持 Android。适用于 YouTube Music、Spotify、Apple Music。Spotify 与 Apple Music 支持为 v121 新增。Spotify 已在真机上用免费账号确认（歌词窗口、同步、暂停、切歌）。Apple Music 需要付费订阅，尚未在真实应用中确认——如有问题请反馈。Spotify 广告会被跳过。
- 翻译包提供英语、日语和简体中文（日语和中文从 v125 开始）。尚未覆盖所有歌曲，没有翻译的歌曲只显示原文和发音。翻译由机器完成，可能有不自然的句子。会随着增加在这里发布。
- 翻译由机器翻译生成并经过自动检查，部分句子可能不够自然。欢迎反馈。
- 内置数据库（约 3,200 首）中没有的歌曲会在 LRCLIB 查找，可能没有翻译，或找不到歌词。
- 使用蓝牙输出时，歌词可能略早或略晚。双击校准后，该设备会记住。
- 未在 Google Play 上架。本应用为个人制作，与 YouTube・Google・Spotify・Apple 无关。

### 联系方式
bcodeh3@gmail.com · [GitHub Issues](https://github.com/Backhong3/ryrimate/issues)（公开平台，请勿填写个人信息）。

### Policies and contact
[Privacy Policy](https://backhong3.github.io/ryrimate/privacy.html) · [Terms of Use](https://backhong3.github.io/ryrimate/terms.html) · [Contact](https://backhong3.github.io/ryrimate/contact.html) · [For AI glasses makers](https://backhong3.github.io/ryrimate/ai-glasses.html). Partners and businesses: ryrimate.app@gmail.com
