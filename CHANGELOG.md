# Cubby 바뀐 점 / Changelog / 変更履歴

## 0.1.68 (2026-12-01)

### 한국어

- 게임 카드 우클릭 메뉴를 새로 만들었습니다. 항목은 모두 바로 동작합니다.
- 실행 ▸ 실행(Ctrl+Enter) · 일본어 로캘로 실행(Ctrl+Shift+Enter, 이번만) · 관리자 권한으로 실행
- 폴더 열기(Ctrl+E) · 정보 수정…(F2)
- 정보 찾기 ▸ 사이트 정보 다시 찾기(작품 번호·원래 제목·제목 중 골라 찾기) · 세이브 파일 웹 검색(브라우저로 엶)
- 안전 ▸ 바이러스 검사(Windows 보안으로 게임 폴더만 검사, 아무것도 지우지 않음) · 격리 공간(샌드박스)에서 실행(Windows Pro 이상)
- 내 기록 ▸ 플레이 기록(F4, 모든 기록 지우기 포함) · 코멘트(F6)
- 내보내기 ▸ 정보 파일로 저장(JSON) · 게임 포장하기(게임 폴더 + 정보 + 대표 그림을 zip 하나로)
- 지우기 ▸ 목록에서만 지우기(Del) · 게임 파일 휴지통으로(Shift+Del, 보낼 폴더와 크기를 보이고 제목을 다시 적어 확인. 휴지통에서 되살릴 수 있고, 휴지통보다 큰 폴더는 Windows가 영구 삭제할지 먼저 물음. 사용자 폴더·다운로드 폴더 전체 같은 곳은 보내지 않음)
- 게임마다 코멘트를 여러 개 남기고 하나를 메인으로 정할 수 있습니다. 기존 런처에서 가져오는 코멘트도 이제 코멘트로 들어갑니다.
- 게임 카드에 태그가 보입니다. 태그를 누르면 그 태그가 있는 게임만 보이고, 여러 개를 누르면 모두 가진 게임만 남습니다. 다시 누르거나 위쪽의 "#태그 ×"로 풉니다.
- 정보 수정 창을 새로 짰습니다. 위에 사이트 주소·작품 번호 가져오기, 왼쪽에 그림(미리보기·사이트 그림 고르기), 오른쪽에 정보 칸이 있습니다. 가져온 값은 칸에만 채우고 저장은 따로 합니다.
- 실행 파일(.exe) 하나를 창에 끌어다 놓으면 작품 번호를 찾아 "새 게임으로 추가할까요?"라고 묻고, 사이트 정보로 채운 "새 게임 추가" 창을 띄웁니다. 그림을 골라 바로 등록합니다.
- 게임 추가 화면에 "실행 파일로 추가…"를 더했습니다. 창에 실행 파일을 끌어다 놓는 것과 같은 흐름입니다.
- 사이트 정보 다시 찾기: 작품 번호를 첫 검색어로 두고, 작품 번호가 있는 게임은 찾지 않고 바로 받을 수 있습니다. 지금 제목이 작품 번호 그대로면 제목 칸을 처음부터 체크합니다.
- 폴더 스캔에서 이름 끝이 setup인 설치 파일과 모드 도구 폴더(BepInEx·MelonLoader·XUnity) 안의 실행 파일을 게임 후보로 잡지 않습니다. 엔진을 알 수 없는 후보(런처·도구일 수 있음)는 처음에 체크하지 않습니다.
- 게임 포장 같은 진행 알림이 지난 알림에 여러 줄로 쌓이지 않고 한 줄이 바뀝니다.
- 설정의 태그 관리에 접힘·펼침 화살표를 보입니다.

### English

- Rebuilt the game card right-click menu. Every item works.
- Launch ▸ Launch (Ctrl+Enter) · Launch with Japanese locale (Ctrl+Shift+Enter, this time only) · Run as administrator
- Open folder (Ctrl+E) · Edit info… (F2)
- Find info ▸ Find site info again (search by work ID, original title or title) · Search the web for save files (opens your browser)
- Safety ▸ Virus scan (scans only the game folder with Windows Security; nothing is deleted) · Run in Windows Sandbox (Windows Pro or later)
- My records ▸ Play history (F4, including clearing all records) · Comments (F6)
- Export ▸ Save info file (JSON) · Pack game (game folder + info + cover in one zip)
- Remove ▸ Remove from list only (Del) · Send game files to Recycle Bin (Shift+Del; shows the folder and size and asks you to retype the title; restorable from the Recycle Bin, and Windows asks before permanently deleting a folder too large for it; folders such as your user or Downloads folder are never sent)
- Each game can have multiple comments, with one marked as main. Comments imported from the old launcher now go into comments.
- Tags are shown on game cards. Click a tag to show only games with that tag; clicking several keeps only games that have all of them. Click again or use "#tag ×" at the top to clear.
- Redesigned the info editor: fetch from a site address or work ID at the top, images on the left (preview and site image picker), fields on the right. Fetched values only fill the fields; saving is separate.
- Dropping a single executable (.exe) onto the window finds its work ID, asks "Add as a new game?", and opens an "Add new game" window filled with site info. Pick images and register right away.
- Added "Add from executable…" to the Add Games page. It works the same as dropping an .exe onto the window.
- Find site info again: the work ID is now the first search option, and a game with a work ID can fetch its info directly without searching. If the current title is just the work ID, the title field is checked by default.
- Folder scan no longer lists installers (names ending in "setup") or executables inside mod tool folders (BepInEx, MelonLoader, XUnity) as games. Candidates with an unknown engine (they may be launchers or tools) are not checked by default.
- Progress notices (such as packing) no longer pile up in the notification history; the same notice is updated in place.
- The tag manager in Settings shows a fold/unfold arrow.

### 日本語

- ゲームカードの右クリックメニューを作り直しました。すべての項目がそのまま動作します。
- 起動 ▸ 起動(Ctrl+Enter)・日本語ロケールで起動(Ctrl+Shift+Enter、今回のみ)・管理者として起動
- フォルダーを開く(Ctrl+E)・情報の編集…(F2)
- 情報を探す ▸ 作品情報を探し直す(作品番号・原題・タイトルから選んで検索)・セーブファイルをWeb検索(ブラウザーで開く)
- 安全 ▸ ウイルス検査(Windows セキュリティでゲームフォルダーだけを検査、何も削除しません)・サンドボックスで起動(Windows Pro 以上)
- 自分の記録 ▸ プレイ記録(F4、すべての記録の削除を含む)・コメント(F6)
- エクスポート ▸ 情報ファイルとして保存(JSON)・ゲームをまとめる(ゲームフォルダー+情報+代表画像を1つのzipに)
- 削除 ▸ 一覧からだけ削除(Del)・ゲームファイルをごみ箱へ(Shift+Del、送るフォルダーとサイズを表示し、タイトルを入力し直して確認。ごみ箱から元に戻せます。ごみ箱より大きいフォルダーは Windows が完全に削除するか先に確認します。ユーザーフォルダーやダウンロードフォルダー全体などは送りません)
- ゲームごとにコメントを複数残し、1つをメインにできます。既存ランチャーから取り込むコメントもコメントとして入るようになりました。
- ゲームカードにタグを表示します。タグを押すとそのタグがあるゲームだけを表示し、複数押すとすべてを持つゲームだけが残ります。もう一度押すか、上部の「#タグ ×」で解除します。
- 情報の編集ウィンドウを作り直しました。上に作品アドレス・作品番号からの取得、左に画像(プレビュー・作品画像の選択)、右に情報欄があります。取得した値は欄に入れるだけで、保存は別に行います。
- 実行ファイル(.exe)を1つウィンドウにドラッグ&ドロップすると、作品番号を探して「新しいゲームとして追加しますか?」と確認し、作品情報で埋めた「新しいゲームの追加」ウィンドウを開きます。画像を選んでそのまま登録できます。
- ゲーム追加画面に「実行ファイルから追加…」を追加しました。ウィンドウに .exe をドロップするのと同じ流れです。
- 作品情報を探し直す: 作品番号を最初の検索語にし、作品番号があるゲームは検索せずにそのまま取得できます。今のタイトルが作品番号のままならタイトル欄を最初からチェックします。
- フォルダースキャンで、名前が「setup」で終わるインストーラーや、MOD ツールのフォルダー(BepInEx・MelonLoader・XUnity)内の実行ファイルをゲーム候補にしないようにしました。エンジンが分からない候補(ランチャーやツールの可能性)は最初はチェックしません。
- パッケージ作成などの進行状況の通知が通知履歴に積み重ならず、同じ行が更新されるようにしました。
- 設定のタグ管理に折りたたみの矢印を表示しました。

## 0.1.67 (2026-12-01)

### 한국어

- 게임 카드를 우클릭하면 "설정"과 "삭제"가 나옵니다. "설정"은 게임 설정 창을 열어 정보·실행 수정, 화면 맞추기, 세이브, 치트, 플레이 기록, 등록 삭제를 한곳에서 합니다. "삭제"는 확인한 뒤 목록에서만 지웁니다(게임 파일은 그대로).
- 오른쪽 게임 패널은 실행 단추부터 사이트 정보까지만 보여 줍니다. 패널의 "설정…" 단추로도 게임 설정 창을 엽니다.
- 사이트 정보에서 찾아서 고른 작품은 작품 번호와 주소를 저장해 두고, 다음부터는 찾지 않고 "사이트 정보 받기"로 바로 받습니다. 연결된 작품은 사이트 정보 칸에 보입니다.
- 폴더나 실행 파일을 넣을 때 작품 번호(RJ)를 게임 폴더 이름뿐 아니라 위 폴더 이름, 실행 파일 이름, 게임 폴더 안 파일 이름에서도 찾습니다. "외부 정보 받기"가 켜져 있으면 등록한 뒤 제작사·장르·출시일·평점·대표 그림 같은 빈 칸을 사이트 정보로 저절로 채웁니다.
- 기존 런처에서 가져올 때 대표 그림이 빠지던 게임(Steam·Ren'Py 게임 등)을 줄였습니다. 옮긴 그림 폴더에서 같은 이름을 찾고, 인터넷 주소로 적힌 그림은 "외부 정보 받기"가 켜져 있으면 받고, 그래도 없으면 게임 폴더의 대표 그림을 씁니다. 이미 가져온 게임은 라이브러리 → 정리 → "그림 없는 게임 채우기"로 채울 수 있습니다.
- 게임 추가 화면에서 가져오기·스캔 중에 다른 탭에 다녀와도 진행 상황과 찾은 게임 목록이 남습니다. 같은 가져오기를 두 번 시작하지 않습니다.
- 라이브러리에 새로고침 단추(검색 칸 옆)를 더했습니다. F5로도 목록을 다시 읽습니다.
- 정렬 방식을 기억합니다(껐다 켜도 마지막에 고른 정렬 그대로).
- 설정의 태그 관리를 접었다 펼 수 있습니다(펼친 상태를 기억).

### English

- Right-click a game card for "Settings" and "Delete". "Settings" opens a game settings window for editing info and launch options, display fitting, saves, cheats, play history and removal in one place. "Delete" removes the game from the list after confirmation (game files are kept).
- The game panel on the right now shows only the launch buttons through site info. Its "Settings…" button also opens the game settings window.
- When you search for and pick a work in site info, its work ID and address are saved, so next time "Get site info" fetches it directly without searching. The linked work is shown in the site info section.
- When adding a folder or executable, Cubby now looks for the DLsite work ID (RJ) not only in the game folder name but also in parent folder names, the executable name and file names inside the game folder. With "external info" on, empty fields such as maker, genre, release date, rating and cover are filled from site info automatically after registering.
- Fewer games (such as Steam and Ren'Py games) lose their cover when importing from the old launcher: images are found in moved image folders by name, images saved as web addresses are downloaded when "external info" is on, and otherwise a cover from the game folder is used. Games already imported can be filled via Library → Tidy → "Fill games without images".
- On the Add Games page, the progress and found games now stay when you switch tabs during an import or scan, and the same import cannot be started twice.
- Added a refresh button to the library (next to the search box). F5 also reloads the list.
- The sort order is remembered (it stays the same after restarting).
- The tag manager in Settings can be collapsed and expanded (the state is remembered).

### 日本語

- ゲームカードを右クリックすると「設定」と「削除」が表示されます。「設定」はゲーム設定ウィンドウを開き、情報・起動設定の編集、画面の調整、セーブ、チート、プレイ記録、登録削除をまとめて行えます。「削除」は確認のうえ一覧からだけ削除します(ゲームファイルはそのまま)。
- 右側のゲームパネルには、起動ボタンから作品情報までだけを表示するようにしました。パネルの「設定…」ボタンからもゲーム設定ウィンドウを開けます。
- 作品情報で検索して選んだ作品は作品番号とアドレスを保存し、次回からは検索せずに「作品情報の取得」で直接取得します。紐づいた作品は作品情報の欄に表示されます。
- フォルダーや実行ファイルを追加するとき、作品番号(RJ)をゲームフォルダー名だけでなく、上位フォルダー名、実行ファイル名、ゲームフォルダー内のファイル名からも探します。「外部情報の取得」がオンなら、登録後にサークル・ジャンル・発売日・評価・代表画像などの空欄を作品情報で自動的に埋めます。
- 既存ランチャーからの取り込みで代表画像が抜けるゲーム(Steam・Ren'Pyのゲームなど)を減らしました。移動した画像フォルダーから同じ名前の画像を探し、インターネットのアドレスで記録された画像は「外部情報の取得」がオンなら取得し、それでもなければゲームフォルダーの代表画像を使います。取り込み済みのゲームは、ライブラリ → 整理 →「画像のないゲームを補う」で補えます。
- ゲーム追加画面で取り込み・スキャン中に別のタブへ移っても、進行状況と見つかったゲームの一覧が残るようにしました。同じ取り込みを二重に開始しないようにしました。
- ライブラリに更新ボタン(検索欄の横)を追加しました。F5キーでも一覧を再読み込みします。
- 並び順を記憶するようにしました(再起動しても最後に選んだ並び順のまま)。
- 設定のタグ管理を折りたたんだり広げたりできるようにしました(開いた状態を記憶)。

## 0.1.65 (2026-12-01)

### 한국어

- 첫 공개판입니다. 게임 폴더를 스캔해 RPG Maker MV·MZ, Ren'Py, Unity, WOLF RPG, TyranoScript, GameMaker, Unreal 게임을 한곳에 모아 실행하고 플레이 시간을 기록합니다.
- 진행 상태(하고 싶음·하는 중·클리어·보류), 태그, 세이브 백업, 화면 맞추기(확대 화면 FSR 1.0·Anime4K 포함), DLsite·Steam·VNDB 사이트 정보 받기를 씁니다.
- 이제 GitHub 릴리스에서 업데이트합니다. 설정 → 업데이트의 "업데이트 확인"을 누를 때만 인터넷으로 묻고, 설치 전에 서명을 확인합니다.
- 업데이트 폴더를 따로 고르면 예전처럼 그 폴더에서 받을 수 있습니다.
- 제3자 라이선스 고지(THIRD_PARTY_NOTICES.txt)를 설치 폴더와 릴리스에 함께 둡니다.

### English

- First public release. Cubby scans your game folders and gathers RPG Maker MV/MZ, Ren'Py, Unity, WOLF RPG, TyranoScript, GameMaker and Unreal games in one place, launches them and records play time.
- Includes play status (Want to play / Playing / Cleared / On hold), tags, save backups, display fitting (built-in scaler with FSR 1.0 and Anime4K) and site info from DLsite, Steam and VNDB.
- Updates now come from GitHub Releases. Cubby only contacts the internet when you press "Check for updates" in Settings → Update, and verifies the signature before installing.
- You can still pick an update folder to update from that folder instead.
- Third-party license notices (THIRD_PARTY_NOTICES.txt) are included in the install folder and in each release.

### 日本語

- 最初の公開版です。ゲームフォルダーをスキャンして、RPGツクールMV・MZ、Ren'Py、Unity、WOLF RPG、ティラノスクリプト、GameMaker、Unrealのゲームを一か所にまとめて起動し、プレイ時間を記録します。
- 進行状況(やりたい・プレイ中・クリア・保留)、タグ、セーブのバックアップ、画面の調整(内蔵の拡大表示でFSR 1.0・Anime4Kに対応)、DLsite・Steam・VNDBの作品情報の取得が使えます。
- アップデートはGitHubのリリースから届くようになりました。設定 → アップデートの「アップデート確認」を押したときだけインターネットに接続し、インストール前に署名を確認します。
- アップデート用フォルダーを選べば、これまでどおりそのフォルダーから更新できます。
- サードパーティーのライセンス表記(THIRD_PARTY_NOTICES.txt)をインストール先と各リリースに同梱しています。

