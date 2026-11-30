# Şemalar, Devam: Parti MF'sinin Bitişi ve (B)'nin Canlı Kanıtı

Tarih: 2026-11-30 · Sürüm: 2.2 · Durum: taslak · Sahibi: operatör
Okunma: bir partinin `done_mf`'i ya da çıkış isteği yazılırken, P1 aktarılırken ve P1'in (B)'si okunurken
Çapa: beklemede: P1 aktarımı — aktarılmış ağacın devirlerinin `yaz` sonuçları, genesis olmayan ilk devir dahil

---

`26j`'nin MF8 ve MF9 "Bitti" cümlelerinin okunuşu (rapor masası uzlaşısı (2026-11-30), seed-112; operatör kararı,
sahibin yetkisiyle, sahibin gevşetmeme kuralı altında; hiçbir şey gevşemez). Arayüz olgularıdır; kodun nasıl
yazılacağı Kurucu'nundur. Aşama sayfaları satır numarasıyla değil, satırlarıyla ya da sözleriyle anılır: beyindeki
kopyaları Kurucu'nundur; aşama spec'i tohumla çelişirse tohum geçerlidir (`02:13`).

**"Bitti" ve "canlı".**
- Bir partinin MF'si `done_mf`'e (`26c:12-14`, `26e:13`) kuralları ve bağlantısı önyükleme hakeminde kanıtlanınca
  girer: testleri bildirilmiş ve yeşil, modülsüz kırmızısı (`asama-0/14` "Modülsüz kırmızı"; `29b:73` "modülsüz
  kırmızı her MF içindir") ve rakip.
- Partinin kodu canlıya yalnız kendi aktarımıyla girer: (A), operatör aktarımı, (B)'de partinin ilk okuyucusunun
  canlı koşusu (`02:46-49`, `02:80`, `01a:53-55`; `asama-1/13`'ün 2-4. adımları; `26h:12-13`; `asama-1/06` "Önce: P1
  partisi"). Bu yüzden `26j:27-28`'in (MF8, "her canlı devirde boş girdiyle koştuğunda") ve `26j:40-41`'in (MF9, "ret
  canlı koştuğunda") canlı koşusu `done_mf`'in koşulu değildir: partinin (B)'sinde okunur (aşağıda).
- Emsal Aşama 0'dır: MF'leri önyükleme hakeminin koşusu yeşilken kapandı, gerçek koşuları (B)'nindir (`asama-0/14`'ün
  "Kum" sütunu, ör. MF17 "gerçeği (B)", MF18 "gerçeği #genesis"; `asama-0/10a`'nın #merge ve #ret satırları).
- MF9 bu kanıtla biter; MF10–MF12 önekte kendi testleriyle gelir (`26e:13`). Eklenen her MF'yi kendi modülsüz
  kırmızısı, isteği kendi biçimi yargılar (`26c:14-17`; `29b:73` "Kendi başını adlandıran istek"); nasılı Kurucu'nundur.
- **MF8, açıkça.** `26j:27`'nin harfiyle MF8'in 2026-11-21'den beri `done_mf`'teki yeri durmazdı: kodunu hiçbir canlı
  devir koşmadı. Alınan okunuşla durur, MF9'unkiyle aynı nedenle.
- İkinci yol reddedildi: bir partinin kodunu çıkışından önce canlı koşturan adım hiçbir sayfada yoktur ve eklenmez;
  (B)'den önceki tek gerçek koşu `29b:73`'ün kanaryasıdır, yalnız `runner.contained`.

**Canlı ret (B)'de gereklidir** (sıkılaştırma, sahibe bildirilir: P1'in (B)'si MF8 ya da MF9 için koşul
adlandırmıyordu; hiçbir denetim düşmez).
- Adım: P1'in (B)'si. Aktarılmış ağacın devirlerinin `yaz` sonuçlarında, MF9'un okunduğu devir dahil, okunur
  (`26j:33-34`); yetkili kayıt GitHub'daki koşu ve imzalı sonuçtur (`29y:10-11`).
- MF9, her hedefin en az bir hazır adayı olan genesis olmayan ilk devirde okunur: o hazır adayların her biri nedenleri
  arasında `no_organ` ile reddedilir, hiçbiri merge olmaz. Genesis olmayan bir devirde hazır adayı olmayan hedef için
  MF9 o devirde okunmamıştır, ne yeşil ne kırmızıdır; okunmamış olgu geçti sayılmadığından her hedefin en az bir hazır
  adayı olan bir devir okunana dek (B) yeşil değildir.
- MF8 ("her canlı devirde": okunan her devir, genesis devri de): her devir `ok`'tur ve `brain/state` boş girdiden
  `findings.jsonl` ya da `unresolved.jsonl` satırı almaz (`26j:13-15`, `:27-28`).
- Okunmamış olgu hiçbir zaman geçti sayılmaz (`29j:67-68`'deki gibi).
- Kim: (B)'nin hükmü operatörün okumasıdır: operatör GitHub'daki imzalı sonucu aktarımda, aktarımın gününde okur.
  Kurucu sonraki oturumunda dosyasının hâlâ tuttuğunu okur (`29y`) ve her zamanki yolla bildirir (`26l`). Dosya en
  yeni koşuları tutar (`29y:14`): dosyasında olmayan devri Kurucu okunmamış diye bildirir; o devir hiçbir zaman geçti,
  tek başına da kırmızı sayılmaz.
- Kırmızı (bir merge, `no_organ`'sız bir ret, bir MF8 satırı, `ok` olmayan bir devir, operatörün okumadığı bir olgu):
  (B) kırmızıdır, operatör aktarımı geri alır (`asama-1/13`'ün 4. adımı: "kırmızıysa operatör aktarımı geri alır");
  Kurucu kusuru kanıtıyla adlandırır ve düzeltilmiş SHA'dan (A)'yı yeniden ister (`29b:73`); `done_mf` küçülmez (bitmiş
  MF'yi bildirmeyen push `done_mf_withdrawn:MF<k>` ile reddedilir).
- MF9'un organ adlı yarısının (`organ_not_listed:<id>`, `accept` satırı) P1'de canlı koşusu yoktur. İlk canlı
  okuyucusu Aşama 1 MF5'in kırmızı testidir (`asama-1/06`'nın 5. satırı: "Canlı koşuda kapı adayı reddeder", "bu ret bu
  satırın kırmızı testidir"; `26j:79`): o aday merge olursa ya da başka bir nedenle reddedilirse MF5 kapanmaz. O
  zamana dek onu test 55 işte tutar (beyin `6fe0f96`, `referee/tests/test_allowlist.py:739-740`).

**Kapsamadığı.** Aşama 1'in kendi MF'leri (aktarılmış hakem üzerinden canlı koşuyla kapanırlar, `asama-1/06`'nın
girişi); MF10–MF12'nin bitiş koşulları (canlı maddeleri yoktur); Aşama 1 çıkış partisi; P2, P3; (B)'den sonra
bulunan bir kapı kusuru (şerit yazarı düzeltir, sonraki aktarımda canlıdır: `01a:59-61`, `02:74-80`); MF8'in ilk
gerçek girdisi (Aşama 1 MF1, `26j:27-28`).

**Reddedilenler.** `26j:40`'ı harfiyle tutup sahip istisnası istemek: karşılanamaz ve istisna bir aşamanın çıkış
koşulunundur (`02:51-53`), bir partinin `not_all_micro_features_done`'una ulaşmaz. 9'u (B) koşulu yazmadan eklemek:
düşen denetim, yani gevşetme. Geçici bir durum ya da MF8'i çıkarmak: böyle durum yoktur, `done_mf` küçülmez. Aşama 1
MF5'i ya da MF6'yı öne almak: P1'in (B)'sinden sonradırlar (`26h:12-15`). (A)'da canlı bir iş kanaryası: gerek
yoktur, test 55 işi koşar.

**Yeniden zamanlama, adıyla** (sahibe bildirilir). (A) canlı ret görülmeden geçebilir; (B)'deki bir hata tutulan bir
çıkış yerine bir aktarımın geri alınmasına mal olur. Gevşetme değildir: harfi koşul hiçbir zaman karşılanamazdı ve
hiçbir kod onu okumadı; sayfalar her partinin canlı koşusunu zaten (B)'ye koyar. `26j:27-28` ve `:40-41`'in sözleri
durur; `CHANGELOG-18:55-59` bir günlüktür, değişmez.
