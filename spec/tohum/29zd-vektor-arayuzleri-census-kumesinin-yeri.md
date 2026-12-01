# Vektör Arayüzleri: Koşan Hakemin `census` Kümesinin Yeri

Tarih: 2026-12-01 · Sürüm: 2.2 · Durum: taslak · Sahibi: operatör
Okunma: bir hedefin `census` kümesi yazılırken, okunurken ve denetlenirken
Çapa: `setup/summary.json` (`targets[].census`); `seed/bootstrap/vectors/vectors.json` (`census`, `census_copy`)

---

**Koşan hakem bir hedefin `census` kümesini nerede bulur, ikinci okuma** (rapor masası uzlaşısı (2026-12-01),
seed-113; operatör kararı, sahibin yetkisiyle, sahibin gevşetmeme kuralı altında; iki sıkılaştırma, hiçbir şey
gevşemez). `29za:40-43`'ün kümenin yerini söyleyen sözlerinin ("kendi ağacında hedefin `kind`'ıyla anahtarlı tutar";
"Hiçbir dosya okunmadığı için dosya ya da anahtar adı yoktur") yerine geçer; `29za:44-58`, puanlayıcının kuralları
(`26q` (10)) ve `29e` durur. O sözler `29e:55-64` ile birlikte tutulamazdı: hakemin ağacı `referee/`'dir (`26c:39`,
`25a:15`) ve kopyanın kümesinin yedi kural kimliği genelliğin aradığı bir adı taşır (`29zc:50-52`).
- (1) **Biçim.** Küme operatörün verisidir, hakemin tarafında, hedef başına: `setup/summary.json` `targets[].census` =
  `{tool, vector, rules: [{rule_id, units: [..]}]}`, tam bu anahtarlar; `safety_paths` gibi isteğe bağlıdır (`26c:32`).
  `tool` tek araçtır (`29za:24-25`); `vector` kümenin yapıldığı tohum grubudur (oyuncakta `census`, kopyada
  `census_copy`); `rule_id` aracın kendi kimliğidir, vektörün komutunun taşıdığı gibi (`29zc:20`); `units` kuralın
  etkin olduğu birimlerdir, her biri hedefin `unit_candidates`'inden (`26c:33`), ya her kuralda ya hiçbirinde
  (oyuncakta yok).
- (2) **Yazan.** Yalnız operatör, o hedefin tohum vektör grubundan, grubu commit'leyen ya da değiştiren tohum dönemini
  teslim eden adımda; kümeyi yalnız böyle bir dönem değiştirir. Kurucu beyin reposuna yazar, hakem reposuna yazmaz
  (`01a:30`); aktarım `setup/`'ı olduğu gibi tutar (`25a:15`). Koşuda hiçbir beyin dosyası, çağıran, politika,
  `state_root`, vektör dosyası ya da hedef kaynak değildir (`29za:41-42` ve `:44-46` durur).
- (3) **Okuyan.** Döngü ve çıkış hizmet ettikleri hedefin kümesini işin checkout'undaki `setup/summary.json`'dan,
  `targets[]`'ın tek okuyucusuyla okur (`29s` "Hedefler"); başka yerden, çağırandan asla (`29za:44-46`). `referee/`
  hiçbir hedefin kümesini tutmaz: türe göre tablo yok, oyuncağınki de yok (yedisi de taşınır, her tür için tek kural),
  kural başı birim tablosu yok; `kind` küme seçmez. `referee/` puanlayıcıyı ve kütüphaneyi tutar.
- (4) **Kanıt.** Bir başı yargılayan her `pull`'da önyükleme hakemi, `vectors_sha256`'yı tuttuğu gibi (`01c:62-63`), her
  `targets[].census`'u `vector`'ünün adlandırdığı gruba eşit tutar. Grup yapıldığı hedefe adla değil, türü ve
  `base_sha`'sıyla bağlıdır (`census` `base_sha`'sı boş oyuncağa, `29za:9-11`, `29o:45-46`; `census_copy` `29zc:10`'un
  `base_sha`'sındaki kopyaya) ve önceki bir hedef onu adlandırmamıştır; aynı araç, kural kimlikleri ve birimleri. Fark
  ya da durduğu hedefe bağlı olmayan grup koşuyu operatörün nedeniyle durdurur: `census_set_differs:<hedefin sırası>`;
  içinde kural kimliği ya da ad yoktur (`29e:62-63`), Kurucu'ya ret sayılmaz (`25:65-67`).
- Her çıkış isteğinde kendine bağlı grubu olan ve `census`'u olmayan hedef kırmızı çıkış nedenidir,
  `census_missing:<sıra>`: çıkış aktarılamaz. Veri operatörün olduğundan Kurucu'nun ret serisine sayılmaz.
- Koşunun raporu saydığını gösterir: `census.rules_total` (`26b:43`; oyuncakta 7, `29za:11`; kopyada 186, `29za:66`)
  ve raporun yanında `census_sha256`, saydığı `census` nesnesinin RFC 8785 baytlarının sha256'sı (`26b`'nin alanları
  durur). Özetin sha256'sı zaten her imzalı sonuçtadır (`25:62-64`).
- Birimler karşılaştırılabilsin diye tohum vektörünün her `census_copy` vakası `purpose`'un yanında yapılı bir `units`
  anahtarı taşır (operatör verisi; `vectors_sha256` onunla değişir); `census` grubu değişmez.
- (5) **Eksik, bozuk, değişmiş.** Döngüde `census`'u olmayan hedefin sayımı yoktur, hükmü asla `PASS` değildir
  (`29za:47-49`). (1) olmayan, iki araçlı, kuralsız, bir kuralı iki kez ya da `units`'i yalnız bazı kurallarda taşıyan
  küme `census_invalid`'dir: sayılmaz, hükmü asla `PASS` değildir (`29za:50-52`); önyükleme hakemi onu okurken koşuyu
  durdurur (operatör dosyası, `26c`). Okunamayan özet `summary_unreadable`'dır (beyin `33e4607`,
  `referee/loop/cek.py:156-157`, `:171-172`). Yargılanan bir `pull`'dan sonra değişen küme bir sonrakinde (4) ile
  yakalanır; Kurucu onu (2) gereği değiştiremez. `29za:13` gücünü korur: düşen kural kimin düşürdüğüne bakmadan
  kırmızıdır.
- (6) **Genellik değişmez.** `29e:55-64` yazıldığı gibi `referee/` altındaki her dosyada okunur, testler ve tutulan
  mutantlar dahil; bir ad, dosya, sözcük ya da kodlama için istisna yoktur; tanımlayıcı listesi değişmez.

**Reddedilenler.** Kural kimliklerinin özeti, bölünmüş ya da kodlanmış kimlik (raporun (i)'si ve (b) okunuşu):
denetimden saklanmaktır, beynin `tests/generality.py`'sinin belge dizgisi onu denetimin göremediği olarak adlandırır.
Yedi kuralı düşürmek ((ii)): `29za:13` onu kırmızı sayar. Bir sözcüğün ya da veri dosyasının muafiyeti ((c)):
#genellik'in gevşetilmesidir, yalnız sahibindir, sayfalar onu gerektirmez. Dönemden önce yeni bir çıkış isteği ((iv)).
`setup/` altında sha256'sıyla adlandırılmış ayrı bir dosya ((a)'nın ikinci biçimi): ikinci bir yer, kazanç yok.
Raporun (iii)'sü (1)-(3) ile cevaplanır: tek yer, yasak yerlerden biri değil.

**Addan geniş.** Küme hedef başınadır: herhangi bir türden ikinci hedefin kendi `census`'u ve kendi vektör grubu olur;
onlar olmadan sayımı yoktur, hükmü asla `PASS` değildir. Bir grup tek bir hedefin kümesidir.

**Kapsamadığı.** Kütüphanenin bir kural için hangi operatörleri tuttuğu (`29za:12-13`, `:24-25`); iki aracın rapor
biçimi (ertelendi, `29za:50-53`); tohumun vektörü kopyanın kural kimliklerini operatör verisi olarak tutar (`29zc`);
Kurucu'nun push öncesi ad denetimi Kurucu'nundur.

**Kurulduğu gibi benimsenen** (beyin `33e4607`; her satır açılıp okundu). Puanlayıcının arayüzü
`report(..., census, enabled_in)` (`referee/harness/score.py:387-389`) ve biçim denetimleri, `census_invalid`: tek
araç değil, kural yok, bir kural iki kez, birimler kümeye uymuyor (`:276-301`); küme verilmezse hüküm `PASS` değil
`census_vector_absent`'tır (`:434-435`). Artık `targets[].census`'tan okunan kümeyi alırlar. Kümenin bugünkü tek canlı
kullanımı `referee/loop/cek.py:353`'tür (önerinin `rules`'u); kaynağı hizmet edilen hedefin alanı olur, türün tablosu
değil. Puanlayıcının çağırandan aldığı `--census` yalnız iki dosyalı vektör komutunundur (`29za:44-46`).

**Tohum ve operatör verisi.** Önyükleme hakemi `targets[].census`'u kabul eder ve biçimini (5) denetler; kabul
etmeseydi anahtarı yazmak her koşuyu durdururdu. (4)'ün iki denetimi onundur. Sıra: önce tohum dönemi teslim edilir;
operatör iki hedefin `census`'unu (oyuncak 7 kural, kopya 186 kural birimleriyle, vektörden) hakem reposunun
`setup/summary.json`'una aynı STOP penceresinde, STOP kalkmadan yazar; arada başı yargılayan hiçbir `pull` koşmaz.
Canlı döngünün aktarılmış Aşama 0 ağacı `targets[]` girdisini adlandırdığı anahtarlarla okur, yeni anahtarı reddetmez.
