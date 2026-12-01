# Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Sekizinci Kayıtları

Tarih: 2026-12-01 · Sürüm: 2.2
Okunma: bir sayfanın geçmişi aranırken
Çapa: git geçmişi ve zincirdeki spec hash satırları

- 2.2 (2026-12-01, E761; tohum dönemi AU; seed-113'e rapor masası uzlaşısı). **İlk iş** (`25` 10b). Teslimden sonra
  operatör iki hedefin `targets[].census`'unu aynı STOP penceresinde yazar (`29zd:73-77`); o yazılmadan çıkış isteği
  `census_missing` ile kapalıdır. Kurucu'nun bugünkü işi P1'in çıkış isteğidir; bu cevap onu durduran iki kuralın
  çatışmasını kaldırır. Sahibin kuralı: hiçbir şey gevşemez. İki panel de raporun (a) okunuşunu tutar: küme operatörün
  verisidir, hedef başına, `setup/summary.json` `targets[].census`'tadır, `referee/` hiçbir hedefin kümesini tutmaz;
  `29e` değişmez (yeni `29zd`). İki sıkılaştırma (sahibe bildirilir): önyükleme hakemi kümeyi her yargılayan `pull`'da
  vektöre tutar, oyuncağın yedisi de taşınır. Tohum kodu (`config.py`, `cli.py`, `decide.py`) ve vektör (`census_copy`
  vakalarının `units`'i) değişir. Panellerin farklı olduğu yerde operatör daha sıkı ya da daha denetlenebilir olanı
  aldı (sahibin yetkisiyle); alınmayanın satırı "seçilmedi" der. Yanıtlanan rapor (Opus ve Sonnet paneli, iki panelin
  madde satırları birleşik); her madde raporun yazıldığı hâliyle, kendi etiketiyle bir satırdır:
  `seed-113-the-copys-census-set-the-pages-keep-in-the-referees-tree-carries-a-name-genellik-refuses` → `29zd`:
  - ref (`29za:40`, `seed_issue`, `open`): yanıtlandı (`29zd:9-14`): `29za:40-43`'ün yer sözlerinin yerine `29zd` geçer,
    işaret `29za:40`'ın ilk cümlesinin sonundadır (`:42`); `29e` durur (Opus ve Sonnet); Opus'un `29za:70-80`'i:
    seçilmedi: operatör kararı (kayıt);
  - evidence_test, komut 1-2: gözlemle teyit edildi (Sonnet: `29e:55-64`'ün okuması node ile, 347 dosya, bir adla
    tam iki dosya, listeyle hiçbiri; `generality.py` okundu, koşulmadı); Opus: aynı iki dosya beyin `33e4607`'de
    grep'le teyit edildi;
  - evidence_test, komut 3-4: teyit edildi, 7 ve 7 (Sonnet; Opus: `census.py`'nin yedi kimliği);
  - evidence_test, komut 5-8: okundu (Sonnet); `29za:13` kataloğu söyler, kümenin yerini değil;
  - gözlenen (`945322c`'nin hükmü): raporun sözüne dayanıldı, hüküm dosyası okunmadı (Opus ve Sonnet); ret doğruydu;
  - hangi ad (çıkarım): ne teyit ne ret (Sonnet); liste oturuma verilmez (`29e:57-58`), cevap hangi ad olursa olsun
    tutar (Opus ve Sonnet);
  - nerede durur, tablo: teyit edildi (beyin `33e4607`, `referee/cases/census.py`; Opus ve Sonnet);
  - nerede durur, mutant: teyit edildi (`referee/tests/mutants/cases.json`'un bir mutantı; Opus ve Sonnet); `29e`
    `referee/`'nin her dosyasını okur (`29zd:49-50`);
  - neden `referee/`'de: yanıtlandı: "kendi ağacında" (`29za:40`), ağaç `referee/`'dir (`26c:39`, `25a:15`); sayfanın
    sözüdür, `29zd` onu değiştirir (Sonnet);
  - genellik okuması: teyit edildi, değişmez (`29zd:49-50`; Opus ve Sonnet);
  - iki kural: teyit edildi; `29e` daraltılarak değil kümenin yeri değiştirilerek çözüldü (`29zd:9-14`; Opus ve Sonnet);
  - yapılmayan, özet ((i)): doğru olarak yapılmadı, yasak kalır: okumadan saklanmaktır (`29zd:52-53`; Opus ve Sonnet);
  - yapılmayan, düşürmek ((ii)): doğru olarak yapılmadı; düşen kural kırmızıdır (`29zd:47-48`; Opus ve Sonnet);
  - yapılmayan, dış dosya ((iii)): cevap olur: tek yer `targets[].census`, yasak yerler yasak kalır (`29zd:21-28`;
    Opus ve Sonnet);
  - yapılmayan, çıkış isteği ((iv)): doğru olarak yapılmadı; dönemden ve `referee/`'den küme kalkınca (Opus ve Sonnet);
  - kendi eksiği: not edildi: yapımın sayfaya karşı kusuru değildir, denetim sözcüğe kördür; `names.json` Kurucu'nun
    aracıdır, sayfa kuralı olarak reddedildi (`29e:57-58`); mutant tabloyla gider (Opus ve Sonnet);
  - addan geniş: yanıtlandı (`29zd:59-60`): küme hedef başınadır, `kind` küme seçmez; ikinci hedef kendi kümesi ve
    grubu olmadan sayılmaz (Opus ve Sonnet); `21:16-19`'un harfine dayanılmadı (Sonnet);
  - sorulan: yanıtlandı (`29zd:15-28`): `setup/summary.json` `targets[].census`, yalnız hizmet edilen hedef için;
  - okunuş (a), biçim: benimsendi, `vector` eklenerek (`29zd:15-20`; Sonnet); Opus'un `vector`'süz biçimi: seçilmedi:
    operatör kararı (kayıt); `units` her kuralda ya da hiçbirinde, `unit_candidates`'ten (Opus ve Sonnet);
  - okunuş (a), sha256'lı dosya: reddedildi: ikinci yer, kazanç yok (`29zd:56`; Opus ve Sonnet);
  - okunuş (a), yazan: benimsendi (`29zd:21-24`): yalnız operatör, vektör grubundan, onu teslim eden adımda;
  - okunuş (a), okuyan: benimsendi (`29zd:25-28`): döngü ve çıkış, hizmet ettikleri hedefin alanından, çağırandan asla;
  - okunuş (a), oyuncağın yedisi: taşınır (`29zd:27`; Opus ve Sonnet): her tür için tek kural, türe göre tablo yok;
  - okunuş (a), payda: benimsendi, kurulduğundan sıkı: Kurucu kümeyi hiç yazmaz, küme vektöre atlanamayan bir
    denetimle bağlıdır (`29zd:29-34`; Opus ve Sonnet);
  - okunuş (a), taslak: özünde benimsendi, sözüyle değil; eksikleri `vector`, birim koşulu, kanıt ve eksik/bozuk
    (`29zd:15-48`; Sonnet); kanıt, birleşik: her yargılayan `pull`'da `census_set_differs:<sıra>` (Sonnet), her çıkışta
    `census_missing:<sıra>` (Opus), raporda `census.rules_total` (Sonnet) ve `census_sha256` (Opus); Opus'un yalnız
    çıkışta `census_mismatch:<id>`'si: seçilmedi: operatör kararı (kayıt); kurulduğu gibi benimsenen `29zd:66-71`'dir;
  - okunuş (b): reddedildi: (i)'nin sayfalı kodlaması, hedef verisi hakem kodunda kalır (`29zd:52-53`; Opus ve Sonnet);
  - okunuş (c): reddedildi: #genellik'in gevşetilmesi, yalnız sahibin; sayfalar gerektirmez (`29zd:54-55`; Opus ve
    Sonnet);
  - cevaba dek, çıkış isteği: doğrudur; istek dönemden ve küme `referee/`'den kalkınca (Opus ve Sonnet);
  - cevaba dek, kod push'ları: doğrudur; hiçbir push bu cevabı beklemez (Opus ve Sonnet);
  - cevaba dek, vektör: tartışılmadı, kimlikler kopyanındır; `census_copy` vakaları `purpose`'un yanında yapılı
    `units` alır (`29zd:40-41`; Sonnet); Opus'un "vektör değişmez"i: seçilmedi: operatör kararı (kayıt);
  - inceleme S2 (PR #49: grup türe bağlıydı, hedefe değil): sıkılaştırma (`29zd:29-36`): grup yapıldığı hedefe adla
    değil, türü ve `base_sha`'sıyla bağlıdır; başka bir hedefte duran grup `census_set_differs:<sıra>` ile durdurur,
    kendine bağlı grubu olup `census`'u olmayan hedef çıkışta `census_missing:<sıra>`'dır; hiçbir şey gevşemez.
  İşaretler (sözler durur, satır kaymaz): `29za:42` (ilk cümlenin sonu), `26c:32` (satırın biçimi), `26q:74` (payda),
  `29d:57` (grubun `units`'i); `27:55` kümenin yerini ya da satırın biçimini söylemez, işaret almadı. Kapsamadığı ve
  reddedilenler `29zd`'dedir. `29e`, tanımlayıcı listesi ve `29za:13` değişmedi; istisna eklenmedi.
