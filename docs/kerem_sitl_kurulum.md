**Uçuş videosu:** https://drive.google.com/file/d/174Fh91ZfN47QlxrWXWO0Byv8D8ZYXf5E/view?usp=sharing

# ArduPlane SITL Kurulumu (Kerem)

SITL, uçuş kartında çalışan ArduPilot yazılımını gerçek uçak olmadan bilgisayarda çalıştırmak demek. Aşağıda kendi bilgisayarımda nasıl kurup uçurduğum yazıyor.

## 1. Sistem Bilgisi

- İşletim sistemi: Windows 11 üzerinde WSL2, Ubuntu 24.04.5 LTS
- Python: 3.12.3 (ArduPilot'un kendi sanal ortamı)
- ArduPilot commit: `8318c69501` (`git rev-parse --short HEAD`)
- MAVProxy: 1.8.75

## 2. Kurulum ve Tekrar Çalıştırma

### İlk kurulum (bir kere yapılır)

PowerShell'de:

```powershell
wsl --install -d Ubuntu-24.04
```

Ubuntu açıldıktan sonra:

```bash
cd ~
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd ~/ardupilot
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile
```

ArduPilot `~/ardupilot` klasöründe duruyor, takım reposunun içinde değil.

Grafik pencerelerinin açıldığını `xeyes` ile kontrol ettim (`sudo apt install x11-apps mesa-utils`).

### Kurulu bilgisayarda uçurma (yaklaşık 15 dakika)

PowerShell'de simülasyonu başlat:

```powershell
wsl -d Ubuntu-24.04 -- bash -lic 'cd ~/ardupilot/ArduPlane && sim_vehicle.py -v ArduPlane --console --map'
```

Console penceresinde `EKF3 IMU0 is using GPS` ve `pre-arm good` yazısını bekle. Sonra komutları aynı terminale tek tek yaz:

| Komut | Ne yapıyor |
|---|---|
| `status HEARTBEAT` | Uçaktan haberleşme mesajı geliyor mu gösterir |
| `output add 127.0.0.1:14551` | Veriyi ikinci bir porta da gönderir (listede yoksa ekle) |
| `output` | Açık portları listeler |
| `arm throttle` | Kontroller geçerse motoru aktif eder |
| `mode takeoff` | Otomatik kalkış yapar |
| `mode loiter` | Uçak 50 m civarına çıkınca yaz, daire çizer |

`ARMING_CHECK` ayarına dokunmadım. Terminalde `Ctrl+C` yaparsan simülasyon kapanır.

### Takım reposu ve Python 3.11 ortamı (Windows)

Takım ortak olarak Python 3.11 kullanıyor. Bu, ArduPilot'un WSL içindeki Python'undan ayrıdır. PowerShell'de sırayla:

```powershell
winget install Python.Python.3.11
git clone https://github.com/Raphul1/tekno-iha-otonom.git
cd tekno-iha-otonom
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

`Activate.ps1` izin hatası verirse önce `Set-ExecutionPolicy -Scope Process RemoteSigned` yaz.

### İsteğe bağlı: Gazebo (4. hafta için)

Bu haftanın zorunlu işi değil. Gazebo Harmonic ve `ardupilot_gazebo` eklentisi [eklentinin kurulum sayfasındaki](https://github.com/ArduPilot/ardupilot_gazebo) adımlarla kuruluyor. Delta kanat (Zephyr) için iki ayrı terminal açılıyor:

```bash
gz sim -v4 -r zephyr_runway.sdf
```

```bash
cd ~/ardupilot/ArduPlane
sim_vehicle.py -v ArduPlane -f gazebo-zephyr --model JSON --map --console
```

Kalkış için sırayla `mode fbwa`, `arm throttle`, `rc 2 1900`, `rc 3 1800`. Uçak yükselince `rc 2 1500` ve `mode circle`. `rc 2 1900` yazılmazsa uçak pistte sürünüyor.

### Buradan nasıl devam edilir

1. Yukarıdaki sade simülasyonla uçuşu kendin yap.
2. Telemetri programı `127.0.0.1:14551` portuna bağlanacak.
3. 18 Ocak'tan itibaren Gazebo'da kamera ve hedef eklenecek (`simulasyon_analiz.md`).

## 3. Aktif MAVLink Portları ve PreArm Gözlemleri

Açılışta tek çıkış hazır geliyor. 14551'i ben ekledim:

```text
2 outputs
0: 172.26.128.1:14550    (hazır geliyor, Windows tarafı)
1: 127.0.0.1:14551       (elle eklendi)
```

`172.26.128.1` adresi başka bilgisayarda farklı olabilir. `output add` kalıcı değil, her açılışta tekrar yazmak gerekiyor.

PreArm:

- Normal SITL'de uyarı almadım. `pre-arm good` yazdıktan sonra `arm throttle` kabul edildi.
- Gazebo denemesinde `Accels inconsistent` uyarısı yüzünden arm olmadı. Simülasyonu `-w` ile (kayıtlı ayarları sıfırlayarak) yeniden başlatınca arm oldu.
- Yine Gazebo'da `Throttle (RC3) is not neutral` uyarısı aldım. Sebebi arm etmeden önce gaz vermiş olmam. Önce arm, sonra gaz vermek gerekiyor.

## 4. Karşılaşılan Hatalar ve Çözümleri

### Grafik penceresi hataları

- Harita penceresi Alt+Tab'da görünüyordu ama ekranda boştu, başlığında `[WARN:COPY MODE]` yazıyordu. `/mnt/wslg/weston.log` içinde ortak bellek hatası (`Input/output error`) vardı. `wsl --update` yapıp bilgisayarı yeniden başlatınca düzeldi. Sadece `wsl --shutdown` yetmedi.

### Ağ / bağlantı hataları

- `Failed to download /SRTM3/filelist_python`: arazi yükseklik verisi inmedi. Uçuşu etkilemedi.

### Diğer

- `Warning, time moved backwards`: WSL saati geri gidince çıkıyor. Uçuşu etkilemedi.
- `Ctrl+C` ile kopyalamaya çalışınca simülasyon kapandı. Terminalde kopyalamak için yazıyı seçip sağ tıklamak gerekiyor.

## 5. Kanıt Linki

Kalkış, LOITER, `status HEARTBEAT` ve `output` çıktılarının göründüğü kayıt:
https://drive.google.com/file/d/174Fh91ZfN47QlxrWXWO0Byv8D8ZYXf5E/view?usp=sharing

Videodaki komutlar bir betikle sırayla gönderildi.
