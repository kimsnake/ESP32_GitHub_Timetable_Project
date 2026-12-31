# ESP32 GitHub Timetable

ESP32-2432S028 (320×240, landscape) class timetable display. The LCD uses four panels: current time + weekday, class type, time remaining, and start time / class status.

## Files

- `schedule.json`: public timetable; contains **no student details**
- `firmware/ESP32_GitHub_Timetable/ESP32_GitHub_Timetable.ino`: Arduino firmware
- `firmware/ESP32_GitHub_Timetable/secrets.h.example`: Wi-Fi configuration template
- `secrets.h`: local-only Wi-Fi credentials (**never upload or commit**)

## Setup

1. Install the Arduino IDE board platform **esp32 by Espressif Systems** (3.3.11 was used previously).
2. Install **Adafruit GFX Library**, **Adafruit ST7735 and ST7789 Library**, and **ArduinoJson 7**.
3. Copy `secrets.h.example` to `secrets.h` **in the same folder as the .ino**, then enter your **2.4 GHz** Wi-Fi name/password locally.
4. Open `firmware/ESP32_GitHub_Timetable/ESP32_GitHub_Timetable.ino` in Arduino IDE, select **ESP32 Dev Module**, select the COM port, and upload.
5. Open Serial Monitor at **115200 baud**, line ending **Newline**.

The firmware already points to:
`https://raw.githubusercontent.com/kimsnake/ESP32_GitHub_Timetable_Project/main/schedule.json`

### Display states

- Green: no lesson now, more than 10 minutes until next lesson
- Yellow: 10 minutes or less until lesson starts
- Blue: lesson in progress
- Red: 10 minutes or less until lesson ends
- Gray: **시간표 정보 없음** (no verified timetable)

The timetable is downloaded **once on startup**, after Wi-Fi connection and Korea time synchronization. There is **no built-in timetable and no persistent fallback**. If download/validation fails or Wi-Fi is lost after startup, the LCD hides lesson information and requires a restart to retry. The clock can continue to run locally after initial NTP sync; Wi-Fi availability alone does not prove the wider internet is reachable.

### Editing `schedule.json`

The `weekly` object maps weekday keys `sun`, `mon`, `tue`, `wed`, `thu`, `fri`, and `sat` to lessons with `start`, `end`, and `type` (exactly three characters, each an uppercase ASCII letter (`A`–`Z`) or a digit (`0`–`9`), such as `SPP`, `BQP`, `SPE`, `FLL`, `BQE`, `EV3`, `A12`, or `123`). The LCD displays only the three-character code, not the full course name. New three-character codes do not require a firmware update. Times use 24-hour `HH:MM`. Days with no lessons have an empty array.

The optional-by-content, but structurally required, `overrides` object supports per-date replacements. Entries must list **all lessons for that date**, or `[]` for a day off:

```json
"overrides": {
  "2026-12-10": []
}
```

**Firmware compatibility:** flash the flexible three-character-code firmware before adding `FLL` to the live `main/schedule.json`. Older firmware rejects unrecognized class types and will hide the entire timetable. The January 2027 FLL timetable can be staged separately until the device has been updated.

Modify and commit `schedule.json` in GitHub, then **restart ESP32** to fetch the change. The raw GitHub file may be cached briefly. Do not add students' names or personal data.

### Serial test commands

- `STATUS` – Wi-Fi and schedule status
- `SIM 2 15:25` – simulate Tuesday 15:25
- `SIM 4 16:55` – simulate Thursday 16:55
- `SIMDATE 2026-12-04 13:55` – simulate Friday Dec 4, 13:55, applying that date's override
- `SIMDATE 2026-12-04 14:05` – display the extra 14:00–15:20 lesson
- `SIMDATE 2026-12-04 15:15` – test the 10-minute end warning
- `SIMDATE 2026-12-26 09:05` – test the Saturday SPP substitute class
- `SIMDATE 2026-12-26 10:15` – test the end warning for the first SPP class
- `SIMDATE 2027-01-07 12:55` – after the January FLL timetable is activated, check the FLL start warning
- `TEST FLL` / `TEST EV3` / `TEST A12` – preview any valid three-character course code on the LCD. Displays a blue **TEST MODE** screen with a sample 00:40 timer. Works even if Wi-Fi, time sync, or schedule download has failed; it never changes `schedule.json` or the loaded lesson list. Input is normalized to uppercase; invalid codes are rejected. Use `AUTO` to exit preview.
- `COLORS` – LCD color test
- `AUTO` – return to actual Korean time
- `HELP` – command list

### Display options

The verified earlier sketch used `USE_ST7789 1`, `LCD_INVERT_COLORS 0`. Other hardware versions may differ.

The firmware has not been newly compiled/tested on the user's device after adding HTTPS/JSON support; check serial logs for TLS, HTTP or JSON errors.
