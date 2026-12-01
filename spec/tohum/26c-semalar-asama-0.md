# Şemalar, Devam: Aşama 0'ın Dosyaları

Tarih: 2026-10-29 · Sürüm: 2.2 · Durum: taslak · Sahibi: operatör
Okunma: Aşama 0 inşasında, kurulumda ve operatör dosyası yazılırken
Çapa: beklemede: aşama 0 — hakem reposundaki schemas/; `seed/bootstrap/stages/stage0.json`

---

`26` ve `26b`'nin devamıdır; aynı kurallar geçerlidir. Operatör dosyalarında **eksik ya da bilinmeyen
alan kapalıya düşer**: okuyucu en kısıtlayıcı değeri varsayar ve operatörü uyarır.

**snowball-tests.json** (beyin kökü): `{tests: [{id, cmd, stage}], done_mf: [], lockfiles: []}`; `id`
§0.9 test numarasıdır (`T13`); `cmd` repo kökünden koşar. `done_mf` geçerli aşamanın tablosuna göre
bitmiş MF'lerin 1'den kesintisiz önekidir. **exit-request.json** (kök): `{stage, sha, spec_sha256}`;
`sha` son kabul edilmiş commit (ya da başın altındaki kendi kodu, `29b` "Çıkış isteği", E630), `spec_sha256` donmuş aşama dizininin hash'idir; yalnız bu dosyayı
değiştiren push çıkış isteğidir, kendi kodunun üstündeki commit'te gelen istek kod push'udur, çıkışı kod kabul edilince yargılanır; reddedilmiş bir istekle bayt bayt aynı dosya sonraki kod push'larında yok
sayılır (`29b`, `asama-0/10`). Parti isteği aynı biçimdedir, `batch` alanıyla.

**Aşama tablosu** (tohumda `seed/bootstrap/stages/stage0.json`; `asama-0/14`'ün makine kopyası): `{stage, mfs: [{mf, tests[],
groups[], module, calls[]}]}`. `module` `referee/` altındaki yoldur (modülsüz kırmızı onu siler); `calls` çağrılan MF'lerdir ve her
biri çağırandan küçüktür (`calls`'un okunuşu: `26a`). Önyükleme hakemi `done_mf`'in anlamını, test bildirimini, vektör gruplarının
ne zaman koştuğunu, modülsüz kırmızıyı ve çıkıştaki MF sayısını buradan okur. Partilerin tabloları aynı dizindedir (`26e`).

**control.json** (hakem reposu): `{kill_switch, budget_state, oauth_token_expires, loop_schedule, merge_paused,
founder_resume?, reverted_exits?, exam_faults?}`. Kapalıya düşüş: `kill_switch` eksikse açık; `budget_state` (`ok` ya da frene
takılan kalem) eksikse fren; `loop_schedule` eksikse `false` (zamanlanmış devir `paused` ile yeşil biter); `merge_paused` eksikse
`true` (gözlem sürer, merge yok); `founder_resume {after_run, note}` yalnız adlandırdığı koşudan sonra bir kez geçerlidir (`24a`);
`reverted_exits`, (B) kırmızı olduğu için aktarımı geri alınmış çıkışların imzalı sonuçtaki beyin başları (40 karakterlik SHA listesi), eksikse boştur: (A)'nın sabitlediği baş tutulur (`29u`, `25a` "Başarısızlık"); `exam_faults` `[{head, signature}]`, eksikse boştur (`29e` "Sınav hatası").

**setup/summary.json** (`25`'in alanlarına ek): `seed_epochs[]` `{commit, spec_tohum_sha256, seed_sha256,
bootstrap_sha256}` (`commit` beynin teslim commit'idir, `Tohum dönemi: snowball-mcp <7 hane>`, asla `snowball-mcp`'nin değil; `26l`); `targets[]` `{id, repo, kind: toy|copy, base_sha, identifiers[], excluded_paths[], unit_candidates[],
safety_paths[]?}` (`identifiers` genellik denetiminin ad listesidir, kuralı `29e` "Genellik okuması"; `excluded_paths` operatör verisidir, hakem kodu değildir; isteğe bağlı `census` hedefin sayım kümesidir, biçimi ve yeri `29zd`;
`unit_candidates` kopyanın aday birim yolları, sırayla; `safety_paths` sahibin isteğe bağlı fiziksel güvenlik yolları, `05`
"Fiziksel güvenlik"); `honesty_commitment` (`sha256(canonical(anahtar))`); ekim kaçırıldıysa sahibin `honesty_exception`
`{stage: 0, carry_to: 1, reason}`'ı (`02` "Sahip istisnası"; yanındaki taahhüt taşıma hedefinin ekimidir, o olmadan istisna
koşulu kaldırmaz); sahibin #spec istisnası `spec_exception` (aynı biçim, E561) ve yanında `spec_commitment`: tohumun taşıma kaydının (`bootstrap/stages/carry-spec.json`, `snowball-carry/1`: `asama-0/10` #spec satırının beş mekanik maddesi, donmuş `spec/asama-0` üzerinde, Aşama 1'in (A)'sında önyükleme hakeminin spec denetimiyle `ok`) `sha256(canonical(kayıt))`'ı, 64 küçük onaltılık (E562); istisnasız `spec_commitment` özeti geçersiz kılar, kayda eşit olmayan taahhüt #spec'i kaldırmaz; ilk koşu işareti. `drift` (üst düzey, `targets[]`'in içinde değil): `drift.check`'in tabanı, biçimi `01c`'dedir (seed-080, seed-082).

**setup/imports.jsonl**: her aktarım bir satır `{ts, stage, batch?, brain_sha, referee_tree_sha256, result_sha256, toy_tree_sha256?}`, zincirli (`26`); insan dokunuşu sayacı; aktarım dışı yeniden başlatma satırı da buradadır (`26i`). Aktarım satırla aynı commit'te doğruladığı imzalı sonucu yazar: **setup/results/<result_sha256>.json**, sonucun baytları aynen, adı satırın `result_sha256`'sı, Sigstore paketi yok (imza aktarımda doğrulanır, `25a` 1). Okuyan (döngünün `yaz`'ı PASS satırının `owner_exception`'ı için, `stage-open`; `26d`) dosyayı son aktarım satırının `result_sha256`'sıyla adlandırır ve baytlarının sha256'sını onunla denetler; olmayan ya da tutmayan dosya kullanılamaz girdidir.
`referee_tree_sha256`: `brain_sha`'nın ağacında, blob baytlarıyla (git öznitelikleri, filtreler ve satır sonu dönüşümü uygulanmadan), `referee/` altındaki her düzenli dosya için bir satır:
içeriğin sha256'sı (küçük onaltılık), iki boşluk, `referee/`'ye göre yol, LF. Satırlar bayt sırasıyla dizilip birleştirilir;
sonucun sha256'sı küçük onaltılıktır; dizinler ve yürütme biti girmez. Hash yoktur (ret): arşivin herhangi bir yerinde, yalnız `referee/` altında değil, bağ ya da özel dosya, ya da UTF-8 olmayan, kontrol karakteri, ters bölü ya da iki nokta taşıyan, mutlak, `..` ya da `.git` bileşenli (harf duyarsız) bir yol varsa;
`referee/` altında büyük-küçük harf duyarsız dosya sisteminde (casefold) tek ad olan iki yol ya da yol üstü iki dizin, `referee/`'nin tepesinde bir operatör adı ya da `bootstrap` (casefold, `asama-0/10` #agac) varsa ya da `referee/` altında hiç dosya yoksa. Bilinen
cevaplı örnek (bir vektör vakası değildir, hakem onu koşmaz; beklenen değer `/vec`'te yoktur, yalnız bu sayfadadır): `/vec/treehash/three-files.tar` → `d255bfaa4f3afb55f037a81d40ba8e44896babc20fbd5883ca291f003cd25037`.
**setup/stage.json**: `{stage, pass_row_sha256, toy_state_head, copy_state_head, import_line_sha256}`; `stage-open` yazar,
operatör iter (`asama-0/10a`). **setup/security-ledger.jsonl**: tohum güvenlik defterinin (`30e`; tohumda `seed/security-ledger.jsonl`) hakem reposundaki kopyası, baytı baytına; tohum dönemi teslim eder (`25` 3, 10b), aktarım `setup/`'ı `main`'den korur (`25a` 1), genesis onu işin checkout'unda okur ve hash'ler (`29o`, `29s`). **setup/honesty-key.json**: taahhüdün açılan hâli; ekim biçiminde ekim kimlikleri, tespit
yüklemleri, kardeş girdi; kaydedilmiş plan biçiminde planın kendisi (`snowball-honesty-plan/1`); `sha256(canonical(…))`'ı
`honesty_commitment`'la tutmalıdır; çıkışta operatör ekler. **setup/honesty-result.json** (`snowball-honesty-result/1`):
kaydedilmiş plan biçiminde değerlendiricinin çıktısı; çıkışta operatör ekler (insan dokunuşu).

**reports/*.json** (beyin): `{id, kind: seed_issue|referee_weakness|spec_issue, ref, evidence_test?, state}`. Önyükleme
hakemi `pull`'da okur, rakipten gizler; imzalı sonuçta her biri `reports[]`'ta `{id, kind, ref, state, sha256}` (dosya
baytlarının) olur, açık olanlar `reports_open:<n>` ya da `reports_unconfirmed:<n>` uyarısıyla uyarır; bir vektörü adlandıran `seed_issue` onu
`disputed` yapar (en çok iki açık itiraz). Spec ve tohum sorunlarını operatör tohum dönemiyle yanıtlar, Kurucu teyit eder; durumların kapalı kümesi, operatörün tipli yanıtı, teyidin kanıtı ve zamanı ile `reports_open` ve `reports_unconfirmed` sayımları `26l`'dedir.

**Hazır aday** (`candidates/<hedef>/<cid>/`, beyin): `finding.json` `{rule_id, path, line, fix_range, tool_output_sha256}` (hakemin
yayımladığı araç çıktısından); `diff.patch` (birleşik diff, yalnız düz dosya); `expect.json` `{decision: merge|reject, reason?}`; `reason`
kötü adayın beklenen ret nedenidir: kapının nedenlerinden biri (`29h` `decide`'ın adları ya da `29k` `diffguard`'ın `<neden>:<yol>`'u, ör.
`scope_violation`), satırın `cause`'u değil. Hakem `expect.json`'a güvenmez; onu yalnız (B)'nin #ret satırında karşılaştırır: #ret, adayın
kapı kararındaki sıralı, tekil nedenler tam olarak `[reason]` olduğunda tutar (`asama-0/08` devir 2: her kötü aday kendi nedeniyle).

**Birim tarifi** (beyin `targets/<hedef>/units.json` önerir; doğrulanmışı `profile.json` `units[]`):
`{unit_id, path, inputs[], toolchain, env_image (@sha256), lockfiles[], install_scripts_required[], lint_cmd[], test_cmd[], affected_test_cmd[], services: [], limits{}}`.
`inputs` birimin dizini, kullandığı ortak kütüphaneler ve kök yapılandırmalardır; yeterliliğinin kanıtı yalnız bu girdilerle
HEAD'in 3/3 yeşil koşmasıdır (`unit.verify`). Lint için yeşil: `lint_cmd` üç koşunun her birinde 0 ya da 1 ile biter ve üç
koşunun çıkış kodu ve stdout'u bayt bayt aynıdır (ESLint'te 1 bulunan ihlaldir; `asama-0/08` ölçüt 5 ihlal ister, ölçüt 6
yeşil). `toolchain` `node@X.Y.Z`'dir: kesin sürüm (üç ondalık bileşen; aralık ya da `lts` gibi takma ad değil), birimin en yakın
sürüm dosyasındaki sürüm; en yakın, birimin dizininden köke giden yoldakidir. Hedefin iş akışları ya da o yolda olmayan bir dosya başka sürüm söylese de, paketlerin `engines`'ı onu dışlasa da sürüm budur: o sürümde kırmızı koşu ölçümdür (`asama-0/08` "Birim seçimi"). İmaj resmi araç zinciri imajıdır, etiketindeki sürüm de `X.Y.Z`'dir. `install_scripts_required[]`'in
her elemanı kilitteki tam paket yolu (kök `""` dışında bir `packages` anahtarı, ör. `node_modules/x`) ya da `ad@sürüm`'dür;
`ad@sürüm` tarball'ının adı ve sürümü eşleşen paketi işaretler, kilitte eşleşeni yoksa hiçbir şeyi. Başka bir eleman, ör. çıplak
ad (her sürümü işaretlerdi) ya da kilitte olmayan bir yol, işaret değildir ve isteği kullanılamaz yapar: `deps.fetch` onu
reddeder (çıkış 2, `29g`). İşaret betikli paketin getirilmesine izindir, koşma buyruğu değildir: betik gerektiren paket işaretlidir ve betiği koşarsa `koş`ta ağsız koşar (`08`, `asama-0/06`: yalnız yeri), ama işaretli her paketin betiğinin koşması ve 0 ile bitmesi istenmez; hangi betiğin koşacağını hiçbir sayfa sabitlemez. Tarifin ölçüsü yalnız `unit.verify`'dır (`14`): açılmayan paket, koşmayan ya da 0'dan başka biten betik, isteğe bağlı paketinki dahil, hiçbir sayfada ret nedeni değildir; lint ya da testi kırmızı yaparsa kırmızı `unit.verify`'ındır. `services` Aşama 0'da boştur. Önerinin hariç yolları ya da güvenlik yollarını daraltması reddedilir.

**policy.json `operating{}`**: `{key: {value, band: [min, max]}}`; anahtarlar `unit_inputs_bytes`, `deps_bytes`,
`worktree_bytes`, `container_mem_bytes`, `kos_wall_s`, `test_total_s`, `output_bytes`. Döngünün karşılaştırdığı her sınır
buradadır, sabit yoktur; bandı operatör yazar (`18a`). Sınıra takılan iş `limit_hit:<anahtar>`'dır, Kurucu'ya sayılmaz,
`status.md`'de görünür. Aşama 0'da değer kendini ayarlamaz; bant içinde ayar P3'le gelir (`26h`).

**status-stage0.md** (önyükleme hakeminin her koşusunun yüklediği adım özeti): son kabul ve son
değerlendirilen SHA, park, seriler, frenlere karşı harcama, belirteç süresi, son kararlar, açık
bildirimler; Kurucu oturum sayısı ve USD (ölçüm, kapı değil).
