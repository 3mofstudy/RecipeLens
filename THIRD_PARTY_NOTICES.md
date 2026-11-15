# 第三方軟體聲明 Third-Party Notices

食影筆記（RecipeLens）本身的原始碼依 [MIT 授權](LICENSE) 釋出。
安裝程式另外內附下列第三方軟體，它們各自依原作者的授權條款散布，不受 RecipeLens 的 MIT 授權約束。

RecipeLens's own source code is released under the [MIT License](LICENSE).
The installer also bundles the third-party software listed below. Each component is distributed under its own license and is not covered by RecipeLens's MIT License.

---

## 隨附的外部工具 Bundled tools

這些工具放在安裝資料夾的 `tools\` 內，由 RecipeLens 以獨立程式呼叫。
These tools are placed in the `tools\` folder of the installation and are run by RecipeLens as separate programs.

### FFmpeg（ffmpeg.exe、ffprobe.exe）

- 用途 Purpose：擷取影片截圖、轉換音訊 / extracting screenshots and audio
- 來源 Source：[BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds)（win64 gpl build）
- 授權 License：GNU General Public License（GPL）。完整條款見安裝資料夾 `tools\ffmpeg\LICENSE.txt`。
  Full text: `tools\ffmpeg\LICENSE.txt` in the installation folder.
- 原始碼 Source code：<https://ffmpeg.org/download.html>、<https://github.com/BtbN/FFmpeg-Builds>
- 官方網站 Website：<https://ffmpeg.org/>

FFmpeg 是 FFmpeg 專案的商標。本程式未修改 FFmpeg，只以獨立執行檔的方式呼叫。
FFmpeg is a trademark of the FFmpeg project. RecipeLens does not modify FFmpeg and only runs it as a separate executable.

### yt-dlp（yt-dlp.exe）

- 用途 Purpose：下載影片、字幕與資訊欄 / downloading videos, subtitles and descriptions
- 授權 License：[The Unlicense](https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE)
- 官方網站 Website：<https://github.com/yt-dlp/yt-dlp>

yt-dlp 的 Windows 執行檔內含 Python 與其他第三方套件，它們依各自的授權散布，詳見 yt-dlp 專案說明。
The yt-dlp Windows executable bundles Python and other third-party packages under their own licenses; see the yt-dlp project for details.

### Deno（deno.exe）

- 用途 Purpose：供 yt-dlp 執行網站所需的 JavaScript / lets yt-dlp run JavaScript required by some sites
- 授權 License：[MIT License](https://github.com/denoland/deno/blob/main/LICENSE.md)
- 官方網站 Website：<https://deno.com/>

---

## 內含的函式庫 Bundled libraries

以下清單由 `pip-licenses` 從 RecipeLens 的執行環境產生（2026 年 11 月 15 日），不含只在打包時使用的工具。
Python 執行環境本身依 [PSF License 2.0](https://docs.python.org/3/license.html) 散布。

The list below was generated with `pip-licenses` from RecipeLens's runtime environment (November 15, 2026) and excludes build-only tools.
The Python runtime itself is distributed under the [PSF License 2.0](https://docs.python.org/3/license.html).

| 元件 Component | 版本 Version | 用途 Purpose | 授權 License | 網址 URL |
|---|---|---|---|---|
| anyio | 4.16.0 | 間接相依 / dependency | MIT | <https://anyio.readthedocs.io/en/stable/versionhistory.html> |
| av | 18.1.0 | 讀取音訊 / audio decoding | BSD-3-Clause | <https://pyav.basswood.io> |
| brotli | 1.2.1 | 壓縮 / compression | MIT | <https://github.com/google/brotli> |
| certifi | 2026.10.23 | 間接相依 / dependency | Mozilla Public License 2.0 (MPL 2.0) | <https://github.com/certifi/python-certifi> |
| cffi | 2.1.1 | 間接相依 / dependency | MIT-0 | <https://cffi.readthedocs.io/en/latest/whatsnew.html> |
| charset-normalizer | 3.5.2 | 間接相依 / dependency | MIT | <https://github.com/jawah/charset_normalizer/blob/master/CHANGELOG.md> |
| click | 8.5.1 | 間接相依 / dependency | BSD-3-Clause | <https://github.com/pallets/click/> |
| colorama | 0.4.6 | 間接相依 / dependency | BSD License | <https://github.com/tartley/colorama> |
| cryptography | 50.0.2 | 間接相依 / dependency | Apache-2.0 OR BSD-3-Clause | <https://github.com/pyca/cryptography> |
| ctranslate2 | 4.8.5 | 模型推論 / inference | MIT | <https://opennmt.net> |
| faster-whisper | 1.2.1 | 語音辨識 / speech recognition | MIT License | <https://github.com/SYSTRAN/faster-whisper> |
| filelock | 4.2.9 | 檔案鎖定 / file locking | MIT | <https://github.com/tox-dev/filelock> |
| flatbuffers | 25.12.19 | 間接相依 / dependency | Apache Software License | <https://google.github.io/flatbuffers/> |
| fsspec | 2026.9.0 | 間接相依 / dependency | BSD-3-Clause | <https://github.com/fsspec/filesystem_spec> |
| google-api-core | 2.44.0 | Google API | Apache Software License | <https://github.com/googleapis/google-cloud-python/tree/main/packages/google-api-core> |
| google-api-python-client | 2.201.0 | Google 雲端硬碟 / Drive | Apache Software License | <https://github.com/googleapis/google-api-python-client/> |
| google-auth | 2.62.1 | Google 登入 / sign-in | Apache Software License | <https://github.com/googleapis/google-cloud-python/tree/main/packages/google-auth> |
| google-auth-httplib2 | 0.4.4 | Google API | Apache Software License | <https://github.com/googleapis/google-cloud-python/tree/main/packages/google-auth-httplib2> |
| google-auth-oauthlib | 1.5.0 | Google 登入 / sign-in | Apache Software License | <https://github.com/googleapis/google-cloud-python/tree/main/packages/google-auth-oauthlib> |
| googleapis-common-protos | 1.76.0 | Google API | Apache-2.0 | <https://github.com/googleapis/google-cloud-python/tree/main/packages/googleapis-common-protos> |
| h11 | 0.16.0 | 間接相依 / dependency | MIT License | <https://github.com/python-hyper/h11> |
| hf-xet | 1.8.0 | 下載語音模型 / model download | Apache-2.0 | <https://github.com/huggingface/xet-core> |
| httpcore2 | 2.16.0 | 間接相依 / dependency | BSD-3-Clause | <https://github.com/pydantic/httpx2> |
| httplib2 | 0.32.1 | HTTP | MIT License | <https://github.com/httplib2/httplib2> |
| httpx2 | 2.16.0 | 間接相依 / dependency | BSD-3-Clause | <https://github.com/pydantic/httpx2> |
| huggingface_hub | 2.4.0 | 下載語音模型 / model download | Apache Software License | <https://github.com/huggingface/huggingface_hub> |
| idna | 3.20 | 間接相依 / dependency | BSD-3-Clause | <https://github.com/kjd/idna> |
| lxml | 6.1.3 | XML（python-docx） | BSD-3-Clause | <https://lxml.de/> |
| markdown-it-py | 4.2.0 | Markdown 解析 | MIT License | <https://github.com/executablebooks/markdown-it-py> |
| mdurl | 0.1.2 | Markdown 解析 | MIT License | <https://github.com/executablebooks/mdurl> |
| mutagen | 1.48.1 | yt-dlp 中繼資料 / metadata | GPL-2.0-or-later | <https://mutagen.readthedocs.io> |
| numpy | 2.5.4 | 數值運算 / numerics | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | <https://numpy.org> |
| oauthlib | 4.0.1 | OAuth | BSD-3-Clause | <https://github.com/oauthlib/oauthlib> |
| onnxruntime | 1.31.1 | 語音偵測 / VAD | MIT License | <https://onnxruntime.ai> |
| opentelemetry-api | 1.45.2 | 間接相依 / dependency | Apache-2.0 | <https://github.com/open-telemetry/opentelemetry-python/tree/main/opentelemetry-api> |
| packaging | 26.3 | 間接相依 / dependency | Apache-2.0 OR BSD-2-Clause | <https://github.com/pypa/packaging> |
| pillow | 13.0.0 | 影像處理 / images | MIT-CMU | <https://python-pillow.org> |
| proto-plus | 1.29.0 | Google API | Apache Software License | <https://github.com/googleapis/google-cloud-python/tree/main/packages/proto-plus> |
| protobuf | 7.36.2 | Google API | 3-Clause BSD License | <https://developers.google.com/protocol-buffers/> |
| pyasn1 | 0.6.5 | 間接相依 / dependency | BSD-2-Clause | <https://github.com/pyasn1/pyasn1> |
| pyasn1_modules | 0.4.2 | 間接相依 / dependency | BSD License | <https://github.com/pyasn1/pyasn1-modules> |
| pycparser | 3.12 | 間接相依 / dependency | BSD-3-Clause | <https://github.com/eliben/pycparser> |
| pycryptodomex | 3.24.2 | yt-dlp 加解密 | BSD License; Public Domain | <https://www.pycryptodome.org> |
| pyparsing | 3.3.3 | 間接相依 / dependency | MIT | <https://github.com/pyparsing/pyparsing/> |
| PySide6 | 6.12.0 | 視窗介面 / UI | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | <https://pyside.org> |
| PySide6_Addons | 6.12.0 | 視窗介面 / UI | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | <https://pyside.org> |
| PySide6_Essentials | 6.12.0 | 視窗介面 / UI | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | <https://pyside.org> |
| PySide6_Pdf | 6.12.0.140 | Qt 附加模組 / Qt add-on | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | <https://pyside.org> |
| PySide6_WebEngine | 6.12.0.140 | Qt 附加模組 / Qt add-on | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | <https://pyside.org> |
| python-docx | 1.2.0 | Word 匯出 | MIT License | <https://github.com/python-openxml/python-docx> |
| PyYAML | 6.0.3 | 間接相依 / dependency | MIT License | <https://pyyaml.org/> |
| reportlab | 5.1.0 | PDF 匯出 | BSD License | <https://www.reportlab.com/> |
| requests | 2.34.2 | 間接相依 / dependency | Apache Software License | <https://github.com/psf/requests> |
| requests-oauthlib | 2.0.0 | OAuth | BSD License | <https://github.com/requests/requests-oauthlib> |
| shiboken6 | 6.12.0 | PySide6 繫結 / bindings | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | <https://pyside.org> |
| tokenizers | 0.23.3 | 文字切分 / tokenization | Apache Software License | <https://github.com/huggingface/tokenizers> |
| tqdm | 4.70.1 | 間接相依 / dependency | MPL-2.0 AND MIT | <https://tqdm.github.io> |
| truststore | 0.10.5 | 間接相依 / dependency | MIT | <https://github.com/sethmlarson/truststore> |
| typing_extensions | 4.16.0 | 間接相依 / dependency | PSF-2.0 | <https://github.com/python/typing_extensions> |
| uritemplate | 4.2.0 | Google API | BSD 3-Clause OR Apache-2.0 | <https://uritemplate.readthedocs.org> |
| urllib3 | 2.8.0 | 間接相依 / dependency | MIT | <https://github.com/urllib3/urllib3/blob/main/CHANGES.rst> |
| websockets | 17.4 | yt-dlp 連線 | BSD-3-Clause | <https://github.com/python-websockets/websockets> |
| yt-dlp | 2026.10.26 | 下載影片資訊 / video info | Unlicense | <https://github.com/yt-dlp/yt-dlp> |
| yt-dlp-ejs | 0.8.0 | yt-dlp JavaScript 元件 | Unlicense AND MIT AND ISC | <https://github.com/yt-dlp/ejs> |

### 關於 MPL 2.0 About MPL 2.0

certifi 與 tqdm 含 Mozilla Public License 2.0 授權的檔案，RecipeLens 未修改它們，原始碼可從上表網址取得。
certifi and tqdm contain files under the Mozilla Public License 2.0. RecipeLens does not modify them; their source code is available at the URLs above.

### 關於 Qt（LGPL v3）About Qt (LGPL v3)

RecipeLens 以動態連結方式使用未修改的 Qt 與 PySide6 函式庫，這些 DLL 位於安裝資料夾的 `_internal\` 內，你可以自行替換成相容版本。
Qt 與 PySide6 的原始碼可從 <https://download.qt.io/> 及 <https://code.qt.io/> 取得。LGPL v3 全文：<https://www.gnu.org/licenses/lgpl-3.0.html>。

RecipeLens uses unmodified Qt and PySide6 libraries through dynamic linking. The DLLs are in the `_internal\` folder of the installation and can be replaced with compatible versions.
Source code for Qt and PySide6 is available at <https://download.qt.io/> and <https://code.qt.io/>. Full LGPL v3 text: <https://www.gnu.org/licenses/lgpl-3.0.html>.

---

## 打包工具 Build tools

- **PyInstaller**（含 altgraph、pefile、pywin32-ctypes、pyinstaller-hooks-contrib）：GPL 2.0 with Bootloader Exception。例外條款允許以 PyInstaller 打包的程式採用任何授權散布。<https://pyinstaller.org/>
- **Inno Setup**：Inno Setup License。<https://jrsoftware.org/isinfo.php>

---

如果發現遺漏或錯誤，請寫信到 contact@3mofstudy.app 或在 GitHub 回報，我們會盡快更正。
If you find anything missing or incorrect, please email contact@3mofstudy.app or open an issue on GitHub.
