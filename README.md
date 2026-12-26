# Waveshare ESP32-S3-RLCD-4.2 - Voice Assistant Satellite

## Steruj domem głosem i zobacz, kiedy dzieje się coś ważnego

RLCD to satelita głosowy dla Home Assistanta. Zbiera Twoje polecenia, dzięki czemu możesz głosem sterować domem i multimediami, a odpowiedzi odtwarza wyraźnie przez głośnik.

Wbudowane diody pokazują stan rozmowy z asystentem, a także mogą sygnalizować ważne zdarzenia w domu: wykryte zalanie, otwarte okno, niedomknięte drzwi lub sytuację wymagającą uwagi w kuchni. Ich działanie możesz dopasować do swoich czujników i automatyzacji.

Ekran jest funkcjonalnym dodatkiem. Pokazuje wybrane informacje, które możesz zmienić samodzielnie albo z pomocą asystenta AI.

## Control your home by voice and see when something needs attention

RLCD is a voice assistant satellite for Home Assistant. It picks up your commands so you can control your home and media by voice, and plays clear spoken replies through its speaker.

The built-in LEDs show the state of your conversation with the assistant. They can also signal important events at home, such as detected water leaks, an open window, a door left open, or a situation in the kitchen that needs attention. Their behavior can be adapted to your sensors and automations.

The screen is a useful addition. It displays selected information that you can change yourself or with help from an AI assistant.

**Zobacz, jak działa RLCD / See RLCD in action:** [film demonstracyjny / demonstration video (MP4, 85 MB)](https://github.com/hookmt/waveshare-esp32-s3-rlcd-4.2/releases/download/v1.0.0/rlcd_voice_demo.mp4). Plik zostanie pobrany / The file will be downloaded.

[![ESPHome](https://img.shields.io/badge/ESPHome-2026.12.2-blue.svg)](https://esphome.io)
[![Hardware](https://img.shields.io/badge/Board-Waveshare%20ESP32--S3--RLCD--4.2-orange.svg)](https://www.waveshare.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An optimized, production-grade **Voice Assistant Satellite** and desktop information hub for **Home Assistant**, built on the **Waveshare ESP32-S3-RLCD-4.2** development board.

![Waveshare ESP32-S3-RLCD-4.2 Assembled](hardware/10_assembled_hero_front.jpg)



---

## Highlights

* **Reflective Display (ST7305):** Ultra-crisp 400x300 monochrome RLCD display readable in ambient daylight with zero backlight glare.
* **Dual Microphones with Hardware AEC (ES7210):** Superior wake-word listening range and acoustic echo cancellation.
* **4-Pixel Addressable Status Halo (WS2812):** Downward-firing ambient LED bar displaying real-time smart home and voice states.
* **Fail-Safe Area Audio Ducking:** Automatically mutes all room media players unconditionally upon wake-word detection until response completion, preventing acoustic feedback.
* **18650 Battery Backup:** Built-in battery holder with calibrated voltage-to-percentage telemetry on GPIO4.
* **Custom 3D-Printed Stand & Enclosure:** Functional desktop enclosure with accessible tactile buttons (`KEY`, `PWR`, `BOOT`).

---

## Area-Aware System Architecture

In a Home Assistant deployment, each Voice Assistant Satellite is assigned to a specific **Area** (e.g. Studio, Kitchen, Bedroom, Living Room), enabling natural, room-aware smart home control:

```text
                        +------------------------------------+
                        |       Home Assistant Server        |
                        |   Voice Pipeline : Area Context    |
                        +------------------------------------+
                                   ^              |
               Wi-Fi ESPHome Native|              | Area Audio Ducking / MUTE
               Wake-word & Speech  |              | during conversation
                                   v              v
      +----------------------------------+   +-------------------------------+
      |   Waveshare ESP32-S3-RLCD-4.2    |   |     Room Media Player(s)      |
      |   Area Voice Satellite           |   |   (e.g., WiiM Mini / Nest /   |
      |   - Flip-clock & Weather display |   |    Spider via Music Assistant)|
      |   - 4-Pixel WS2812 status halo   |   +-------------------------------+
      |   - Contextual room & home Ctrl  |
      +----------------------------------+
```

### How Area-Aware Control Works:
1. **Contextual Voice Commands:** Saying *"turn on the light"* or *"what is the temperature?"* automatically acts on devices in that specific room, without needing to specify the room name. Global commands (*"turn off all lights in the house"*) remain available.
2. **Default Room Media Player:** Commands like *"play radio"* automatically target the room's default media player (e.g. WiiM Mini in Studio, Xiaomi speaker in Kitchen, Spider streamer in Bedroom).
3. **Fail-Safe Room Audio Ducking / MUTE:** While the satellite is actively listening or speaking its reply, Home Assistant unconditionally mutes all media players assigned to that room (regardless of whether they are playing or idle). By eliminating condition checks, this stateless design is immune to state races or delays and guarantees 100% rock-solid acoustic silence.

> [!TIP]
> This satellite pairs seamlessly with room touch hubs such as our [waveshare-esp32-s3-touch-lcd-7c](https://github.com/hookmt/waveshare-esp32-s3-touch-lcd-7c).

---

## 4-Pixel WS2812 Status Bar

The satellite features a custom 4-pixel WS2812 addressable LED strip mounted above the 18650 battery holder, illuminating the desk surface:

| Pixel | Monitored Subsystem | Color Signals |
|---|---|---|
| **Pixel 0** | **Home State** | Breathing Green (All OK), Flashing Amber (Attention needed), Solid Red (Alert/Error) |
| **Pixel 1** | **Voice Assistant** | Solid/Breathing Blue (Listening), Amber (Processing), Green (Speaking reply) |
| **Pixel 2** | **Doors & Alarms** | Cyan (Open door/window), Blink (Active timer or wake alarm) |
| **Pixel 3** | **Infrastructure** | Green (Network & HA Online), Amber (Degraded link), Red (HAOS connection lost) |

Detailed wiring and assembly instructions are available in the [Hardware Installation Guide](hardware/README.md).

---

## Key Technical Fixes in this Firmware

### 1. I2S Audio Bus Collision Resolution
The board shares the I2S digital audio bus between the ES7210 microphone ADC and the ES8311 speaker DAC. In standard implementations, immediate wake-word trigger chimes cause driver contention (`Parent bus is busy` or clipped chimes). 
* **Fix:** A sequenced pipeline plays the audio chime, waits 150 ms for buffer queuing, monitors `speaker.is_playing` until completion, introduces an 80 ms codec stabilization delay, and only then starts microphone capture.

### 2. High-Speed SPI (4 MHz) & Event-Driven Rendering
At the default 1 MHz SPI bus speed, transferring the 15 KB display buffer took over 180 ms, starving the CPU and causing `micro_wake_word: Not enough free bytes in ring buffer` errors.
* **Fix:** Accelerated SPI bus to 4 MHz and set `update_interval: never`. The display now refreshes strictly on event triggers (top-of-minute clock snap and HA state changes), dropping loop latency to ~50 ms.

### 3. Calibrated Battery Telemetry & 22-Hour Field Test
* **Field Test Results:** In real-world battery endurance testing, the satellite operated continuously for **22 hours and 6 minutes** on a single degraded 18650 cell (~2000 mAh real capacity) under normal room use (continuous wake-word listening, active voice dialogues, hourly display renders, and two full OTA firmware updates performed over battery).
* **Power Draw:** Average active current consumption is remarkably low: **~75 - 90 mA** (~0.35W).
* **Piecewise Linear Calibration:** Standard linear voltage-to-percentage mappings report inaccurate numbers near discharge cutoff. Based on recorded battery discharge logs, a calibrated 14-point piecewise linear filter maps raw ADC voltage (GPIO4 with 12 dB attenuation and 3.0x multiplier) into true battery capacity down to the 2.90V cutoff:
  ```yaml
  - calibrate_linear:
      method: exact
      datapoints:
        - 2.90 -> 0.0
        - 3.00 -> 1.0
        - 3.10 -> 4.0
        - 3.20 -> 7.0
        - 3.30 -> 11.0
        - 3.40 -> 17.0
        - 3.50 -> 25.0
        - 3.60 -> 35.0
        - 3.70 -> 47.0
        - 3.80 -> 60.0
        - 3.90 -> 73.0
        - 4.00 -> 85.0
        - 4.10 -> 94.0
        - 4.20 -> 100.0
  ```

### 4. Version v1.1.0 Optimizations (Firmware v11 / ESPHome 2026.12.2)
* **Event-Driven UI & Debounce:** Added `refresh_status_icons` (`80 ms` debounce) and time-sync triggers while skipping clock redraws during active voice replies.
* **Zero-Copy C++ & Safe UTF-8 Truncation:** Replaced redundant `std::string` copies with `const auto &` in display/LED lambdas and fixed multi-byte UTF-8 truncation in `last_stt` (preserving Polish diacritics).
* **Wake-Word / I2S Race Protection:** Added serialized `wake_chime` and `restart_mww` scripts guarding transitions between `Mute`, `Use Wake Word`, announcements, and active Voice Assistant runs.
* **Single Built-In Wake Word (`okay_nabu`):** Configured out of the box with one model to prevent ring-buffer contention (`micro_wake_word: Not enough free bytes in ring buffer`); can be swapped for a custom model JSON/TFLite (e.g., `Hey Luna v3`).
* **Diagnostics & ESPHome 2026.12:** Added `debug` heap/PSRAM/loop-time/reset-reason sensors and `uptime`, and updated `framework` configuration for `ESPHome 2026.12.x` (`ESP-IDF 6.1`).

---

## Repository Structure

```text
├── LICENSE                              # MIT License
├── esphome/
│   ├── esp32_s3_rlcd_42_satellite.yaml  # Main ESPHome production configuration
│   └── secrets.yaml.example             # Wi-Fi and API credentials template
├── hardware/
│   ├── README.md                        # Step-by-step LED strip wiring walkthrough
│   └── *.jpg                            # Visual assembly reference photos
├── enclosure/
│   ├── README.md                        # 3D print parameters and orientation
│   ├── front_rlcd_modified.stl          # Front bezel frame
│   ├── front_rlcd_modified.blend        # Blender editable source file
│   ├── back_rlcd.step                   # Rear enclosure snap cover
│   └── buttons_rlcd.step                # Tactile push-button caps
└── README.md
```

---

## Quick Start

### 1. Configure Credentials
Copy `esphome/secrets.yaml.example` to `esphome/secrets.yaml`:
```bash
cp esphome/secrets.yaml.example esphome/secrets.yaml
```
Fill in your local Wi-Fi SSID and password.

### 2. Flash via ESPHome
Connect the board via USB-C and compile:
```bash
esphome run esphome/esp32_s3_rlcd_42_satellite.yaml
```

### 3. Tailoring to Your Home Assistant using AI (AI-First Customization)
The provided YAML file is based on the author's production `v11` configuration (verified on four physical RLCD satellites in `ESPHome 2026.12.2`), sanitized for public use with `substitutions` and the built-in `okay_nabu` wake word (the public `okay_nabu` adaptation was verified statically without separate hardware re-flashing). It references the author's example Home Assistant entity names, room media players, and `secrets.yaml` keys, which you should adapt to your installation before flashing.

If you want to understand it and adapt it to your own Home Assistant instance, you do not need to manually parse hundreds of lines of code. Simply copy the prompt below and paste it along with `esphome/esp32_s3_rlcd_42_satellite.yaml` into your AI assistant (ChatGPT, Claude, Cursor, or Antigravity):

> **Prompt for your AI Agent / Chat:**
> "I am providing a complete, working ESPHome configuration file tailored to the author's setup. Please help me adapt it to my own Home Assistant environment:
> 1. Briefly explain the key blocks and highlight what needs to be adjusted for my home (Wi-Fi credentials, secrets.yaml mapping, wake-word sensitivity, LED controls).
> 2. If you have MCP access to my Home Assistant, inspect my entities and automatically align media player names, notify services, and area names to match my setup.
> 3. Identify required Home Assistant scripts, helpers, and other dependencies. If anything is unclear, ask me instead of guessing. Help me adapt or prepare them.
> 4. Provide a clean YAML file and explain how to validate it before flashing, including anything you could not verify."

---

## 🇵🇱 Dokumentacja i opis projektu (PL)

### Główne cechy
* **Ekran RLCD 4.2" (ST7305):** monochromatyczny wyświetlacz odbiciowy (~400×300), czytelny w świetle dziennym, całkowicie pozbawiony męczącego podświetlenia nocnego.
* **Podwójny mikrofon z procesorem echa AEC (ES7210):** sprzętowa eliminacja echa akustycznego i wysoka czułość nasłuchu słowa wybudzającego (domyślnie *Okay Nabu* jako pojedynczy model wbudowany, bez ryzyka przepełnienia ring buffera; można podmienić na własny model, np. *Hey Luna v3*).
* **4 diody statusu WS2812 (efekt halo):** zamontowane nad koszykiem akumulatora, oświetlają blat stołu/szafki subtelną poświatą:
  * **Piksel 0 (Stan domu):** zielone oddychanie (OK), pulsujący bursztyn (uwaga), czerwony (błąd/alarm).
  * **Piksel 1 (Asystent VA):** niebieski (nasłuch), bursztyn (przetwarzanie zapytania), zielony (odpowiedź głosowa).
  * **Piksel 2 (Drzwi i alarmy):** turkus (otwarte drzwi/okno), miganie (aktywny minutnik lub budzik).
  * **Piksel 3 (Infrastruktura):** zielony (Home Assistant i sieć online), bursztyn (degradacja), czerwony (brak łączności).
* **Integracja strefowa (Area-Awareness w HA):** satelita przypisany do danego pokoju (np. Studio, Kuchnia, Sypialnia) domyślnie steruje urządzeniami w tym pomieszczeniu ("włącz światło", "jaka jest temperatura") oraz domyślnym odtwarzaczem pokoju ("włącz radio"), z możliwością sterowania całym domem.
* **Bezwarunkowe wyciszanie strefowe (Fail-Safe Audio Ducking / MUTE):** podczas aktywacji asystenta (od słowa wybudzenia do końca odpowiedzi) Home Assistant bezwarunkowo wysyła polecenie wyciszenia do wszystkich odtwarzaczy przypisanych do danego pokoju (zarówno grających, jak i aktualnie bezczynnych). Brak warunkowania stanu ("gra / nie gra") upraszcza logikę i gwarantuje 100% niezawodności bez ryzyka wyścigów stanów (race conditions) czy opóźnień.
* **Ponad 22 godziny pracy na akumulatorze 18650:** zmierzony średni pobór prądu pod obciążeniem to zaledwie ~75-90 mA (~0,35 W). Kalibracja 14-punktowa w ESPHome wiernie odzwierciedla stan rozładowania ogniwa Li-ion aż do progu 2,90 V.
* **Rozwiązany problem magistrali I2S:** wyeliminowano kolizję pomiędzy kodekiem audio ES8311 a mikrofonem ES7210 poprzez sekwencyjne odczekanie na zakończenie dzwonka wybudzenia przed aktywacją toru nagrywania.
* **Przyspieszenie SPI do 4 MHz:** transfer bufora 15 KB zajmuje zaledwie ~50 ms zamiast 180 ms, całkowicie likwidując błędy przepełnienia bufora kołowego słowa wybudzającego (`ring buffer`).
* **Nowości w wydaniu `v1.1.0` (firmware `v11`, `ESPHome 2026.12.2`):** zdarzeniowe odświeżanie ikon (`refresh_status_icons` z debouncem `80 ms`), lambdy `const auto &` bez zbędnego kopiowania napisów i bezpieczne ucinanie UTF-8 dla polskich znaków, sekwencyjna blokada wyścigów I2S/MWW (`wake_chime` i `restart_mww`), czujniki diagnostyczne (`debug` heap/PSRAM/czas pętli) oraz pełna zgodność z `ESP-IDF 6.1`.

### 🤖 Dostosowanie do Twojego systemu z pomocą AI (AI-First Customization)
Udostępniony plik YAML bazuje na działającej konfiguracji `v11` autora (sprawdzonej na czterech fizycznych satelitach RLCD w `ESPHome 2026.12.2`), zanonimizowanej przez `substitutions` oraz wbudowany model `okay_nabu` (publiczny wariant z `okay_nabu` zweryfikowano statycznie bez osobnego flashowania). Plik jest dostosowany do systemu autora (nazwy encji, stref, odtwarzaczy i struktura `secrets.yaml`), więc przed wgraniem należy dopasować go do własnej instalacji.

Jeśli chcesz go zrozumieć i szybko dostosować do Twojego systemu Home Assistant, nie musisz ręcznie analizować setek linii kodu. Skopiuj poniższy prompt i wklej go razem z plikiem `esphome/esp32_s3_rlcd_42_satellite.yaml` do swojego asystenta AI (ChatGPT, Claude, Cursor, Antigravity):

> **Prompt dla Twojego Agenta / Czatu AI:**
> "Wklejam działający, kompletny plik konfiguracyjny ESPHome. Jest on skonfigurowany pod system autora. Pomóż mi dostosować go do mojego systemu Home Assistant:
> 1. Wyjaśnij mi krótko strukturę pliku i wskaż miejsca wymagające zmian pod mój dom (dostęp do Wi-Fi, odwołania do mojego secrets.yaml, czułość wake worda, diody LED).
> 2. Jeśli masz dostęp do mojego Home Assistanta przez serwer MCP, przejrzyj moje encje i dopasuj nazwy głośników, powiadomień oraz pokoi bezpośrednio do mojej instalacji.
> 3. Wskaż potrzebne skrypty, helpery i inne zależności Home Assistanta. Jeśli czegoś nie wiesz, zapytaj mnie, nie zgaduj. Pomóż mi je dostosować lub przygotować.
> 4. Zwróć mi czysty plik YAML i opisz, jak sprawdzić go przed wgraniem oraz czego nie udało się zweryfikować."

---

## License & Attribution

Designed and maintained by **hookmt** ([GitHub](https://github.com/hookmt)).
Open-source under the MIT License.
