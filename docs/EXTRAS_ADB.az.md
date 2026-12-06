# Kompüter vasitəsilə əlavə imkanlar

Telefonu bir dəfə kabellə kompüterə qoşun, köməkçimizi işə salın — və XiaoDroidLink Android-in adi tətbiqlərə vermədiyi iki imkanı alır:

| Nə | Köməkçisiz | Köməkçi ilə |
|---|---|---|
| Telefonu düymə ilə kilidləyirsiniz | avtomobildə musiqi dayanır, avtomobil yenidən qoşulur | **musiqi çalmağa davam edir, bağlantı qalır** |
| «Ekran yayımına icazə ver» sorğusu | hər qoşulmada | **heç vaxt** |
| Sürüş zamanı telefon tərpənmədən durur | tutqun | **demək olar ki, qara** (əldə — adi) |
| Android avtomobil idarəetmə xidmətini dayandırıb («xidmət düzgün işləmir») | əllə söndürüb-yandırmaq | **özü yenidən işə düşür** |

XiaoDroidLink köməkçisiz də işləyir — bunlar yalnız təkmilləşdirmələrdir. Hamısını həmin köməkçi ilə söndürmək olar.

Lazımdır: kompüter (Windows, Mac və ya Linux), USB kabel, XiaoDroidLink **8.26 və ya daha yeni**. 5 dəqiqə çəkir.

---

## Addım 1. Telefonda «USB sazlama»nı yandırın

Bunu bir dəfə edirsiniz. Menyu adları telefonun dilindən asılıdır, ona görə mötərizədə ingiliscəsi də verilib.

**Samsung**
1. Parametrlər → **Telefon haqqında** (About phone) → **Proqram təminatı məlumatı** (Software information).
2. **«Quraşdırma nömrəsi»nə** (Build number) **7 dəfə** toxunun. Telefon PIN-kodu soruşa bilər. «Tərtibatçı rejimi yandırıldı» yazısını görəcəksiniz.
3. Parametrlərə qayıdın → ən aşağıda **«Tərtibatçı seçimləri»** (Developer options).
4. **«USB sazlama»nı** (USB debugging) yandırın.

**Xiaomi, Redmi, POCO**
1. Parametrlər → **Telefon haqqında** (About phone).
2. **«OS versiyası»na** (OS version, və ya «MIUI versiyası») **7 dəfə** toxunun.
3. Parametrlər → **Əlavə parametrlər** (Additional settings) → **Tərtibatçı seçimləri** (Developer options).
4. **«USB sazlama»nı** (USB debugging) yandırın.
5. İndi **«USB sazlama (Təhlükəsizlik parametrləri)»** (USB debugging (Security settings)) bəndi görünür. Ona iki şey lazımdır:
   - **Mi hesabına giriş**: Parametrlər → **Mi Account** (və ya Xiaomi Account) → daxil olun;
   - telefonda **SIM kart**.
   Hər ikisi hazır olanda Tərtibatçı seçimlərini yenidən açın və **«USB sazlama (Təhlükəsizlik parametrləri)»ni** yandırın. Telefon təsdiq istəyəcək — «Bəli» düyməsinə toxunun.
6. Kabeli çıxarıb yenidən taxın və telefonda **«İcazə ver»** (Allow) düyməsinə toxunun.
   «(Təhlükəsizlik parametrləri)» boz görünürsə, 5-ci bənddəki hər iki şərti yoxlayın.
   **Köməkçi niyə «qismən edildi» deyir:** bu bənd olmadan Xiaomi köməkçiyə ekranın tutqunlaşdırılması və xidmətin yenidən başladılması icazələrini verməyə imkan vermir. Hesaba **telefonda** daxil olmaq lazımdır; avtomobilin hesabı lazım deyil.

**Digər telefonlar** (Honor, vivo, OnePlus, Pixel, Motorola…)
1. Parametrlər → **Telefon haqqında** (About phone) → **«Quraşdırma nömrəsi»nə** (Build number) **7 dəfə** toxunun.
2. Parametrlər → **Sistem** (System) → **Tərtibatçı seçimləri** (Developer options) (və ya parametrlərdə «developer» / «tərtibatçı» axtarın).
3. **«USB sazlama»nı** (USB debugging) yandırın.

## Addım 2. Köməkçini yükləyin

**[⬇ XiaoDroidLink-Helper.zip](https://github.com/vvkovtun/xiaodroidlink-releases/raw/main/helper/XiaoDroidLink-Helper.zip)**

Arxivi **açın** (sağ klik → «Hamısını çıxar» / Mac-də iki dəfə klik). İçində üç fayl var — sizə yalnız öz kompüterinizinki lazımdır.

## Addım 3. Telefonu kabellə qoşun və köməkçini işə salın

**Windows**
- **`XiaoDroidLink-Helper-Windows.bat`** faylına iki dəfə klikləyin.
- Mavi «Windows protected your PC» pəncərəsi çıxsa → **«More info»** (Ətraflı) → **«Run anyway»** (Yenə də işə sal).

**Mac**
- **`XiaoDroidLink-Helper-Mac.command`** faylına **sağ klik** (və ya Control-klik) → **«Open»** → yenə **«Open»**.
- Mac onu aça bilmədiyini desə: System Settings → **Privacy & Security** → aşağıda **«Open Anyway»**.

**Linux**
- Faylın olduğu qovluqda terminal açın və yazın: `bash XiaoDroidLink-Helper-Linux.sh`

Köməkçi lazım olan Android alətlərini Google-dan özü yükləyir (təxminən 7 MB) — heç nə quraşdırmaq lazım deyil.

## Addım 4. Köməkçiyə cavab verin

1. Dili seçin: **4** (Azərbaycanca) və Enter.
2. Telefonda **«USB sazlamaya icazə verilsin?»** (Allow USB debugging?) pəncərəsi çıxır → **«Həmişə icazə ver»** (Always allow) qeyd edin → **«İcazə ver»** (Allow).
3. Köməkçi «Telefon tapıldı» yazır və menyu göstərir. **1** yazın və Enter.
4. **«Hazırdır ✓»** görürsünüz. Kabeli çıxarın — bu qədər.

---

## Necə söndürmək olar

Köməkçini eyni qaydada işə salın və seçin:
- **2** — hamısını söndürmək, əvvəlki kimi qaytarmaq;
- **3** — yalnız qara ekranı söndürmək.

Qara ekranı kompütersiz də söndürmək olar: telefonun sürətli parametrlərini aşağı çəkin → **«Extra dim»** (Əlavə tutqunlaşdırma) düyməsi.

## Nəsə alınmırsa

| Köməkçi deyir | Nə etməli |
|---|---|
| «Telefon görünmür» | Başqa kabel götürün (bəziləri yalnız şarj edir). «USB sazlama»nın yandığını yoxlayın. Telefonda USB üçün «Fayl ötürmə» (File transfer) seçin. |
| «Telefon görünmür» yalnız Windows-da | Windows-a telefonun drayveri lazımdır. Samsung: samsung.com saytından «Samsung USB Driver» quraşdırın. Digərləri adətən özü quraşdırılır — qoşduqdan sonra bir dəqiqə gözləyin. |
| «USB sazlamaya icazə verilsin?» pəncərəsi çıxmır | Kabeli çıxarıb yenidən taxın, telefonun kilidini açın. |
| «XiaoDroidLink köhnədir» | Google Play-də XiaoDroidLink-i yeniləyin və köməkçini yenidən işə salın. |
| Xiaomi / Redmi / POCO-da «Qismən edildi» | «USB sazlama (Təhlükəsizlik parametrləri)» söndürülüb. Mi hesabına daxil olun, SIM kart taxın, bəndi yandırın (addım 1, bənd 5–6) və yenidən işə salın. |
| Huawei: avtomobildə ekran qaradır, musiqi çalır | Qaraltma avtomobildəki görüntünü də qaraldır. Köməkçini işə salın və **3** seçin. XiaoDroidLink 9.08-dən Huawei-də qaraltma istifadə olunmur. |
| «Alınmadı» | Köməkçi pəncərəsindəki mətni tətbiqdə «Nəsə işləmir? Hesabat göndər» vasitəsilə göndərin. |

İcazələr XiaoDroidLink yeniləndikdən sonra da qalır və yalnız tətbiq silinəndə yox olur.
