# Şəxsi büdcə analizi — Qrup 1

Rəqəmsal Texnologiyalar və Proqramlaşdırma · Qarabağ Universiteti · Payız 2026

Bir tələbənin sentyabr–noyabr 2026 xərc qeydlərini təhlil edirik. Layihə bu suallara cavab axtarır: xərclər hansı kateqoriyalara gedir, aylıq limit harada aşılır və həftə sonu gündəlik xərc nə qədər artır?

## Qrup üzvləri

| Mərhələ | Üzv |
|---|---|
| 1. İdxal və yoxlama | Ziya |
| 2. Təmizləmə | Ziya |
| 3. Təhlil | Rahiba |
| 4. Qrafiklər | Esmira |
| 5. Model | Said |
| 6. Hesabat | Nihad |

## Fayllar

| Fayl | Nədir |
|---|---|
| `qrup1_sexsi_budce.ipynb` | Bütün kod (6 mərhələ) |
| `hisseler/` | Hər üzvün öz hissəsi ayrıca notebook-da: `1_2_ziya`, `3_rahiba`, `4_esmira`, `5_said`, `6_nihad` |
| `qrup1_xercler.csv` | Orijinal verilən fayl (dəyişdirilmir) |
| `qrup1_xercler_temiz.csv` | Təmizlənmiş verilənlər (kod yaradır) |
| `qrup1_hesabat.xlsx` | Excel hesabatı: Təmiz məlumat, Kateqoriya xülasəsi, Aylıq xərc (kod yaradır) |
| `qrafikler.png` | 3 qrafik: kateqoriya üzrə xərc, gündəlik xərc, həftə içi və həftə sonu (kod yaradır) |
| `hesabat.docx` | 1 səhifəlik mətn |
| `report qrup 1.docx` | Layihənin tam hesabatı |
| `requirements.txt` | Lazım olan kitabxanalar |
| `README.md` | Bu fayl |

## İşlətmə qaydası

1. [colab.research.google.com](https://colab.research.google.com) saytını açın, **File → Upload notebook** ilə `qrup1_sexsi_budce.ipynb` faylını yükləyin.
2. Sol paneldə **Files** bölməsini açın, **Upload** ilə `qrup1_xercler.csv` faylını yükləyin.
3. **Runtime → Run all** seçin. Xanalar ardıcıl işləyir (1-dən 6-ya).
4. Kod `qrup1_xercler_temiz.csv`, `qrup1_hesabat.xlsx` və `qrafikler.png` fayllarını yaradır. Onları Files bölməsindən yükləyə bilərsiniz.

`hisseler/` qovluğundakı fayllar tək-tək də işləyir. `1_2_ziya` faylı orijinal CSV-ni oxuyur, digərləri isə onun yaratdığı `qrup1_xercler_temiz.csv` faylını. Ona görə əvvəlcə `1_2_ziya` işlədilməlidir.

Kompüterdə işlətmək üçün əvvəlcə kitabxanaları quraşdırın:

```
pip install -r requirements.txt
```

## AI istifadəsi

Kodun ilkin variantı AI ilə hazırlanıb. Biz onu `qrup1_xercler.csv` üzərində işlədib yoxladıq və hər üzv öz hissəsini izah edə bilir.
