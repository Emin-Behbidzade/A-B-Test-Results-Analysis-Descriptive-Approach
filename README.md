# A-B-Test-Results-Analysis-Descriptive-Approach
## Metodologiya

- `ab_data.csv` yükləndi: **294 478 sətir**, 5 sütun (user_id, timestamp, group, landing_page, converted)
- İlkin qrup bölgüsü: control 147 202, treatment 147 276 — praktik olaraq balanslaşdırılmış
- **Misassignment yoxlanışı:** `group='treatment'` + `landing_page='old_page'` (və ya əksinə) olan sətirlər aşkarlandı → **3 893 sətir** (ümumi datanın 1.32%-i) silindi
- **Dublikat yoxlanışı:** misassignment silindikdən sonra 1 dublikat `user_id` aşkarlandı və silindi
- **Yekun təmiz dataset: 290 584 istifadəçi** (control: 145 274, treatment: 145 310) — balans nisbəti 0.9998, qruplar hələ də praktiki olaraq bərabərdir

## Əsas Nəticələr

| Qrup | İstifadəçi sayı | Conversion sayı | Conversion Rate |
|---|---|---|---|
| Control (old_page) | 145 274 | 17 489 | **12.04%** |
| Treatment (new_page) | 145 310 | 17 264 | **11.88%** |

- **Mütləq fərq:** −0.16 faiz bəndi (treatment control-dan aşağıdır)
- **Nisbi fərq:** −1.31% (yeni səhifə köhnə səhifədən 1.31% zəif çıxış göstərir)
- **1M istifadəçiyə proyeksiya:** yeni səhifəyə keçid təxminən **1 578 daha az conversion** deməkdir (hər 1M istifadəçi üçün)

## Temporal Bias Yoxlanışı

- Gündəlik conversion rate 23 gün ərzində hər iki qrup üçün hesablandı
- **Control 23 gündən 16-da treatment-dən yüksək** conversion rate göstərdi (treatment yalnız 7 gündə üstün oldu)
- Gündəlik dəyişkənlik (standart kənarlaşma) hər iki qrupda oxşardır (control: 0.395, treatment: 0.417) — sistemli, artan/azalan trend yoxdur, sadəcə gündəlik təbii dalğalanma
- Nəticə: fərq zamanla sabit istiqamətə malikdir (control-un xeyrinə) — bu, təsadüfi gün effekti yox, ardıcıl pattern olduğunu göstərir

## Tövsiyə: **Yeni Səhifə Buraxılmasın (No-Launch)**

Rəqəmlər əsasında:

1. Yeni səhifənin conversion rate-i köhnə səhifədən **aşağıdır** (11.88% vs 12.04%) — müsbət deyil, mənfi fərqdir
2. Fərq kiçik görünsə də (−0.16pp), miqyasda əhəmiyyətlidir: 1M istifadəçidə ~1 578 conversion itkisi deməkdir
3. Gündəlik trend fərqin təsadüfi bir günün təsiri olmadığını, ardıcıl (23 gündən 16-da) control-un üstün olduğunu göstərir
4. Data keyfiyyəti təmizləndikdən sonra da (misassignment + dublikat silindikdən sonra) nəticə dəyişmədi — tapıntı etibarlıdır

**Xülasə:** Mövcud rəqəmlər yeni dizaynın köhnə dizaynı üstələdiyini göstərmir, əksinə yüngül də olsa geriləmə göstərir. Bu məlumatlar əsasında yeni səhifənin bütün istifadəçilərə buraxılması tövsiyə edilmir; əvəzində dizaynın yenidən nəzərdən keçirilməsi və ya əlavə test dövrü tövsiyə olunur.

