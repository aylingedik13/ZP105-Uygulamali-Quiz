
# Görev 5 – Bireysel Değerlendirme

Hesaplamalar sırasında şaşırtan sonuç:** `8-9` veri setinde sistemin spam olarak işaretlediği 100 e-postanın 40'ının (%40) aslında normal e-posta çıkmasına şaşırdım.
Yetersiz bulunan yapay zekâ cevabı:** Basit prompt ile belirsiz e-postaya gerekçesiz şekilde doğrudan "Normal" yanıtı verilmesini yetersiz buldum; doğrulanmamış bir uyarı mesajında risk göz ardı edildi.
İnsan kontrolünün gerekli olduğu durum:** Öğrencinin hesap, kayıt veya sınav durumunu ilgilendiren fakat gönderen doğruluğu net olmayan orta-yüksek spam skorlu (`%70–%89`) e-postalarda insan kontrolü gereklidir.
İlk değiştirilecek özellik:** Öncelikle karar mekanizmasına tek bir spam/normal ayrımı yerine **İNSAN KONTROLÜ ARA BANDI** ekleyip yanlış pozitif (`%12,5`) oranını düşürmeyi hedeflerdim.

kendi bireysel genel değerlendirmem: sayısal kısmı yapay zeka ile daha hızlı şekilde çözümlemek oldukça verimli sonuç veriyor. Sayısal verilerin yapay zeka asistanının yapması ile sonuca daha hızlı ulaştım. 

Toplam 400 e-postanın 80 tanesi gerçek spam olduğu için geriye 320 normal e-posta kalır.
80 gerçek spamın 20 tanesini sistem kaçırdığına göre 60 tanesini doğru yakalamıştır (TP).
Sistem toplam 100 e-postayı spam diye işaretlemişti; bunların 60 tanesi gerçek spam olduğuna göre kalan 40 tanesi yanlışlıkla işaretlenen normal e-postadır (FP).
320 normal e-postadan 40 tanesi yanlış işaretlendiği için geriye 280 doğru bilinen normal e-posta (TN) kalır.

Neden 60/80 ile 60/100 aynı değil?"
İkisinin paydası (baktığımız küme) farklı.
60/80 = %75: Gerçek spamların ne kadarını yakaladığımızı gösterir.
60/100 = %60: Sistemin "spam" dediklerinin ne kadarının gerçekten spam olduğunu gösterir.

Neden Sistem 2'yi seçtin?
Üniversite ortamında sınav duyurusu veya danışman mesajı gibi önemli bir normal mailin spam klasörüne düşmesinin zararı, kullanıcının ara sıra bir spam mail silmesinden daha büyüktür. Sistem 2, yüksek riskli (%90+) mailleri engelleyip %70–%89 arasını insan kontrolüne bırakarak bu riski azaltır.

Basit prompt ile geliştirilmiş prompt arasındaki en net fark neydi?"
Basit prompt, belirsiz e-postada gerekçe sunmadan doğrudan "Normal" diyerek erken karar verdi. Geliştirilmiş prompt ve üçüncü prompt ise rol, ölçüt ve "kanıt yoksa belirsiz de" kuralı eklediğimiz için belirsizliği yakalayıp kullanıcıyı doğrulamaya yönlendirdi.
