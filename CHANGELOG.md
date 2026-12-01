# Cubby 바뀐 점 / Changelog / 変更履歴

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

