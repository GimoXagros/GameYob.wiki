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

### [v0.5.16](https://github.com/GimoXagros/GameYob/releases/tag/v0.5.16) · DS / DSi

[Standard ZIP](https://github.com/GimoXagros/GameYob/releases/download/v0.5.16/gameyob-v0.5.16.zip) · [Custom ZIP](https://github.com/GimoXagros/GameYob/releases/download/v0.5.16/gameyob-custom-v0.5.16.zip) · [Release notes / 변경 내역](https://github.com/GimoXagros/GameYob/blob/master/docs/releases/v0.5.16.md)

- **Startup:** after changing Detect GBA, reset the game. The reporter confirmed Korean Pokémon Silver boots on a test build. See Debug → ROM Info for the active mode and BIOS detection.
- **Saves:** if a save cannot open, press A to retry or B to choose a ROM. Keep the card inserted on write failure. Return to P1 for state files and Suspend; Local Link uses separate `.sav` and `.sa2` files.
- **Printer:** enable **Settings → GB Printer** before starting the game. Check the ROM folder for the newest numbered BMP, even if its name starts with eight hexadecimal characters. Reprint old blank pages. Narikiri Dungeon character prints combine the picture and caption at 75–125% density.
- **Validation:** saves/RTC, Local Link and changed print density were reported working on test builds. Two-device NiFi and mode-specific retests are tracked in [TODO](https://github.com/GimoXagros/GameYob/blob/master/TODO.md).

**한국어** · 세이브를 열지 못하면 A로 재시도하거나 B로 ROM 선택 화면으로 돌아가세요. 기록 오류가 나도 SD 카드를 빼지 마세요. 로컬 링크에서는 1P로 전환해야 상태 저장·불러오기·삭제와 일시중단을 사용할 수 있습니다.

**설정 → GB 프린터**를 켜고 인쇄한 뒤 ROM 폴더에서 가장 최근 BMP를 확인하세요. 한글 파일은 앞에 영문과 숫자 8자리가 붙을 수 있습니다. 나리키리 던전은 농도 75~125%에서 그림과 이름을 160×144 한 장으로 저장합니다. 기존 백지는 다시 인쇄하세요.

**日本語** · セーブを開けないときはAで再試行、BでROM選択に戻ります。書き込みエラー時はSDカードを抜かないでください。ローカルリンクのステート操作とサスペンドは1P専用です。

**設定 → GBプリンター**をオンにし、ROMフォルダーで最新の連番BMPを確認してください。ファイル名が8桁の英数字で始まる場合があります。なりきりダンジョンでは濃度75～125%でキャラクターと名前を160×144のBMP 1枚に保存します。以前の白紙は再印刷してください。

### Updates and support / 업데이트 및 지원 / 更新とサポート

- [Release history](https://github.com/GimoXagros/GameYob/releases) · [Tags](https://github.com/GimoXagros/GameYob/tags) · [Changelog](https://github.com/GimoXagros/GameYob/blob/master/CHANGELOG) · [Build and test](https://github.com/GimoXagros/GameYob/blob/master/BUILDING.md) · [Credits](https://github.com/GimoXagros/GameYob/blob/master/CONTRIBUTORS.md)
- [Report a problem](https://github.com/GimoXagros/GameYob/issues/new): include the revision, device, launcher, settings, steps and ROM SHA-256. Do not attach ROMs, BIOS files or saves.
