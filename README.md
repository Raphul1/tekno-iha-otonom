# Tekno İHA Otonom Uçuş ve Görev Yazılımı

TEKNOFEST İnsansız Hava Araçları (İHA) yarışması için geliştirilen modüler otonom uçuş, MAVLink haberleşme, görüntü işleme ve görev yönetim yazılımı.

Yazılım mimarisi; uçuş kontrolcü haberleşmesini (`core/`), görüntü işlemeyi (`vision/`) ve yarışma görev mantığını (`missions/`) birbirinden ayıracak şekilde tasarlanmıştır. Bu sayede **ArduPilot SITL / Gazebo** simülasyon ortamında doğrulanan görev kodları, yalnızca konfigürasyon dosyası değiştirilerek gerçek uçuş kontrolcüsüne (Pixhawk) aktarılabilir.

---

## Sistem Mimarisi ve Dizin Yapısı

```text
tekno-iha-otonom/
├── config/                  # Simülasyon, gerçek uçuş ve kamera kalibrasyon YAML dosyaları
├── core/                    # MAVLink bağlantı, telemetri, uçuş kontrolü, servo ve failsafe çekirdeği
├── vision/                  # Kamera akışı, hedef tespiti (OpenCV/YOLO) ve GPS konum kestirimi
│   └── weights/             # Eğitilmiş model ağırlıkları (Git tarafından takip edilmez)
├── missions/                # Yarışma görevleri (8 çizme, faydalı yük, yeni görev şablonu)
├── gcs/                     # Uçuş veri kaydı (logger), sunucu istemcisi ve anlık durum izleyici
├── sim/                     # Gazebo dünya dosyaları ve SITL başlatma betiği (start_sitl.sh)
├── scripts/                 # Parametre yedekleme, servo testi ve kamera kalibrasyon araçları
├── tests/                   # Rota matematiği ve balistik bırakma birim testleri
├── docs/                    # Kablolama şemaları, uçuş öncesi kontrol listeleri ve dokümanlar
├── main.py                  # Konfigürasyon ve görev seçerek sistemi başlatan ana giriş noktası
└── requirements.txt         # Python bağımlılıkları
```

---

## Kurulum

Python **3.10 – 3.12** sürümlerinden biri önerilir.

### 1. Repoyu Klonlayın
```bash
git clone [https://github.com/](https://github.com/)<Raphul1>/tekno-iha-otonom.git
cd tekno-iha-otonom
```

### 2. Sanal Ortam Oluşturun ve Bağımlılıkları Kurun

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

**Linux / macOS / WSL:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

> **Not:** Ekransız görev bilgisayarlarında (Raspberry Pi, NVIDIA Jetson vb.) `opencv-python` yerine `opencv-python-headless` kurun. Derin öğrenme (YOLO/PyTorch) kullanılacaksa PyTorch'u cihazın CUDA veya JetPack sürümüne uygun şekilde kurduktan sonra `ultralytics` paketini yükleyin.

---

## Kullanım

### Simülasyonu Başlatma (ArduPilot SITL)
```bash
bash sim/start_sitl.sh
```

### Görevleri Çalıştırma
Sistem, hangi donanım/simülasyon ayarını ve hangi görevi kullanacağını komut satırı argümanlarıyla alır:

```bash
# Simülasyonda Görev 1 (2 direk arası 8 çizme)
python main.py --config config/sim_config.yaml --mission figure_eight

# Simülasyonda Görev 2 (Faydalı yük bırakma)
python main.py --config config/sim_config.yaml --mission payload_drop

# Gerçek uçuşta (Pixhawk seri/telemetri bağlantısı ile)
python main.py --config config/real_flight.yaml --mission payload_drop
```

### Birim Testlerini Çalıştırma
Uçuş veya simülasyon öncesinde matematiksel hesaplamaları (dönüş yarıçapı, 8 rotası, balistik düşüş mesafesi) doğrulamak için:

```bash
pytest tests/
```

---

## Yarışma Görevleri ve Geliştirme Durumu

- [ ] **Çekirdek Altyapı (`core/`):** MAVLink bağlantısı, arka plan telemetri akışı, mod/waypoint kontrolü, parametre yedekleme, servo ve failsafe
- [ ] **Görev 1 (`m1_figure_eight.py`):** İki direk GPS koordinatından parametrik 8 çizme rotası üretimi ve otonom uçuş
- [ ] **Görev 2 (`m2_payload_drop.py`):** Görüntü işleme ile hedef tespiti, yer hızı ve mekanizma gecikmesine göre balistik yük bırakma
- [ ] **Görev 3 (`m3_template_task.py`):** Güncel şartnameye eklenecek yeni görevler için `BaseMission` tabanlı şablon
- [ ] **Görüntü İşleme (`vision/`):** Gecikmesiz kamera akışı, hedef dedektörü ve piksel-GPS dönüşümü
- [ ] **Yer İstasyonu (`gcs/`):** Zaman damgalı telemetri kaydı ve durum ekranı

---

## Geliştirme ve Branch Akışı

* **`main`**: Yalnızca simülasyonda veya saha testinde doğrulanmış kararlı kodları içerir. Doğrudan commit atılmaz.
* **`dev`**: Geliştirilen modüllerin birleştirildiği entegrasyon dalıdır.
* **`feature/<modul-adi>`**: Yeni modül veya görev geliştirilirken açılan çalışma dallarıdır (ör. `feature/mavlink-connection`, `feature/figure-eight`).

---

## Güvenlik Uyarısı

Bu yazılım uçuş kontrolcüsüne doğrudan `ARM`, mod değişikliği, rota yükleme ve servo tetikleme komutları gönderebilir.
* Gerçek donanımda yapılan masaüstü testlerinde **pervaneleri mutlaka sökün**.
* Her saha uçuşu öncesinde `scripts/backup_params.py` ile Pixhawk parametrelerini yedekleyin ve RC kumandadan manuel devralma (override) anahtarını doğrulayın.