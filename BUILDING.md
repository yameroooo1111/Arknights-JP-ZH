# 明日方舟日服 PC 漢化 v2.2.0 建置說明

遊戲安裝方式見 [README.zh-TW.md](README.zh-TW.md)。以下步驟供維護者在 Windows x64 使用。正式版對應日服 PC 38.7.62、資料 53.0.0 和 Unity 2021.3.39f1。採用 BepInEx be.793，翻譯由專案外掛在本機完成。

## 準備同一版的檔案

從 [v2.2.0 Release](https://github.com/yameroooo1111/Arknights-JP-ZH/releases/tag/v2.2.0) 取得兩個 ZIP 和 SHA256SUMS.txt。核對兩個 ZIP 雜湊，將原始碼包單獨解壓。Windows 玩家包保留 ZIP 格式。原始碼包附詞庫、設定、外掛原始碼和內嵌資源，省略 EXE、DLL 與框架二進位檔。先在解壓後的原始碼根目錄執行以下 PowerShell 指令。路徑請按實際位置調整。

```powershell
$player = '..\Arknights-JP-ZH-v2.2.0-win-x64.zip'
$game = 'C:\YostarGames\Arknights_JP'
$prior = '..\previous\Arknights-JP-ZH\runtime\jp-zh-offline-final'
$audit = 'tools/audit/v2.2.0'
Get-FileHash -Algorithm SHA256 -LiteralPath $player
python -B tools/prepare_release_runtime.py --from-package $player
python -B "$audit/release/verify_packages.py" $player '..\Arknights-JP-ZH-v2.2.0-source.zip'
```

補齊工具會按原始碼清單逐檔驗證同版玩家包。v2.2.0 沿用已驗收的 RichTextFix 2.1.14 與 DisplayCoverage 1.1.4，外掛保留驗收時的 JPZH-TEST2 診斷標記。實際版本以清單、DLL 雜湊及啟動器標示為準。

## 重建與測試

使用 CPython 3.12 x64（含 Tcl/Tk 8.6）、.NET、Roslyn 及同一日服版本的本機參照。將 $game 指向已生成 BepInEx/interop 的目錄，需有 BepInEx/core 和 dotnet。$prior 指向已解壓的 2.1.13 玩家包 runtime。若找不到編譯器，請在 rebuild_plugins.py 命令末尾加 --csc 並指定 csc.exe 完整路徑。執行下列命令前，先確認來源樹已補齊。任何命令失敗時應先處理原因。

```powershell
python -m pip install -r requirements-dev.txt
python -B tools/rebuild_plugins.py --game $game --output work/plugins --test
python -B -m unittest discover -s tests -p 'test_*.py'
python -B tools/build_refined.py
python -B tools/verify_release_lifecycle.py --previous-runtime $prior --report work/lifecycle.json
```

比較 work/plugins 的兩個 DLL 與 tools/runtime 的 SHA-256。上面流程保留玩家包實際外掛。若要測試自行編譯的新版，使用獨立工作副本，透過 `python -B tools/prepare_release_runtime.py --from-package $player --plugins work/plugins` 放入新 DLL。若內容不同，應另開內測並更新清單和稽核紀錄。勿將曾改動的組件標為原已驗收版本。

## 打包

本版驗收基準和重播記錄見 [正式版稽核](tools/audit/v2.2.0/README.md)。公開打包指令只接受狀態為 passed_in_game 的正式清單。請使用全新輸出目錄。

```powershell
python -B tools/package_refined.py work/dist
```

產出 Windows 玩家包、原始碼包與 SHA256SUMS.txt。重新建置啟動器的工具鏈與時間可能改變雜湊。原發行包的 verify_packages.py 會檢查已記錄的正式版雜湊，只適用於該次發行的檔案。

## 維護資料

更新資料另需 requirements.txt 及 flatc。使用 tools/refresh_display_data.py 的獨立輸出核對生效的日服資料與國服對照。請保留累積翻譯和人工校訂。安裝器只讀取原始 metadata，在本機建立相容副本。遊戲本體、metadata、interop、個人設定、日誌與備份均不納入發行包。
