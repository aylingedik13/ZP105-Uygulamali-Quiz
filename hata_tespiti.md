
# Görev 2 – Yapay Zekânın Hatalarını Bulma

## 1. "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."
* **Doğru/Yanlış:** **Yanlış**
* **Neden:** Sistemde hem kaçırılan spamlar (FN) hem de yanlışlıkla spam işaretlenen normal e-postalar (FP) bulunmaktadır.
* **Düzeltme ve Doğrulama (`8-9`):** 400 e-postanın $60 + 280 = 340$ tanesi (**%85**) doğru sınıflandırılmış, $20 + 40 = 60$ tanesi (**%15**) hatalı sınıflandırılmıştır.

## 2. "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."
* **Doğru/Yanlış:** **Yanlış**
* **Neden:** İki olasılığın paydaları farklıdır. İlki gerçek spamlar içindeki yakalama oranını, ikincisi spam olarak işaretlenenler içindeki gerçek spam oranını ölçer.
* **Düzeltme ve Doğrulama (`8-9`):** Gerçek spamların tespit edilme olasılığı $\frac{60}{80} = \%75$ iken, spam işaretli e-postanın gerçekten spam olma olasılığı $\frac{60}{100} = \%60$'tır.

## 3. "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."
* **Doğru/Yanlış:** **Yanlış**
* **Neden:** Güven skoru modelin tahmin olasılığını ifade eder, sıfır hata garantisi vermez. Aşırı güven veya beklenmedik e-posta kalıplarında hata yapılabilir.
* **Düzeltme:** %95 güven skoru yüksek bir olasılık gösterir ancak en az **%5** (veya kalibrasyon sapmasına bağlı olarak daha fazla) hata ihtimali devam eder.

## 4. "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."
* **Doğru/Yanlış:** **Yanlış**
* **Neden:** Üniversite ortamında sınav duyurusu, ders/ödev bildirimi veya idari mesajlar spam klasörüne düştüğünde gözden kaçıp sorun yaratabilir.
* **Düzeltme ve Doğrulama (`8-9`):** Normal e-postaların **%12,5'i** ($\frac{40}{320}$) yanlışlıkla spam olarak işaretlenmektedir; bu oran ihmal edilemez.

## 5. "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."
* **Doğru/Yanlış:** **Yanlış**
* **Neden:** Modeller belirsiz, sınırda kalan veya yeni tür oltalama e-postalarında yanılabilir.
* **Düzeltme:** Özellikle kararsız güven skorlarında ve önemli kurumsal/akademik iletilerde insan kontrolü (inceleme/karantina mekanizması) gereklidir.
