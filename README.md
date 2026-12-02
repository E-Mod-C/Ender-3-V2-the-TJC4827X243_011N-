# Repurposing an Ender 3 V2 Screen as a Generic UART Display

*Drive the stock 4.3-inch TJC serial screen from any microcontroller: how to flash it, how the Chinese editor works, and the command set. Unofficial guide, not affiliated with TJC (淘晶驰).*

## 1. What this is

The colour screen on the Ender 3 V2 (the TJC4827X243\_011N variant: 4.3 inch, 480×272) is not a dumb LCD. It is a TJC USART HMI smart serial screen. A small project file (.tft) stored on the screen draws the interface, and anything with a UART controls it by sending short ASCII commands. Flash your own project over the stock Creality one and the screen becomes a standalone display for an ESP32, Arduino, Pi Pico, STM32 and so on.

There are two ways to use it:

- **Designed pages.** Build pages and widgets in the editor. The microcontroller then sends things like `page 1`, `t0.txt="hello"` or `n0.val=42`.
- **Draw it yourself.** Flash one blank page and have the microcontroller draw everything with GUI commands (`fill`, `xstr`, `pic` and so on). This suits dynamic content such as scrolling lists.

The N in \_011N means this variant has no touch layer, so input has to come from the board's encoder or your own buttons.

TJC screens are a different product line from Nextion. Use TJC's own editor for TJC screens, not the Nextion editor.

## 2. What you need

**Hardware**

- An Ender 3 V2 TJC screen board (check the label on the back, see section 3)
- A microcontroller with a UART. An ESP32 (3.3 V logic) was wired straight to the screen here.
- A 5 V supply that can deliver real current (see Troubleshooting)
- A microSD card and reader, for flashing
- Optional: a USB-TTL adapter (CP2102 or FT232) for flashing from the editor instead of an SD card

**Software**

- The USART HMI editor from TJC (Windows, Chinese interface, section 5)
- Your normal microcontroller toolchain, for example the Arduino IDE

## 3. Check which screen you have

Some Ender 3 V2 units shipped with a screen from a different vendor (DWIN, for example). This guide only applies to TJC screens. The model is printed on the back of the board; in this build it was TJC4827X243\_011N. You pick that exact model when you create a project in the editor.

## 4. Wiring

The board's 10-pin connector carries 5V, GND, encoder A, encoder B, beeper, encoder button (ENT), TX and RX, with two pins unused. Pin numbering differs between sources because connector footprints are mirrored, so identify the pins from the board silkscreen and a multimeter rather than trusting a pin number.

| Screen | Microcontroller |
| --- | --- |
| TX | RX |
| RX | TX |
| GND | GND |
| 5V | 5 V supply |

Cross TX and RX. If nothing responds, swap them. Share a common ground between the screen, the microcontroller and the supply.

## 5. Getting the editor

### 5.1 Download

The editor is TJC's USART HMI. Everything official is on TJC's Chinese-language data center (资料中心):

- Download page: http://wiki.tjc1688.com/start/download\_ide.html (click the link labelled 点击此处下载, which means click here to download)
- All versions: http://wiki.tjc1688.com/download/old\_usart\_hmi/history\_download.html
- Data center home: http://wiki.tjc1688.com
- Company site: https://www.tjc1688.com

### 5.2 Versions

This guide was written with v1.67. As of late 2026 the version page lists V1.68.1 as the newest, with V1.67.x and older versions below it. Each version has a normal installer and a portable build (免安装版, no install needed). Use the portable build if the installer throws errors.

### 5.3 You may need a China VPN

Author's note: downloads from outside China (the author is in the UK) came through corrupted. The servers that answered from the UK/EU served broken files, and the installer or archive would not open. Connecting through a VPN server in mainland China and downloading again gave a good file. If your download fails, try that.

Signs of a bad download: an archive that will not extract, an installer that errors immediately, or a file much smaller than the size shown on the page. Use a reputable VPN and follow the rules of the network you are on.

### 5.4 Installing

1. Right-click the downloaded archive and extract it to get an .exe.
2. Run the .exe. If Windows SmartScreen blocks it, click 更多信息 (More info), then 仍要运行 (Run anyway).
3. Click through the installer (Next).

### 5.5 The interface is Chinese only

There is an old unofficial English patch, but it is obsolete and only worked on one specific build of v0.55, so do not expect it to work with current versions. Use the translation tables in section 6, or point a phone translation app at the screen.

## 6. Interface cheat sheet (Chinese to English)

**Menu bar:** 文件 File, 工具 Tools, 设置 Settings, 帮助 Help, 关于 About

**Toolbar:** 打开 Open, 新建 New, 保存 Save, 编译 Compile, 调试 Debug (PC simulator), 下载 Download (flash over serial), 复制 Copy, 剪切 Cut, 粘贴 Paste, 锁定 Lock, 解锁 Unlock, 删除 Delete, 撤销 Undo, 恢复 Redo, 设备 Device (zoom)

**Tools menu:** 字库制作 Font maker, 动画制作 (GmovMaker) animation maker, 视频/音频转换 (VideoBox) video and audio converter, 图片转换 (PictureBox) picture converter

**Panels:** 工具箱 Toolbox, 图片 Pictures, 字库 Fonts, 动画 Animations, 视频 Video, 音频 Audio, 页面 Pages, 属性 Properties, 输出 Output, 事件 Events

**Event tabs:** 前初始化事件 pre-initialize (runs before controls refresh), 后初始化事件 post-initialize, 按下事件 touch press, 弹起事件 touch release, 页面离开事件 page leave. The checkbox 发送键值 means send key value.

**Toolbox widgets:** 文本 Text, 滚动文本 Scrolling text, 数字 Number, 虚拟浮点数 Virtual float, 按钮 Button, 进度条 Progress bar, 图片 Picture, 切图 Cropped picture, 触摸热区 Touch hotspot, 触摸捕捉 Touch capture, 指针 Pointer or gauge, 曲线/波形 Waveform, 滑块 Slider, 定时器 Timer, 变量 Variable, 双态按钮 Dual-state button, 复选框 Checkbox, 单选框 Radio button

**Font maker dialog:** 字高 Font height, 编码 Encoding, 字体抗锯齿 Anti-aliasing, 字体 Font, 字体加粗 Bold, 预览区 Preview, 范围 Range (所有字符 means all characters), 字库名称 Font name, 生成字库 Generate font

**Page properties:** vscope 私有/全局 private or global, effect 立即加载 load immediately, sta 单色 solid colour, bco background colour. The status bar at the bottom shows the encoding, model, size in inches, flash, RAM and frequency.

## 7. Building and flashing a project

1. **New (新建).** Choose a folder and name, then the device model (the one on the back label), the display direction and the encoding (gbk is the default). Choosing a rotated direction gives a portrait project, 272×480 on this screen.
2. **Pictures (图片 tab).** Add images with the + button. A full-screen background must match the screen resolution exactly (JPG works well). Each picture gets an ID in list order, so check the IDs after removing or reordering pictures, because your commands refer to them.
3. **Fonts (字库 tab).** Text commands need at least one font in the project. In the Tools menu open 字库制作, choose a height, a Windows font and a name, click 生成字库, then add the generated .zi file with + in the Fonts tab. The first font is ID 0. Without a font, text commands draw garbage or solid blocks.
4. **Page.** For the draw-it-yourself approach leave page0 empty and set its background to black (or your wallpaper). For designed pages, drop widgets on the pages and give them names.
5. **Compile (编译).**
6. **Get the .tft.** After compiling, open the build or output folder from the File (文件) menu and copy out the .tft file. Menu wording varies a little between editor versions.
7. **Flash with an SD card.** Format the card as FAT32 (format it on Windows; cards formatted under Linux have been reported to fail), copy the .tft into the root of the card, power the screen off, insert the card and power on. The screen detects the card, shows its upgrade screen and loads the project. When it finishes, power off, remove the card and power on again. If you never flash, the screen keeps showing the stock project.
8. **Or flash over serial.** Connect a USB-TTL adapter (TX to RX, RX to TX, GND, 5V), pick the COM port and press 下载. Use a CP2102 or FT232 adapter; CH340 and PL2303 adapters are reported to cause failed downloads.

## 8. Controlling the screen from a microcontroller

### 8.1 Protocol basics

- Plain UART, 8N1. 9600 baud worked out of the box here; other rates are possible (section 10).
- Every command is ASCII text followed by three bytes: `0xFF 0xFF 0xFF`. Without the terminator nothing happens.
- Command names are lowercase and arguments are comma separated. Strings go in double quotes; numbers do not.
- Wait about two seconds after power-up before the first command.
- By default the screen only answers on the UART when something goes wrong (section 8.6).

### 8.2 Minimal ESP32 example

```cpp
// Generic example: ESP32 (Arduino) driving a TJC UART HMI screen
#define SCREEN_RX 16   // ESP32 RX2, wired to the screen TX
#define SCREEN_TX 17   // ESP32 TX2, wired to the screen RX

void tjc(const String &cmd) {
  Serial2.print(cmd);
  Serial2.write(0xFF); Serial2.write(0xFF); Serial2.write(0xFF);
  delay(5);                  // let the screen finish the command
}

void setup() {
  Serial2.begin(9600, SERIAL_8N1, SCREEN_RX, SCREEN_TX);
  delay(2000);               // give the screen time to boot
  tjc("page 0");
  tjc("cls BLACK");
  tjc("fill 0,0,480,40,1659");   // x,y,w,h,colour
  tjc(R"(xstr 10,8,460,24,0,WHITE,1659,0,1,1,"Hello from ESP32")");
}

void loop() {}
```

Coordinates assume the landscape 480×272 layout; adjust them for portrait. The same bytes work from any microcontroller with a UART.

### 8.3 Switching pages

- `page 1` or `page main` jumps to a page by ID or by name.
- Assigning `dp=1` does the same (dp is the current-page system variable).
- `sendme` asks which page is showing. The reply is `0x66`, the page ID, then the terminator.
- With designed pages, each page holds widgets you update (section 8.5). With a single blank page you never switch.

### 8.4 Drawing directly (GUI commands)

| Command | Syntax | Notes |
| --- | --- | --- |
| `cls` | `cls color` | Clear the screen to a colour |
| `pic` | `pic x,y,picid` | Draw a picture from the project at x,y |
| `picq` | `picq x,y,w,h,picid` | Copy a region of a full-screen picture to the same position on screen |
| `xpic` | `xpic x,y,w,h,x0,y0,picid` | Like picq with a separate source position |
| `xstr` | `xstr x,y,w,h,fontid,fg,bg,xalign,yalign,sta,"text"` | Draw text in a box |
| `fill` | `fill x,y,w,h,color` | Filled rectangle |
| `line` | `line x,y,x2,y2,color` | Line |
| `draw` | `draw x,y,x2,y2,color` | Rectangle outline (use fill for a solid one) |
| `cir` | `cir x,y,r,color` | Circle outline |
| `cirs` | `cirs x,y,r,color` | Filled circle |

xstr details:

- xalign is 0 left, 1 centre, 2 right. yalign is 0 top, 1 middle, 2 bottom.
- Text wraps at the box width, and anything past the box height is dropped.
- sta is the background mode: 0 crops from the page background image, 1 is a solid colour (bg is the colour), 2 is a picture (bg is the picture ID), 3 is no background (transparent).

**Wallpaper behind text.** Restore the region with picq (same x, y, w, h as the text area), then draw the text with sta=3. In testing, sta=2 did not line up with the wallpaper. picq expects a full-screen picture because source and destination coordinates are the same.

**Highlighted row.** Fill a coloured rectangle, then draw the text on top with sta=3.

### 8.5 Setting widget values (designed pages)

- Text: `t0.txt="hello"`. Only txt is a string attribute, and strings need quotes.
- Numbers: `n0.val=15` or `j0.val=50`, with no quotes.
- Convert a number to text with covx: `covx h0.val,t0.txt,0,0`.
- Maths runs strictly left to right with no operator precedence: `+ - * / % & | ^ << >>`.
- Another page's widget is reached as `main.t0.txt="x"`, which needs that widget's vscope set to global.
- Access by ID with `b[5].txt="x"` or `p[2].b[4].txt="y"`.
- `vis b0,0` and `vis b0,1` hide and show a widget, `ref t0` redraws it, `click b0,1` fires its press event.
- if, while and for logic only exists in editor events. It cannot be sent over serial.

### 8.6 Reading things back

- `get t0.txt` returns `0x70`, the string, then the terminator. Numeric attributes return `0x71`, four bytes (little-endian), then the terminator.
- `prints t0.txt,0` sends the raw value without markers. `printh 0A 0B` sends raw bytes.
- By default (`bkcmd=2`) the screen reports only failures. Use `bkcmd=3` to report successes too.

Status bytes (each followed by `0xFF 0xFF 0xFF`):

- `0x00` invalid instruction, `0x01` success, `0x02` invalid component ID or name, `0x03` invalid page ID or name, `0x04` invalid picture ID, `0x05` invalid font ID, `0x06` file operation failed
- `0x1A` invalid variable name, `0x1B` invalid variable operation, `0x1C` assignment failed, `0x1E` wrong number of parameters, `0x20` escape character misuse, `0x23` variable name too long (29 characters maximum), `0x24` serial buffer overflow
- Events: `0x65` touch event, `0x66` page ID, `0x67` touch coordinates, `0x86` and `0x87` auto sleep and wake, `0x88` powered up, `0x89` SD upgrade started

### 8.7 Colours

Colour arguments are decimal RGB565 values or names: RED 63488, GREEN 2016, BLUE 31, YELLOW 65504, GRAY 33840, BROWN 48192, BLACK 0, WHITE 65535. To convert: colour = ((R>>3)<<11) | ((G>>2)<<5) | (B>>3).

### 8.8 Pacing and speed

Commands execute one after another and GUI drawing shows immediately. ref\_stop and ref\_star pause widget refresh only, not GUI drawing. Draw only what changed instead of clearing and redrawing everything. Leave a few milliseconds between commands (more after cls and pic) so the buffer does not overflow. At 9600 baud a long command takes tens of milliseconds just to transmit, so a higher baud rate (section 10) makes redraws faster.

## 9. Command reference (condensed)

| Command | Purpose |
| --- | --- |
| `page` | Switch page |
| `ref` | Redraw a widget |
| `click` | Fire a press (1) or release (0) event |
| `get`, `prints`, `printh` | Read a value, send raw data, send raw hex bytes |
| `vis` | Hide or show a widget (255 means every widget on the page) |
| `tsw` | Enable or disable touch on a widget |
| `add`, `addt`, `cle` | Waveform data: add, bulk transfer, clear |
| `covx`, `strlen`, `btlen`, `substr`, `spstr` | Type conversion and string helpers |
| `sendme` | Report the current page ID |
| `doevents` | Let the screen refresh during long loops |
| `randset` | Set the range for the `rand` variable |
| `touch_j` | Touch calibration |
| `ref_stop`, `ref_star` | Pause and resume widget refresh |
| `com_stop`, `com_star` | Pause and resume command execution |
| `code_c` | Clear unexecuted commands from the buffer |
| `rest` | Reset the screen |
| `wepo`, `repo`, `wept`, `rept` | User EEPROM read and write (models that have it) |
| `cfgpio` | Extension IO (models that have it) |
| `crcrest`, `crcputs`, `crcputh`, `crcputu` | CRC calculation helpers |
| `setlayer`, `move`, `play`, `twfile`, `delfile`, `refile`, `findfile`, `rdfile`, `newfile`, `newdir`, `deldir`, `redir`, `finddir` | Marked X3/X5 only in the vendor document (layers, animated move, audio, file system). Test before relying on them on other models. |

System variables you can read and assign:

| Variable | Meaning |
| --- | --- |
| `dp` | Current page ID (assign to switch page) |
| `dim`, `dims` | Backlight 0 to 100, now and at power-up |
| `baud`, `bauds` | Baud rate now (lost at power-off) and saved default |
| `sleep` | 1 enters sleep, 0 wakes |
| `thsp`, `ussp` | Auto-sleep after this many seconds without touch or serial data (0 is off) |
| `thup`, `usup` | Wake on touch, wake on serial data |
| `wup` | Page shown after waking (255 means the previous page) |
| `bkcmd` | Which command results are reported: 0 none, 1 success, 2 failure (default), 3 both |
| `sendxy` | 1 reports touch coordinates |
| `delay` | Pause the screen for N milliseconds |
| `spax`, `spay` | Extra character spacing for xstr |
| `addr` | Device address (256 to 2815) for several screens on one bus. Commands then start with the 2-byte address, low byte first. |
| `recmod` | 0 normal command parsing, 1 custom protocol (section 10) |

## 10. Advanced notes

- **Baud rate.** `bauds=115200` followed by the terminator stores a new default rate; `baud=115200` changes it only until power-off. Supported rates: 2400, 4800, 9600, 19200, 38400, 57600, 115200, 230400, 256000, 512000, 921600. Switch the microcontroller to the new rate straight afterwards.
- **CRC mode.** A command can end with a 2-byte CRC16 (Modbus, low byte first) and a `0x01` byte, then the terminator `0xFE 0xFE 0xFE` instead of the normal one. Needs editor 0.56 or newer. A failed check returns `0x09`.
- **Custom protocol (recmod=1).** The screen stops executing serial commands and stores incoming bytes in a buffer that your project code reads (`usize`, `u[index]`, `ucopy`, `udelete`). To leave it over serial, send the 24-character string DRAKJHSUYDGBNCJHGJKSHBDN followed by `0xFF 0xFF 0xFF`. Connecting the editor's simulator also forces it out.
- **Official tools.** TJC publishes open-source TFTFileDownload (flash a .tft from your own program) and SerialFileUp (send files to the screen) on the data center.

## 11. Troubleshooting

- **Stock UI still showing.** The .tft was not loaded. Check the card is FAT32, the file is in the root, and you powered on with the card inserted.
- **Screen glitches or keeps resetting.** Check the power. A USB port that could not supply enough current caused exactly this here.
- **Coloured blocks or garbage instead of text.** No font in the project, or the wrong font ID.
- **Text runs off the edge.** At font height 24 a character is about 12 pixels wide. Size text boxes and truncate strings to match.
- **Nothing responds.** Missing terminator, TX and RX not crossed, baud mismatch, or the first command sent too soon after power-up.
- **Wallpaper looks offset behind text.** Use picq plus sta=3 (section 8.4).
- **Error bytes come back.** Look the code up in section 8.6; most are a wrong ID or name.
- **Serial commands stop working.** A project that sets recmod=1 disables them (section 10).

## 12. Using the board's encoder and beeper

The encoder (A, B, ENT) and the beeper are plain lines on the same connector and are not processed by the screen. Wire them to GPIOs and read or drive them from the microcontroller. Mechanical encoders bounce, so plan on debouncing with an RC filter on A and B, software, or both.

## 13. Resources

- TJC data center (editor downloads and documentation): http://wiki.tjc1688.com
- TJC company site: https://www.tjc1688.com
- Vendor instruction set document (串口HMI指令集): on the data center. This guide is a condensed English summary of it.
- Community: the Unofficial Nextion/TJC User Forum, unofficialnextion.com

TJC, USART HMI, Nextion and Creality are trademarks of their respective owners. This guide is an independent write-up of a personal project.
