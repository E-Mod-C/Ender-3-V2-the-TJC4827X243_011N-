# Ender 3 V2 TJC screen → general-purpose UART display
 
Turn the 4.3″ screen from an Ender 3 V2 (the **TJC** variant) into a UART display that any microcontroller (a blank ESP32, an Arduino, a Pi Pico…) can drive with plain text commands: switch pages, draw text, shapes and images straight onto the glass.
 
This guide covers:
 
- what the screen is and how to wire it
- the **Chinese-only USART HMI editor**: where to get it, how to read it, how to build a project
- flashing your own firmware (`.tft`) onto the screen
- the UART protocol, with generic ESP32 examples (page switching + direct drawing)
- an English quick reference of the command set, system variables and return codes
- pitfalls we hit along the way
 
It deliberately contains **no project-specific microcontroller code**. Any MCU with a spare UART works the same way.
 
> **Unofficial.** Not affiliated with TJC (Shenzhen Taojingchi Electronics) or Creality. The command reference below is an English summary of TJC's official Chinese documentation. Everything here was tested on one **TJC4827X243_011N** screen with **USART HMI editor v1.67**; menu names can differ slightly between editor versions.
 
## Contents
 
1. [The screen](#1-the-screen)
2. [What you need](#2-what-you-need)
3. [Wiring](#3-wiring)
4. [The HMI editor (Chinese)](#4-the-hmi-editor-chinese)
5. [Creating the project](#5-creating-the-project)
6. [Flashing the screen](#6-flashing-the-screen)
7. [Driving the screen from a microcontroller](#7-driving-the-screen-from-a-microcontroller)
8. [Command reference](#8-command-reference)
9. [System variables](#9-system-variables)
10. [Return codes](#10-return-codes)
11. [Troubleshooting and gotchas](#11-troubleshooting-and-gotchas)
12. [Resources and credits](#12-resources-and-credits)
 
Suggested repo layout:
 
```
README.md
docs/uart-hmi-command-set-zh.pdf   # TJC's official command set (see section 12 about redistribution)
images/                            # your photos and screenshots
```
 
---
 
## 1. The screen
 
| | |
|---|---|
| Model (ours) | `TJC4827X243_011N` |
| Size / resolution | 4.3″, 480 × 272 (landscape). Can be run portrait, 272 × 480 |
| Flash / RAM / clock | 8 MB / 512 KB (524288 B) / 200 MHz (as shown in the editor's status bar) |
| Touch | None. In TJC's model naming the last letter is the touch type: `N` = none, `R` = resistive, `C` = capacitive |
| Interface | UART, default 9600 baud, 8N1 |
| Logic level | 3.3 V TTL (worked directly with an ESP32; check the datasheet for your exact model) |
| Power | 5 V |
 
**Identify your screen first.** Ender 3 V2 printers shipped with screens from more than one vendor. This guide is only for the TJC ones, whose model string starts with `TJC`. Other vendors need a different editor and toolchain.
 
**What it does out of the box:** it runs Creality's screen firmware, which expects to talk to the printer's mainboard. Once you flash your own `.tft` (section 6) it becomes a blank canvas that only does what your microcontroller tells it to. If you want a way back, try to keep a copy of the original `.tft` before flashing. We have not tested restoring it.
 
## 2. What you need
 
**Hardware**
 
- the Ender 3 V2 TJC screen
- a stable 5 V supply for the screen (see the power warning in section 3)
- a microcontroller with a free UART and 3.3 V logic (we used an ESP32)
- a microSD card formatted as **FAT32** (used to flash the screen)
- jumper wires
 
**Software**
 
- **USART HMI editor**: Windows only, Chinese UI (section 4)
- an image editor (for backgrounds)
- your usual microcontroller toolchain (Arduino IDE, PlatformIO, …)
- possibly a **China-region VPN** to download the editor (section 4.2)
 
## 3. Wiring
 
| Screen | Microcontroller |
|---|---|
| TX | RX of a free UART |
| RX | TX of that UART |
| GND | GND (common ground is required) |
| 5 V | **separate 5 V supply** (share its GND with the MCU) |
 
ESP32 example: UART2 with `GPIO16 = RX` and `GPIO17 = TX`, 9600 baud.
 
<!-- TODO: add a photo of the screen's connector with the pin labels, and your wiring photo. -->
 
> **Power warning.** If the screen blinks, disconnects and reconnects about once a second, it is not getting enough current. We saw exactly this when powering it from a computer USB port that could not supply the current; a proper supply fixed it. Do not assume a flaky UART or a bad `.tft` before checking power.
 
**The lower part of the board (encoder + buzzer).** The Ender's screen board has a lower section with a rotary encoder and a buzzer, exposed on pins labelled `A`, `B`, `ENT` (the push button), `+` and `-`. You can leave it attached and use it as an input knob. We eventually cut ours off to replace it with a custom PCB with a better encoder and loudspeaker.
 
## 4. The HMI editor (Chinese)
 
TJC screens are programmed with TJC's own **USART HMI** editor.
 
### 4.1 Where to get it
 
- Company site: <https://www.tjc1688.com>
- Official documentation center (资料中心): <http://wiki.tjc1688.com>. Look in its download/software area for the editor installer.
 
> **TODO (author):** paste the exact download link you used for v1.67 here.
 
### 4.2 The China VPN problem
 
In our experience, downloading the editor from Europe gave **corrupted files**. Routing the download through a **China-region VPN** fixed it. If your archive or installer is corrupt, truncated, or will not open, try again through a VPN with a Chinese exit. Check that using a VPN is allowed on your network and in your country.
 
### 4.3 There is no English version
 
- The English **Nextion Editor** cannot open TJC projects. TJC's `.hmi` files need the Chinese USART HMI editor (see the note in the [HASwitchPlate repo](https://github.com/aderusha/HASwitchPlate/tree/master/Nextion_HMI)).
- A community [English patch](https://github.com/hagronnestad/tjc-usart-hmi-english-patch) exists, but it is marked obsolete and only works on one specific build of editor 0.55, so it will not help with v1.67.
- Use the cheat sheet below, or point a phone translation app's camera at the screen.
 
### 4.4 UI cheat sheet (Chinese → English)
 
**Menu bar**
 
| Chinese | English |
|---|---|
| 文件 | File |
| 工具 | Tools |
| 设置 | Settings |
| 帮助 | Help |
| 关于 | About |
 
**Toolbar**
 
| Chinese | English |
|---|---|
| 打开 / 新建 / 保存 | Open / New / Save |
| 编译 | Compile |
| 调试 | Debug (built-in simulator) |
| 下载 | Download (flash over serial) |
| 复制 / 剪切 / 粘贴 | Copy / Cut / Paste |
| 锁定 / 解锁 | Lock / Unlock (a control's position) |
| 删除 / 撤销 / 恢复 | Delete / Undo / Redo |
| 设备 | Device (settings) |
 
**Tools menu**
 
| Chinese | English |
|---|---|
| 字库制作 | Font maker (generates `.zi` fonts) |
| 动画制作 (GmovMaker) | Animation maker |
| 视频/音频转换 (VideoBox) | Video / audio converter |
| 图片转换 (PictureBox) | Picture converter |
 
**Panels and tabs**
 
| Chinese | English |
|---|---|
| 工具箱 | Toolbox (controls) |
| 页面 | Pages |
| 属性 | Properties |
| 事件 | Events |
| 输出 | Output (compile messages) |
| 界面 | Design canvas tab |
| 图片 / 字库 / 动画 / 视频 / 音频 | Pictures / Fonts / Animations / Video / Audio (tabs at the bottom-left) |
 
**Events**
 
| Chinese | English |
|---|---|
| 前初始化事件 | Pre-initialize event (runs before the controls are drawn) |
| 后初始化事件 | Post-initialize event |
| 按下事件 / 弹起事件 | Touch press / release event |
| 页面离开事件 | Page-leave event |
| 发送键值 | "Send key value" checkbox (sends touch events over UART) |
 
**Properties**
 
| Chinese | English |
|---|---|
| 私有 / 全局 (`vscope`) | Private / Global (global is required to access a control from another page) |
| 立即加载 (`effect`) | Load immediately |
| 单色 (`sta`) | Solid colour |
| `bco` | Background colour |
 
**Toolbox controls**
 
文本 Text · 滚动文本 Scrolling text · 数字 Number · 虚拟浮点数 Virtual float · 按钮 Button · 进度条 Progress bar · 图片 Picture · 切图 Crop picture · 触摸热区 Touch hotspot · 触摸捕捉 Touch capture · 指针 Pointer · 曲线/波形 Waveform · 滑块 Slider · 定时器 Timer · 变量 Variable · 双态按钮 Dual-state button · 复选框 Checkbox · 单选框 Radio button
 
**Font maker window**
 
| Chinese | English |
|---|---|
| 字库制作工具 | Font maker tool |
| 字高 | Font height |
| 编码 | Encoding |
| 字体 | Font |
| 字体抗锯齿 | Anti-aliasing |
| 字体加粗 | Bold |
| 预览区 | Preview |
| 范围 / 所有字符 | Range / all characters |
| 字库名称 | Font name |
| 生成字库 | Generate font |
 
<!-- TODO: add a screenshot of the editor with English labels overlaid. -->
 
## 5. Creating the project
 
1. **New project** (toolbar 新建). Choose the device model matching your screen (`TJC4827X243_011`). The status bar at the bottom then shows the model, size (`4.3 (480X272)`), flash, RAM and clock. Keep the default text encoding (`gbk`) unless you know you need something else. Save the `.HMI` file.
2. **Orientation (optional).** To use the screen in portrait, set the display direction in the device settings (the 设备 item / 设置 menu; label wording varies by version) so the page becomes 272 × 480. Then design everything, including background pictures, at the rotated size. If you ever load external JPGs at run time, they must be pre-rotated to match.
3. **Page 0.** Every project has `page0`, and the screen boots into it. For a screen that a microcontroller draws on, leave page 0 **empty** with a solid colour background (page properties: `sta` = solid colour, `bco` = 0 for black). All UI is then drawn at run time with GUI commands (section 7).
4. **Add at least one font. This is mandatory.** The `xstr` text command draws garbage (we saw a stray coloured rectangle) if the font ID does not exist.
   1. *Tools → 字库制作* (Font maker).
   2. Set **font height** (we used 24), **encoding** `gbk`, pick a Windows **font**, leave **range** on all characters, give it a **name**, click **生成字库** (Generate). This writes a `.zi` file.
   3. In the bottom-left panel open the **字库** (Fonts) tab, click **+**, and select the `.zi`. It appears as `ID:0` and is addressed as font `0` in commands.
   4. With a proportional font at height 24 we measured roughly 12 px per character. Measure yours before computing text widths.
5. **Add pictures (optional).** Bottom-left **图片** (Pictures) tab → **+** → pick a JPG. The thumbnail shows its ID and size (for example `ID:3 (272X480 …) jpg`). Use that ID in `pic`, `picq` and `xstr`. For a full-screen background the image must be exactly the page size.
6. **Compile** (toolbar 编译) and check the **输出** (Output) panel for errors.
 
## 6. Flashing the screen
 
### 6.1 SD card (what we used)
 
1. Compile, then export or locate the generated **`.tft`** file. In the File menu look for the "open build folder" or "output production file" style entries; the exact label varies by editor version.
2. Format a microSD card as **FAT32** and copy the `.tft` to its root. Keep just that one `.tft` on the card to avoid ambiguity.
3. With the screen **unpowered**, insert the card into the screen's SD slot.
4. Power the screen on. It detects the card and flashes itself automatically (it sends byte `0x89` on UART when the SD update starts).
5. When it finishes, remove the card and power-cycle the screen. It now boots into your page 0. The screen sends `0x88` on UART once start-up succeeds.
 
If the screen still shows the old Ender UI, it never flashed: re-check the FAT32 format, the file extension, and that the card was inserted before power-on.
 
### 6.2 Over serial (not tested by us)
 
The editor's 下载 (Download) button can flash over UART with a USB-to-TTL adapter. TJC documents the protocol (a `connect` handshake followed by `whmi-wri filesize,baud,res0` and raw 4096-byte packets), so you can also script it. We used the SD method because it needs no adapter.
 
## 7. Driving the screen from a microcontroller
 
### 7.1 Protocol basics
 
- Every command is an **ASCII string** followed by **three bytes `0xFF 0xFF 0xFF`** (raw bytes, not the text "FF").
- Command names are **lower case**; colour names such as `RED` are upper case.
- Replies from the screen also end with `FF FF FF`.
- Default **9600 baud, 8N1**.
- Commands that fail return an error byte (section 10). Success is silent by default.
 
### 7.2 Minimal ESP32 example (Arduino core)
 
```cpp
#include <Arduino.h>
 
constexpr int      HMI_RX   = 16;    // MCU pin that receives from the screen's TX
constexpr int      HMI_TX   = 17;    // MCU pin that sends to the screen's RX
constexpr uint32_t HMI_BAUD = 9600;
 
// Send one command, then the mandatory 3-byte terminator.
void hmiSend(const String &cmd) {
  Serial2.print(cmd);
  Serial2.write(0xFF);
  Serial2.write(0xFF);
  Serial2.write(0xFF);
}
 
void setup() {
  Serial.begin(115200);
  Serial2.begin(HMI_BAUD, SERIAL_8N1, HMI_RX, HMI_TX);
  delay(2000);                       // let the screen finish booting first
 
  hmiSend("bkcmd=3");                // debug aid: report success AND failure of every command
  hmiSend("page 0");                 // switch to page 0
  hmiSend("cls BLACK");              // clear to black
  hmiSend("fill 0,0,480,40,1659");   // filled bar (RGB565 decimal colour)
  // font 0 must exist in your project; text is left-aligned, vertically centred, solid background
  hmiSend("xstr 10,8,460,24,0,WHITE,1659,0,1,1,\"Hello from a blank ESP32\"");
}
 
void loop() {
  // Replies end with FF FF FF; dump raw bytes while you are learning the protocol.
  while (Serial2.available()) Serial.printf("%02X ", Serial2.read());
}
```
 
Adjust the coordinates if you run portrait (272 × 480).
 
### 7.3 Switching pages
 
| Command | Effect |
|---|---|
| `page 0` or `page main` | Switch to a page by ID or name. Code written after a `page` command in the same event is ignored |
| `dp=1` | Same as `page 1` (`dp` is the current page ID; readable and writable) |
| `sendme` | The screen replies `66 <pageID> FF FF FF` with the current page ID |
 
Add as many pages as you like in the editor. Each page can be empty (draw on it from the MCU) or contain editor controls.
 
### 7.4 Drawing directly to the screen (GUI commands)
 
| Command | Parameters | What it does |
|---|---|---|
| `cls` | `color` | Clear the screen to a solid colour |
| `fill` | `x,y,w,h,color` | Filled rectangle |
| `draw` | `x,y,x2,y2,color` | Hollow rectangle (corner to corner) |
| `line` | `x,y,x2,y2,color` | Line |
| `cir` | `x,y,r,color` | Hollow circle |
| `cirs` | `x,y,r,color` | Filled circle |
| `pic` | `x,y,picid` | Draw a library picture at a position |
| `picq` | `x,y,w,h,picid` | Copy a rectangle of a **full-screen** picture to the **same coordinates** on screen |
| `xpic` | `x,y,w,h,x0,y0,picid` | Copy a rectangle from picture position `(x0,y0)` to screen position `(x,y)` |
| `xstr` | `x,y,w,h,fontid,pointcolor,backcolor,xcenter,ycenter,sta,string` | Draw text in a box |
 
**Colours** are RGB565 numbers written in decimal, or one of these names:
 
| Name | Decimal | | Name | Decimal |
|---|---|---|---|---|
| `BLACK` | 0 | | `GREEN` | 2016 |
| `WHITE` | 65535 | | `YELLOW` | 65504 |
| `RED` | 63488 | | `GRAY` | 33840 |
| `BLUE` | 31 | | `BROWN` | 48192 |
 
**`xstr` details**
 
- `xcenter`: 0 left, 1 centre, 2 right. `ycenter`: 0 top, 1 middle, 2 bottom.
- `sta` (background mode): `0` crop from a picture, `1` solid colour, `2` picture, `3` no background. For modes 0 and 2, `backcolor` is a picture ID instead of a colour.
- Text that runs past `w` wraps to the next line; anything past `h` is dropped.
- Put the string in double quotes. Avoid `"` inside it, or escape it according to the PDF.
- Use ASCII, or send non-ASCII text in the project's encoding (GBK by default) and generate the font with those glyphs.
 
**Transparent text over a wallpaper.** To show a background image behind text, restore the region from the full-screen picture, then draw the text with `sta=3`:
 
```text
picq 0,100,264,32,3            ← restore wallpaper (picture ID 3) in this row
xstr 4,104,256,24,0,WHITE,0,0,1,3,"transparent text"
```
 
In our tests `sta=2` drew the picture starting from its top-left corner inside every text box instead of the matching part of the picture, which gave a banded, repeated look. `picq` followed by `sta=3` gave the correct result.
 
**Drawn pixels are not remembered.** GUI drawing paints pixels and nothing else. A page refresh (for example `page 0`) repaints the page, so redraw afterwards. To change one list row, repaint just that row: restore its background (or fill), then draw the text.
 
### 7.5 Using editor controls instead (alternative)
 
If you add controls such as Text (`t0`), Number (`n0`) or Progress bar (`j0`) in the editor, the MCU can set their attributes with plain assignments (each followed by `FF FF FF`):
 
```text
t0.txt="hello"        ← the txt attribute is a string: constants need double quotes
n0.val=123            ← every other attribute is numeric: no quotes
dim=80                ← system variable (backlight 0–100)
main.t0.txt="x"       ← another page's control: that control's vscope must be Global
```
 
Rules from the PDF: only `txt` is a string attribute; string and numeric types cannot be assigned to each other directly (use `covx`); arithmetic is evaluated strictly left to right with no operator precedence or brackets; `if`, `while` and `for` only work in editor event code, not over UART.
 
### 7.6 Reading data back
 
- `get t0.txt` returns `70 <text bytes> FF FF FF`. A numeric attribute (`get n0.val`) returns `71 <4 bytes little-endian> FF FF FF`.
- `prints t0.txt,0` sends the raw value with no header or terminator (`0` = automatic length). `printh 0D 0A` sends constant raw bytes.
- On touch variants, a control with "send key value" ticked sends `65 <page> <id> <event> FF FF FF` (event `01` press, `00` release). With `sendxy=1`, touches send `67 <X hi> <X lo> <Y hi> <Y lo> <event> FF FF FF`. Our `N` screen has no touch, so these never fire.
 
### 7.7 Speed and flicker
 
- At 9600 baud one long `xstr` takes tens of milliseconds just to transmit. A full-screen redraw of many rows is visibly slow and flickers.
- Redraw only what changed (the two rows that changed selection, not the whole list).
- A short pause (5–10 ms) between GUI commands is cheap insurance. Wait about 2 s after power-up before the first command.
- `ref_stop` / `ref_star` do not help here: per TJC's documentation they only defer control refreshes, and GUI drawing is not affected.
- You can raise the baud rate. `baud=115200` changes it immediately (lost at power-off) and `bauds=115200` is the power-on default. After sending it, reopen the MCU's UART at the new rate. **We did not test this.** TJC's variable table lists rates up to 921600, but its error table only lists up to 115200, so stay at or below 115200 unless you test.
 
## 8. Command reference
 
English summary of TJC's official command set. Commands marked are documented as **X3/X5-series only**; they are probably unavailable on this model, so test before relying on them.
 
### Object and system commands
 
| Command | Parameters | Function |
|---|---|---|
| `page` | `pageid` | Switch to a page (ID or name) |
| `ref` | `obj` | Redraw a control |
| `click` | `obj,event` | Fire a control's press (`1`) or release (`0`) event |
| `get` | `att` | Return a value with a header (`0x70` string / `0x71` number) and terminator |
| `prints` | `att,lenth` | Send a value raw (no header or terminator) |
| `printh` | `hex` | Send constant raw hex bytes, space-separated |
| `vis` | `obj,state` | Hide (`0`) / show (`1`) a control; `255` = all controls on the page |
| `tsw` | `obj,state` | Disable (`0`) / enable (`1`) touch; `255` = all |
| `randset` | `minval,maxval` | Set the range for the `rand` variable |
| `add` | `objid,ch,val` | Append a point (0–255) to a waveform (by ID only) |
| `cle` | `objid,ch` | Clear a waveform channel (`255` = all) |
| `addt` | `objid,ch,qyt` | Waveform pass-through of `qyt` bytes |
| `doevents` | – | Let the screen refresh during a long event |
| `sendme` | – | Send the current page ID |
| `covx` | `att1,att2,lenth,format` | Convert number ↔ string (format 0 number, 1 currency, 2 hex) |
| `strlen`, `btlen` | `att0,att1` | String length in characters / in bytes |
| `substr` | `att0,att1,star,lenth` | Substring |
| `spstr` | `src,dec,key,index` | Split a string on a delimiter and take part `index` |
| `touch_j` | – | Touch calibration |
| `ref_stop`, `ref_star` | – | Pause / resume control refresh (GUI drawing unaffected) |
| `com_stop`, `com_star` | – | Pause / resume executing queued serial commands |
| `code_c` | – | Clear the serial command buffer |
| `rest` | – | Reset the screen |
| `wepo`, `repo` | `att,add` | Write / read a value to / from user storage (EEPROM; hardware dependent) |
| `wept`, `rept` | `add,lenth` | Pass-through write / read of user storage |
| `cfgpio` | `id,state,obj` | Configure expansion IO (hardware dependent) |
| `crcrest`, `crcputs`, `crcputh`, `crcputu` | see PDF | Modbus CRC16 helpers (result in `crcval`) |
|  `setlayer`, `move`, `play` | see PDF | Change layer order, animate a control, play audio |
|  `twfile`, `delfile`, `refile`, `findfile`, `rdfile`, `newfile`, `newdir`, `deldir`, `redir`, `finddir` | see PDF | RAM/SD file-system operations |
 
### GUI commands
 
See section 7.4.
 
### Advanced notes
 
- **Command CRC:** instead of the `FF FF FF` terminator you may end a command with `FE FE FE` and put a Modbus CRC16 (2 bytes, little-endian) plus a `01` byte before it. A bad CRC returns `09 FF FF FF`. Needs editor 0.56+.
- **Active parsing mode (`recmod=1`):** the screen stops executing UART commands and stores incoming bytes in a buffer (`usize`, `u[index]`, `ucopy`, `udelete`) for custom protocols. **To a beginner this looks like a dead screen.** The editor's simulator forces it back to normal mode. Over UART the exit sequence is the 24-character string `DRAKJHSUYDGBNCJHGJKSHBDN` (upper case) followed by `FF FF FF`. Do not enable it unless you need it.
 
## 9. System variables
 
Assign with `name=value` (or read with `get`/`prints`). A selection from TJC's list:
 
| Variable | Meaning |
|---|---|
| `dp` | Current page ID (writing switches page) |
| `dim` / `dims` | Backlight 0–100: current / power-on default |
| `baud` / `bauds` | UART rate: current (lost at power-off) / power-on default (saved) |
| `bkcmd` | Command feedback: `0` none, `1` success only, `2` failure only (**default**), `3` both |
| `sendxy` | `1` = send touch coordinates in real time |
| `delay` | Pause for N ms (the screen keeps buffering UART data) |
| `sleep` | `1` sleep, `0` wake. `ussp` / `thsp` = auto-sleep timeouts (UART / touch), `thup` / `usup` = wake on touch / UART, `wup` = page to show after wake |
| `spax`, `spay` | Extra letter / line spacing for `xstr` (default 0) |
| `thc`, `thdra` | Pen colour and on/off for touch drawing |
| `rand` | Random number (set the range with `randset`) |
| `tch0`–`tch3` | Live touch X/Y and last-press X/Y (read-only) |
| `addr` | Device address (see PDF before using multi-drop) |
| `crcval` | CRC result (read-only) |
| `rtc0`–`rtc6` | Real-time clock (hardware dependent) |
| `pio0`–`pio7`, `pwm4`–`pwm7`, `pwmf` | Expansion IO / PWM (hardware dependent) |
| `volume`, `audio0`, `audio1`, `eql`/`eqm`/`eqh`, `eq0`–`eq9` | Audio (hardware dependent) |
| `recmod` | `0` normal, `1` active parsing (see warning above) |
 
## 10. Return codes
 
The screen answers with a code byte followed by `FF FF FF`. By default (`bkcmd=2`) only failures are reported; set `bkcmd=3` while debugging.
 
| Byte | Meaning |
|---|---|
| `00` | Invalid command |
| `01` | Command succeeded |
| `02` | Invalid control ID / name |
| `03` | Invalid page ID / name |
| `04` | Invalid picture ID |
| `05` | Invalid font ID |
| `06` | File operation failed |
| `09` | CRC check failed |
| `11` | Invalid baud rate |
| `12` | Invalid waveform ID or channel |
| `1A` | Invalid variable name |
| `1B` | Invalid variable operation (for example a string assigned to a number) |
| `1C` | Assignment failed |
| `1D` | EEPROM operation failed |
| `1E` | Wrong number of parameters |
| `1F` | IO operation failed |
| `20` | Escape character used wrongly |
| `23` | Variable name too long (max 29 characters) |
| `24` | Serial buffer overflow |
 
Unsolicited messages (not affected by `bkcmd`):
 
| Byte(s) | Meaning |
|---|---|
| `65 page id event` | Touch event on a control (touch variants) |
| `66 page` | Current page ID (reply to `sendme`) |
| `67 xH xL yH yL event` | Touch coordinates (`sendxy=1`) |
| `68 …` | Touch while asleep |
| `70 …` / `71 …` | String / number returned by `get` |
| `86` / `87` | Auto-sleep entered / auto-wake |
| `88` | Screen finished start-up |
| `89` | SD-card update started |
| `FD` / `FE` | Pass-through finished / ready |
 
## 11. Troubleshooting and gotchas
 
| Symptom | Likely cause and fix |
|---|---|
| Still shows the Ender UI after "flashing" | Card not FAT32, wrong file, or inserted after power-on. Redo section 6.1 |
| Screen blinks and reconnects about once a second | Power supply too weak (computer USB port). Use a proper 5 V supply |
| Garbage or a coloured rectangle where text should be | The font ID does not exist in the project. Add a font (section 5, step 4) and reflash |
| Commands do nothing | Missing `FF FF FF`, wrong baud, TX/RX swapped, or no common ground. Send `bkcmd=3` and print the replies |
| Stray drawing right after power-up | Commands sent before the screen finished booting. Wait about 2 s |
| Text cut off on the right | The box `w` is too small, or the characters are wider than you assumed. Measure the font |
| Wallpaper looks banded or repeated behind text | You used `xstr` `sta=2`. Use `picq` + `sta=3` (section 7.4) |
| Slow redraws and visible flicker | Redraw only changed regions; consider a higher baud rate (section 7.7) |
| Screen ignores every command | `recmod=1` is active. Use the exit sequence in section 8 |
| Editor download is corrupt | Retry through a China-region VPN (section 4.2) |
| Can't read the editor | Use the cheat sheet in section 4.4 |
 
## 12. Resources and credits
 
- TJC (Shenzhen Taojingchi Electronics): <https://www.tjc1688.com>
- TJC documentation center: <http://wiki.tjc1688.com>
- TJC UART command set (Chinese PDF: 串口HMI指令集). It also covers HMI syntax, system variables, return formats, name groups, active parsing mode, the download protocol, CRC and file transfer. If you add the PDF to this repo as `docs/uart-hmi-command-set-zh.pdf`, check TJC's redistribution terms first, or link to the official site instead.
- Community English patch for editor 0.55 (obsolete): <https://github.com/hagronnestad/tjc-usart-hmi-english-patch>
- Nextion/TJC `.zi` font format notes: <https://github.com/hagronnestad/nextion-font-editor>
 
> **TODO (author):** add a license for your own text and photos. The TJC command set and editor remain TJC's.
