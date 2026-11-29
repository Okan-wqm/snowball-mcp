# Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Beşinci Kayıtları

Tarih: 2026-11-29 · Sürüm: 2.2
Okunma: bir sayfanın geçmişi aranırken
Çapa: git geçmişi ve zincirdeki spec hash satırları

- 2.2 (2026-11-29, E757–E758; tohum dönemi AR; seed-109 ve seed-110'a rapor masası uzlaşısı). **İlk iş** (`25` 10b).
  Teslimden itibaren önyükleme hakeminin hiçbir denetimi kırmızı olmaz: bu dönem yalnız `29j`'nin ve `29u`'nun sonunu
  değiştirir; ne bir tablo, ne bir vektör, ne hakemin kodu değişir. Kurucu'nun bugünkü işi sürer, sırası
  `CHANGELOG-14`'ünkidir. Sahibin kuralı: hiçbir şey gevşemez; iki panelin önerileri de sıkılaştırmadır. Ayrıştıkları
  yerde operatör (sahibin yetkisiyle) okunmamış olguyu geçirmeyen, kanıtsız işi geri almayan seçeneği ve daha sıkı
  kimlik kuralını aldı; alınmayanın satırı "seçilmedi: operatör kararı (kayıt)" der. Sıkılaştırmalar (sahibe
  bildirilir): `build_ok`'u okunmamış ya da doğru okunup lint toplamları okunmamış `green` ya da `flaky` karar bitmez
  (`build_break` ve `lint_regression` yine aynı devirde geri alınır), kurulanın onu geçti sayan `sentinel` satırı
  kapanır; eksik araç, taraf ya da boş eşlem okunmamıştır (`29j:64-80`, E758); `brain/c/<id>`'ye inebilen her aday
  `26p:38`'in noktasız kimliğindedir, noktalı hazır aday `koş`'ta `candidate_id_invalid` (`29u:63-72`, E757). Gevşetme
  yok; sahip kararı gerekmez; yapım Kurucu'nundur. Yanıtlanan raporlar (Opus ve Sonnet paneli, iki panelin madde
  satırları birleşik); her madde raporun yazıldığı hâliyle, kendi etiketiyle bir satırdır:
  `seed-109-the-closed-read-s-id-is-a-candidate-id-and-two-forms-of-candidate-id-stand` → `29u:63-72`:
  - evidence_test (`29u:49-51`, `26p:38-40`, `CANDIDATE_ID`, `ID`; `ClosedPulls`): teyit edildi, satırlar uyar;
    `kos.py:203` noktalı, `candidate_rerun.py:79` noktasız; koşulmadı (Opus ve Sonnet); test cevapla değişir (Opus);
  - dayanak (`29u:50-51`, "`<id>` aday kimliğidir"): biçim adlandırılmamış, `29u:61` `26p:37-39`'a gönderir
    (Sonnet); yanıtlandı: `:50`'nin `<id>`'si `26p:38`'in biçimindedir (`29u:63-66`; Opus);
  - iki biçim (çalışma-zamanı noktasız, hazır aday noktalı olabilir, aynı `target.land`): kodla teyit edildi
    (`cek.py:180-182`, `26r:15-17`; Sonnet); yanıtlandı: hazır aday da `26p:38`'in biçimindedir, başka `<cid>`
    `koş`'ta `candidate_id_invalid`, yalnız o adayın; organ kimliği değişmez (`29u:66-71`; Opus);
  - boşluk (korumanın biçimi söylenmez): yanıtlandı: `26p:38`'inki (Opus); Sonnet'in "geniş biçim"i: seçilmedi:
    operatör kararı (kayıt);
  - arada (koruma geniş biçimi alır, dal adı olmayanı reddeder): son biçim olarak reddedildi: kümesinden geniş koruma
    karar verilmemiş kimliği alır (Opus); kurulduğu gibi benimseme (Sonnet): seçilmedi: operatör kararı (kayıt);
    kurulan dal adı reddi dar biçimin içinde kalabilir (Opus); Sonnet'in düzeltmesi (`..`, sondaki `.`, `.lock`
    inişte reddedilir, karara dönmez; okumadan, koşulmadı): hepsinde nokta vardır, tek biçim kapatır (`29u:69-70`);
  - çalışma-zamanı (noktalı kimliği `koş` reddeder): teyit edildi, değişmez (Opus ve Sonnet); koruma da reddeder (Opus);
  - soru (a) (her aday için `26p:38`): seçildi (`29u:63-72`; Opus); bedel: yedi hazır adayda nokta yok (beyin
    `64b9829`'da yeniden okundu); Sonnet'in reddi: seçilmedi: operatör kararı (kayıt);
  - soru (b) (kurulduğu gibi geniş biçim): reddedildi (Opus); Sonnet'in seçimi ve T2: seçilmedi: operatör kararı
    (kayıt); T2'nin üç sınıfı tek biçimle kapanır;
  - "hiçbir şey kırmızı değil": teyit edildi, engellemez (Opus ve Sonnet).
  `seed-110-a-red-verdict-beside-an-unread-fact-or-with-no-red-test-has-no-cause-the-pages-agree-on` → `29j:64-80`:
  - evidence_test (`07:33-39`, `26f:11-14`, `29j:53-60`; `tests.test_revert.Assess`): satırlar uyar, yalnız `26f:11-14`
    bir satır kaymıştır, paragraf `26f:12-15`'tir (raporun güncellemesi de öyle der); komut yazıldığı gibi koşmadı,
    tutan biçim `discover -s tests -p 'test_revert.py' -k Assess`; sayfa değişmez (Opus ve Sonnet);
  - giriş (D7'nin iki girdisi): yanıtlandı: sayfaların uzlaştığı tek okuma `29j`'dedir (Opus ve Sonnet);
  - (1) durum (testini adlandıran doğrulanmış `red`, okunmamış olgu): yanıtlandı: çelişki gerçektir; `07:36-37`'nin
    "`unknown` dışında"sı `red` olmayan kararındır (seed-065; `29j:79-80`) (Opus ve Sonnet); `null`'lar okundu (Sonnet);
  - (1) a (`unknown` ile geri almak lafzı bozar): yanıtlandı, benimsendi: `unknown` ile de geri alınır, okuma `29j`'de
    (Opus ve Sonnet);
  - (1) b (olguyu beklemek): reddedildi: hiç bitmez (`26f:14`, `26f:20-22`), `03d9251` kurmuştu (Opus ve Sonnet);
    bekleyişi sınırlayan sayfa yok, `07:70-71` o durumu borç sayar (Sonnet);
  - (1) c (okunan olguların nedeni, `test_regression`): reddedildi: okunmamış `build_ok`'u doğru okur; rakip yeniden
    üretti (`repro:fca26c549304a4f7`), `73e96d2`'nin reddi durur (Opus ve Sonnet);
  - (1) inceleme (üç koşu üçünü de bir sayfaya karşı saydı): yanıtlandı: `29j`'deki metin tek okumadır (Opus ve
    Sonnet); Opus'un "(3) geri alınır"ı: seçilmedi: operatör kararı (kayıt);
  - (1) kurulan (okunan olguların ilk nedeni; artık durmaz): not edildi; `52574e0`'ın neden hesabı cevaptır (Opus ve
    Sonnet); olgu `yaz` satırında `null` kalır (Sonnet); `facts_unread` dönerse kurulduğu gibi (Opus);
  - (1) soru (olgu okunmadan mı, hangi nedenle): yanıtlandı: aynı devirde; `build_ok` okunmamış `unknown`, yanlış
    `build_break`, doğru ve toplamlar okunmamış `unknown` (`29j:69-73`; Opus ve Sonnet); okunmuş aracın artışı
    `lint_regression`, eksik araç, taraf ya da boş eşlem okunmamış (PR #46 incelemesi M2);
  - (2) durum (dört sonuçsuz koşu, `red []`): yanıtlandı: ulaşılır, baş için belirlenimli (Sonnet); `red`'dir (Opus);
  - (2) kurulan (`unknown` ile geri alınır): kurulduğu gibi benimsendi (Opus ve Sonnet);
  - (2) soru (geri alınır mı, bitmemiş mi, kırmızı değil mi): yanıtlandı: geri alınır, sonu geri alma satırıdır
    (`29j:74-75`; Opus ve Sonnet); "kırmızı değil" reddedildi: sıfır sonucu geçti okur; "bitmemiş" reddedildi: baş her
    devir yine sonuç vermez, sonraki her merge'ü tutar (Sonnet);
  - testler (cevapla değişecek iki test): not edildi: ikisi de yok, testler Kurucu'nundur (Opus ve Sonnet); okunmamış
    olgulu, nedeni `unknown` olan `green`/`flaky` satırları "karar yok" olur, kırmızıların tuttuğu değişmez (Sonnet);
  - güncelleme (yapım `52574e0`'a döndü): teyit edildi; değişen yalnız okunmamış olgulu `green`/`flaky` (Opus); son
    cümlesi kapanan gevşekliktir (Sonnet);
  - (3) durum (okunmamış olgulu `green`/`flaky`): yanıtlandı: olgu `07:37-38`'in nedenini saklayabilir (Opus ve Sonnet);
  - (3) soru (biter mi, bitmeden mi kalır): yanıtlandı: `build_break` ve `lint_regression` aynı devirde geri alınır
    (`07:37-38`; PR #46 incelemesi M1); değilse bitmez: `rerun` gibi karar yok, satır ve geri alma yok, baş sonraki
    devirde okunur (`29j:76-78`; Sonnet); bitirmek reddedildi (Opus ve Sonnet); okunmamış olguda geri almak reddedildi:
    sayfada olmayan tetik, hakemin okuma hatası geri alma sayılır (Sonnet); Opus'un "aynı devirde o nedenle geri
    alınır"ı: seçilmedi: operatör kararı (kayıt);
  - (3) devir (kaç devir): yanıtlandı: hiçbir devir sayısı geçti diye bitirmez; geri alma ya da sert duruşla biten
    bir sınır yeni bir sayıdır, tutulan nöbetçi canlı görüldükten sonraki ilk döneme ertelendi (Sonnet); Opus'un
    "beklenen devir yok"u: seçilmedi: operatör kararı (kayıt);
  - (3) inceleme (bitirmek `07:37-38`'e, bitirmemek `26f:12-15`'e karşı): yanıtlandı: ikisi birlikte okunur, bitiş iki
    olgunun okunmasını ister (Opus ve Sonnet);
  - kapanış ((3) eklendi): yanıtlandı: üçü de (Opus ve Sonnet).
  seed-110 Kurucu'nun engellenmiş maddesini yanıtlar, seed-109 engellemez; `29j:1-62`, `29u:1-61` yer değiştirmedi.
