# Çıkıştan Sonra: Sabitlenen SHA ve `main`

Tarih: 2026-11-14 · Sürüm: 2.2 · Durum: taslak · Sahibi: operatör
Okunma: Aşama 0'ın (A)'sı kabul edildikten sonra; (B) sürerken, yeni çıkış isteğinde, aktarımda ve `stage-open`'da
Çapa: `seed/bootstrap/snowball_bootstrap/cli.py` (`exit_pin`), `decide.py`; `seed/bootstrap/tests/test_flow.py`

---

Sahibin kararı (2026-11-14, kesin; E590): (A) kabul edilince sabitlenen yalnız kabul edilen SHA'dır, `main` değildir.
(A)'nın kendisi `29b` "Çıkış isteği"ndedir; sonrasını bu sayfa söyler. `asama-0/01` D1, `asama-0/10a` ve
`asama-0/11`'deki dondurma cümlelerinin yerini bu sayfa alır (`02` 1: tohum geçerlidir; donmuş sayfalar değişmez).

**Sabit.** İmzalı durum (A)'nın başını `exit_accepted_sha`'da tutar. Aktarım SHA'yı imzalı sonucun
`exit.brain_sha`'sından alır; (B) o SHA'nın `referee/` ve oyuncak ağacını koşar (`25a` 1-2). Alanı yalnız (A)'dan
yeniden geçip kabul edilen bir çıkış isteği değiştirir; reddedilen istek eskisini bırakır. Kilit sonraki aşamayı açınca
ya da operatör o başı `control.json` `reverted_exits`'e yazınca (`25a` "Başarısızlık"; aktarımdan önce `29b` "Çıkıştan
sonra") sonraki sonuç alanı unutur ve liste sonradan temizlense de geri gelmez. Başka hiçbir push alanı değiştirmez.

**`main` serbesttir.** Kurucu (A)'dan sonra da `main`'e iter; her push olağan yargılanır (`29b`). Spec, test, manifest,
`docs/`, oyuncak ya da `referee/` değişikliği (A)'dan sonra ret nedeni değildir: `changed_after_exit` ve
`referee_changed_after_exit` yazılmaz. Kabul edilen push `last_accepted_sha`'yı ilerletir, `exit_accepted_sha`'ya
dokunmaz; `main`'in sabit SHA'dan ileride olması olağan durumdur. Yan dal yalnız `main`'e ait olmayan işi tutar (`15`
9).

**Hakeme ne ulaşır.** Hakemin kodu yalnız aktarımla değişir (`25a` 1-4): kabul edilen bir `referee/` değişikliği de
oyuncağın ağacı da döngüye bir sonraki aktarımla ulaşır. Sabit varken push'un kendi değişiklikleri `referee/`'ye
dokunuyorsa imzalı sonucun `warnings`'inde `referee_ahead_of_exit:<sabit SHA'nın ilk 7 hanesi>` vardır: ret nedeni
değildir, karar ve seriler değişmez; `main`'deki hakem kodunun koşan hakemden ayrıldığını söyler.

**Döngü ne okur.** `çek` `candidates/` ve `targets/`'ı kabul edilmiş SHA'da (`state.last_accepted_sha`) okur. Koşan
hakem ağacı son aktarım satırının `brain_sha`'sındaki `referee/`'dir: o SHA kabul edilmiş SHA'nın kendisi ya da atasıdır
ve oradaki `referee/` hash'i satırın `referee_tree_sha256`'sıdır. Kabul edilmiş SHA'daki `referee/`'nin aktarılandan
farklı olması durdurma nedeni değildir; `asama-0/01` D1'in son hücresindeki karşılaştırmanın yerini bu cümle alır.

**Aşama kilidi.** `stage-open` beyni okumaz: PASS satırını, hedeflerin son genesis satırını ve son aktarım satırını
bağlar (`25a` 9, `26d`). `main`'in aktarılan SHA'dan ileride olması kilidi ne engeller ne açar; kilitten sonra
yargılanan ilk push Aşama 1 tablosuyla yargılanır ve sonucu alanı unutur.

**İkinci (A).** Sabit varken kabul edilen yeni bir çıkış isteği alanı yeni başla değiştirir; aktarılmış olan değişmez,
yeni baş yalnız operatör onu aktarırsa koşar. Yerine yenisi geçmiş eski bir başı `reverted_exits`'e yazmak hiçbir şeyi
boşaltmaz; kilit (B)'nin koştuğu aktarım satırını bağlar (E377).

**Geçiş.** Kararın öncesinde imzalanmış bir (A) aynen geçerlidir: durumun şeması değişmez, alan okunur ve yeniden
yargılanmaz; kararın öncesinde `changed_after_exit` ya da `referee_changed_after_exit` ile reddedilmiş bir baş yeniden
yargılanmaz, içeriği sonraki push'la gelir.

**Kapalı PR'ların okuması** (rapor masası uzlaşısı (2026-11-28), seed-107; yol ve taban kurulduğu gibi benimsendi,
beyin `0d896f0`, bir sıkılaştırmayla). `01b:78`'in kapalı PR okuması yazarın korumasında tek GET'tir, yalnız bu
yazımla: `GET pulls?state=closed&head=<sahip>:brain/c/<id>&base=brain/integration&per_page=100`; `<sahip>`
yapılandırılmış reponun sahibidir (bir çatalın dalı listelenmez), `<id>` aday kimliğidir. Koruma kapalı okumayı yalnız
baş `brain/c/<id>` ve taban `brain/integration` için kabul eder; başka sorgu, baş ya da taban reddedilir (yapım
`brain/` altındaki her iki dalı alır: `referee/target/write.py:16-18`, `:262`). **L-AM2 daraldı** (bir sıkılaştırma,
sahibe bildirilir): `01b:78`'in L-AM2'ye bağladığı okuma bu tek yazımdır; yazma, merge ve ref kuralı değişmez.
L-AM2'nin `GET commits/<sha>/pulls`'u bu okuma değildir: GitHub'ın belgesine göre birleşmeden kapatılmış PR'ı
listelemez; açık PR'ların okuması kalır (`07:78`). Sayılan öğe GitHub'ın `closed` ve `merged_at` `null` diye
listelediği PR'dır; sayılanı olmayan tam sayfa (100) bir okuma hatasıdır, devrin kesintisi (kurulduğu gibi
benimsendi), ret değildir; ikinci sayfa okunmaz. Kimin, ne zaman ve neden kapattığı okunmaz. **Zaman sınırı yoktur:**
`pull_closed` o baştan o tabana birleşmeden kapatılmış her listelenen PR'ı, ne zaman açıldığına bakmadan sayar,
genesis devrinde de (etkinleştirme D5'in merge'ünü kesimden önce okur, beyin `referee/activate.py:270`); kurulan ret
durur. PR'ı birleşmeden kapatılmış aday kimliği bir genesis'ten sonra da kullanılmıştır: sonraki denemeye üretici yeni
bir kimlik verir (kimlik, üreticinin yazdığı `candidates/<id>/` yolundaki addır, `26p:37-39`).

**Aday kimliğinin tek biçimi** (rapor masası uzlaşısı (2026-11-29), seed-109; sıkılaştırma, sahibe bildirilir).
`brain/c/<id>` dalına inebilen her adayın kimliği `26p:38`'in biçimindedir: `[A-Za-z0-9][A-Za-z0-9_-]{0,127}`,
noktasız (kimlik dalın adıdır, `26p:76`; yukarıda `:61`). `:50`'nin `<id>`'si budur; koruma kapalı okumayı yalnız
`<id>`'si bu biçimde olan baş için kabul eder. Hazır aday (`candidates/<hedef>/<cid>/`, `26c:55`) da bu biçimdedir:
noktalı ya da başka biçimli bir `<cid>` `koş`'ta `candidate_id_invalid` ile reddedilir, onun için bir şey yazılmaz
(`26p:40` gibi); ret yalnız o adayındır. Çalışma-zamanı adayının noktalı kimliğini `koş` reddeder (`26p:40`), koruma
da reddeder. Geniş biçim (nokta olabilir; yalnız git'in dal adı saymadığı `..`, sondaki `.` ve `.lock` reddedilir)
alınmadı: bunların hepsinde nokta vardır. `26r:17`'nin "yalnız çalışma-zamanı aday kimlikleri" sözü organ kimliğine
karşıdır; organ kimliğinin biçimi (`26r:15-16`, nokta olabilir) değişmez. Olgu (2026-11-29, beyin `64b9829`): beynin
yedi hazır adayının (`toy` beş, `copy` iki) hiçbirinin kimliğinde nokta yoktur.
