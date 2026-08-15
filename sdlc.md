Problem ve Kullanıcılar
Problem: Kullanıcıların günlük tutarken hissettikleri duygu durumlarını nesnel olarak takip edememeleri ve geçmişe dönük psikolojik durum analizlerini görselleştirememeleri.
Kullanıcılar (Hedef Kitle): Kendi ruh sağlığını ve duygu durumunu günlük olarak takip etmek isteyen, kişisel farkındalığını artırmayı hedefleyen son kullanıcılar.
2. Kısıtlamalar (Constraints)
Teknik: API ile iletişimde JWT (JSON Web Token) kullanılarak güvenli yetkilendirme yapılması zorunludur. Token, istemci (client) tarafında güvenli bir şekilde saklanmalıdır.
Kullanıcı Deneyimi (UX): Günlük yazma ekranı, kullanıcının odağını dağıtmamak için olabildiğince minimalist olmalı; duygu seçimi ekranda kalabalık yaratmamalıdır.
Performans: Ekranlar arası geçişler akıcı olmalı ve geçmiş günlük listesi yüklenirken kullanıcıya geri bildirim (loading/skeleton ekranı) verilmelidir.
3. Kullanıcı Hikayeleri (User Stories) ve Kabul Kriterleri
Story 1: Bir kullanıcı olarak, günlük yazımı tamamlarken o anki duygu durumumu (mutlu, üzgün, nötr vb.) seçmek istiyorum, böylece hislerimle günlüğümü eşleştirebilirim.
Kabul Kriterleri (Acceptance Criteria):
GIVEN (Daha önceden): Kullanıcı "Yeni Günlük" ekranında metnini yazdıysa.
WHEN (Eğer): "Kaydet" veya "Duygu Ekle" butonuna tıklarsa.
THEN (O zaman): Sistem en az 5 farklı temel duygu kategorisini göstermeli, kullanıcı sadece birini seçebilmeli ve veriler eşleşmiş şekilde backend'e gönderilmelidir.
Story 2: Bir kullanıcı olarak, geçmişteki günlüklerimi liste halinde görmek istiyorum, böylece eski anılarımı ve duygularımı okuyabilirim.
Kabul Kriterleri (Acceptance Criteria):
GIVEN (Daha önceden): Kullanıcı başarıyla giriş yaptıysa (Login).
WHEN (Eğer): Ana sayfaya (Dashboard) yönlendirilirse.
THEN (O zaman): Daha önce yazdığı günlükler tarihe göre (en yenisi en üstte) sıralanmalı ve her kaydın yanında o güne ait seçilmiş "duygu ikonu" görünmelidir.
Story 3: Bir kullanıcı olarak, sadece kendi e-posta ve şifremle (veya Google/Apple Auth ile) sisteme girebilmek istiyorum, böylece en özel düşüncelerim gizli kalır.

Story 4: Bir kullanıcı olarak, yazdığım günlüğü sonradan düzenlemek veya tamamen silmek istiyorum, böylece fikirlerim değiştiğinde kaydı güncelleyebilirim.

Story 5: Bir kullanıcı olarak, geçmiş 30 gündeki duygu dalgalanmalarımı bir grafik veya istatistik olarak görmek istiyorum, böylece ruh halimin genel gidişatını anlayabilirim.

4. Yüksek Seviye Tasarım ve Mimari (High-Level Design)
A. Bağlam Diyagramı (Context):
Son Kullanıcı ➔ Frontend Uygulaması (UI & State Management) ➔ RESTful API (Backend) ➔ Veritabanı

B. Ana Frontend Bileşenleri (Component Sketch):
Auth Module: Kullanıcının giriş yapıp yapmadığını kontrol eden ve sayfaları koruyan (Guard/Middleware) katman.
Dashboard / Timeline UI: Günlüklerin ve duygu grafiklerinin gösterildiği ana ekran.
Editor Component: Metin girişi ve duygu seçiminin yapıldığı interaktif yazım alanı.
API Service Layer: Axios/Fetch (veya kullanılan HTTP kütüphanesi) ile backend uç noktalarına istek atan ve hata yönetimini (Error Handling) üstlenen servis modülü.
C. Tasarım Kararı (Trade-off Note):
Karar: Metin üzerinden duygu analizi yapma işleminin doğrudan istemci tarafında (Frontend cihazında) yapılmasından vazgeçildi.
Gerekçe: Analiz modelleri Frontend tarafına yüklendiğinde uygulama boyutu çok artacak ve performans (özellikle mobil cihazlarda) düşecekti. Bu nedenle, performans kazanmak adına analiz yükü (veya ileride eklenecek bir yapay zeka mekanizması) tamamen Backend API tarafına bırakılmıştır.
5. Keşif Soruları (Discovery Questions - Geliştirme Öncesi Sorular)

Kullanıcı internet bağlantısı yokken (offline) günlük yazabilmeli mi? Eğer evetse, veriler cihazda nasıl saklanacak?
Duygu durumları emojilerle mi, renklerle mi yoksa metin etiketleriyle mi gösterilmeli?
Çok uzun metinli günlükler listeleme ekranında tamamen görünmeli mi, yoksa "Daha fazla oku" şeklinde mi kesilmeli?
Kullanıcı şifresini unutursa kurtarma senaryosu sadece e-posta üzerinden mi yapılacak?
Yazılan günlüklerde fotoğraf veya konum verisi ekleme ihtiyacı ileride doğabilir mi? (Veritabanı tasarımını etkiler).
