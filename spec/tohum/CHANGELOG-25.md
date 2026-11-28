# Değişiklik Günlüğü — Tohum, 2.2'nin Yirmi Dördüncü Kayıtları

Tarih: 2026-11-28 · Sürüm: 2.2
Okunma: bir sayfanın geçmişi aranırken
Çapa: git geçmişi ve zincirdeki spec hash satırları

- 2.2 (2026-11-28, E754–E756; tohum dönemi AP; seed-107 ve seed-108'e rapor masası uzlaşısı: kapalı PR'ların okuması,
  aktarılmış hakemin `head_sha`'sız geri alma satırı). **İlk iş** (`25` 10b). Teslimden itibaren önyükleme hakeminin
  hiçbir denetimi kırmızı olmaz: bu dönem yalnız `25a`'nın ve `29u`'nun sonunu değiştirir; ne bir tablo, ne bir vektör,
  ne hakemin kodu değişir. Kurucu'nun bugünkü işi sürer, sırası `CHANGELOG-14`'ünkidir. Sahibin kararı (2026-11-28):
  hiçbir şey gevşemez; panellerin gevşetme diye adlandırdığı her seçenek reddedildi, gevşetmeyeni alındı (E756).
  **L-AM2 daraldı** (sıkılaştırma, sahibe bildirilir; `29u:47-61`, E754): kapalı PR okuması tek yazımdır, baş
  `brain/c/<id>`, taban `brain/integration`; zaman sınırı yoktur. `26f:17-18` her yeni geri alma satırında olduğu
  gibidir, eski satır yazıldığı gibi okunur, baş biçimle yargılanmaz, oyuncağın yeni genesis'i P1 aktarımında
  planlıdır (`25a:65-80`, E755). Gevşetme yok; sahip kararı gerekmez; yapım (koruma, eski satır) Kurucu'nundur.
  Yanıtlanan raporlar (Opus ve Sonnet paneli, iki panelin madde satırları birleşik; operatör kararı, sahibin yetkisiyle,
  sahibin gevşetmeme kararı altında); her madde raporun yazıldığı hâliyle, kendi etiketiyle bir satırdır:
  `seed-107-the-read-of-closed-pull-requests-has-no-named-route-and-pull-closed-has-no-bounds` → `29u:47-61`:
  - evidence_test (`01b:75-80`, `07:78-80`, `25a:30-33`; `ClosedPulls`, `LandStanding`, `StandingDiffers`): teyit
    edildi, satırlar rapora uyar; testler panellerce yeniden koşulmadı (Opus ve Sonnet);
  - (1) yol (L-AM2 yalnız `GET commits/<sha>/pulls`'u adlandırır; yapım `pulls?state=closed&head=…&base=…`'yı ekler):
    yanıtlandı, kurulduğu gibi benimsendi, sıkılaştırmayla: koruma yalnız baş `brain/c/<id>`, taban `brain/integration`
    alır, yapım her iki `brain/` dalını alır (`write.py:16-18`) (`29u:47-53`; Opus ve Sonnet); L-AM2 daraldı (E754);
    Sonnet'in "gevşetme L-AP1" adı: okuma E748'de verilmişti, tek yazım onu daraltır, yeni gevşetme yok (kayıt);
  - (1) soru (yolu adlandırmak ya da commit'in listesini kastetmek): yanıtlandı: yol adlandırıldı; commit'in listesi
    birleşmeden kapatılmışı vermez, açık PR'ların okuması kalır (`07:78`) (Opus ve Sonnet);
  - (1) not (adayın dalının kapalı PR'ı canlı görülmedi): yanıtlandı: bir sınırdır, hata değil; hâlâ görülmedi (Opus ve
    Sonnet); yol dalın ailesine bağlı değildir (Sonnet); masa canlı kapatma ekmez (Opus);
  - (2) kimin kapattığı (`25a`'nın silmesi açık PR'ı kapatır; yapım `state` ve `merged_at` okur): yanıtlandı: okunmaz,
    alan eklenmez (`29u:57`) (Opus ve Sonnet; Sonnet reddetti); silmeyle kapanan PR'ı (3)'ün sınırıyla dışarıda
    bırakmak (Opus ve Sonnet): reddedildi: sahibin gevşetmeme kararı (kayıt); böyle PR da sayılır;
  - (3) hangi genesis'ler arası (`26p:76-80` kimliği son genesis'le sınırlar, `01b:75-80` `pull_closed`'u sınırlamaz):
    yanıtlandı: sınır yok, kurulan ret durur; kimlik bir genesis'ten sonra da kullanılmıştır, üretici yeni kimlik verir
    (`29u:57-61`, `26p:37-39`); "son genesis'ten beri" sınırı (gevşetme L-AP1 Opus, L-AP2 Sonnet): reddedildi:
    sahibin gevşetmeme kararı (kayıt);
  - (3) soru (son genesis'ten beri açılanlar mı, hepsi mi; zaman ya da sayı): yanıtlandı: hepsi (`29u:57-58`); zaman da
    sayı da gerekmez; iki panelin "son genesis'ten beri" cevabı: reddedildi: sahibin gevşetmeme kararı (kayıt);
  - (4) genesis devri (etkinleştirme D5'in merge'ünün kapalı PR'ını okur, kapalı olan o adayın reddidir): yanıtlandı:
    kurulduğu gibi kalır (`29u:58-59`; `activate.py:270`); Opus'un bu reddi geri çekmesi, Sonnet'in "genesis devri
    okumaz"ı (L-AP1 Opus, L-AP2 Sonnet): reddedildi: sahibin gevşetmeme kararı (kayıt);
  - (4) taban (`01b` adlandırmaz; yapım yalnız `brain/integration`'a okur): yanıtlandı, kurulduğu gibi benimsendi,
    şimdi sayfada ve korumanın yazımında (`29u:49-52`, `01b:40-41`) (Opus ve Sonnet);
  - liste (bir sayfadan uzun liste): yanıtlandı, kurulduğu gibi: sayılanı olmayan tam sayfa devrin kesintisidir, ret
    değil; ikinci sayfa okunmaz (`29u:55-57`); bedel: olursa her devir bir kişi bakana kadar kesintidir (Opus);
    Sonnet'in (3)'ün sınırına dayanan gerekçesi: reddedildi: sahibin gevşetmeme kararı (kayıt);
  - çatal (aynı adlı çatal dalı yalnız `head` süzgeciyle ayrılır): yanıtlandı, kurulduğu gibi: `<sahip>` reponun
    sahibidir, çatalın dalı listelenmez, `head.repo` okunmaz (`29u:49-50`) (Opus ve Sonnet);
  - giriş ve vaatler, "hiçbir şey kırmızı değil": teyit edildi; vaatler yalnız (1)'in daralmasıyla değişir, belgeler ve
    testler cevabı izler, Kurucu'nundur (Opus ve Sonnet); Sonnet'in (3) ve (4) farkı: reddedildi: sahibin gevşetmeme
    kararı (kayıt).
  `seed-108-a-revert-row-the-transferred-referee-wrote-without-head-sha-has-no-rule` → `25a:65-80`:
  - evidence_test (`26f:17-18`, `26f:78-80`, `bed5c14`, döngü koşusu; dört test): teyit edildi, sayfa satırları uyar;
    `b1f68c2`'nin `referee/ledger/schema.py:303`'ü `{merge_sha}` yazar (Sonnet); testler koşulmadı (Opus ve Sonnet);
  - verilen (`26f:17-18`, `26f:78-80`): teyit edildi: her yeni satır ikisini taşır (`25a:66-67`; Opus ve Sonnet);
  - boşluk (yalnız `merge_sha` taşıyan satıra kural yok; aktarılmış ağaç `81209a04…`, `26f:78`'den önce): yanıtlandı
    (`25a:67-72`): rapordan geniş, oyuncakta 44, kopyada 0 satır; `head_sha` 2026-11-20'de geldi (E662; Opus ve Sonnet);
  - gözlenen (koşu 46156039353 `6d373ad`'ı geri aldı; satır okunmadı): okundu: oyuncağın 1220. satırı, `{merge_sha}`,
    `build_break` (Opus ve Sonnet);
  - defter (o satır son adlandıran satırdır, her geri alma bir tane ekler): teyit edildi: yerini 1245. satır aldı
    (2026-11-28T18:23:37Z), o da `head_sha`'sız (Opus ve Sonnet); günde yaklaşık beş (Opus);
  - kusur (`0d896f0`'ın zorunlu `head_sha`'sı aktarımdan sonra defteri her devir reddederdi): yanıtlandı: ret `13`'ün
    davranışıdır, kusur değildir, oyuncağın planlı genesis'i karşılar (`25a:73-77`); iki panel kusur dedi; biçimle
    onarım (Sonnet): reddedildi: sahibin gevşetmeme kararı (kayıt); `e1ee6a1`'in kaldırması reddedildi (Opus ve Sonnet);
  - arada (1) (şema `head_sha`'yı isteğe bağlı alır): reddedildi (Opus ve Sonnet): `26f:17-18`'i yeni satırlar için
    gevşetir; yerine eski satır aktarım noktasıyla okunur, ikinci şema yok (`25a:67-72`);
  - arada (2) (eski satırdan sonraki baş biçimle yargılanır): reddedildi: sahibin gevşetmeme kararı (kayıt); `13`'ün
    kurcalama kuralını (E637) gevşetir (Opus (a'), Sonnet L-AP3); `13:50-58` tutar (`25a:72-73`);
  - ikiz (aynı geri alma commit'inin ikinci merge'ü de geçer): teyit edildi (Opus ve Sonnet); Sonnet'in sınırlı
    gevşetme olarak kabulü: reddedildi: sahibin gevşetmeme kararı (kayıt);
  - kural kaynağı (`target.write.revert_commit`; `head_sha`'lı satır kimlikle karşılaştırılır): yanıtlandı, sayfa
    değişmez (`07:66-69`, `29i:20-23`, `13:53-55`) (Opus ve Sonnet);
  - (a) (geçerli kalır, baş biçimle): eski satır okuma olarak geçerlidir (`25a:68-69`) (Sonnet); her `head_sha`'sız
    satır için reddedildi (Opus ve Sonnet); baş biçimle: reddedildi: sahibin gevşetmeme kararı (kayıt);
  - (b) (yalnız belirtilen bir noktadan önce): seçildi (`25a:67-72`; Opus ve Sonnet): kabul edilmiş, `head_sha` yazan
    hakemi kuran aktarım; nokta başka ağaçlı ilk `setup/imports.jsonl` satırı, `ts` ile (Sonnet); yeni alan yok;
  - (c) (aktarım her hedefin yeni genesis'iyle başlar): oyuncak için seçildi: P1 aktarımında planlı yeni genesis
    (`25a:73-75`); Opus sahibe bıraktı, Sonnet bedelinden reddetti ama seçenek tuttu; kopya değişmez (kayıt, E755);
  - gözlenmedi (beynin HEAD'i aktarıma kadar koşmaz): teyit edildi; canlı döngü `81209a04…`'ü koşar (Opus ve Sonnet);
  - "hiçbir şey kırmızı değil": teyit edildi (Opus); satır yok (Sonnet).
  seed-108 Kurucu'nun engellenmiş maddesini yanıtlar, seed-107 engellemez; `25a:1-63`, `29u:1-45` yer değiştirmedi.
