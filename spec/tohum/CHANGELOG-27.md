# Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Altıncı Kayıtları

Tarih: 2026-11-30 · Sürüm: 2.2
Okunma: bir sayfanın geçmişi aranırken
Çapa: git geçmişi ve zincirdeki spec hash satırları

- 2.2 (2026-11-30, E759; tohum dönemi AS; seed-111'e rapor masası uzlaşısı). **İlk iş** (`25` 10b). Teslimden itibaren
  önyükleme hakeminin hiçbir denetimi kırmızı olmaz: bu dönem yalnız `26r`'nin sonunu değiştirir; ne bir tablo, ne bir
  vektör, ne hakemin kodu değişir. Kurucu'nun bugünkü işi sürer, sırası `CHANGELOG-14`'ünkidir. Sahibin kuralı: hiçbir
  şey gevşemez. İki panel de Kurucu'nun geri çekilen yapımını kurulduğu gibi benimser; ayrıştıkları tek yerde operatör
  (sahibin yetkisiyle) `valid: false`'ın yanında `status: ok` bırakmayanı aldı, alınmayanın satırı "seçilmedi: operatör
  kararı (kayıt)" der. Sıkılaştırma (sahibe bildirilir): çağrılmış organın girişinin her 126 ya da 127 çıkışı geçerli
  olmayan koşudur, son nedeni `entry_not_runnable` (`ok` olacak koşunun `status`'u da), hiçbir şey tutulmaz,
  `26p:21` onlara ulaşmaz (`26r:54-80`, E759); başlamamış girişin geçerli okunması kapanır. Adın kökeni: beyin
  `caa0d06` (`referee/runner/organs.py:76-77`), `2ce0115` o yapımı geri çekti; raporun bugünkü JSON'u ilk güncellemeyi
  taşımaz. Gevşetme yok; sahip kararı gerekmez; yapım Kurucu'nundur. Yanıtlanan rapor (Opus ve Sonnet paneli, iki
  panelin madde satırları birleşik); her madde raporun yazıldığı hâliyle, kendi etiketiyle bir satırdır:
  `seed-111-an-organ-whose-language-the-image-lacks-has-a-valid-run-as-built-and-26r-says-not-valid` → `26r:54-80`:
  - evidence_test (`26r:47-51`, `26r:11-13`, `contained.py`, `organs.py:117-136`): okundu, uyar; beyin `18e30dc`'de
    `contained.py:815` `valid=status == "ok"`, `:153` `NOT_RED_EXITS`, `:798-799` yalnız 125 `runner_fault`,
    `organs.py:121-140` hükmü olduğu gibi taşır (Opus); `26r:11-13` kaymıştır: cümle `26r:10-11`'de, İmaj'ın "kurulduğu
    gibi"si `:45`'te (Sonnet); koşulmadı (Opus ve Sonnet);
  - dayanak (`26r:49-50`, "nedeni koşununkidir"): teyit edildi (Sonnet); sonraki satırla yanıtlandı (Opus);
  - kurulduğu gibi (sayfa her maddeyi kurulduğu gibi, sıkılaştırma değil der; uyuşmaz): yanıtlandı (`26r:75-76`):
    `:49-50` yazıldığında yapım değildi, seed-073 (d)'nin yapımında böyle kural yoktu (Opus); madde sıkılaştırmadır,
    cümle onun için düzeltildi (Opus ve Sonnet); `:49-50`'yi yapıma uydurmak reddedildi: gevşetir (Sonnet); `:10-11` ve
    `:45` düzenlenmedi, satır kaymaz (Opus);
  - girdi (`['node', 'adapters/x/main.js']`, node'suz imaj, 127 ya da 126, `ok`, `valid` doğru, çıktı tutulur; beklenen:
    geçersiz ve neden): okumayla teyit edildi (`contained.py:798-815`, `organs.py:136-140`, `kos.py:332-339`; Sonnet);
    yanıtlandı (`26r:64-70`): beklenti durur; `valid` yanlış, `reasons` `entry_not_runnable` ile biter, `exit` 127,
    `output {sha256: null, reasons: [run_invalid]}` (`26p:24`), devir sürer (`26p:26-27`) (Opus ve Sonnet); `status`
    `entry_not_runnable` (Sonnet);
  - (1) soru (hangi neden; durumlar `ok`, `runner_fault`, `limit_hit:*`, `breach:in_changed`, `unreadable_output`):
    yanıtlandı (`26r:64-70`): `entry_not_runnable`, Kurucu'nun adı, `red_control_green`'den sonra, kurulduğu gibi
    (`organs.py:76-77`, `:145`, `tests/test_organs.py:274-278`; Opus ve Sonnet); koşunun `status`'u odur, `reasons`
    onunla biter, durum listesi teyit edildi (`contained.py:66-69`), durum yalnız çağrılmış organın koşusunadır
    (Sonnet); "durumlar değişmez, koşu `ok` kalır" (Opus): seçilmedi: operatör kararı (kayıt); neden çağrılmış koşunun
    girdisindedir, çağrının reddi ya da tanımın nedeni değil (Opus); `runner_fault` reddedildi: 125'in, kesintinin adı
    (`29t:40`, `29v:64`); iki koda tek ad, kod `exit`'te (Sonnet);
  - (1) ad (ad bir arayüz sözcüğüdür, sayfa vermiyor): yanıtlandı: ad sayfadadır (`26r:64`; Opus ve Sonnet); operatörün
    sözcüğü, sahip maddesi değil; organ koşusunun dizin nedeni, kapı nedeni ya da `cause` değil (`26r:80`; Sonnet);
  - (2) soru (her 126/127 mı, yalnız docker'ın başlatamadığı mı): yanıtlandı (`26r:57-63`): **her** biri (Opus ve
    Sonnet); çalışma ortamının kodları (docker, kabuk, `env`; `contained.py:91-92`, `:826`; Opus); "yalnız docker'ın
    başlatamadığı" reddedildi: `26r:49-50`'yi gevşetir, başlamış sarmalayıcıyı açık bırakır, ikinci bir işaret ister
    (Opus); her ikinci işaret reddedildi: stderr metni (yalnız hash'i var), sarmalayıcı, yoklama ya da bayrak
    (`26r:19-20`, `check_argv`), "`/out`'ta ve stdout'ta hiçbir şey yok" (daha gevşek), imaj yoklaması (dil alanı yok)
    (Sonnet);
  - (2) kabuk (başlamış giriş de 126 ya da 127 ile bitebilir, aracı eksik betik): teyit edildi; o örnek `26r:49-50`'nin
    durumudur, iki sayfaya göre de geçersiz; kaybolan yalnız kendi nedeniyle 126/127 ile biten giriş, bedel adlandırıldı
    (`26r:73-74`; Sonnet);
  - (2) kırmızı (`NOT_RED_EXITS` ikisini de arıza sayar): teyit edildi (`contained.py:153`, `:826`), emsal olarak
    benimsendi, `contained.py:798` (125) ve `29d:20` ile; `NOT_RED_EXITS` değişmez (Sonnet); sonuç saymaz (Opus);
  - testler (hiçbir test kurulan cevabı doğru diye tutmaz; `organs.py`'nin notu raporu adlandırır): yanıtlandı: testler
    sayfayı izler, Kurucu'nundur; `caa0d06`'nın testleri ve mutantları cevaba uyar (Opus); `2ce0115`'in
    `CalledTest.test_an_entry_that_started_and_ended_126_or_127_is_a_valid_run`'ı tersini tutar, `organs.py:46-49`'un ve
    `kos.py`'nin notları yapımla değişir (Opus ve Sonnet);
  - güncelleme, yapım (126/127 ile biten her organ koşusu geçersiz diye kuruldu, geri çekildi): kurulduğu gibi
    benimsendi: iki kod, kontrolünkinden sonra tek neden, `exit` durur, hiçbir şey tutulmaz (`caa0d06`:
    `organs.py:76-77`, `:144-145`, `kos.py:333-335`; Opus ve Sonnet); düzeltme: `status` nedeni taşır, yapımda
    `status: ok` ile `valid: false` yan yana dururdu (`test_organs.py:270`; Sonnet); geri çekme o günün sayfalarına göre
    doğruydu (Opus);
  - güncelleme, tutma (yapım `26p:21`'i bozar, başlayıp 127 ile biten giriş çıktısını kaybeder): yanıtlandı
    (`26r:71-74`): bilerek kaybeder; `26p:21` geçerli koşuyu söyler; `contained.py:798`'in 125'teki bedeli; `26p:24`'ün
    listesi örnektir (Sonnet); istisna `26r`'de, `26p` 80 satır, düzenlenmedi (Opus);
  - güncelleme, keskin (tek koşu ve kodla `26r:49-50` ile `26p:21` birlikte tutulamaz, başka işaret yok): yanıtlandı:
    doğru; sıkı ve gevşemeyen `26r:49-50` kazanır, işaret gerekmez (Opus ve Sonnet); ayırma reddedildi: gevşetir,
    sarmalayıcıyı açık bırakır, kod, stdout ve stderr dışında işaret ister (Opus);
  - güncelleme, neden (`26r:50` nedeni koşununki sayar, durumlarda yok): yanıtlandı (`26r:64-70`): bir durum eklenir
    (Sonnet); "`runner.contained`'ın durumları değişmez" (Opus): seçilmedi: operatör kararı (kayıt);
  - güncelleme, şimdiki yapım (geçerli, kod girdide, çıktı tutulur; `CalledTest` bağlar): yanıtlandı: cevabın yerini
    aldığı davranış (Opus ve Sonnet); test tersini tutar, yapımla Kurucu değiştirir (Sonnet);
  - güncelleme, not (evidence_test'in not cümlesi durur): not edildi: not yapımla değişir (Opus ve Sonnet);
  - açık madde (defterin f2443 (t) maddesi; f2458 ona (i126) der): yanıtlandı: cevap kurulunca kapanır, o zamana dek
    çıkış isteğinin listesinde (Sonnet); engellemez, sıradaki dönem (Opus ve Sonnet);
  - inceleme S1 (PR #47: durumu zaten `ok` olmayan 126/127 koşusu): sıkılaştırma (`26r:68-70`): o durum ve nedeni
    kalır, `entry_not_runnable` `reasons`'ta onlardan sonra eklenir; `breach:in_changed` (beyin `caa0d06`,
    `contained.py:800-801`), `unreadable_output`, `limit_hit:*`; `runner_fault` 126/127 ile gelmez; yalnız başka türlü
    `ok` olacak koşunun `status`'u `entry_not_runnable`'dır; ihlal gizlenmez, hiçbir şey gevşemez.
  Kapsamadığı (`26r:77-80`, iki panel birleşik): başka kodla biten giriş, 125, sinyaller, 124, organ girişi olmayan
  koşular, `26r:49-53`'ün imaj ve lint aracı kuralları. `26r:1-53` ve `26p` yer değiştirmedi.
