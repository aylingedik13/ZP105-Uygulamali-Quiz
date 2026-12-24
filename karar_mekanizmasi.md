# Görev 3 – Karar Mekanizması Tasarlama

## 1. Karar Aralıkları

* **Sistem 1 (Daha fazla spam engelleme odaklı):**
  * **Normal E-posta:** `%0 – %39`
  * **İnsan Kontrolü:** `%40 – %64`
  * **Spam:** `%65 – %100`

* **Sistem 2 (Normal mesajların yanlış engellenmesini azaltma odaklı):**
  * **Normal E-posta:** `%0 – %69`
  * **İnsan Kontrolü:** `%70 – %89`
  * **Spam:** `%90 – %100`

## 2. Altı E-postanın Karşılaştırmalı Sonuç Tablosu

| E-posta | Spam Skoru | Sistem 1 Kararı | Sistem 2 Kararı |
| :--- | :---: | :--- | :--- |
| **A** | %98 | Spam | Spam |
| **B** | %85 | Spam | İnsan Kontrolü |
| **C** | %67 | Spam | Normal E-posta |
| **D** | %52 | İnsan Kontrolü | Normal E-posta |
| **E** | %29 | Normal E-posta | Normal E-posta |
| **F** | %8 | Normal E-posta | Normal E-posta |

## 3. Sistem Tercihi ve Gerekçesi
Üniversite e-posta sistemi için **Sistem 2**'yi tercih ederim. Önemli bir ders, sınav veya duyuru e-postasının yanlışlıkla engellenmesi, bir spam mesajın kullanıcının kutusuna düşmesinden daha büyük sorun yaratabilir. Sistem 2, yüksek riskli (`%90+`) e-postaları doğrudan engellerken `%70–%89` aralığındaki şüpheli mesajları insan kontrolüne bırakarak normal iletileri korur.

