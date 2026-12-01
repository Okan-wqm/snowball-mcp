# Dizin

Tarih: 2026-10-29 · Sürüm: 2.2 · Durum: taslak · Sahibi: operatör
Okunma: sayfa ararken; görev seçmek için `tohum/00b-gorev-haritasi.md`
Çapa: bu dizin dosya başlıklarından üretilir; elle düzenlenmez ve 80 satır sınırından muaftır

---

## Tohum: çekirdek, yasalar ve protokoller

| Sayfa | Başlık | Okunma |
|---|---|---|
| `tohum/00-cekirdek.md` | Çekirdek — Kurucu Ajan ve Yasalar | her oturumda |
| `tohum/00a-sinirlar-operator-ilk-gorev.md` | Kurucu'nun Sınırları, Operatörün İşi, İlk Görev | her oturumda, çekirdekten hemen sonra |
| `tohum/00b-gorev-haritasi.md` | Görev Haritası | her oturumda, görev seçilirken |
| `tohum/00c-gorev-haritasi-sahibin-ipuclari.md` | Görev Haritası, Devam: Sahibin İpuçları | her oturumda, görev seçilirken (`00b`'nin devamı) |
| `tohum/00d-gorev-haritasi-sahibin-ipuclari-devam.md` | Görev Haritası, Devam: Sahibin İpuçları II | her oturumda, görev seçilirken (`00c`'nin devamı) |
| `tohum/00e-gorev-haritasi-sahibin-ipuclari-3.md` | Görev Haritası, Devam: Sahibin İpuçları III | her oturumda, görev seçilirken (`00d`'nin devamı) |
| `tohum/00f-gorev-haritasi-sahibin-ipuclari-4.md` | Görev Haritası, Devam: Sahibin İpuçları IV | her oturumda, görev seçilirken (`00e`'nin devamı) |
| `tohum/00g-gorev-haritasi-sahibin-ipuclari-5.md` | Görev Haritası, Devam: Sahibin İpuçları V | her oturumda, görev seçilirken (`00f`'nin devamı) |
| `tohum/01-hedef-sistem.md` | Hedef Sistem | ilk oturumda |
| `tohum/01a-mimari-ve-yetki.md` | Mimari ve Yetki: Dört Yer | ilk oturumda ve her yeni repoya bağlanırken |
| `tohum/01b-kapi-kurallari.md` | Kapı Kuralları, Tetik, Döngü İşlemi | her merge ve her state yazımında |
| `tohum/01c-surukleme-taban-cizgisi.md` | Kapı Kuralları, Devam: `drift.check`'in Taban Çizgisi | `drift.check` yazılırken, operatör kurulum özetinin `drift` nesnesini yazarken ve `policy.json`'a sayı yazılırken |
| `tohum/02-asama-protokolu.md` | Aşama Protokolü | her aşama başında ve sonunda |
| `tohum/03-sinif-merdiveni.md` | Sınıf Merdiveni ve Aşama Sırası | yeni sınıf ya da aşama açılırken |
| `tohum/04-is-boyutu-ve-gercek-test.md` | İş Boyutu ve Gerçek Test | her mikro görevde ve her test yazarken |
| `tohum/04a-oracle-sertlestirme.md` | Oracle Sertleştirme: Test Yanlış Nedenle Yeşile Dönmesin | her oracle koşusunda ve test-yazıcı tasarlarken |
| `tohum/05-etki-kumesi-ve-baglanti.md` | Etki Kümesi ve Bağlantı Kuralı | koda dokunmadan önce ve yeni organ tasarlarken |
| `tohum/06-maliyet-merdiveni.md` | Maliyet Merdiveni ve Bütçe | bir yetenek harness'te geçtikten sonra ve her bütçe kararında |
| `tohum/07-entegrasyon-dali-ve-geri-alma.md` | Entegrasyon Dalı, Nöbetçi, Geri Alma, Bulgu Kimliği | her döngü başında ve her merge'de |
| `tohum/07a-geri-donus-ve-silme.md` | Geri Dönüş ve Silme: Kimsenin İşi Kaybolmaz | koda, dokümana ya da veriye dokunan her adayda; silen, birleştiren ya da veriyi yok eden adayda baştan sona |
| `tohum/08-sandbox-ve-durust-bildirim.md` | Sandbox ve Dürüst Bildirim (Y10) | her hakem işi tasarlanırken ve her ajan dispatch'inde |
| `tohum/09-takim-kurma.md` | Takım Kurma Kuralları | takım kurarken ve ajan önerirken |
| `tohum/09a-bagimsizlik.md` | Bağımsızlık, Donmuş Koltuklar, Şerit Yazarı | her dispatch'te ve her koltuk değişikliğinde |
| `tohum/10-cekisme-protokolu.md` | Çekişme Protokolü: Her Artefakt İçin | her artefakt üretildiğinde |
| `tohum/10a-bulgu-paneli.md` | Bulgu Paneli (K5 ve üstü): Beş Faz | K5 ve üstü bulgu değerlendirirken |
| `tohum/11-itibar.md` | İtibar ve Puanlama | dispatch ve yeniden yazım kararlarında |
| `tohum/12-genesis.md` | Genesis: Organ Yazma, Ölçme, Kaldırma, Yeniden Yazma | yeni organ yazarken ve ablasyonda |
| `tohum/12a-genesis-provasi.md` | Genesis Provası: Kendini Geliştirmenin Testi | bir sınıfta organ yaşam döngüsünü canlıya alan aşamanın spec'i yazılırken |
| `tohum/13-memory-ve-zincir.md` | Memory Kuralları ve Zincirli Defterler | yeni memory açarken ve her defter yazımında |
| `tohum/14-repoya-baglanma.md` | Repoya Bağlanma | yeni repoda ve property eklerken |
| `tohum/15-dokumantasyon.md` | Dokümantasyon: Tarihli Sayfalar, Üretilmiş Raporlar, Hedefin Kendi Dokümanı | her sayfa yazarken, her döngüde doküman üretilirken ve her K8 işinde |
| `tohum/16-hafiza-modeli.md` | Hafıza Modeli: Sekiz Hafıza, Tek Defter | yeni hafıza türü önerirken ve her defter şeması değişikliğinde |
| `tohum/17-kas-buyutme-sinyalleri.md` | Kas Büyütme Sinyalleri: Hangi Ölçüm Hangi Organı Doğurur | her döngü sonunda, genesis kuyruğu kurulurken |
| `tohum/18-politika-ve-dinamik-esikler.md` | Politika Dosyası ve Dinamik Eşikler | her kapı kararında, her aşama spec'i dondurulurken ve her eşik değişikliği önerisinde |
| `tohum/18a-politika-baslangic-degerleri.md` | Politika Başlangıç Değerleri: Anayasal Bölüm | kurulumda `policy.json` yazılırken ve bir eşiğin ilk değeri aranırken |
| `tohum/18b-politika-performans-degerleri.md` | Politika Başlangıç Değerleri: Performans Bölümü | etkinleştirmede performans bölümü yazılırken ve bir eşiğin ilk değeri aranırken |
| `tohum/19-olcum-istatistigi.md` | Ölçüm İstatistiği: PASS Ne Zaman Anlamlıdır | her çıkış testi tasarlanırken ve her verdict okunurken |
| `tohum/20-metrikler.md` | Metrikler: Bir Bakım Sistemi Neyi Sayar | `status.md` üretilirken ve her Gözcü değerlendirmesinde |
| `tohum/21-cok-repo.md` | Çok Repo: Bağlanma Modu, Ne Taşınır, Ne Taşınmaz | beyin yeni bir repoya bağlanırken |
| `tohum/21a-kuresel-bilgi-ve-terfi.md` | Küresel Bilgi: Bağlam, Koşul, Sentez ve Terfi | ikinci repo bağlanınca, ithal bilgi kullanılırken ve bir bilgi ya da organ terfi edilirken |
| `tohum/22-dersler.md` | Dersler: Öğrenme Planlayıcıya ve Implementer'a Akar | plan yaparken, düzeltme yazarken |
| `tohum/22a-ders-provasi.md` | Ders Provası: Öğrenmenin ve Kullanmanın Testi | ders görünümünü, merge'ü ya da çok repolu terfiyi getiren aşamanın spec'i yazılırken |
| `tohum/22b-ders-provasi-gercek-beyin.md` | Ders Provası, Gerçek Beyinde: Gizli Havuz, Kalibrasyon, Sınav | ders provası gerçek beyinde koşulmadan önce, aile havuzu yazılırken ve kendini geliştirmenin kanıtı tartışılırken |
| `tohum/22c-ders-provasi-esit-kollar-ve-denemeler.md` | Ders Provası, Gerçek Beyinde, Devam: Eşit Kollar ve Denemeler | prova hakemi (`exit.drill`) ve yargıcı (`harness.drill`) yazılırken, bir prova denemesi açılırken ve bir etki kararı okunurken |
| `tohum/23-yama-degil-mimari-cozum.md` | Yama Değil, Mimari Çözüm | her düzeltme tasarlanırken ve panel faz 4'te |
| `tohum/24-calisma-modeli.md` | Çalışma Modeli: Beyin, Hakem ve Kurucu Nasıl Koşar | Aşama 0 inşasından önce ve her dispatch değişikliğinde |
| `tohum/24a-kurucu-ve-yerlesim.md` | Çalışma Modeli, Devam: Kurucu Başlatıcısı ve Yerleşim | Kurucu başlatıcısını yazarken, beyin reposunu kurarken ve her yerleşim değişikliğinde |
| `tohum/25-kurulum-gunu.md` | Kurulum, Birinci Bölüm: İnşadan Önce | ilk başlatmadan önce, bir kez; her tohum döneminde satır 10b |
| `tohum/25a-kurulum-etkinlestirme.md` | Kurulum, İkinci Bölüm: Aşama 0 Çıkışında Aktarım ve Etkinleştirme | Aşama 0 çıkışının (A) parçası yeşil olduğunda, bir kez; her parti ve aşama çıkışında satır 1; her yeni hedefte satır 3–7 |
| `tohum/26-semalar.md` | Şemalar ve Kanonik Biçimler: Defter, Bulgu, Vaka, Koşu | Aşama 0 inşasında ve her şema değişikliğinde |
| `tohum/26a-arac-imzalari.md` | Araç İmzaları: Aşama 0 ve 1 | araç yazarken ve çağırırken |
| `tohum/26b-semalar-devam.md` | Şemalar, Devam: Bilgi, Organ, Profil, Politika | Aşama 0 inşasında ve her şema değişikliğinde |
| `tohum/26c-semalar-asama-0.md` | Şemalar, Devam: Aşama 0'ın Dosyaları | Aşama 0 inşasında, kurulumda ve operatör dosyası yazılırken |
| `tohum/26d-semalar-pass-satiri.md` | Şemalar, Devam: Aşama 0'ın PASS Satırı ve Kilidin Açılışı | Aşama 0'ın (B) devirlerini ve genesis, merge, PASS ve kök satırlarını yazan kod yazılırken; kilidin açılışından önce |
| `tohum/26f-semalar-nobetci-ve-prova.md` | Şemalar, Devam: Döngünün Nöbetçi, Geri Alma ve Prova Satırları | Aşama 0'ın D7 ve D8'ini ve kopyanın genesis kapısını yazan kod yazılırken |
| `tohum/26e-semalar-asama-1.md` | Şemalar, Devam: Aşama 1'in Parti Tabloları | Aşama 1'de her parti yazılırken ve parti çıkış isteğinden önce; kilidin açılışından önce |
| `tohum/26h-semalar-asama-1-ilk-dilim.md` | Şemalar, Devam: Aşama 1'in İlk Dilimi | Aşama 1'de sıradaki MF ya da parti seçilirken, P1'in MF8'i ve MF9'u yazılırken, Aşama 1'in çıkış satırları ve harness'in politika değerleri okunurken |
| `tohum/26i-semalar-gozcu.md` | Şemalar, Devam: Gözcü'nün Satırları ve Görünümleri | Gözcü (P1 MF7) yazılırken, bir `freeze` satırı okunurken ve kapı bir dondurmayı okurken |
| `tohum/26j-semalar-p1-bulgu-izin-aday.md` | Şemalar, Devam: P1'in Bulgu Yazıcısı, İzin Listesi ve Aday Yolu | P1'in MF8–MF12'si yazılırken ve bir aday paketi, bulgu ya da `accept` satırı okunurken |
| `tohum/26k-semalar-bulgu-durumlari.md` | Şemalar, Devam: Bulgu Durumlarının Yazıcıları | P1 MF8'in durum geçişleri ve P1 MF12'nin karar okuması yazılırken, bir bulgu satırı okunurken |
| `tohum/26l-semalar-rapor-yasam-dongusu.md` | Şemalar, Devam: Raporların Yaşam Döngüsü | bir rapor yazılırken ya da durumu değiştirilirken, bir tohum döneminden sonraki ilk oturumda ve imzalı sonucun rapor uyarıları okunurken |
| `tohum/26m-semalar-p1-kalanlar.md` | Şemalar, Devam: P1'in Kurulmuş Satırlarının Kalanları | P1 MF2–MF4 (`snapshot.make`, `cases.build`, `harness.score`) yazılırken ya da değiştirilirken ve P1'in çıkış isteğinden önce |
| `tohum/26n-semalar-p1-kalanlar-devam.md` | Şemalar, Devam: Test 9 ve 11, Sürükleme Etkinliği, Ertelenenler | P1 MF5 ve MF6 (`harness/offline.py`, `drift/check.py`) yazılırken ya da değiştirilirken, Aşama 1'in bütçe anahtarları adlandırılırken ve P1'in çıkış isteğinden önce |
| `tohum/26o-semalar-ajan-maliyeti-ve-kesinti.md` | Şemalar, Devam: Oturumun ve Ajan Koşusunun Maliyeti, Rakip Kesintisi, Haftalık Kota | bir ajan koşusunun maliyeti ya da bir `cost` satırı okunurken; `previous-session.json`, `mirror.json` ya da `cost-pending.json` okunurken |
| `tohum/26p-semalar-organ-ciktisi-ve-yeniden-kosu.md` | Şemalar, Devam: Organın Çıktısı ve Çalışma-Zamanı Adayının Yeniden Koşusu | P1 MF10–MF12 yazılırken ya da değiştirilirken, bir organın çıktısı ya da bir aday paketi okunurken |
| `tohum/26q-semalar-paket-bulgusu-ve-kosu.md` | Şemalar, Devam: Paketin Bulgusu, Avcı Koşusu ve Puanlamanın Paydası | P1 MF12 ve MF4 (`loop/candidates.py`, `loop/decide.py`, `harness/score.py`) ve `cases.build` yazılırken ya da değiştirilirken, bir paketin `finding`'i ya da bir koşunun puanı okunurken ve P1'in çıkış isteğinden önce |
| `tohum/26r-semalar-organ-dosyasi.md` | Şemalar, Devam: Organın Dosyası, Taşınması ve İmajı | P1 MF1 ve MF9 (`runner/organs.py`, `gate/allowlist.py`) ve `çek`'in organ okuması yazılırken ya da değiştirilirken, bir organ dosyası, `pulled`'ın organları ya da `accept.json` okunurken |
| `tohum/26s-semalar-p3-tablosu.md` | Şemalar, Devam: P3'ün Tablosu | Aşama 1'de P3 seçilirken ya da yazılırken, P3'ün çıkış isteğinden önce ve `fixer.llm`'in çağrı başı frenleri okunurken |
| `tohum/26t-semalar-parti-bitisi-ve-b-kaniti.md` | Şemalar, Devam: Parti MF'sinin Bitişi ve (B)'nin Canlı Kanıtı | bir partinin `done_mf`'i ya da çıkış isteği yazılırken, P1 aktarılırken ve P1'in (B)'si okunurken |
| `tohum/26g-semalar-kurucu-dersi.md` | Şemalar, Devam: Kurucu'nun Dersi ve Ders Dizini | defterine ders yazarken ve `/work/logs/lessons.json` okunurken |
| `tohum/27-sozluk-ve-okuyucular.md` | Sözlük ve Okuyucular | yeni terim ya da dosya eklerken |
| `tohum/27a-okuyucular-hedef-durumu.md` | Okuyucular, Devam: Hedefteki Durum Dosyaları | yeni durum dosyası, bölüm ya da görünüm eklerken |
| `tohum/28-dondurma.md` | Dondurma: Ne Durur, Nasıl Kalkar | Gözcü kararlarında ve her dondurmada |
| `tohum/28a-dondurma-asama-1.md` | Dondurma, Devam: Aşama 1'de Gözcü | Gözcü (P1 MF7) yazılırken ve test 41 okunurken |
| `tohum/29-tohum-koltuklari.md` | Tohum Koltukları: Rakip, Test-Yazıcı, Şerit Yazarı | kurulumda ve Aşama 0 başında |
| `tohum/29a-tohum-vektorleri.md` | Tohum Vektörleri: Değişmeyen Beklenen Çıktılar | zincir, istatistik ve puanlama kodu yazarken |
| `tohum/29b-onyukleme-hakemi.md` | Önyükleme Hakemi: Aşama 0'ın Yargıcı | kurulumda ve Aşama 0 boyunca |
| `tohum/29e-onyukleme-hakemi-devam.md` | Önyükleme Hakemi, Devam: Kurucu Kayıtları, Sır Desenli Metin, Sınav Hatası, Bütçe Durması, Genellik Okuması | Aşama 0 boyunca; Kurucu kaydı itilirken, bir `secret_in_*` reddi okunurken, bir ret sınav hatası sayılınca, bir baş rakip frenine takılınca ve bir #genellik nedeni okunurken |
| `tohum/29c-prova-vektorleri.md` | Prova Vektörleri: Ders Provasının Referans Yargıcı | ders provasının yargıcını (`harness.drill`) yazarken (Aşama 2 partisi) ve ders provası tasarlanırken |
| `tohum/29q-prova-gucu-ve-kalibrasyon.md` | Prova Vektörleri, Devam: Ayırma Gücü ve Ailelerin Kalibrasyonu | ders provası tasarlanırken, tuzak ailesi havuza alınırken ve bir provanın FAIL ya da UNMEASURABLE'ı okunurken |
| `tohum/29d-vektor-gruplari.md` | Tohum Vektörleri, Devam: Aşama 0'ın Grupları ve Genel Koşucu | Aşama 0'ın her mikro özelliğini yazarken ve önyükleme hakeminin vektör koşucusu değişirken |
| `tohum/29f-vektor-arayuzleri.md` | Vektör Arayüzleri: `secrets`, `contained` | Aşama 0'ın MF2 ve MF3'ünü yazarken; bu grupların komutu, girdisi ya da çıktısı değişirken |
| `tohum/29g-vektor-arayuzleri-devam.md` | Vektör Arayüzleri, Devam: `npmlock`, `recipe` | Aşama 0'ın MF5 ve MF6'sını yazarken; bu grupların komutu, girdisi ya da çıktısı değişirken |
| `tohum/29h-vektor-arayuzleri-mf8-13.md` | Vektör Arayüzleri: `k0map` | Aşama 0'ın MF8'ini yazarken; bu grubun komutu, girdisi ya da çıktısı değişirken |
| `tohum/29i-vektor-arayuzleri-mf8-13-devam.md` | Vektör Arayüzleri, Devam: `refs`, `append` | Aşama 0'ın MF9 ve MF10'unu yazarken; bu grupların komutu, girdisi ya da çıktısı değişirken |
| `tohum/29j-vektor-arayuzleri-mf8-13-son.md` | Vektör Arayüzleri, Devam: `root`, `flaky`, `cause` | Aşama 0'ın MF11, MF12 ve MF13'ünü yazarken; bu grupların komutu, girdisi ya da çıktısı değişirken |
| `tohum/29k-vektor-arayuzleri-yol-kurallari.md` | Vektör Arayüzleri, Yol Kuralları: `profile`, `diffguard` | Aşama 0'ın MF4 ve MF7'sini yazarken; bu grupların komutu, girdisi ya da çıktısı değişirken |
| `tohum/29m-vektor-arayuzleri-mf14-18.md` | Vektör Arayüzleri: `revert_drill`, `prompt` | Aşama 0'ın MF14 ve MF15'ini yazarken; bu grupların komutu, girdisi ya da çıktısı değişirken |
| `tohum/29n-vektor-arayuzleri-mf14-18-devam.md` | Vektör Arayüzleri, Devam: `status` | Aşama 0'ın MF16'sını yazarken; bu grubun komutu, girdisi ya da çıktısı değişirken |
| `tohum/29o-vektor-arayuzleri-mf14-18-son.md` | Vektör Arayüzleri, Son: `genesis` | Aşama 0'ın MF18'ini yazarken; bu grubun komutu, girdisi ya da çıktısı değişirken |
| `tohum/29p-kontrol-komutu.md` | Kontrol Komutu: Döngü İşlerinin İlk Adımı | `loop.yml` yazılırken; döngünün her işinde |
| `tohum/29r-is-akisi-yaml-altkumesi.md` | İş Akışı YAML Altkümesi | `loop.yml` yazılırken |
| `tohum/29s-dongu-girdileri.md` | Döngü Girdileri: Beyin, Hedefler, Sigstore | `loop.yml` ve döngünün `çek` ve `yaz` işleri yazılırken |
| `tohum/29t-kendi-harita-denetimi.md` | Kendi Haritası: Beynin Çiziminin Hakem Denetimi | `docs/map/brain.md` ya da üreticisi yazılırken ve bir `self_map_*` bulgusu okunurken |
| `tohum/29u-cikistan-sonra.md` | Çıkıştan Sonra: Sabitlenen SHA ve `main` | Aşama 0'ın (A)'sı kabul edildikten sonra; (B) sürerken, yeni çıkış isteğinde, aktarımda ve `stage-open`'da |
| `tohum/29v-politika-okumasi.md` | Politika Okuması: Anahtarın Yolu ve Döngünün Okumaları | `policy.json`'dan değer okuyan kod ya da test yazılırken ve bir `policy_reads_*` bulgusu okunurken |
| `tohum/29y-dongu-kosulari.md` | Döngünün Koşuları: Kurucu'nun Gördüğü Son Koşular | döngünün koşuları ve `/work/logs/loop-runs.jsonl` okunurken |
| `tohum/29z-cikis-kanaryasi.md` | Çıkış Kanaryası: (B)'den Önce Gerçek Bir Konteyner | çıkış isteği yazılırken, bir `canary:` eksiği okunurken ve `runner.contained`'ın `run` komutu değişirken |
| `tohum/29za-vektor-arayuzleri-asama-1-cikisi.md` | Vektör Arayüzleri: Aşama 1 Çıkışının Sayımı ve Saldırgan Set | `cases.build` ve `exit.sample` yazılırken ve Aşama 1 çıkış partisi tasarlanırken |
| `tohum/29zb-vektor-arayuzleri-p1-durum-dosyalari.md` | Vektör Arayüzleri: P1'in Durum Dosyalı Kökü | P1 MF8'in kökü yazılırken ve `root_files` grubu okunurken |
| `tohum/29zc-vektor-arayuzleri-kopyanin-census-vektoru.md` | Vektör Arayüzleri: Kopyanın `census` Vektörü | kopya hedefin K0 sayımı okunurken ve `census_copy` grubu okunurken |
| `tohum/29zd-vektor-arayuzleri-census-kumesinin-yeri.md` | Vektör Arayüzleri: Koşan Hakemin `census` Kümesinin Yeri | bir hedefin `census` kümesi yazılırken, okunurken ve denetlenirken |
| `tohum/30-guvenlik-katalogu.md` | Güvenlik Kataloğu: İlkeler, Zamanlama, Ortak Kader | her güvenlik işinde, her bildirimde ve yeni bir hedefe bağlanırken |
| `tohum/30a-katalog-erisim-ve-enjeksiyon.md` | Güvenlik Kataloğu I: Erişim, Kimlik, Enjeksiyon, Web | kapsam bu sınıflara dokunduğunda; güvenlik avcısı, Kurucu ve K6 düzeltme işinde |
| `tohum/30b-katalog-kiracilik-ve-graphql.md` | Güvenlik Kataloğu II: Çok Kiracılık, GraphQL, Kaynak Tüketimi | profil `tenancy.model` `none` değilse ya da hedef GraphQL sunuyorsa; güvenlik avcısı ve K6 işinde |
| `tohum/30c-katalog-bellek-sir-tedarik.md` | Güvenlik Kataloğu III: Bellek, Kripto, Sır, Tedarik Zinciri, Hata İşleme, Ajanlar | kapsam bu sınıflara dokunduğunda; hakemin ve beynin kendi denetiminde her zaman |
| `tohum/30d-hedef-guvenlik-profili.md` | Hedef Güvenlik Profili: Tehdit Modeli ve Kural–Test Bağı | yeni bir hedefe bağlanırken, her güvenlik testi bağlanırken ve her K6 işinde |
| `tohum/30e-guvenlik-defteri.md` | Güvenlik Defteri: Zincirli Kayıt, Yaşam Döngüsü, Öğrenme | her güvenlik bulgusunda, düzeltmesinde, testinde ve feragatinde; yeni bir hedefe bağlanırken |
| `tohum/30f-guvenlik-avcisi.md` | Güvenlik Avcısı: Bağımsız, Salt Okunur, Ölçülen | araç kullanan ilk çalışma-zamanı ajanının aktarımında (koltuk), her güvenlik koşusunda ve kanarya tasarlanırken |
| `tohum/31-mimari-ilkeler.md` | Mimari İlkeler Kataloğu: Danışma, Seçim, Kanıt | bir tasarım ya da düzeltme biçimi seçilirken; iki yerde bulunan hata, aynı veriyi isteyen ikinci servis, yeni ekosistem, kaynakla ya da kodla çelişen rapor ve doküman; rakip tekrar ve ikinci kaynak iddiası kurarken |
| `tohum/31a-dogruluk-ve-veri-sahipligi.md` | Mimari İlkeler I: Doğruluk ve Veri Sahipliği | bir gerçek birden çok yerde durduğunda; ikinci servis aynı veriyi istediğinde; rapor kaynakla çeliştiğinde; iki yazar ya da iki tanım bulunduğunda |
| `tohum/31b-tekrar-ve-uyum.md` | Mimari İlkeler II: Tekrar ve Uyum | bir hata iki yerde bulunduğunda; klon dedektörü bir eşleşme bildirdiğinde; ortak bir soyutlama ya da paylaşılan kütüphane önerilirken; rakip tekrar iddiası kurarken |
| `tohum/31c-sinirlar-ve-yapi.md` | Mimari İlkeler III: Sınırlar ve Yapı | modül, servis ya da organ sınırı çizilirken; yeni bir ekosistem (pnpm, poetry, cargo, Go modülleri) desteklenirken; dış ya da eski bir modele bağlanırken |
| `tohum/31d-degisim-durum-olay.md` | Mimari İlkeler IV: Değişim, Durum ve Olaylar | bir işleyici hem veritabanına yazıp hem mesaj yayımladığında; en az bir kez teslim edilen mesaj tüketilirken; birden çok servisi kapsayan iş akışında; defter ve değişmez veri tasarlanırken |
| `tohum/31e-guvenilirlik-ve-evrim.md` | Mimari İlkeler V: Güvenilirlik ve Evrim | paylaşılan bir arayüz (GraphQL alanı, olay, konu, yapılandırma anahtarı) değişirken; eski bir modül değiştirilirken; yapılandırma, politika ve gözlemlenebilirlik incelenirken; bir ilke benimsenip kontrole bağlanırken |
| `tohum/31f-dokumantasyon-ve-bilgi.md` | Mimari İlkeler VI: Dokümantasyon ve Bilgi | bir repo ilk kez haritalanırken; doküman ile kod çeliştiğinde; her K8 işinde; sistem hedefin dokümanını yazmaya ya da üretmeye başlarken |
| `tohum/31g-karar-rehberi.md` | Mimari İlkeler VII: Karar Rehberi | aşağıdaki durumlardan biri ortaya çıktığında, `decision` satırı yazılmadan önce |
| `tohum/31h-catismalar-ve-tarama.md` | Mimari İlkeler VIII: Çatışmalar ve Tarama Sinyalleri | iki ilke aynı durumda farklı yön gösterdiğinde; bir repo ilkeler açısından taranırken; rakip bir tasarımı çürütmeye çalışırken |
| `tohum/CHANGELOG.md` | Değişiklik Günlüğü — Tohum | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-29.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Sekizinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-28.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Yedinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-27.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Altıncı Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-26.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Beşinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-25.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Dördüncü Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-24.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Üçüncü Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-23.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi İkinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-22.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Birinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-21.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yirminci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-20.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On Dokuzuncu Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-19.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On Sekizinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-18.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On Yedinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-17.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On Altıncı Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-16.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On Beşinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-15.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On Dördüncü Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-14.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On Üçüncü Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-13.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On İkinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-12.md` | Değişiklik Günlüğü — Tohum, 2.2'nin On Birinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-11.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Onuncu Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-10.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Dokuzuncu Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-8.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Yedinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-9.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Sekizinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-7.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Altıncı Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-6.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Beşinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-5.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Dördüncü Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-4.md` | Değişiklik Günlüğü — Tohum, 2.2'nin Üçüncü Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-3.md` | Değişiklik Günlüğü — Tohum, 2.2'nin İkinci Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-2.md` | Değişiklik Günlüğü — Tohum, 2.2'nin İlk Kayıtları | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-1.md` | Değişiklik Günlüğü — Tohum, 2.1 ve öncesi | bir sayfanın geçmişi aranırken |
| `tohum/CHANGELOG-arsiv.md` | Değişiklik Günlüğü — Tohum, Dizinin Arşivi | bir sayfanın geçmişi aranırken |

## Aşama 0 — Yürüyen İskelet: İlk Canlı Döngü

| Sayfa | Başlık | Okunma |
|---|---|---|
| `asama-0/00-ozet.md` | Aşama 0 — Yürüyen İskelet: İlk Canlı Döngü | aşama başında |
| `asama-0/01-amac.md` | Aşama 0 §0.1 — Amaç | Aşama 0 çalışırken |
| `asama-0/02-dogruluk-ozellikleri.md` | Aşama 0 §0.2 — Doğruluk özellikleri | Aşama 0 çalışırken |
| `asama-0/03-roller.md` | Aşama 0 §0.3 — Roller | Aşama 0 çalışırken |
| `asama-0/04-hata-seti.md` | Aşama 0 §0.4 — Hata seti (P1'e taşındı) | Aşama 0 çalışırken |
| `asama-0/05-property-ve-sinif-etiketleri.md` | Aşama 0 §0.5 — Property ve sınıf etiketleri (P1'e taşındı) | Aşama 0 çalışırken |
| `asama-0/06-snapshot-uretimi.md` | Aşama 0 §0.6 — Snapshot üretimi (P1'e taşındı) ve çalışma ağacı | Aşama 0 çalışırken |
| `asama-0/07-bulgu-ve-kosu-semasi.md` | Aşama 0 §0.7 — Bulgu ve koşu şeması (P1'e taşındı) | Aşama 0 çalışırken |
| `asama-0/08-kabul-kurali-ve-esleme.md` | Aşama 0 §0.8 — Kabul kuralı, K0 eşlemesi, devir sırası | Aşama 0 çalışırken |
| `asama-0/09-harness-in-kendi-testleri.md` | Aşama 0 §0.9 — Hakemin kendi testleri | Aşama 0 çalışırken |
| `asama-0/10-cikis-testi.md` | Aşama 0 §0.10 — Çıkış testi, (A): pinli SHA'da önyükleme hakemi | Aşama 0 çalışırken |
| `asama-0/10a-cikis-canli-dongu.md` | Aşama 0 §0.10a — Çıkış testi, (B): aktarım ve canlı döngü | Aşama 0 çalışırken ve (A) yeşil olduğunda |
| `asama-0/11-yasaklar.md` | Aşama 0 §0.11 — Yasaklar | Aşama 0 çalışırken |
| `asama-0/12-butce.md` | Aşama 0 §0.12 — Bütçe (kaçak freni; değerleri yalnız operatör değiştirir) | Aşama 0 çalışırken |
| `asama-0/13-teslim-listesi.md` | Aşama 0 §0.13 — Teslim listesi | Aşama 0 çalışırken |
| `asama-0/14-sirali-mikro-ozellikler.md` | Aşama 0 §0.14 — Sıralı mikro özellikler | Aşama 0 çalışırken |
| `asama-0/CHANGELOG.md` | Değişiklik Günlüğü — Aşama 0 | bir sayfanın geçmişi aranırken |

## Aşama 1 — İlk Adapter: Lint (K0), Döngü En Basit Hâliyle

| Sayfa | Başlık | Okunma |
|---|---|---|
| `asama-1/00-ozet.md` | Aşama 1 — İlk Adapter: Lint (K0), Döngü En Basit Hâliyle | aşama başında |
| `asama-1/01-amac.md` | Aşama 1 §1.1 — Amaç | Aşama 1 çalışırken |
| `asama-1/02-dogruluk-ozellikleri.md` | Aşama 1 §1.2 — Doğruluk özellikleri | Aşama 1 çalışırken |
| `asama-1/03-girisler.md` | Aşama 1 §1.3 — Girişler | Aşama 1 çalışırken |
| `asama-1/04-roller.md` | Aşama 1 §1.4 — Roller | Aşama 1 çalışırken |
| `asama-1/05-dongu-adim-adim.md` | Aşama 1 §1.5 — Döngü, adım adım | Aşama 1 çalışırken |
| `asama-1/06-sirali-mikro-ozellikler.md` | Aşama 1 §1.6 — Sıralı mikro özellikler | Aşama 1 çalışırken |
| `asama-1/07-harness-olcumu.md` | Aşama 1 §1.7 — Harness ölçümü | Aşama 1 çalışırken |
| `asama-1/08-cikis-testi.md` | Aşama 1 §1.8 — Çıkış testi (hepsi birlikte PASS) | Aşama 1 çalışırken |
| `asama-1/09-yasaklar.md` | Aşama 1 §1.9 — Yasaklar | Aşama 1 çalışırken |
| `asama-1/10-butce.md` | Aşama 1 §1.10 — Bütçe (kaçak freni; değerleri yalnız operatör değiştirir) | Aşama 1 çalışırken |
| `asama-1/11-sonuc-ne-soyler.md` | Aşama 1 §1.11 — Sonuç ne söyler | Aşama 1 çalışırken |
| `asama-1/12-teslim-listesi.md` | Aşama 1 §1.12 — Teslim listesi | Aşama 1 çalışırken |
| `asama-1/13-aktarim-partileri.md` | Aşama 1 §1.13 — Aktarım partileri | Aşama 0 çıkışından sonra, her parti yazılırken ve aktarılırken |
| `asama-1/13a-hata-seti.md` | Aşama 1 §1.13a — P1: Hata seti | P1 partisi yazılırken ve Aşama 1 çalışırken |
| `asama-1/13b-property-ve-sinif-etiketleri.md` | Aşama 1 §1.13b — P1: Property ve sınıf etiketleri | P1 partisi yazılırken ve Aşama 1 çalışırken |
| `asama-1/13c-snapshot-uretimi.md` | Aşama 1 §1.13c — P1: Snapshot üretimi | P1 partisi yazılırken ve Aşama 1 çalışırken |
| `asama-1/13d-bulgu-ve-kosu-semasi.md` | Aşama 1 §1.13d — P1: Bulgu ve koşu şeması | P1 partisi yazılırken ve Aşama 1 çalışırken |
| `asama-1/13e-puanlama-ve-metrikler.md` | Aşama 1 §1.13e — P1: Puanlama ve metrikler | P1 partisi yazılırken ve Aşama 1 çalışırken |
| `asama-1/CHANGELOG.md` | Değişiklik Günlüğü — Aşama 1 | bir sayfanın geçmişi aranırken |

## Aşama 4 — LLM Avcı: Mantık Hataları (K5), Kalıpsız

| Sayfa | Başlık | Okunma |
|---|---|---|
| `asama-4/00-ozet.md` | Aşama 4 — LLM Avcı: Mantık Hataları (K5), Kalıpsız | aşama başında; Aşama 3 PASS alınca yeniden yazılır |
| `asama-4/01-amac.md` | Aşama 4 §4.1 — Amaç | Aşama 4 çalışırken |
| `asama-4/02-dogruluk-ozellikleri.md` | Aşama 4 §4.2 — Doğruluk özellikleri | Aşama 4 çalışırken |
| `asama-4/03-girisler.md` | Aşama 4 §4.3 — Girişler | Aşama 4 çalışırken |
| `asama-4/04-roller.md` | Aşama 4 §4.4 — Roller | Aşama 4 çalışırken |
| `asama-4/05-avci-bildigi-ve-ciktisi.md` | Aşama 4 §4.5 — Avcının bildiği ve çıktısı | Aşama 4 çalışırken |
| `asama-4/06-kosu-protokolu.md` | Aşama 4 §4.6 — Koşu protokolü | Aşama 4 çalışırken |
| `asama-4/07-panel-ve-oracle.md` | Aşama 4 §4.7 — Panel, oracle ve kalıcı düzeltme | Aşama 4 çalışırken |
| `asama-4/08-cikis-birinci-kapi.md` | Aşama 4 §4.8 — Çıkış testi, birinci kapı: isabet | Aşama 4 çalışırken |
| `asama-4/09-cikis-ikinci-kapi.md` | Aşama 4 §4.9 — Çıkış testi, ikinci kapı: maliyet inişi | Aşama 4 çalışırken |
| `asama-4/10-yasaklar.md` | Aşama 4 §4.10 — Yasaklar | Aşama 4 çalışırken |
| `asama-4/11-butce.md` | Aşama 4 §4.11 — Bütçe (başlangıç; yalnız operatör değiştirir) | Aşama 4 çalışırken |
| `asama-4/12-sonuc-ve-teslim.md` | Aşama 4 §4.12 — Sonuç ne söyler ve teslim listesi | Aşama 4 çalışırken |
| `asama-4/13-sirali-mikro-ozellikler.md` | Aşama 4 §4.13 — Sıralı mikro özellikler | Aşama 4 çalışırken |
| `asama-4/CHANGELOG.md` | Değişiklik Günlüğü — Aşama 4 | bir sayfanın geçmişi aranırken |
