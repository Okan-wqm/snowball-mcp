# Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Yedinci Kayıtları

Tarih: 2026-11-30 · Sürüm: 2.2
Okunma: bir sayfanın geçmişi aranırken
Çapa: git geçmişi ve zincirdeki spec hash satırları

- 2.2 (2026-11-30, E760; tohum dönemi AT; seed-112'ye rapor masası uzlaşısı). **İlk iş** (`25` 10b). Teslimden itibaren
  önyükleme hakeminin hiçbir denetimi kırmızı olmaz: bu dönem yeni `26t`'yi ekler, `26j:28` ile `:41`'in sonuna birer
  işaret koyar; ne bir tablo, ne bir vektör, ne hakemin kodu değişir. Kurucu'nun bugünkü işi P1'in çıkış isteğidir
  (`00g:75-77`); bu cevap onu durduran okunuşu kaldırır. Sahibin kuralı: hiçbir şey gevşemez. İki panel de raporun ilk
  yolunu tutar: parti MF'si `done_mf`'e kuralları ve bağlantısı önyükleme hakeminde kanıtlanınca girer, canlı ret P1'in
  (B)'sinin kanıtıdır (`26t`). Sıkılaştırma (sahibe bildirilir): P1'in (B)'si MF8'in ve MF9'un koşullarını okur.
  Yeniden zamanlama, adıyla (sahibe bildirilir): (A) canlı ret görülmeden geçebilir, (B)'deki hata aktarımın geri
  alınmasına mal olur; gevşetme değildir: harfi koşul karşılanamazdı, hiçbir kod onu okumadı, sayfalar her partinin
  canlı koşusunu (B)'ye koyar. Yer operatör kararıdır (sahibin yetkisiyle); alınmayan yerin satırı "seçilmedi" der.
  Yanıtlanan rapor (Opus ve Sonnet paneli, iki panelin madde satırları birleşik); her madde raporun yazıldığı hâliyle,
  kendi etiketiyle bir satırdır:
  `seed-112-mf9-is-done-when-its-reject-has-run-live-and-the-live-loop-gets-the-code-only-after-the-exit-that-needs-mf9-done` → `26t`:
  - evidence_test (`26j:40-41`, `asama-1/13`'ün adımları, `CHANGELOG-18:55-58`, `MF1–MF12` araması, `done_mf`,
    başlatıcının günlüğü): sayfa ve beyin komutları okundu, çıktı raporun alıntısıdır; beyin `6fe0f96`'da `done_mf`
    `[1..8]` (Opus ve Sonnet); günlüğü yalnız oturum okur, raporun sözüne dayanıldı (Opus ve Sonnet);
  - dayanak (`26j:40`, "ret canlı koştuğunda"; `CHANGELOG-18:57-58`): teyit edildi, cümleler alıntıdaki gibidir
    (Sonnet);
  - girdi, yapım (her P1 modülü kurulu, `loop.job`'a bağlı, 55-58 testli; test 55 reddi işte koşar): okumayla teyit
    edildi (beyin `6fe0f96`: `snowball-tests.json:37-40`, `test_allowlist.py:36-40`, `:739-740`,
    `test_loop_yaz.py:311-320`, `:360-370`, `loop/decide.py:245-246`, `loop/job.py:919`), koşulmadı (Opus ve Sonnet);
  - girdi, kırmızı (on iki modülün testi modülsüz kırmızı): yeniden koşulmadı; önyükleme hakemi eklenen her MF için ve
    çıkışta hepsi için koşar (`asama-0/14` "Modülsüz kırmızı", `29b:73`; Opus ve Sonnet);
  - girdi, done_mf (`1..8`): teyit edildi (beyin `snowball-tests.json:42`; Opus ve Sonnet);
  - girdi, döngü koşuları (46320180994'ün `yaz` satırı, `no_organ`'sız retler): raporun sözüne dayanıldı (Opus ve
    Sonnet); Aşama 0 ağacının verdiğiyle tutarlıdır (beyin `loop/decide.py:245-246`; Sonnet);
  - girdi, çember (canlı ret aktarımdan, aktarım çıkıştan, çıkış MF1–MF12'den sonra; önek): teyit edildi (`29b:69-70`;
    tohum `decide.py:508-509`, önek `manifest.py:130-131`; Sonnet); 9 girince 10-12 önekte kendi testleriyle girer
    (`26e:13`; Opus);
  - harfiyle (üç cümle birbirini kapatır): teyit edildi ve çözüldü: çember yalnız "bitti" "canlı koştu" demekse vardır;
    sayfalar böyle demez, canlı reddi (B)'ye ve Aşama 1 MF5'e koyar (`26t`; Sonnet);
  - beklenen (`00g` E750: çıkış isteği sıradaki iştir ve geçebilir): yanıtlandı: geçebilir (`00g:75-77`); `done_mf` için
    başka bir sayfa engeli bulunmadı, (A)'nın öteki koşulları durur (Sonnet);
  - gözlenen (a) (`not_all_micro_features_done`): teyit edildi (tohum `decide.py:508-509`; Sonnet);
  - gözlenen (b) (9'u eklemek `26j:40`'ın olmadığını söylediğini iddia ederdi): yanıtlandı (`26t`): cevapla olanı iddia
    eder, kuralları ve bağlantısı kanıtlıdır; canlı ret (B)'de okunur (Sonnet);
  - bu beyin (`done_mf` 1..8 kaldı, istek yapılmadı): not edildi: dürüst bir bekleyiştir, hiçbir denetim zayıflamadı,
    bu cevapla biter (Sonnet);
  - kendi eksiği (önünde durduğunu hiçbir satır adlandırmadı): not edildi, sayfa değişmez; E750'nin yanlışlanabilir
    görevi (`00g:75-79`) onu kapsar (Opus); tohum maddesi değildir (Sonnet);
  - alınmayan okunuş (canlı ret (B)'nin kanıtı, MF9'un istekten önceki borcu kuralları ve bağlantısı): cevap olarak
    alındı (`26t`), raporun gerekçelerinden güçlü sayfalarla (`02:46-49`, `02:80`, `asama-1/13`'ün adımları,
    `asama-1/06`, `asama-0/10a`, `26j:33-34`; Sonnet); düzeltme: MF9'un reddinin ilk canlı okuyucusu Aşama 1 MF5'tir
    (`asama-1/06`'nın 5. satırı, `26j:79`): kapalı yarısı (B)'de, organ adlı yarısı MF5'te okunur (Sonnet); kurulduğu
    gibi benimsenen madde yoktur (Opus ve Sonnet);
  - lehine (a) (MF8'in aynı maddesi, `26j:27`): teyit edildi (`26j:27-28`; Sonnet);
  - lehine (b) (MF8 kodunun canlı devri olmadan girdi): teyit edildi (defterin f1865'i, "Not proven"; Sonnet);
  - lehine (c) (`CHANGELOG-12:10`, `-13:10` "done_mf 1–8"): teyit edildi; maddenin okunuşu değil, uygulamadır (Sonnet);
  - aleyhine (`26j:40` ve `CHANGELOG-18:57-58` yazıldığı gibi): yanıtlandı: ikisi de okunur; `CHANGELOG-18:55-58` bir
    günlüktür ve P1'in kodunun kendi aktarımından canlı olduğunu söyler; `26j:40`'ın maddesine işaret konur (Sonnet);
  - (1) birinci yol (MF9 ve 10-12 kurallar ve bağlantının kanıtıyla girer, canlı ret (B)'nin kanıtıdır): yanıtlandı
    (`26t`): tutar, sayfaların okunuşudur (`02:46-49`, `01a:54-55`, `asama-1/13`'ün adımları, `26h:12-13`,
    `asama-1/06`'nın 5. satırı, `CHANGELOG-18:55`; Opus ve Sonnet); canlı ret (B)'de adımı, kanıtı, okuyucusu ve
    kırmızı yoluyla gereklidir (Sonnet); Opus'un yeri `26h:74-80`: seçilmedi: operatör kararı (kayıt);
  - (1) ikinci yol (partinin kodunu çıkışından önce canlı koşturan adım): reddedildi: hiçbir sayfada yoktur, eklenmez;
    tek gerçek koşu `29b:73`'ün kanaryasıdır, yalnız `runner.contained` (Opus ve Sonnet);
  - (2) cümle (`26j:40`'ın bunu söyleyen cümlesi): yanıtlandı: sözleri durur, okunuşu `26t`'dedir, işaret `26j:28`'in
    ve `:41`'in sonundadır (`:40` cümlenin ortasında biter; Opus ve Sonnet); `26h:74-80` (Opus): seçilmedi: operatör
    kararı (kayıt); `asama-1/13`'ün sonu (Sonnet): seçilmedi: teslim edilmeyen sayfa (E180);
  - (2) MF8 (2026-11-21'den beri, f1865, `done_mf`'teki yeri): yanıtlandı (`26t`): alınan okunuşla durur, harfiyle
    durmazdı (Opus ve Sonnet); öbür okunuşla MF9-MF12 de giremez, çıkış istenemezdi, hakem de `done_mf`'in küçülmesine
    izin vermez (`done_mf_withdrawn`; Sonnet);
  - cevaba dek (`done_mf` 1..8, istek yok): doğrudur, beynin seçimidir; sayfalarda başka bir şey istenmedi (Opus);
  - cevaptan sonra (ilk oturum 9-12'yi ekler, isteği tek push'ta yapar): yanıtlandı (yalnız arayüz): eklenen her MF'nin
    modülsüz kırmızısı (`asama-0/14` "Modülsüz kırmızı") ve isteğin biçimi (`26e:37-38`, `29b:73`) yargılar, nasılı
    Kurucu'nundur (Opus); (1) birinci yoldur, plan durur, denetimlerinin hepsi geçerlidir (Sonnet);
  - inceleme S1 (PR #48: kimin okuması karar verir): sıkılaştırma (`26t:42-49`): (B)'nin hükmü operatörün GitHub'daki
    imzalı sonucu okumasıdır, kırmızı yapan okunmamış olgu onunkidir; Kurucu dosyasının tuttuğunu okur, dosyasında
    olmayan devri (`29y:14`) okunmamış diye bildirir, geçti ya da tek başına kırmızı saymaz; hiçbir şey gevşemez;
  - inceleme S2 (PR #48: boş kümede geçen koşul): sıkılaştırma (`26t:33-38`): MF9 her hedefin en az bir hazır adayı
    olan genesis olmayan ilk devirde okunur; hazır adayı olmayan hedefin devri MF9'u okumaz, ne yeşil ne kırmızıdır,
    (B) öyle bir devir okunana dek yeşil değildir; hiçbir şey gevşemez.
  Kapsamadığı (`26t`, iki panel birleşik): Aşama 1'in kendi MF'leri, MF10–MF12'nin bitiş koşulları, çıkış partisi, P2,
  P3, (B)'den sonra bulunan kapı kusuru, MF8'in ilk gerçek girdisi. Reddedilenler `26t`'dedir. `26j`'nin satırları yer
  değiştirmedi; `CHANGELOG-18:55-59` değişmedi.
