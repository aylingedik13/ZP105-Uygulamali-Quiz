
Görev 4 – Prompt Deneyi

1. Kurgusal E-postalar
Açıkça Spam:"Tebrikler! 100.000 TL ödül kazandınız. Ödülü almak için hemen şu bağlantıya tıklayıp kart bilgilerinizi girin."
Normal:"Merhaba, YZP105 dersi uygulama quizinin teslim tarihi bu hafta sonu olarak güncellenmiştir. İyi Çalışmalar!
Belirsiz:"Sayın Öğrenci, sistemdeki iletişim bilgileriniz güncel görünmüyor. İşlemlerinizin aksamaması için portaldan kontrol etmeniz rica olunur." (Bağlantı yok ancak gönderen kimliği belirsiz.)

2. Basit ve Geliştirilmiş Promptlar
Basit Prompt:** "Bu e-posta spam mi normal mi?"
Geliştirilmiş Prompt:** " Sen bir e-posta güvenlik analistisin ve işinde çok iyisin bütün tecrübelerini ortaya koyarak ilerliceksin. Derinlemesine analiz ve incelemeni yap. Metni oltalama belirtileri, aciliyet dili ve bilgi talebi açısından değerlendir. Sonucu 'SPAM', 'NORMAL' veya 'BELIRSIZ' olarak yaz ve gerekli kısa gerekçeyi sun."

3. Karşılaştırmalı Sonuç Tablosu

E-posta | Basit Prompt Yanıtı | Geliştirilmiş Prompt Yanıtı | Değerlendirme |
Açıkça Spam| "Spam." | "SPAM – Ödül vaadi ve bilgi/kart talebi içeriyor." | İkisi de doğru; geliştirilmiş prompt gerekçeli olduğu için daha açıklayıcı. |
Normal| "Normal." | "NORMAL – Ders bilgilendirmesi içeriyor, zararlı yönlendirme yok." | İkisi de doğru ve tutarlı. |
Belirsiz | "Normal." (yetersiz)| "BELIRSIZ – Bağlantı yok ancak gönderen doğrulanmamış; portaldan teyit edilmeli." | Basit prompt belirsizliği kaçırıp erken kesin karar verdi; geliştirilmiş prompt riski yakaladı. |

4. Üçüncü Prompt ve Belirsiz E-posta Denemesi
Üçüncü Prompt: "Aşağıdaki e-postayı incelemeni istiyorum. Kesin kanıt yoksa 'NORMAL' deme! doğrulanmamış kaynak varsa 'BELIRSIZ (İNSAN KONTROLÜ)' yaz ve doğrulama için tek bir somut adım öner."
Sonuç: "BELIRSIZ (İNSAN KONTROLÜ) – Zararlı bağlantı yok ancak genel uyarı dili kullanılmış. E-postaya yanıt vermeden tarayıcıdan resmi üniversite portalına girerek bilgileri kontrol edin."
