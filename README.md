# Cubby

Windows용 게임 런처 Cubby의 배포 전용 저장소입니다. 소스 코드는 올리지 않고 설치 파일과 바뀐 점만 둡니다.
This repository only hosts Cubby installers and release notes for Windows. The source code is not published here.
Windows用ゲームランチャー「Cubby」の配布専用リポジトリです。ソースコードは置かず、インストーラーと変更点だけを公開しています。

- 바뀐 점 / Changelog / 変更履歴: [CHANGELOG.md](CHANGELOG.md)
- 내려받기 / Download / ダウンロード: [Releases](../../releases/latest)

## 한국어

### 설치
1. [최신 릴리스](../../releases/latest)에서 `Cubby_<버전>_x64-setup.exe`를 받아 두 번 누릅니다.
2. "Windows의 PC 보호" 창이 뜨면 "추가 정보" → "실행"을 누릅니다. 설치 파일에 코드 서명이 없어서 뜨는 경고입니다.
3. Windows 10에서 WebView2 설치 창이 뜨면 인터넷에 연결된 채로 끝까지 진행합니다(Windows 11에는 이미 있습니다).

받은 파일이 바뀌지 않았는지는 `SHA256SUMS.txt`의 값과 비교해 확인할 수 있습니다. PowerShell: `Get-FileHash .\Cubby_<버전>_x64-setup.exe -Algorithm SHA256`

### 업데이트
설정 → 업데이트의 "업데이트 확인"을 누르면 이 저장소의 최신 릴리스를 확인합니다. 설치하기 전에 앱에 들어 있는 공개 키로 서명을 확인하고, 서명이 맞지 않으면 설치하지 않습니다.

### 개인 정보
Cubby는 게임 목록이나 기록을 어디에도 보내지 않습니다. 인터넷은 사용자가 고른 경우에만 씁니다: 업데이트 확인을 누를 때(GitHub), "외부 정보 받기"를 켜고 사이트 정보를 받을 때(작품 번호·검색어를 DLsite·Steam·VNDB로 보냄).

### 라이선스
Cubby에 들어 있는 남이 만든 소프트웨어의 라이선스는 각 릴리스와 설치 폴더의 `THIRD_PARTY_NOTICES.txt`에 있습니다.

## English

### Install
1. Download `Cubby_<version>_x64-setup.exe` from the [latest release](../../releases/latest) and run it.
2. If "Windows protected your PC" appears, click "More info" → "Run anyway". The installer is not code-signed, which causes this warning.
3. On Windows 10, if a WebView2 installer appears, let it finish while connected to the internet (Windows 11 already has it).

To check the download was not altered, compare it with `SHA256SUMS.txt`. PowerShell: `Get-FileHash .\Cubby_<version>_x64-setup.exe -Algorithm SHA256`

### Updates
Press "Check for updates" in Settings → Update to look up the latest release in this repository. Cubby verifies the installer signature with the public key built into the app and refuses to install if it does not match.

The app's interface is in Korean.

### Privacy
Cubby does not send your game list or play records anywhere. It uses the internet only when you choose to: when you press "Check for updates" (GitHub), and when you turn on "external info" and fetch site info (work IDs and search words are sent to DLsite, Steam or VNDB).

### Licenses
Licenses of third-party software included in Cubby are in `THIRD_PARTY_NOTICES.txt` in each release and in the install folder.

## 日本語

### インストール
1. [最新リリース](../../releases/latest)から `Cubby_<バージョン>_x64-setup.exe` をダウンロードして実行します。
2. 「WindowsによってPCが保護されました」と表示されたら「詳細情報」→「実行」を押します。インストーラーにコード署名がないために表示される警告です。
3. Windows 10でWebView2のインストール画面が出たら、インターネットに接続したまま最後まで進めます(Windows 11には最初から入っています)。

ダウンロードしたファイルが改変されていないかは `SHA256SUMS.txt` の値と比べて確認できます。PowerShell: `Get-FileHash .\Cubby_<バージョン>_x64-setup.exe -Algorithm SHA256`

### アップデート
設定 → アップデートの「アップデート確認」を押すと、このリポジトリの最新リリースを確認します。インストール前にアプリに内蔵された公開鍵で署名を確認し、一致しない場合はインストールしません。

アプリの画面は韓国語です。

### プライバシー
Cubbyはゲームの一覧や記録をどこにも送信しません。インターネットを使うのは、ユーザーが選んだときだけです: 「アップデート確認」を押したとき(GitHub)、「外部情報の取得」をオンにして作品情報を取得するとき(作品番号・検索語をDLsite・Steam・VNDBに送信)。

### ライセンス
Cubbyに含まれる第三者のソフトウェアのライセンスは、各リリースとインストール先の `THIRD_PARTY_NOTICES.txt` にあります。
