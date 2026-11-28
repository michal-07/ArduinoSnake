# ArduinoSnake
Przenośna konsola Snake na NodeMCU ESP8266 z LCD 16x2 i rankingiem online
# 🐍 ESP8266 Snake Console z Rankingiem Online (IoT)

Przenośna konsola do gry **Snake** zbudowana na bazie mikrokontrolera **NodeMCU v3 (ESP8266)**, wyświetlacza znakowego **LCD 16x2 (I2C)** oraz **klawiatury membranowej 4x4**. Urządzenie umożliwia wpisywanie nicku gracza w trybie T9 oraz automatyczną synchronizację wyników w chmurze za pośrednictwem **Firebase Realtime Database**, z podglądem tabeli TOP 10 na żywo w przeglądarce.

---

## ✨ Główne funkcjonalności

* **Klasyczna rozgrywka Snake** renderowana na ekranie znakowym LCD 16×2 z wykorzystaniem niestandardowych znaków (CGRAM).
* **Wpisywanie nicku w trybie T9** za pomocą klawiatury numerycznej (`2–9` wybór liter, `*` kasowanie, `#` zatwierdzenie).
* **Automatyczny zapis wyników w chmurze** przez szyfrowane połączenie HTTPS (`POST` JSON) po zakończeniu każdej rozgrywki.
* **Live Leaderboard (TOP 10)** – lekka strona internetowa (`index.html`) odświeżająca tabelę wyników na żywo co 3 sekundy.

---

## 🛠️ Wykorzystane komponenty (Hardware)

* **Mikrokontroler:** NodeMCU v3 (ESP8266 ESP-12E)
* **Wyświetlacz:** LCD 16x2 HD44780 z konwerterem magistrali I2C (PCF8574, adres `0x27`)
* **Klawiatura:** Klawiatura membranowa matrycowa 4x4
* **Konwerter napięć:** Dwukierunkowy konwerter poziomów logicznych 3.3V ↔ 5V (Iduino ST1167)
* **Dodatkowe:** Mała płytka stykowa (rozdzielacz zasilania 5V / GND), przewody połączeniowe

---

## 🔌 Schemat połączeń (Pinout)

Ze względu na różnicę poziomów logicznych pomiędzy ESP8266 (3.3V) a wyświetlaczem LCD (5V), magistrala I2C przechodzi przez konwerter poziomów logicznych. Układ pinów klawiatury został dobrany tak, aby uniknąć konfliktów sprzętowych z pinami rozruchowymi (*boot pins*) układu ESP8266.

| Komponent | Pin komponentu | Pin NodeMCU v3 | Uwagi techniczne |
| :--- | :--- | :--- | :--- |
| **LCD (I2C)** | `SDA` / `SCL` | `D2` / `D1` | Przez konwerter poziomów 3.3V ↔ 5V (`TXI`/`TXO`) |
| **LCD / Konwerter** | `VCC` (`HV`) / `GND` | `VU` (5V) / `G` | Rozdzielone przez szynę zasilania na płytce stykowej |
| **Konwerter (LV)** | `LV` / `GND` | `3V` (3.3V) / `G` | Napięcie referencyjne dla logiki ESP8266 |
| **Klawiatura (Wiersze)** | Piny 1–4 (od lewej) | `D5`, `D6`, `D7`, `D3` | Piny z bezpiecznym `INPUT_PULLUP` |
| **Klawiatura (Kolumny)** | Piny 5–8 (od lewej) | `D4`, `D0`, `RX`, `D8` | **Uwaga:** Pin `RX` (GPIO3) należy odłączyć na czas wgrywania kodu |

---

## 🏗️ Architektura rozwiązania

Projekt składa się z trzech warstw: warstwy sprzętowej (IoT), warstwy chmurowej (Serverless BaaS) oraz warstwy prezentacji (Frontend Web).

```text
+-----------------------+       I2C (3.3V <-> 5V)       +-----------------------+
|   Klawiatura 4x4      | ---> [ NodeMCU v3 (ESP8266) ] <---> [ Wyświetlacz LCD 16x2 ]
| (sterowanie + T9)     |             |                 +-----------------------+
+-----------------------+             | HTTPS / REST API (JSON)
                                      v
                        +---------------------------+
                        | Firebase Realtime Database |
                        |     (/rankingv1.json)      |
                        +---------------------------+
                                      ^
                                      | Fetch API (GET co 3s)
                        +---------------------------+
                        |   Frontend Web (HTML/JS)  |
                        |      (Tabela TOP 10)      |
                        +---------------------------+
