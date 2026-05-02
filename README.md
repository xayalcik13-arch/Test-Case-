# Test Case

**Test Case ID:** TC_001X  
**Test Case Adı:** İstifadəçi qeydiyyatı (Login)  
**Modul:** Qeydiyyat  
**Prioritet:** Yüksək  
**Test Növü:** Manual / Functional Test – Pozitiv  

---

## Ön Şərtlər

1. Sayt açıq olmalıdır:  
   https://buggy-e-commerce--leylamusazade99.replit.app/register
2. İstifadəçi **"Sign in"** bölməsində olmalıdır.

---

## Test Addımları

| Addım ID | Test Addımı | Gözlənilən Nəticə |
|----------|-------------|-------------------|
| TA1 | **"Create one"** düyməsini klik et | Qeydiyyat üçün yeni forma açılır |
| TA2 | **Full name** xanasına `Xayal` daxil et | Daxil edilən məlumat xananın içində görünür |
| TA3 | **Email** xanasına `xayalcik13@gmail.com` daxil et | Daxil edilən məlumat xananın içində görünür |
| TA4 | **Phone** xanasına `0557404140` daxil et | Daxil edilən məlumat xananın içində görünür |
| TA5 | **Password** xanasına `Xm123456` daxil et | Daxil edilən məlumat xananın içində görünür |
| TA6 | **Confirm Password** xanasına `Xm123456` daxil et | Daxil edilən məlumat xananın içində görünür |
| TA7 | **"Create Account"** düyməsini klik et | İstifadəçi uğurla qeydiyyatdan keçir və yeni səhifə açılır |

---

## Gözlənilən Nəticə

İstifadəçi uğurla qeydiyyatdan keçir və yeni səhifə açılır.

---

## Faktiki Nəticə

İstifadəçi uğurla qeydiyyatdan keçdi və yeni səhifə açıldı.

---

## Status

**Passed**

---

## Qeydlər

1. **Password** sahəsinin minimum 8 simvol tələbi yalnız **"Create Account"** düyməsi klik edildikdən sonra göstərilir.
2. Qeydiyyatdan keçdikdən sonra məhsullar dərhal görünmədi. Səhifə yeniləndikdən sonra məhsullar düzgün şəkildə yükləndi.



# Test Case

**Test Case ID:** TC_002X  
**Test Case Adı:** İstifadəçi girişi (Sign In)  
**Modul:** Giriş  
**Prioritet:** Yüksək  
**Test Növü:** Manual / Functional Test – Pozitiv  

---

## Ön Şərtlər

1. Sayt açıq olmalıdır:  
   https://buggy-e-commerce--leylamusazade99.replit.app/register

---

## Test Addımları

| Addım ID | Test Addımı | Gözlənilən Nəticə |
|----------|-------------|-------------------|
| TA1 | **"Sign In"** düyməsini klik et | Giriş üçün yeni forma açılır |
| TA2 | **Email** xanasına `xayalcik13@gmail.com` daxil et | Daxil edilən məlumat xananın içində görünür |
| TA3 | **Password** xanasına `Xm123456` daxil et | Daxil edilən məlumat xananın içində görünür |
| TA4 | **"Sign In"** düyməsini klik et | İstifadəçi uğurla daxil olur və yeni səhifə açılır |

---

## Gözlənilən Nəticə

İstifadəçi uğurla sayta daxil olur.

---

## Faktiki Nəticə

İstifadəçi uğurla sayta daxil oldu.

---

## Status

**Passed**

---

## Qeydlər

1. Sayta daxil olduqdan sonra məhsullar dərhal görünmədi. Səhifə yeniləndikdən sonra məhsullar düzgün şəkildə yükləndi


  # Test Case

**Test Case ID:** TC_003X  
**Test Case Adı:** Səbətin düzgün işinin yoxlanılması  
**Modul:** Səbət  
**Prioritet:** Yüksək  
**Test Növü:** Manual / Functional Test – Pozitiv  

---

## Ön Şərtlər

1. Sayt açıq olmalıdır:  
   https://buggy-e-commerce--leylamusazade99.replit.app
2. İstifadəçi düzgün **email** və **password** ilə sistemə daxil olmalıdır.

---

## Test Addımları

| Addım ID | Test Addımı | Gözlənilən Nəticə |
|----------|-------------|-------------------|
| TA1 | Nauşnik məhsulunun şəklinə klik et | Məhsulun detallı məlumat səhifəsi açılır |
| TA2 | **"Add to Cart"** düyməsini bir dəfə klik et | Səbət ikonunun üzərində məhsul sayı `1` olaraq görünür |
| TA3 | Səbət ikonuna klik et | Səbət səhifəsi açılır və əlavə edilən məhsul siyahıda görünür |

---

## Gözlənilən Nəticə

Məhsul uğurla səbətə əlavə edilir və səbətdə göstərilir.

---

## Faktiki Nəticə

Məhsul uğurla səbətə əlavə edildi və səbətdə göstərildi.

---

## Status

**Passed**

---

## Qeydlər

1. **"Wishlist"** düyməsinə klik edildikdə heç bir əməliyyat baş vermir.


# Test Case

**Test Case ID:** TC_004X  
**Test Case Adı:** Profildə dəyişikliklərin yadda saxlanılması  
**Modul:** Profil  
**Prioritet:** Yüksək  
**Test Növü:** Manual / Functional Test – Pozitiv  

---

## Ön Şərtlər

1. Sayt açıq olmalıdır:  
   https://buggy-e-commerce--leylamusazade99.replit.app
2. İstifadəçi düzgün **email** və **password** ilə sistemə daxil olmalıdır.

---

## Test Addımları

| Addım ID | Test Addımı | Gözlənilən Nəticə |
|----------|-------------|-------------------|
| TA1 | **"Profile"** düyməsini klik et | Profil səhifəsi açılır |
| TA2 | **"Name"** sahəsində `Xayal` dəyərini `Teymur` ilə əvəz et | Yeni ad sahədə görünür |
| TA3 | **"Email"** sahəsində `xayal_13@mail.ru` dəyərini `teymur_13@mail.ru` ilə əvəz et | Yeni email sahədə görünür |
| TA4 | **"Save Changes"** düyməsini klik et | Dəyişikliklər yadda saxlanılır və profil məlumatları yenilənir |

---

## Gözlənilən Nəticə

Profil məlumatlarında ad və email uğurla dəyişdirilir.

---

## Faktiki Nəticə

Profil məlumatlarında ad və email uğurla dəyişdirildi.

---

## Status

**Passed**


# Test Case

**Test Case ID:** TC_005X  
**Test Case Adı:** Əsas səhifədə axtarış funksiyasının yoxlanılması  
**Modul:** Axtarış  
**Prioritet:** Yüksək  
**Test Növü:** Manual / Functional Test – Pozitiv  

---

## Ön Şərtlər

1. Sayt açıq olmalıdır:  
   https://buggy-e-commerce--leylamusazade99.replit.app
2. İstifadəçi düzgün **email** və **password** ilə sistemə daxil olmalıdır.

---

## Test Addımları

| Addım ID | Test Addımı | Gözlənilən Nəticə |
|----------|-------------|-------------------|
| TA1 | **"Axtar"** xanasına `Aura Mirrorless X2` məhsul adını daxil et | Məhsul adı axtarış sahəsində görünür |
| TA2 | Klaviaturada **Enter** düyməsini bas | Axtarılan məhsul əsas səhifədə göstərilir |

---

## Gözlənilən Nəticə

Axtarılan məhsul əsas səhifədə uğurla göstərilməlidir.

---

## Faktiki Nəticə

Heç bir məhsul göstərilmədi.

---

## Status

**Failed**

---

## Qeydlər

1. **"Axtar"** sahəsinin axtarış düyməsi düzgün işləmir.

# Test Case

**Test Case ID:** TC_006X  
**Test Case Adı:** İstifadəçi qeydiyyatı (Neqativ)  
**Modul:** Qeydiyyat  
**Prioritet:** Yüksək  
**Test Növü:** Manual / Functional Test – Neqativ  

---

## Ön Şərtlər

1. Sayt açıq olmalıdır:  
   https://buggy-e-commerce--leylamusazade99.replit.app/register
2. İstifadəçi **"Sign In"** bölməsində olmalıdır.

---

## Test Addımları

| Addım ID | Test Addımı | Gözlənilən Nəticə |
|----------|-------------|-------------------|
| TA1 | **"Create One"** düyməsini klik et | Qeydiyyat forması açılır |
| TA2 | **Full Name** sahəsinə `0000000000` daxil et | Məlumat sahədə görünür |
| TA3 | **Email** sahəsinə `xayalcik13@gmail.com` daxil et | Məlumat sahədə görünür |
| TA4 | **Phone** sahəsinə `0000000000` daxil et | Məlumat sahədə görünür |
| TA5 | **Password** sahəsinə `0000000000` daxil et | Məlumat sahədə görünür |
| TA6 | **Confirm Password** sahəsinə `0000000000` daxil et | Məlumat sahədə görünür |
| TA7 | **"Create Account"** düyməsini klik et | Sistem qeydiyyatı rədd etməli və uyğun xəta mesajı göstərməlidir |

---

## Gözlənilən Nəticə

Yanlış və etibarsız məlumatlarla istifadəçi qeydiyyatdan keçməməlidir.

---

## Faktiki Nəticə

İstifadəçi qeydiyyatdan keçdi və yeni səhifə açıldı.

---

## Status

**Failed**

---

## Qeydlər

1. Sistem ad və telefon sahələrində yalnız rəqəmlərin daxil edilməsinə icazə verir.
2. **Password** sahəsinin minimum simvol tələbi yalnız **"Create Account"** düyməsi klik edildikdən sonra göstərilir.
3. Qeydiyyatdan sonra məhsullar dərhal yüklənmədi; səhifə yeniləndikdən sonra göstərildi.


# Test Case

**Test Case ID:** TC_007X  
**Test Case Adı:** Əsas səhifədən çıxış etmək  
**Modul:** Log Out  
**Prioritet:** Yüksək  
**Test Növü:** Manual / Functional Test – Pozitiv  

---

## Ön Şərtlər

1. Sayt açıq olmalıdır:  
   https://buggy-e-commerce--leylamusazade99.replit.app
2. İstifadəçi düzgün **email** və **password** ilə sistemə daxil olmalıdır.

---

## Test Addımları

| Addım ID | Test Addımı | Gözlənilən Nəticə |
|----------|-------------|-------------------|
| TA1 | **"Profile"** düyməsini klik et | Profil səhifəsi açılır |
| TA2 | **"Log Out"** düyməsini klik et | İstifadəçi sistemdən çıxış edir və əsas səhifəyə yönləndirilir |

---

## Gözlənilən Nəticə

İstifadəçi sistemdən uğurla çıxış etməli və əsas səhifəyə yönləndirilməlidir.

---

## Faktiki Nəticə

İstifadəçi sistemdən çıxış edə bilmədi.

---

## Status

**Failed**

---

## Qeydlər

1. Əsas səhifədə və ya profil bölməsində **"Log Out"** düyməsi mövcud deyil.
   
