# 12_Buton_Kontrollu_LED_Yakma (Direct GPIO Control)

Bu proje, **STM32F407-Discovery** kartı üzerinde bir butonun durumunu okuyarak, bir LED'i doğrudan (anlık olarak) kontrol eden temel bir uygulamadır.

Bu depo, GPIO çevre biriminin **Giriş (Input)** ve **Çıkış (Output)** modlarının en yalın etkileşimini gösterir. Karmaşık algoritmalar veya diziler kullanılmadan, "Butona basarsan yanar, çekersen söner" mantığı işlenmiştir.

---

### 🎯 Proje Senaryosu

Uygulama, "Momentary Switch" (Yaylı Anahtar) mantığıyla çalışır. LED'in durumu, doğrudan butonun o anki fiziksel durumuna bağlıdır.

1.  **Bekleme Durumu (Buton Serbest):**
    * Dahili Pull-Up direnci pini 3.3V'a çeker (`SET`).
    * Kod bunu algılar ve LED'i **KAPALI** tutar.

2.  **Aktif Durum (Butona Basılı):**
    * Buton, pini Toprağa (GND) çeker (`RESET`).
    * Kod bunu algılar ve LED'i **AÇIK** tutar.

---

### ⚙️ Pull-Up Konfigürasyonu

Kodun düzgün çalışması için `.ioc` dosyasında buton pininin (`PA0`) **Pull-Up** olarak ayarlanması zorunludur.

1.  **Pin Modu:** `PA0` -> `GPIO_Input`
2.  **Pin Ayarı:** `System Core > GPIO > PA0`
3.  **Pull-Up/Down:** `Pull-up` seçili olmalıdır.

*(Not: Bu ayar yapılmazsa buton kararsız (floating) çalışır ve LED kendi kendine yanıp sönebilir.)*

<img width="843" height="644" alt="image" src="https://github.com/user-attachments/assets/48b67254-9e9d-4e19-99a7-65d42794f563" />
---

### 🛠️ Gerekli Donanım

* **1x** STM32F407-Discovery Geliştirme Kartı
* **1x** LED (Kırmızı vb.)
* **1x** 220 Ohm Direnç
* **1x** Push-Button
* **Breadboard ve Jumper Kablolar**

---

### 🔌 Devre Şeması

Buton bağlantısı **Pull-Up** mantığına göre (GND'ye) yapılmalıdır.

| Bileşen | STM32 Pini | Bağlantı Detayı |
| :--- | :--- | :--- |
| **Buton** | `PA0` | Bir bacak **PA0**, diğer bacak **GND** |
| **LED** | `PA1` | Anot -> **PA1**, Katot -> Direnç -> **GND** |


<img width="393" height="545" alt="image" src="https://github.com/user-attachments/assets/2bceb6be-3925-4f5d-acf1-ef7507168033" />

---

### 💻 Kod Bloğu

<img width="784" height="344" alt="image" src="https://github.com/user-attachments/assets/5f462da9-3611-41bd-81b3-09a928d08dda" />

---

### 🚀 Nasıl Kullanılır?

1.  Bu depoyu klonlayın (`git clone ...`).
2.  STM32CubeIDE yazılımını açın.
3.  `File > Open Projects from File System...` seçeneği ile proje klasörünü seçin.
4.  Proje içindeki `.ioc` dosyasını açarak pin yapılandırmasını inceleyebilirsiniz.
5.  Derleyin (Build) ve ST-Link V2 üzerinden kartınıza yükleyin (Run).
