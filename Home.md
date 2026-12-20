## GameYob Custom · DS / DSi

[Download / 다운로드 / ダウンロード](https://github.com/GimoXagros/GameYob/releases/latest) · [English](https://github.com/GimoXagros/GameYob/blob/master/docs/guides/user-guide.en.md) · [한국어](https://github.com/GimoXagros/GameYob/blob/master/docs/guides/user-guide.ko.md) · [日本語](https://github.com/GimoXagros/GameYob/blob/master/docs/guides/user-guide.ja.md)

### Choose a build / 실행 파일 선택 / 実行ファイルの選択

| Launcher mode | Standard ZIP | Custom ZIP |
| --- | --- | --- |
| DS, DS Lite, 3DS in DS mode | `gameyob.nds` | `gameyob-custom.nds` |
| DSi mode (TWL) | `gameyob_dsi.nds` | `gameyob-custom-dsi.nds` |

Choose **one** ZIP. Back up saves, states and settings, extract the archive and copy the appropriate executable to your SD card. The launcher determines the mode. The Custom ZIP changes filenames, not save locations. No ROM, BIOS or native 3DSX is included.

ZIP 하나만 선택하세요. 세이브·상태·설정을 백업한 뒤 압축을 풀고 런처 모드에 맞는 실행 파일을 SD 카드에 복사하세요. 3DS의 DS 모드에서는 첫 줄을 선택하세요. Custom판도 설정과 세이브를 공유할 수 있습니다.

セーブ・ステート・設定をバックアップし、ZIPを1つだけ展開してください。3DSのDSモードでは上段を選びます。Custom版でもセーブや設定は共有される場合があります。

### First launch / 첫 실행 / 初回起動

- Open a .gb or .gbc file. Default controls: **R** menu · **L** fast-forward. Use **Settings → Button Mapping** to change them.
- 한국어 설정: **Settings → Language**에서 한국어를 선택한 후 설정을 저장하세요. 치트 파일은 ROM과 같은 폴더에 같은 이름으로 둡니다. 예: Game.gbc → Game.cht.
- 日本語設定：**Settings → Language** で日本語を選び、設定を保存してください。チートファイルはROMと同じフォルダーに同じベース名で置きます。
- [Custom language files](https://github.com/GimoXagros/GameYob/blob/master/languages/README.md) · [Compatibility and known issues](https://github.com/GimoXagros/GameYob/blob/master/docs/features/emulation-compatibility.md) · [Local wireless link](https://github.com/GimoXagros/GameYob/blob/master/docs/features/wireless-link.md)

### [v0.5.15](https://github.com/GimoXagros/GameYob/releases/tag/v0.5.15) · DS / DSi

[Standard ZIP](https://github.com/GimoXagros/GameYob/releases/download/v0.5.15/gameyob-v0.5.15.zip) · [Custom ZIP](https://github.com/GimoXagros/GameYob/releases/download/v0.5.15/gameyob-custom-v0.5.15.zip) · [Release notes / 변경 내역](https://github.com/GimoXagros/GameYob/blob/master/docs/releases/v0.5.15.md)

- **Startup:** after changing Detect GBA, reset the game. The reporter confirmed Korean Pokémon Silver boots on a test build. See Debug → ROM Info for the active mode and BIOS detection.
- **Saves:** retry a failed write before exiting. Keep the SD card inserted and back up remaining temporary or backup files.
- **Printer:** enable Settings → GB Printer. Reprint old blank pages. In PC core tests, the Japanese and Korean editions of Tales of Phantasia: Narikiri Dungeon produced one 160×144 BMP per tested print. DS/DSi hardware confirmation is pending.

**한국어** · GBA 감지 설정을 바꾼 뒤에는 게임을 리셋하세요. 한국어판 포켓몬스터 은은 제보자가 테스트 빌드에서 정상 부팅을 확인했습니다. 저장 오류가 뜨면 SD 카드를 빼지 말고 다시 시도하세요. 설정에서 GB 프린터를 켜고 기존 백지 인쇄물은 다시 인쇄하세요. 테일즈의 그림과 하단 글자가 BMP 한 장으로 저장되는 것을 PC에서 확인했으며, 실기 확인은 남아 있습니다.

**日本語** · GBA検出を変更したらリセットしてください。韓国語版ポケモン銀の起動はテスト版で報告者が実機確認しました。保存エラー時はSDカードを抜かずに再試行してください。設定でGBプリンターを有効にし、白紙になった画像は再印刷してください。テイルズの画像と下部の文字がBMP 1枚にまとまることをPCで確認しました。実機での印刷は未確認です。

### Updates and support / 업데이트 및 지원 / 更新とサポート

- [Release history](https://github.com/GimoXagros/GameYob/releases) · [Tags](https://github.com/GimoXagros/GameYob/tags) · [Changelog](https://github.com/GimoXagros/GameYob/blob/master/CHANGELOG) · [Build and test](https://github.com/GimoXagros/GameYob/blob/master/BUILDING.md) · [Credits](https://github.com/GimoXagros/GameYob/blob/master/CONTRIBUTORS.md)
- [Report a problem](https://github.com/GimoXagros/GameYob/issues/new): include the revision, device, launcher, settings, steps and ROM SHA-256. Do not attach ROMs, BIOS files or saves.
