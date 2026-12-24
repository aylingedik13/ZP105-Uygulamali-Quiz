
# Görev 1 – Veri Analizi ve Olasılık (`8-9` Aralığı)

## 1. Temel Veriler
* Toplam e-posta: **400**
* Gerçek spam: **80**
* Spam olarak işaretlenen: **100**
* Tespit edilemeyen gerçek spam (FN): **20**

## 2. Sınıflandırma Sayılarının Hesaplanması
* **Doğru tespit edilen spam (TP):** $80 - 20 = 60$
* **Yanlışlıkla spam olarak işaretlenen normal (FP):** $100 - 60 = 40$
* **Toplam normal e-posta:** $400 - 80 = 320$
* **Doğru sınıflandırılan normal (TN):** $320 - 40 = 280$

*(Kontrol: $60 + 20 + 40 + 280 = 400$)*

## 3. Dört Sınıflandırma Sonucu Tablosu

| Sınıflandırma Sonucu | Gerçek Durum | Sistem Kararı | Sayı |
| :--- | :--- | :--- | :---: |
| **Doğru Tespit Edilen Spam (TP)** | Spam | Spam | **60** |
| **Tespit Edilemeyen Gerçek Spam (FN)** | Spam | Normal | **20** |
| **Yanlışlıkla Spam İşaretlenen Normal (FP)** | Normal | Spam | **40** |
| **Doğru Sınıflandırılan Normal (TN)** | Normal | Normal | **280** |
| **Toplam** | | | **400** |

## 4. Olasılık Hesaplamaları

1. **Bir e-postanın gerçekten spam olma olasılığı:**
   $$P(\text{Spam}) = \frac{80}{400} = 0{,}20 \text{ (\%20)}$$

2. **Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı:**
   $$P(\text{Spam İşareti} \mid \text{Gerçek Spam}) = \frac{60}{80} = 0{,}75 \text{ (\%75)}$$

3. **Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı:**
   $$P(\text{Gerçek Spam} \mid \text{Spam İşareti}) = \frac{60}{100} = 0{,}60 \text{ (\%60)}$$

4. **Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı:**
   $$P(\text{Spam İşareti} \mid \text{Normal}) = \frac{40}{320} = 0{,}125 \text{ (\%12,5)}$$
