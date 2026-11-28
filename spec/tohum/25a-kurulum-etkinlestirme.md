# Kurulum, İkinci Bölüm: Aşama 0 Çıkışında Aktarım ve Etkinleştirme

Tarih: 2026-10-29 · Sürüm: 2.2 · Durum: taslak · Sahibi: operatör
Okunma: Aşama 0 çıkışının (A) parçası yeşil olduğunda, bir kez; her parti ve aşama çıkışında satır 1; her yeni hedefte satır 3–7
Çapa: hakem reposundaki `setup/summary.json`, ikinci bölüm; `setup/imports.jsonl`; `brain/state` genesis satırı

---

Hedef repoya dokunan kurulum, Aşama 0'ın ürettiği döngü hakemiyle yapılır; bu yüzden ikinci bölümdür.
Önyükleme hakemi pinli bir beyin SHA'sında Aşama 0 çıkışının (A) parçasını yeşil raporlamış olmalıdır
(`asama-0/10`); bu bölüm (B)'nin parçasıdır (`asama-0/10a`).

| # | İş | Neden |
|---|---|---|
| 1 | **Operatör aktarımı:** kill switch'i aç, sonra önyükleme paketinin `import` komutunu koştur (Aşama 0 çıkışında ve her parti çıkışında aynı komut; `29b`). Komut hiçbir çalışma ağacını okumaz ve yazmaz: hakem reposunu kendi geçici dizinine çıplak klonlar (yalnız `main`'i; oyuncaktan da yalnız `main` getirilir), pinli beyin commit'ini oraya git'in nesne denetimiyle (`fetch.fsckObjects`) getirir ve yalnız git nesneleriyle çalışır; yerel yol olarak verilen bir repo çağıranın dizininden okunur (sürücüye göreli yol o sürücünün dizininden), boş repo adı durdurur. Kill switch o `main`'in `control.json`'ıdır (tam `true`); açık değilse çalışmaz. İmzalı sonucu doğrular. Yeni `main`'in ağacı pinli SHA'daki `referee/` ağacı ve `main`'den tam adıyla alınan korunanlardır: operatör dosyaları (`policy.json`, `control.json`, `bootstrap.json`, `setup/`, `seats/`, `vectors/`) ve **önyükleme hakeminin `bootstrap/` ağacı ile `bootstrap.yml`'ı** (itme yargıcı kalır); `referee/.github/workflows/loop.yml` `.github/workflows/loop.yml`'a düşer, `main`'in başka hiçbir şeyi kalmaz. Hiçbir nesne yazılmadan önce `referee/`'nin her adı denetlenir; `26c`'nin reddettiği ad (denetim karakteri, ters bölü, iki nokta, `..`, harf duyarsız `.git`), bir dosya sisteminin başka ad okuduğu ad (sonda nokta ya da boşluk, aygıt adı, `~` ve rakam), Windows'un tutamadığı ad (`\|?*"<>`, 260 karakterden uzun yol; komut hangi sistemde koşarsa koşsun), 255 bayttan uzun tek ad (ext4'ün sınırı; NTFS'nin 255 UTF-16 birimi hiç daha çok bayt değildir), git'in kendisi için okuduğu ad (`.git`, checkout'un baytlarını değiştiren `.gitattributes`, başka yerden getiren `.gitmodules`; her derinlikte, harf duyarsız ve HFS+'ın yok saydığı kod noktaları olmadan), harf duyarsız olarak korunan bir girdi olan, onu tutan ya da ona giden ad, harf duyarsız tek ad olan iki ad, bağ ya da alt modül durdurur. `referee/`'nin blob'larından `26c` hash'i Rekor'daki (A) kaydıyla aynıdır; birleşik ağaçta her korunan girdi `main`'inkidir ve geri kalanı imzalı ağaçtır. Aktarım aynı commit'te `setup/imports.jsonl`'a bir satır ekler, sayaç bir artar ve doğruladığı imzalı sonucun baytlarını aynen `setup/results/<result_sha256>.json` olarak yazar (Sigstore paketi konmaz; `26c`): `main`'de o yolda aynı baytlar zaten varsa aktarım durmaz, başka baytlar varsa durur. Hiçbir şey itilmeden önce git'in nesne denetimi (`receive.fsckObjects`) her itmenin göndereceğini denetler: yeni commit'in eriştiği, o uzak deponun okunan `main`'inin erişmediği nesneleri; başka bir daldaki ya da `main`'in zaten tuttuğu nesne durdurmaz. Aldığını denetleyen bir uzak deponun reddedeceği, oyuncak itildikten sonra değil, burada durdurur. Commit `main`'in üstüne, okunan `main`'e kirayla (`--force-with-lease=refs/heads/main:<sha>`) zorlamadan itilir: `main` arada ilerlediyse ya da geri alındıysa itme reddedilir, hakemde hiçbir şey değişmez ve ret uzak `main`'in o anki başını adlandırır. Operatör sonra `main`'i yerel klonuna çeker | Hakem kodu yalnız aktarımla değişir (`01a`); yargıç aktarılanla değişmez |
| 2 | Aynı komut oyuncak hedefin reposunun `main`'ine ağacı pinli SHA'daki `tests/fixtures/toy-repo/` olan bir commit iter (aynı ad kuralları ve hiçbir derinlikte `.github` yok: oyuncakta iş akışı yoktur, satır 6; hash'i (A)'daki `toy_tree_sha256`); oyuncak önce, hakem sonra itilir, her biri okunan `main`'ine kirayla. Parti aktarımı oyuncağa dokunmaz | Oyuncak hedefin içeriği (A)'da yargılanan olsun |
| 3 | İki hedefte (oyuncak ve kopya) ruleset'ler: `brain/state` için `deletion`, `non_fast_forward`; `brain/integration` için `deletion`, `non_fast_forward`, `pull_request` ve zorunlu kontrol (adı `snowball-gate`, strict, `integration_id` = yazar App'i). Hiçbirinde bypass aktörü yok. **Provadaki olgu** (seed-061; 2026-11-16, `GET /repos/{repo}/rulesets/{id}` ile okundu): oyuncakta (`Okan-wqm/snowball-rehearsal-toy`) ve kopyada (`Okan-wqm/snowball-rehearsal-copy`) aynı beş ruleset vardır, hepsi `enforcement: active`. `brain-state` (dal, `refs/heads/brain/state`): `deletion`, `non_fast_forward`; bypass aktörü yok. `brain-integration` (dal, `refs/heads/brain/integration`): `deletion`, `non_fast_forward`, `pull_request` (`required_approving_review_count: 0`, `allowed_merge_methods: [merge]`, `require_extra_approval_for_unattributed_changes: true`, öbürleri `false` ya da boş), `required_status_checks` (bağlam `snowball-gate`, `integration_id: 5559796`, `strict_required_status_checks_policy: true`, `do_not_enforce_on_create: true`); bypass aktörü yok. `main` (dal, `~DEFAULT_BRANCH`): `update`, `deletion`, `non_fast_forward`. `brain-disi` (dal, `~ALL`; hariç `refs/heads/brain/**`, `refs/heads/brain/**/*` ve `~DEFAULT_BRANCH`): `creation`, `update`, `deletion`, `non_fast_forward`; `refs/heads/brain/**/*` 2026-11-17'de operatörce, sahibin onayıyla eklendi (seed-063; ad, hedef, kurallar, bypass aktörleri değişmedi). `GET /repos/{repo}/rules/branches/<dal>` iki hedefte (2026-11-17): `brain/x`, `brain/c/good`, `brain/drill/x`, `brain/revert/x` için kural yok (eklemeden önce `brain/x` dışındakiler `creation`, `update`, `deletion`, `non_fast_forward`); `brain/state` `deletion`, `non_fast_forward`; `brain/integration` `deletion`, `non_fast_forward`, `pull_request`, `required_status_checks`; `main` `update`, `deletion`, `non_fast_forward`; `brain/` dışı bir dal `creation`, `update`, `deletion`, `non_fast_forward`. `etiket` (etiket, `~ALL`): `creation`, `update`, `deletion`, `non_fast_forward`. Son üçünün bypass aktörü `RepositoryRole` 5, `bypass_mode: always` | Zincir ve entegrasyon dalı yazar App'ine bile yeniden yazılamasın |
| 4 | **Yazma modu şartı:** hedef `main` ruleset'inde yazar App'i bypass değildir ve `main` güncellemesi ya onaylı inceleme ister ya da güncelleme kısıtıyla yalnız operatör rolüne açıktır (kopyada aynalama işi bu roldedir, `25` 10a). Hedef bunu taşıyamıyorsa (özel repo, Free) bağlanma `mode: training`'dir | Yazar App'i `main`'e ulaşamasın (`21`) |
| 5 | Hedefe kurulu App'lerin listesini özete beyan et. **Aşama 0'da yoktur:** özette alanı (`26c`) ve okuyucusu yoktur, genesis App beyanını okumaz (`29o`); alan okuyucusuyla, `drift.check`'le P1 aktarımında gelir (`01a` Y4, `01b`) | Etkinlik API'sinde beyan dışı aktör sert duruştur (`01b`; P1) |
| 6 | Hedefin mevcut iş akışlarından sır kullanan ve `brain/**` dallarında ya da PR'larında tetiklenen biri olmadığını doğrula; kopyada Actions tamamen kapalıdır; oyuncakta iş akışı yoktur | Ajan yazımlı kod sırla koşmasın; çatal çaresi yoktur |
| 7 | **Etkinleştirme:** bu aktarımın prova fikstürleri hakem sırrı olarak yazılmışken (`26f`) kill switch'i kapat; `loop_schedule` kapalı kalır, operatör devirleri elle tetikler. Döngü hakemi önce oyuncak hedefte `brain/state`'i genesis satırıyla açar, `brain/integration`'ı `main`'den keser, profili ve birim tarifini türetir, mandal tabanını kendi araç koşusuyla yazar ve `asama-0/08`'in devir sırasını koşar; oyuncağın 1–5. devirleri yeşil olunca aynı (B) içinde kopyada `targets[].base_sha`'dan genesis yapar. Güvenlik avcısının koltuğu ve güvenlik profili (`30d`, `30f`) P2 aktarımıyla gelir | İlk durum ve canlı kanıt |
| 8 | **Kopyanın adayları:** Kurucu yalnız `candidates/<kopya>/`'yı değiştiren bir push yapar (yayımlanan bir `fix`'i aynen uygulayan iyi aday ve bir birim testini kıran kötü aday); önyükleme hakemi kod isteği gibi yargılar; `referee/` döngüye yalnız aktarımla gelir (`29u`). Operatör kopyanın devirlerini tetikler | Kopyada ilk gerçek merge |
| 9 | **Kilidin açılışı:** PASS satırından sonra `stage-open` komutunu koştur; PASS satırını okur, zinciri tohum koduyla ve kökü Sigstore ile doğrular, `setup/stage.json`'u yazar (`asama-0/10a`, `26c`; PASS satırının alanları ve komutun kuralı `26d`); incele ve it. Sonra `control.json` `loop_schedule: true`; kopyanın aynalaması günlük açılır (`25` 10a) | Aşama 1 ancak PASS'ten sonra açılsın |

**Başarısızlık.** Satır 1, 7 ya da 8 kırmızıysa sistem sert durur. Operatör kill switch açık ve `loop.yml` kapalıyken
sırayla: (1) **Arşiv.** İki hedefte `refs/heads/brain/` altındaki her dalın başını aynı hedef repoda
`refs/tags/arsiv/<aktarım>/<dal>` etiketine yazar; `<aktarım>` başarısız aktarım satırının `row_hash`'idir (sıra
numarası değil: geri alma satırı sayaçtan çıkarır ve sonraki aktarım aynı sıraya düşer). Nesneler GitHub'da erişilebilir
kalır; başarısız koşunun zinciri ve Rekor kökleri denetlenebilir. (2) **Silme.** Satır 3'ün iki ruleset'inin
uygulamasını yalnız silme süresince kapatır, her `brain/` dalını (`brain/state`, `brain/integration`, `brain/c/*`,
`brain/drill/*`, `brain/revert/*`) siler ve ikisini aynı ayarlarla geri açar; bypass aktörü eklenmez: genesis
`bypass_actors`'ı okumaz, geri açılmamış ruleset'i ise `state_rules_missing` ya da `integration_rules_missing` ile
durdurur (`29o`). Yazar App'i dal silemez (`29i` `refs`); silme bir insan dokunuşudur, dalın yeniden kesimi ne
senkron ne zorla itmedir (`07`). (3) **Yeniden aktarım.** Aktarım commit'ini `git revert` eder ve çıkışın imzalı
sonuçtaki başını `control.json` `reverted_exits`'e ekler (`26c`): durum (A)'nın başını unutur (`29u`),
itme yargıcı aktarımdan etkilenmediği için Kurucu'nun yolu açık kalır. Düzeltilmiş SHA (A)'dan yeniden geçer; aktarımı
yine operatörün işidir ve insan dokunuşu sayacında görünür; prova fikstürleri yeni aktarım satırı için yeniden üretilir
(`26f`). (B) iki hedefte yeni bir defterin ilk genesis'inden satır 7'deki gibi koşar: oyuncak API'deki `main`'den,
kopya `targets[].base_sha`'dan kesilir; döngü başı olan bir hedefe genesis yazmaz. Bir defterde yine de birden çok
genesis varsa `stage-open` son genesis'i okur (`26d`).
**Dış kesinti** (sahip kararı, 2026-11-17, E633). Canlı bir (B) döngü koşusu yalnız adı konmuş bir dış kesinti
yüzünden kırmızıysa (döngünün çağırdığı dış bir hizmetten HTTP 5xx ya da bağlantı hatası: Rekor/Sigstore, npm kayıt
deposu, GitHub API'si ya da Actions erişilemez; kırmızı işin kendi çıktısında görünür), operatör o devir için koşuyu
Başarısızlık'tan önce bir kez yeniden tetikleyebilir. Yeniden tetik yalnız kırmızı koşu hiçbir hedef ref'i yazmadıysa
uygulanır (sahip kararı, 2026-11-18, E638): yazılmış ref'leri adlandıran bir `yaz` sert duruşu, yani hedefe yazdıktan
sonra kırmızı olan koşu, yeniden tetiklenmez; Başarısızlık uygulanır. Yeniden tetik bir insan dokunuşudur ve kaydedilir
(`pilot-log.md`, iki koşunun kimliği). Yeniden tetiklenen koşu yine kırmızıysa ya da kırmızı beynin kendi mantığından
geliyorsa (bir ret, kesintiden gelmeyen kullanılamaz girdi, böyle bir kesinti olmayan sert duruş; E635), Başarısızlık
bugünkü gibi uygulanır.

**Her yeni hedef.** Satır 3–7 her yeni yazma modu hedefinde tekrar edilir; satır 6 P1 aktarımından sonra
`drift.check` ile her döngü yeniden doğrulanır (`21`), ondan önce yalnız genesis'te; satır 5 P1'le gelir.
**Eğitim hedefi** için satır 3–4 yerine: operatörün özel **eğitim deposunu** (ilk eğitim hedefinde) aç, yazar App'ini
yalnız oraya kur, hedef başına bir dal ayır; üçüncü kişi repolarına hiçbir App kurulmaz, hakem onları kimliksiz klonlar.

**Mühürlü depo (K5 ön koşulu, `03`).** Held-out havuzunu getiren aşama açılınca, ilk held-out havuzundan önce:
özel mühürlü depoyu aç; **mühür App'ini** yalnız oraya kur (içerik yazma); mühür App anahtarını ve
HMAC mühür anahtarını hakem reposunun sırlarına ekle. Bu, aşama çıkışındaki aktarım gibi bir insan
dokunuşudur ve sayaçta görünür.

Bu bölümün özeti de hakem reposuna yazılır ve genesis satırına bağlanır. P1 aktarımından sonra her döngü
kurulumun bozulmadığını `drift.check` ile doğrular; bozulmuşsa sistem sert durur ve kalkış operatörün
döngü dışı işidir (`28`).

**Aktarılmış hakemin `head_sha`'sız geri alma satırı** (rapor masası uzlaşısı (2026-11-28), seed-108; sıkılaştırma,
hiçbir şey gevşemez). `26f:17-18` her yeni geri alma satırında olduğu gibidir: `payload {merge_sha, head_sha}`, ikisi
de zorunlu; `head_sha`'yı isteğe bağlı yapan şema reddedildi (beyin `e1ee6a1`'in reddi durur). **Eski satır:**
`head_sha` yazan bir hakemi kuran kabul edilmiş aktarımdan önce yazılmış `{merge_sha}` geri alma satırı yazıldığı gibi
okunur: defter yalnız eklemedir (`01b:33`, `13:70-72`), satır onarılmaz, yeni alan yoktur. O aktarım, defterin son
genesis satırının adlandırdığı aktarım satırından (`import_line_sha256`) sonra başka bir `referee_tree_sha256` taşıyan
ilk `setup/imports.jsonl` satırıdır; eski satırın `ts`'i onunkinden kesin olarak öncedir. Böyle bir satır yoksa hiçbir
`head_sha`'sız satır eski değildir ve uymaz; `ts`'i o satırınkine eşit ya da sonra olan da uymaz. Son eski satırdan
sonraki baş biçimle yargılanmaz: eski satır başı kimlikle adlandırmaz ve `13:50-58` olduğu gibi tutar (E637). Bugünkü
oyuncakta bir aktarımdan sonra `çek`'in sonucu `13`'ün zincir kırığıdır: beyin `0d896f0` onu şemayla verir; eski satır
için şemanın yerini bu okuma alır, sonuç aynıdır, gevşetme değildir. **Oyuncağın yeni genesis'i planlıdır**, yalnız
oyuncakta: `head_sha` yazan hakemi kuran aktarımda (P1 aktarımı) `25a:25-33`'ün arşivi (`<aktarım>` P1 aktarım
satırının `row_hash`'idir) ve silmesi, sonra yeni defterin ilk genesis'i (`25a:38-39`); kopyaya dokunulmaz: defterinde
geri alma satırı yoktur, dalları ne arşivlenir ne silinir. Olgu (2026-11-28): oyuncağın defterinde 44 `head_sha`'sız
geri alma satırı vardır (satır 41–1245, hepsi provanın merge'ünü geri alır); hepsini `setup/imports.jsonl`'un ilk
satırının (2026-11-19T08:58:57Z) aktardığı ağaç `81209a04…` yazdı, `26f:18`'in `head_sha`'sından önce.
