# SEMAHAN Simülasyon Karar Matrisi (Kerem)

Not: Destek bilgilerini ArduPilot belgelerinden kontrol ettim, 1–5 puanları benim değerlendirmem. Adaylardan sadece Gazebo'yu kurup denedim; Zephyr delta kanadı `rc 2 1900` ile kalkıp daire çizdi. Diğer üçünü kurmadım.

## Referans taban: ArduPlane dahili SITL modeli

Bu hafta uçurduğumuz model (`--model plane`), ArduPilot'un içindeki basit C++ uçuş fiziğidir. Kurulum istemez ve hafiftir; mod geçişleri, görev mantığı ve MAVLink haberleşmesi için yeterlidir. Kamera, 3B sahne ve bizim delta gövdemize özel aerodinamik sunmaz.

## Karar matrisi (1–5)

| Kriter | Ağırlık | 1. Gazebo Harmonic + ardupilot_gazebo | 2. JSBSim (harici FDM) | 3. FlightGear | 4. Webots |
|---|---|---|---|---|---|
| ArduPlane SITL entegrasyonu | %25 | **5** resmi eklenti, `gazebo-zephyr` hazır | **5** ArduPilot doğrudan destekler | **3** çoğunlukla JSBSim'e görsel katman | **2** hazır sabit kanat desteği yok |
| Sanal kamera & OpenCV/Python | %25 | **5** kamera sensörü, GStreamer yayını | **1** görüntü üretmez | **2** ekran/video aktarımı dolaylı | **5** Python API ile doğrudan kare okuma |
| Delta / uçan kanat modelleme | %20 | **4** Zephyr delta örneği hazır | **4** güçlü aerodinamik, model katsayısı ister | **3** uçak modeli hazırlamak zahmetli | **1** kaldırma için özel fizik eklentisi ister |
| Özel yarışma parkuru (8 + hedef) | %15 | **5** SDF ile direk ve hedef yerleştirme kolay | **1** sahne yok | **2** özel sahne hazırlamak zor | **4** sahne editörü güçlü |
| Bilgisayar performans gereksinimi | %10 | **3** GPU ister, WSL'de risk | **5** çok hafif | **2** ağır | **3** orta |
| Dokümantasyon & bakım durumu | %5 | **5** ArduPilot resmi belgesi | **4** bakımı sürüyor | **3** proje aktif, SITL belgeleri dağınık | **4** aktif, ArduPilot örnekleri multikopter odaklı |
| **Ağırlıklı toplam (5.00)** | %100 | **4.60** | **3.15** | **2.50** | **3.05** |

Hesap örneği (Gazebo): 5×0.25 + 5×0.25 + 4×0.20 + 5×0.15 + 3×0.10 + 5×0.05 = 4.60

## Sonuç ve sebepleri

Puanlarda 5 "hazır geliyor", 3 "uğraşınca oluyor", 1 "yok" demek.

**1. Gazebo (4.60), seçtiğim.** ArduPilot'un resmi eklentisi var. Sanal kamera eklenebiliyor, yani görüntü işlemeyi de burada deneyebiliriz. Hazır bir delta kanat örneği (Zephyr) var ve parkura direk, hedef koymak kolay. Zayıf yanı ekran kartı istemesi.

**2. JSBSim (3.15).** Uçuş fiziği iyi ve çok hafif. Ama grafik arayüzü yok; kamera ve parkur olmadığı için hedef tespitini deneyemeyiz.

**3. Webots (3.05).** Kamerayı Python'dan okumak çok kolay. Ama ArduPilot belgesine göre sabit kanat desteği yok, kaldırma kuvveti için fizik eklentisini kendimiz yazmamız gerekir.

**4. FlightGear (2.50).** Görüntüsü güzel ama ağır. Kameradan görüntü almak ekran üzerinden dolaylı oluyor, kendi parkurumuzu kurmak da zahmetli.

## Teknik ayrım notları

### ArduPlane dahili fiziği ve JSBSim farkı

Dahili model ArduPilot kaynak kodunun parçasıdır, az parametreyle yaklaşık bir uçak davranışı hesaplar. JSBSim ayrı kurulan bağımsız bir uçuş dinamiği kütüphanesidir; uçağı XML dosyasındaki aerodinamik katsayılar, kütle ve motor verisiyle modeller ve `-f jsbsim` ile SITL'e bağlanır. İkisi de görüntü üretmez.

### Microsoft AirSim neden elendi?

Microsoft AirSim projesini arşivledi; ArduPilot'un AirSim sayfası da arşivlendi ve güncel kodla sınanmıyor. ArduPilot'un AirSim desteği multikopter ve kara aracı içindir, sabit kanadımıza uymaz. Devamı olan Project AirSim'in ArduPilot örnekleri de multikopter içindir ve Unreal Engine ağır bir donanım ve kurulum ister.

### Pilotaj simülatörü (SeligSIM / RealFlight) ile yazılım/CV simülasyonu farkı

SeligSIM ve RealFlight öncelikle insan pilotun kumandayla uçuş pratiği yapması içindir; gerçekçi uçuş hissi ve görsellik ön plandadır. Yazılım/CV simülasyonunda ise amaç otopilotu ve görüntü işleme kodunu otomatik ve tekrarlanabilir biçimde sınamaktır: sanal kameradan kare almak, hedeflerin konumunu bilmek ve MAVLink ile komut vermek gerekir. RealFlight ArduPilot SITL'e bağlanabilse de ücretli ve Windows'a bağlıdır; bizim ihtiyacımız olan betiklenebilir sahne ve kamera hattı Gazebo'da daha uygundur.

## SEMAHAN İçin Önerilen Mimari

- **Ana simülasyon:** Gazebo Harmonic + ardupilot_gazebo (fizik, sahne ve kamera tek yerde).
- **Hızlı mantık testleri:** ArduPlane dahili SITL (grafiksiz, hafif).
- **İleride:** Gerçek uçak verisi oluşunca aerodinamiği daha doğru modellemek için JSBSim değerlendirilebilir.

**Risk:** WSL2'de grafik pencerelerinde sorun yaşadım (`COPY MODE`). Gazebo açıldı ve uçtu, ama kamera ve parkur eklenince akıcı kalır mı bilmiyorum. Olmazsa Ubuntu 24.04'ü WSL yerine doğrudan kurmayı deneriz.

### 4. hafta (18 Ocak 2027) ilk adımlar

1. Gazebo Harmonic ve `ardupilot_gazebo` eklentisi bende kurulu; ekipte lazım olan bilgisayarlara da kur.
2. `zephyr_runway.sdf` sahnesini aç, `sim_vehicle.py -v ArduPlane -f gazebo-zephyr --model JSON --map --console` ile LOITER turunu tekrarla. Kalkış: `mode fbwa`, `arm throttle`, `rc 2 1900`, `rc 3 1800`; yükselince `rc 2 1500`.
3. Zephyr modeline aşağı bakan 640×480 kamera ekle, piste bir kırmızı ve bir mavi kare koy.
4. Kamera karelerini OpenCV ile oku ve Yiğit'in `vision/detector.py` modülüne ver.

## Kaynaklar

- [ArduPilot: SITL with Gazebo](https://ardupilot.org/dev/docs/sitl-with-gazebo.html)
- [ardupilot_gazebo eklentisi](https://github.com/ArduPilot/ardupilot_gazebo)
- [ArduPilot: SITL with JSBSim](https://ardupilot.org/dev/docs/sitl-with-jsbsim.html)
- [ArduPilot: SITL with Webots](https://ardupilot.org/dev/docs/sitl-with-webots.html)
- [ArduPilot: SITL with AirSim (arşiv)](https://ardupilot.org/dev/docs/sitl-with-airsim.html)
- [ArduPilot: Simulation listesi](https://ardupilot.org/dev/docs/simulation-2.html)
- [ArduPilot: SITL with Webots (Python)](https://ardupilot.org/dev/docs/sitl-with-webots-python.html)
