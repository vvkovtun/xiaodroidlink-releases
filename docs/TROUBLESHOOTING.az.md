# XiaoDroidLink — ekrandakı xətalar və onları necə düzəltmək olar

Dillər: [English](TROUBLESHOOTING.md) · [Українська](TROUBLESHOOTING.ua.md) · [Русский](TROUBLESHOOTING.ru.md) · [Azərbaycanca](TROUBLESHOOTING.az.md)

Tətbiqin telefonda və avtomobil ekranında göstərdiyi bütün mesajlar və hər biri ilə nə etməli. Mətninizi səhifədə axtarışla (Ctrl+F) və ya aşağıdakı mündəricatda tapın.

- [Tətbiq xətaları harada göstərir](#where-the-app-shows-errors)
- [Qırmızı «İşləmir» kartı](#the-red-not-working-card)
  - [Toxunuş və tətbiqlərin açılması işləmir](#touch-and-app-launch-are-not-working)
  - [Musiqi və bildirişlər işləmir](#music-and-notifications-are-not-working)
  - [Xəritə və telefon ekranı göstərilmir](#map-and-phone-screen-are-not-shown)
  - [Musiqi avtomobilə getmir](#music-is-not-going-to-the-car)
  - [Avtomobil tapılmır və ya qoşulmur](#the-car-cannot-be-found-or-connected)
- [Qoşulma zamanı xətalar](#errors-while-connecting)
- [Avtomobil panelindəki mesajlar](#messages-on-the-car-dashboard)
- [Daxili naviqasiya](#built-in-navigation)
- [Bağlantı tez-tez kəsilir](#the-connection-keeps-dropping)
- [Heç nə kömək etmədisə](#if-nothing-helped)

Ekran şəkilləri adi Android 16-da çəkilib və ingilis dilindədir. Samsung, Xiaomi və digər telefonlarda sistem parametrlərinin adları bir az fərqlidir — hər addımda Samsung-da harada baxmaq lazım olduğu yazılıb. Menyu adları telefonun dilindən asılıdır, ona görə mötərizədə ingiliscəsi də verilib.

<a id="where-the-app-shows-errors"></a>
## Tətbiq xətaları harada göstərir

| Telefonda | Avtomobil ekranında |
|---|---|
| <img src="../images/help/en-main-problems.png" width="260" alt="Əsas ekranda qırmızı «İşləmir» kartı"> | <img src="../images/help/en-car-problems.png" width="560" alt="Avtomobil panelində qırmızı xəta sətri"> |

1. Telefonda əsas ekranın yuxarısında **qırmızı «İşləmir» kartı**. Hər sətir nəyin işləmədiyini deyir və lazımi parametri açan `Düzəlt` düyməsi var.
2. Avtomobil panelində **«!» işarəli qırmızı sətir**. Bu, telefondakı problemin eynisidir. Sonundakı `(+3)` daha üç problemin gözlədiyini bildirir — sətir hamısı düzələnə qədər onları bir-bir göstərir. Avtomobil ekranından düzəltmək olmur: telefon lazımdır.
3. Telefonda **mərhələ adının altındakı sətir** (`Avtomobil axtarılır…`, `Xəta`) — bağlantı ilə hazırda nə baş verir.

Kart və qırmızı sətir səbəb aradan qalxan kimi özü yox olur. Tətbiqi yenidən başlatmağa ehtiyac yoxdur.

<a id="the-red-not-working-card"></a>
## Qırmızı «İşləmir» kartı

<a id="touch-and-app-launch-are-not-working"></a>
### Toxunuş və tətbiqlərin açılması işləmir

> Telefon: Əlçatanlıq → XiaoDroidLink → yandır

Avtomobil ekranındakı toxunuşlar telefona çatmır və paneldəki tətbiqlər açılmır. Əlçatanlıq (Accessibility) xidməti söndürülüb.

1. Bu sətrin yanındakı `Düzəlt` düyməsinə toxunun, izahatı oxuyun və `Razıyam` toxunun.
2. Siyahıda **XiaoDroidLink: car touch controls** tapın ("Downloaded apps" / "Installed apps" — «Yüklənmiş» / «Quraşdırılmış tətbiqlər» bölməsi).
3. Açarı yandırın və `İcazə ver` (Allow) ilə təsdiqləyin.

| 1. Razılaşın | 2. Xidməti tapın | 3. Yandırın | 4. İcazə verin |
|---|---|---|---|
| <img src="../images/help/en-a11y-consent.png" width="190" alt="Parametrlər açılmazdan əvvəl izahat"> | <img src="../images/help/en-a11y-list.png" width="190" alt="Əlçatanlıq siyahısı"> | <img src="../images/help/en-a11y-toggle.png" width="190" alt="XiaoDroidLink xidmətinin açarı"> | <img src="../images/help/en-a11y-allow.png" width="190" alt="Girişin təsdiqi"> |

Samsung: `Parametrlər → Əlçatanlıq → Quraşdırılmış tətbiqlər → XiaoDroidLink: car touch controls` (Settings → Accessibility → Installed apps).

**Açar boz görünür və ya Android «Məhdudlaşdırılmış parametr» (Restricted setting) deyir.** Bu, tətbiq mağazadan deyil, APK faylından quraşdırılanda olur:

```text
Parametrlər → Tətbiqlər → XiaoDroidLink → ⋮ (üç nöqtə, yuxarıda sağda) → Məhdudlaşdırılmış parametrlərə icazə ver
(Settings → Apps → XiaoDroidLink → ⋮ → Allow restricted settings)
```

Üç nöqtə yoxdursa, əvvəlcə açarı sınayın, imtina alın və bu səhifəyə qayıdın: bənd yalnız ilk imtinadan sonra görünür.

**Xidmət özü sönür.** Android onu tətbiq yeniləndikdən sonra və bəzən məcburi dayandırmadan sonra söndürür. Yenidən yandırın və batareya məhdudiyyətini götürün (`İcazələr` → `Batareya məhdudiyyətsiz`).

<a id="music-and-notifications-are-not-working"></a>
### Musiqi və bildirişlər işləmir

> Telefon: XiaoDroidLink-ə bildirişlərə giriş verin

Paneldə trekin adı yoxdur, pleyer düymələri heç nə etmir, mesajlar və Google Maps göstərişləri görünmür. Musiqi blokunda `Musiqi çalınmır` / `Bildirişlərə giriş lazımdır` yazılıb.

1. `Düzəlt` toxunun.
2. Siyahıda **XiaoDroidLink** seçin.
3. Bildirişlərə girişə icazə verən açarı (Allow notification access) yandırın və təsdiqləyin.

| 1. XiaoDroidLink seçin | 2. Girişə icazə verin |
|---|---|
| <img src="../images/help/en-notif-list.png" width="220" alt="Bildirişlərə girişi olan tətbiqlər"> | <img src="../images/help/en-notif-toggle.png" width="220" alt="Bildirişlərə giriş açarı"> |

Samsung: `Parametrlər → Bildirişlər → Əlavə parametrlər → Bildirişlərə giriş` (Settings → Notifications → Advanced settings → Notification access).

Açar bozdursa, bu, həmin «Məhdudlaşdırılmış parametr»dir — yuxarıya baxın.

<a id="map-and-phone-screen-are-not-shown"></a>
### Xəritə və telefon ekranı göstərilmir

> Telefonda XiaoDroidLink-i açın və ekran yayımına icazə verin

Avtomobil paneli göstərir, amma Google Maps və ya telefon ekranı əvəzinə `Telefon ekranını yayımlamağa icazə yoxdur` və ya `Telefon ekranı yayımlanmır` yazılıb. Android yayım icazəsini **hər qoşulmada** soruşur; onu yadda saxlamaq olmur ([kompüter vasitəsilə əlavə imkanlarla](EXTRAS_ADB.az.md) — artıq soruşmur).

1. Telefonda XiaoDroidLink-i açın (və ya `Avtomobildə xəritə və səsi yandırın` bildirişinə toxunun).
2. Android pəncərəsində bütün ekranın paylaşılmasını (Share entire screen) saxlayın və ekranı paylaş (Share screen) düyməsinə toxunun (köhnə versiyalarda: `Bütün ekran` → `Başla`).

<img src="../images/help/en-cast-1.png" width="240" alt="Android ekran yayımı pəncərəsi">

- «Tək tətbiq» (A single app) seçsəniz, avtomobil yalnız həmin tətbiqi göstərir, paneldəki xəritə isə boş qalır.
- `Ləğv et` toxunmusunuzsa, tətbiq daxili OpenStreetMap xəritəsi ilə panel kimi işləməyə davam edir. Pəncərəni `İcazələr` → `Ekran yayımı` → `İcazə ver` ilə qaytarın.
- Avtomatik qoşulmadan sonra hələ icazə yoxdur — telefonda bildiriş çıxır və ona toxunmaq lazımdır.

<a id="music-is-not-going-to-the-car"></a>
### Musiqi avtomobilə getmir

Avtomobil görüntünü göstərir, amma səs telefondan çalır. Başlığın altındakı ipucu hansı hal olduğunu deyir:

| İpucu | Nə etməli |
|---|---|
| `Telefon: XiaoDroidLink-də «CarLink ilə səs» yandırın` | `Düzəlt` toxunun və ya `Ayarlar` → `CarLink ilə səs` yandırın. |
| `Telefon: ekran yayımına icazə verin — onsuz səs göndərilmir` | CarLink ilə səs ekran yayımı ilə birlikdə gedir. `Düzəlt` toxunun və əvvəlki bölmədəki kimi yayıma icazə verin. |

**Spotify və SoundCloud avtomobildə çalmır.** Onlar başqa tətbiqlərə öz səslərini götürməyə imkan vermir, YU7 isə Bluetooth ilə musiqi qəbul etmir. Ona görə XiaoDroidLink onları pleyer kimi göstərmir. Səsin YouTube Music, Deezer, Samsung Music və VLC-dən işlədiyi yoxlanılıb.

CarLink ilə yalnız musiqi ötürülür. Naviqasiya səsi, ChatGPT və zənglər avtomobilin Bluetooth-undan istifadə edir — `Avtomobilin Bluetooth-u qoşulmayıb` bildirişini görsəniz, ona toxunun və Bluetooth siyahısında avtomobili seçin. Tətbiq həmin an bağlantını kəsir (YU7 CarLink işləyərkən Bluetooth qəbul etmir) və Bluetooth qoşulan kimi özü yenidən qoşulur. Avtomobilin Bluetooth-unu CarLink başlamazdan əvvəl qabaqcadan qoşmayın: avtomobil CarLink başlayanda belə bağlantını kəsir. Bildiriş vasitəsilə qoşulduqdan sonra avtomobil ekranında CarLink-i bağlamayın — onda Bluetooth sonrakı qoşulmalarda da qalır. Ətraflı: istifadəçi təlimatında avtomobilin Bluetooth-u ilə zənglər və səs bölməsi.

<a id="the-car-cannot-be-found-or-connected"></a>
### Avtomobil tapılmır və ya qoşulmur

> Bluetooth, məkan, mikrofon və bildirişlərə icazə verin

Əsas icazələr yoxdur. `Düzəlt` toxunun və hər pəncərəni qəbul edin. Məkan lazımdır, çünki Android onsuz Bluetooth cihazlarını və Wi‑Fi şəbəkələrini axtarmağa icazə vermir.

Pəncərələr artıq çıxmırsa (əvvəl iki dəfə imtina etmisinizsə):

```text
Parametrlər → Tətbiqlər → XiaoDroidLink → İcazələr → «Yaxındakı cihazlar», «Məkan», «Mikrofon», «Bildirişlər»ə icazə verin
(Settings → Apps → XiaoDroidLink → Permissions → Nearby devices, Location, Microphone, Notifications)
```

<a id="errors-while-connecting"></a>
## Qoşulma zamanı xətalar

Mətn əsas ekranda mərhələ adının altında görünür. Dörd nişan `Bluetooth · Kod · Wi‑Fi · Avtomobil` bağlantının hansı mərhələyə çatdığını göstərir.

| Bluetooth sönülüdür | Avtomobil tapılmadı |
|---|---|
| <img src="../images/help/en-bt-off.png" width="240" alt="Xəta: Bluetooth sönülüdür"> | <img src="../images/help/en-car-not-found.png" width="240" alt="Avtomobil tapılmadı"> |

### «Bluetooth» mərhələsi

| Mesaj | Nə deməkdir | Nə etməli |
|---|---|---|
| `Əvvəlcə Bluetooth və məkana icazə verin` | Əsas icazələr yoxdur. | Android pəncərələrini qəbul edin və yenidən `Qoşul` toxunun. |
| `Bluetooth sönülüdür` | Telefonda Bluetooth söndürülüb. | Bluetooth-u yandırın, `Ayır`, sonra `Qoşul` toxunun. |
| `Avtomobil ekranında CarLink-i açın` | Tətbiq avtomobili axtarır. Xəta deyil. | YU7 ekranında CarLink-i açın və yarım dəqiqəyə qədər gözləyin. |
| `Avtomobil tapılmadı. Avtomobildə CarLink-i bağlayıb yenidən açın` | Avtomobil 30 saniyə ərzində cavab vermədi. | Avtomobildə CarLink-i bağlayıb yenidən açın. Telefonu yaxınlaşdırın. Telefonun Bluetooth-unu söndürüb yandırın. Telefonun məkanının yandığını yoxlayın (yalnız icazəni deyil, açarın özünü). |
| `Bluetooth axtarış xətası (rəqəm)` | Android axtarışı başlada bilmədi. | Bluetooth-u söndürüb yandırın. Təkrarlanarsa, telefonu yenidən başladın. |
| `Avtomobil Bluetooth ilə cavab vermir` | Avtomobil tapıldı, amma bağlantı alınmadı. | Avtomobildə CarLink-i bağlayıb yenidən açın, sonra `Ayır` → `Qoşul`. |
| `Avtomobil CarLink kimi cavab vermir` | Tapılan cihaz CarLink protokolu ilə danışmır. | Avtomobil ekranında başqa qoşulma üsulu deyil, məhz CarLink göstərildiyinə əmin olun. Yenidən açın. |
| `Bluetooth əlaqəsi kəsildi` | Əlaqə kəsildi; tətbiq özü yenidən qoşulur. | Gözləyin. Bərpa olunmazsa: `Ayır` → `Qoşul`. |

### «Kod» mərhələsi

| Mesaj | Nə deməkdir | Nə etməli |
|---|---|---|
| `Avtomobil ekranındakı kodu daxil edin` | Avtomobil 6 rəqəm göstərir. | Onları tətbiqdə və ya birbaşa `Avtomobil 6 rəqəm göstərir` bildirişində yazın. |
| `Kod 6 rəqəmdən ibarətdir` | Rəqəmlər azdır və ya çoxdur. | Düz altı rəqəm daxil edin. |
| `Kod qəbul edilmədi. Avtomobildəki yeni kodu daxil edin` | Kodun vaxtı bitib və ya səhv yazılıb. | Avtomobil artıq yeni kod göstərir — onu daxil edin. |
| `Avtomobil ekranındakı kod lazımdır` | Avtomobil kodsuz girişdən imtina etdi (məsələn, telefonu unudub). | Ekrandakı kodu daxil edin. |
| `Kodu göndərmək alınmadı, yenidən cəhd edin` | Göndərərkən Bluetooth kəsildi. | Yenidən `Kodu göndər` toxunun. |
| `Avtomobil kod istəyir — yenidən qoşulur` | Kodsuz avtomatik qoşulma alınmadı. | Heç nə; gözləyin — tətbiq yenidən başlayır və kod istəyir. |
| `Kodsuz giriş` | Avtomobil telefonu tanıdı. Xəta deyil. | — |

Avtomobil heç vaxt kod göstərmirsə, avtomobildə CarLink-i bağlayın, yenidən açın və telefonda `Qoşul` toxunun.

### «Wi‑Fi» mərhələsi

| Mesaj | Nə deməkdir | Nə etməli |
|---|---|---|
| `Qeyd: aktiv VPN avtomobillə əlaqəni bloklaya bilər` | Qoşulmadan əvvəl xəbərdarlıq. | VPN-i söndürün və ya orada XiaoDroidLink-i istisna edin (split tunnelling). |
| `VPN avtomobillə əlaqəni bloklayır. VPN-i söndürün və ya orada XiaoDroidLink-i istisna edin` | VPN avtomobilin şəbəkəsini ələ keçirib. | Eynisi. Sonra `Ayır` → `Qoşul`. Həmçinin «həmişə aktiv VPN»i və VPN kimi işləyən şəxsi DNS / reklam bloklayıcılarını yoxlayın. |
| `Avtomobilin Wi‑Fi şəbəkəsi görünmür, cəhd 1/3` | Telefon avtomobilin şəbəkəsini görmür; tətbiq yenidən cəhd edir. | Avtomobildə CarLink-i açıq saxlayın. Gözləyin. **Azərbaycandasınızsa** — [aşağıdakı bölməyə](#channel-149) baxın. |
| `Avtomobilin Wi‑Fi şəbəkəsinə qoşulmaq alınmadı` | Ardıcıl üç cəhd alınmadı. | Telefonun Wi‑Fi-ını söndürüb yandırın. Android «Cihaza qoşulsun?» göstərərsə, qəbul edin. Avtomobildə CarLink-i bağlayıb yenidən açın. Telefonun Wi‑Fi parametrlərində köhnə avtomobil şəbəkələrini unudun. |
| `Avtomobilin Wi‑Fi şəbəkəsi itdi` | İş zamanı şəbəkə yox oldu; tətbiq yenidən qoşulur. | Gözləyin. Təkrarlanarsa, telefonda Wi‑Fi-dan mobil internetə «ağıllı» keçidi söndürün. |

<a id="channel-149"></a>

#### Bəzi ölkələrdə avtomobilin Wi‑Fi-ı görünmür (Azərbaycan, Gürcüstan, Türkiyə, Belarus, Misir…)

CarLink avtomobilləri (Xiaomi YU7, Jetta VS8, Toyota bZ3X, Lynk & Co 08 və digərləri) şəbəkəsini həmişə 5 GHz-də,
149-cu kanalda (5745 MHz) işlədir. Telefon bunu dəyişə bilmir — avtomobil sorğunu nəzərə almır (YU7-də yoxlanılıb).

Telefon ölkəni mobil şəbəkədən (SIM və baza stansiyası) götürür və yalnız orada icazə verilən tezlikləri aktivləşdirir.
Bəzi ölkələr 5725–5850 MHz-ə (149–165 kanallar) icazə vermir, ona görə belə ölkənin mobil şəbəkəsindəki telefon
avtomobilin Wi‑Fi-ını sadəcə görmür. Rusiya, Ukrayna, Qazaxıstan, Ermənistan, Polşa və AB bu diapazona icazə verir —
həmin avtomobil orada işləyir.

149-cu kanala icazə verilməyən ölkələr ([wireless-regdb](https://git.kernel.org/pub/scm/linux/kernel/git/wens/wireless-regdb.git/tree/db.txt) tezlik bazasına görə):
Əfqanıstan, Əlcəzair, Azərbaycan, Belarus, Butan, Kamboca, Çad, Misir, Efiopiya, Gürcüstan, Qrenlandiya, İran, Yaponiya,
Lesoto, Malavi, Mavritaniya, Mərakeş, Oman, Samoa, Səudiyyə Ərəbistanı, Cənubi Afrika, Surinam, Tunis, Türkiyə, Özbəkistan,
Yəmən, Zimbabve, həmçinin Aruba, Angilya, Qvadelupa, Martinika, Reyunyon, Mayotta, Fransız Qvianası və digər Fransa və
Niderlandın dənizaşırı əraziləri. Telefonların tezlik cədvəlləri bir az fərqlənə bilər; bu yol Belarusdakı istifadəçilər
tərəfindən təsdiqlənib. Telefonun proqram təminatı belə məhdudiyyətləri olan regiona bağlı olanda da eyni şey baş verə bilər.

Bəzi avtomobillər Azərbaycanda bu addımlar olmadan da qoşulur — əvvəlcə adi qaydada cəhd edin.

**Nə etməli (Belarusdakı istifadəçi tərəfindən təsdiqlənib, 09.11.2026):**

1. Təyyarə rejimini yandırın.
2. Telefonu yenidən başladın, təyyarə rejimini yandırılmış saxlayın.
3. Wi‑Fi və Bluetooth-u yandırın (təyyarə rejimi yanılı qalır).
4. Avtomobildə CarLink-i açın və `Qoşul` toxunun.

Mobil şəbəkə olmadan telefon ölkəni bilmir və məhdudiyyəti tətbiq etmir. Yenidən başlatmadan son ölkəni yadda saxlayır,
ona görə 2-ci addım vacibdir. Avtomobil görüntünü göstərəndən sonra təyyarə rejimini söndürə bilərsiniz — avtomobillə
bağlantı avtomobildən düşənə qədər qalır, mobil internet və zənglər isə qayıdır (istifadəçi tərəfindən təsdiqlənib,
09.11.2026). Belə ölkədə olduğunuz müddətdə avtomobildən hər düşəndən sonra növbəti qoşulma üçün addımları əvvəldən
təkrarlayın; ölkədən çıxandan sonra hər şey adi qaydada işləyir.

Samsung-da proqram təminatının regionunu (CSC) Avropa regionuna, məsələn XXV-yə dəyişmək də kömək edir, amma uzun
müddətə yox: təyyarə rejimindən sonra telefon ölkəni yenidən mobil şəbəkədən götürür.

Digər istifadəçilərin təcrübəsinə görə, root olan Xiaomi telefonlarında Wi‑Fi regionunu 149-cu kanala icazə verilən ölkəyə
(məsələn, Avropa ölkəsinə) dəyişmək də kömək edir. Bu, Xiaomi Interconnectivity ilə eyni məsələdir: avtomobil və
telefon eyni kanalda birbaşa Wi‑Fi ilə qoşulur.

### «Avtomobil» mərhələsi

| Mesaj | Nə deməkdir | Nə etməli |
|---|---|---|
| `Avtomobil yayımı başlatmadı. «Qoşul» düyməsinə yenidən toxunun` | Telefon avtomobilin şəbəkəsinə qoşuldu, amma avtomobil görüntü istəmədi. | `Ayır` → `Qoşul`. Ardıcıl iki dəfə olarsa, avtomobildə CarLink-i bağlayıb yenidən açın. |
| `Avtomobil yayımı bitirdi` | Avtomobil CarLink-i bağladı (alışdırma söndü, başqa ekran açıldı). | Avtomobildə CarLink-i açın; `Avtomatik qoşulma` yanılıdırsa, telefon özü yenidən qoşulur. |
| `Əlaqə kəsildi, yenidən qoşulur…` | Tətbiq əlaqəni bərpa edir. | 10–20 saniyə gözləyin. |
| `Ekran yayımı yoxdur: yalnız panel, Google xəritəsi yoxdur` | Yayım pəncərəsini ləğv etmisiniz. | [Xəritə və telefon ekranı göstərilmir](#map-and-phone-screen-are-not-shown) bölməsinə baxın. |

<a id="messages-on-the-car-dashboard"></a>
## Avtomobil panelindəki mesajlar

### Xəritə və telefon ekranı sahəsində

| Mesaj | Nə etməli |
|---|---|
| `Telefon ekranını yayımlamağa icazə yoxdur` · `Telefon ekranı yayımlanmır` · `Ekran yayımı olmadan xəritə tətbiqi əlçatan deyil` | Telefonda yayıma icazə verin — [yuxarıya](#map-and-phone-screen-are-not-shown) baxın. |
| `Xəritəni görmək üçün telefonun kilidini açın` · `Telefon kilidlidir` | Telefonun kilidini açın. Android kilidli ekranı yayımlamır. Telefonun ekranı özü qaralır; onu kilidləməyə ehtiyac yoxdur. [Əlavə imkanlarla](EXTRAS_ADB.az.md) telefon kilidli olanda da musiqi və bağlantı qalır. |
| `Telefon əldədir — xəritəni qaytarmaq üçün ekrana toxunun` | Telefonu götürüb istifadə edirsiniz, ona görə avtomobil onun ekranını müvəqqəti gizlədir. Avtomobil ekranına toxunun. |
| `Telefondan görüntü gözlənilir…` · `Google Maps açılır…` | Bir neçə saniyə gözləyin. Qalarsa, `Əsas`, sonra yenidən `Xəritələr` toxunun. |
| `OpenStreetMap xəritəsi yüklənir…` | Daxili xəritəyə yeni ərazilər üçün telefonda internet lazımdır. |
| `Telefondakı tətbiqdə «Paneldə Google Maps» funksiyasını yandırın` | Telefonda: `Paneldəki xəritə tətbiqi` → Google Maps, Waze və ya başqa xəritə seçin. |

### Ekranın aşağısında qısa mesajlar

| Mesaj | Nə etməli |
|---|---|
| `… telefonda açıldı (yayım icazəsi yoxdur)` | Tətbiq açıldı, amma avtomobil onu göstərə bilmir. Ekran yayımına icazə verin. |
| `…: toxunuş bağlıdır (əlçatanlıq)` | Tətbiq görünür, amma toxunuşlar heç nə etmir. [Toxunuş və tətbiqlərin açılması işləmir](#touch-and-app-launch-are-not-working) bölməsinə baxın. |
| `… telefonda quraşdırılmayıb` | Tətbiqi quraşdırın və ya onu `Avtomobildəki tətbiqlər`dən silin. |
| `… açmaq alınmadı` | Tətbiqi telefonda bir dəfə əllə açın (bəziləri giriş tələb edir), sonra yenidən cəhd edin. |
| `Pleyer əlçatan deyil` · `Musiqi tətbiqi yoxdur` | Telefonda musiqini bir dəfə başladın. Parametrlərdə `Musiqi düyməsinin pleyeri`ni və bildirişlərə girişi yoxlayın. |
| `Musiqi çalınmır` · `▶ basın` | Heç nə çalmır. ▶ toxunun — musiqi blokunun yuxarısında adı göstərilən düymə ilə seçilmiş pleyer başlayır. |
| `Səsli assistent əlçatan deyil` | ChatGPT quraşdırın və ya assistent seçin: `Android parametrləri → Tətbiqlər → Standart tətbiqlər → Rəqəmsal assistent tətbiqi` (Default apps → Digital assistant app). `Mikrofon düyməsi` sahəsini yoxlayın. |
| `Mesajı açmaq alınmadı` | Messencer söhbəti açmağa imkan vermədi. Onu telefonda açın. |
| `Ayarları açmaq alınmadı` | Telefonda XiaoDroidLink-i əllə açın. |

### Səfər təhlükəsizliyi bloku

| Mesaj | Nə deməkdir |
|---|---|
| `Vəziyyət müvəqqəti əlçatan deyil` | Hava həyəcanı xidməti cavab vermədi. İnternet lazımdır; tətbiq özü yenidən cəhd edir. |
| `Kamera bazası məkanı gözləyir` | Kameraları yükləmək üçün GPS mövqeyi və ya internet yoxdur. Bağlantıya təsir etmir. |

<a id="built-in-navigation"></a>
## Daxili naviqasiya

| Mesaj | Nə etməli |
|---|---|
| `Ən azı 3 simvol daxil edin` | Daha uzun sorğu yazın. |
| `Ünvan tapılmadı` | Şəhəri, küçəni və ev nömrəsini tam yazın; nömrəsiz sınayın. |
| `Ünvan axtarışı alınmadı: …` | İnternet yoxdur və ya axtarış xidməti məşğuldur. Bir dəqiqədən sonra yenidən cəhd edin. |
| `Cari məkan əlçatan deyil` · `Məkan gözlənilir…` | Telefonun məkanını yandırın və açıq səma altında gözləyin. |
| `Marşrut tapılmadı` · `Marşrut qurmaq alınmadı: …` | Siyahıdan başqa ünvan seçin və ya sonra cəhd edin — açıq marşrut serveri bəzən əlçatan olmur. |
| `Yenidən qurmaq alınmadı; əvvəlki marşrutla aparıram` | Yeni marşrut yüklənmədi; köhnəsi ekranda qalır. Tətbiq özü yenidən cəhd edir. |
| `https:// ünvanı lazımdır` | Naviqasiya serveri parametrlərində `https://` ilə başlayan ünvan daxil edin. |

<a id="the-connection-keeps-dropping"></a>
## Bağlantı tez-tez kəsilir

- `İcazələr` → `Batareya məhdudiyyətsiz` → `İcazə ver`. Samsung: `Parametrlər → Tətbiqlər → XiaoDroidLink → Batareya → Məhdudiyyətsiz` (Settings → Apps → XiaoDroidLink → Battery → Unrestricted); həmçinin tətbiqi «Yatan tətbiqlər» (Sleeping apps) siyahılarından çıxarın.
- XiaoDroidLink-i son tətbiqlərdən sürüşdürüb bağlamayın və onun `Avtomobilə qoşulma` bildirişini silməyin.
- VPN-i söndürün.
- Telefonu düymə ilə hər kilidləyəndə musiqi dayanır və avtomobil yenidən qoşulur: Android kilidləmədə ekran yayımını dayandırır. Kilidləməyin — telefon özü qaralır. Və ya bir dəfə [köməkçimizlə əlavə imkanları quraşdırın](EXTRAS_ADB.az.md): onda kilidləmə musiqini və bağlantını saxlayır.
- Kəsilmədən sonra toxunuş işləmirsə, Android-in Əlçatanlıq xidmətini söndürüb-söndürmədiyini yoxlayın (qırmızı kart deyəcək).

<a id="if-nothing-helped"></a>
## Heç nə kömək etmədisə

1. Telefonda `Ayır`.
2. Avtomobil ekranında CarLink-i bağlayın və yenidən açın.
3. Telefonun Bluetooth və Wi‑Fi-ını söndürüb yandırın.
4. `Qoşul`.

Xəta qalarsa, tətbiqdə «Nəsə işləmir? Hesabat göndər» düyməsinə toxunun və ya jurnalı xiaodroidlink@lifestyle.salon ünvanına göndərin. Xətadan dərhal sonra tətbiqdə `Diaqnostika` → `Jurnalı göstər` açın və ekran şəkli çəkin, və ya faylı götürün:

```text
Android/data/salon.lifestyle.xiaodroidlink/files/probe.log
```

Məktubda telefon modelini, Android versiyasını, XiaoDroidLink versiyasını və ekrandakı xətanın dəqiq mətnini yazın.
