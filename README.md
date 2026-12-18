# AI Voice Car

A voice-controlled robot car with a built-in chatbot.

- **Phone web app** (`index.html`): listens to your voice, drives the car over Bluetooth Low Energy, chats with Claude and speaks the replies. Works in Chrome on Android or desktop, and in the Bluefy browser on iPhone.
- **ESP32 firmware** (`firmware/`): runs on an ESP32 DevKit V1 with an L298N motor driver. It takes short text commands like `F 2000` and stops by itself on obstacles or if the phone disconnects.

No API key is stored in this repository. Each user enters their own key in the app's Settings, and it is saved only in that phone's browser.

## Repository layout

```
index.html                 the phone app (HTML + JavaScript, no build step)
manifest.webmanifest       lets you "Add to Home screen" like an app
icon.svg                   app icon
vercel.json                Vercel settings (allows Bluetooth + microphone)
.vercelignore              keeps firmware/ and tests/ off the website
firmware/AI_Voice_Car_ESP32/AI_Voice_Car_ESP32.ino   ESP32 sketch (Arduino IDE)
tests/parser_test.js       40 voice-command tests: npm test
```

## 1. Put it on GitHub

1. Create a new repository on GitHub, for example `ai-voice-car` (public or private both work with Vercel).
2. Upload all the files in this folder, keeping the folders as they are. In the browser: **Add file > Upload files**, drag everything in, then **Commit changes**.
   Or from a terminal in this folder:
   ```
   git init
   git add .
   git commit -m "AI Voice Car"
   git branch -M main
   git remote add origin https://github.com/<your-username>/ai-voice-car.git
   git push -u origin main
   ```

## 2. Deploy on Vercel

1. Sign in at [vercel.com](https://vercel.com) with your GitHub account.
2. **Add New > Project**, pick the `ai-voice-car` repository and click **Import**.
3. Leave **Framework Preset** as **Other**, with no build command and the root directory as it is. Click **Deploy**.
4. You get an address like `https://ai-voice-car.vercel.app`. Every push to GitHub redeploys it automatically.

Vercel serves the site over `https://`, which Chrome needs before it allows Bluetooth and the microphone.

## 3. Flash the ESP32

1. Install the Arduino IDE 2. In **File > Preferences > Additional boards manager URLs** add
   `https://espressif.github.io/arduino-esp32/package_esp32_index.json`.
2. In **Boards Manager** install **esp32 by Espressif Systems** (2.x, 3.x or 4.x all work).
3. Open `firmware/AI_Voice_Car_ESP32/AI_Voice_Car_ESP32.ino`, select **ESP32 Dev Module** and your port, and click **Upload**.
4. Open the Serial Monitor at 115200 baud and type `F 1000` to test the motors (wheels off the ground).

Wiring:

| L298N / part | ESP32 |
| --- | --- |
| ENA / IN1 / IN2 (left side) | GPIO 25 / 26 / 27 |
| IN3 / IN4 / ENB (right side) | GPIO 14 / 33 / 32 |
| 5V / GND | VIN / GND |
| HC-SR04 TRIG / ECHO (ECHO through a 1k/2k divider) | GPIO 5 / 18 |
| Buzzer / headlight LEDs | GPIO 23 / 4 |

## 4. Use it

1. Switch the car on, open your Vercel address in Chrome on the phone, tap **Connect** and choose **AI-Car**.
2. Tap the mic and say "go forward", "turn left for 2 seconds", "faster", "dance" or "stop". Hindi works too ("aage chalo", "ruko").
3. For the chatbot, open **Settings**, paste a Claude API key from [platform.claude.com](https://platform.claude.com) and tap **Save**. Then ask anything, or "draw a square".

## Command protocol (phone to car)

| Command | Action |
| --- | --- |
| `F` `B` `L` `R` `FL` `FR` + optional ms | Forward, back, spin left/right, forward arcs. With a time it runs that long; without, until the next command |
| `S` | Stop and clear queued moves |
| `V 0-100` | Speed in percent |
| `H [ms]` | Horn |
| `LED 1` / `LED 0` | Headlights |
| `OBS 1` / `OBS 0` | Obstacle auto-stop on/off |
| `DANCE` | Dance routine |

The car replies with `STAT <move> <speed> <distance>`, `OBSTACLE <cm>` and `DONE`.
