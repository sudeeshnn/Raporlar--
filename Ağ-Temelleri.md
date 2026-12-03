# AĞ TEMELLERİ

## GİRİŞ

Ağ temelleri, bilgisayarların ve diğer dijital cihazların birbirleriyle iletişim kurmasını sağlayan teknolojileri ve sistemleri inceleyen bilgisayar bilimi alanıdır. Bilgisayar ağları sayesinde cihazlar arasında veri aktarımı yapılabilir, dosyalar paylaşılabilir ve internet erişimi sağlanabilir.

Günümüzde bilgisayar ağları; eğitim, sağlık, bankacılık, iletişim ve yazılım geliştirme gibi birçok alanda önemli bir yere sahiptir.

## BİLGİSAYAR AĞLARININ AMAÇLARI

Bilgisayar ağlarının temel amaçları şunlardır:

- Bilgisayarlar arasında veri ve dosya paylaşımını sağlamak.
- İnternet erişimi sunmak.
- Yazıcı ve benzeri donanımların ortak kullanılmasını sağlamak.
- Bilgi alışverişini kolaylaştırmak.
- Verilerin merkezi olarak yönetilmesini sağlamak.
- Cihazlar arasında hızlı ve güvenilir iletişim kurmak.

## BİLGİSAYAR AĞ TÜRLERİ

Bilgisayar ağları kapsadıkları alanlara göre farklı türlere ayrılır.

### LAN (Local Area Network)

Yerel alan ağıdır. Ev, okul, ofis veya bina gibi sınırlı alanlarda kullanılan ağ türüdür.

### MAN (Metropolitan Area Network)

Şehir veya büyük yerleşim alanlarını kapsayan ağ türüdür. Bir şehir içerisindeki farklı yerel ağları birbirine bağlayabilir.

### WAN (Wide Area Network)

Geniş alan ağıdır. Ülkeler veya kıtalar gibi büyük coğrafi alanları kapsar. İnternet, en büyük WAN örneklerinden biridir.

### PAN (Personal Area Network)

Kişisel alan ağıdır. Bir kişinin telefon, bilgisayar, kulaklık ve akıllı saat gibi cihazları arasında bağlantı kurmasını sağlar. Bluetooth bağlantısı buna örnektir.

## AĞ TOPOLOJİLERİ

Ağ topolojisi, bilgisayarların ve diğer ağ cihazlarının birbirlerine nasıl bağlandığını gösteren fiziksel veya mantıksal yapıdır.

### Bus (Veriyolu) Topolojisi

Tüm cihazların ortak bir iletişim kablosuna bağlandığı ağ yapısıdır.

### Star (Yıldız) Topolojisi

Bütün cihazların merkezi bir anahtar veya hub cihazına bağlandığı topolojidir.

### Ring (Halka) Topolojisi

Cihazların birbirine halka şeklinde bağlandığı ağ yapısıdır.

### Mesh (Örgü) Topolojisi

Cihazların birden fazla bağlantı üzerinden birbirleriyle iletişim kurabildiği topolojidir. Bir bağlantının kesilmesi durumunda alternatif yollar kullanılabilir.

## AĞ DONANIMLARI

Bilgisayar ağlarının kurulması ve çalışması için çeşitli donanım bileşenleri kullanılır.

- **Modem:** İnternet servis sağlayıcısından gelen bağlantıyı yerel ağın kullanabileceği hâle getirir.
- **Router (Yönlendirici):** Farklı ağlar arasında veri paketlerini yönlendirir.
- **Switch (Anahtar):** Yerel ağ içerisindeki cihazları birbirine bağlar.
- **Hub:** Gelen verileri bağlı olduğu tüm cihazlara iletir.
- **Access Point (Erişim Noktası):** Kablosuz cihazların ağa bağlanmasını sağlar.
- **Repeater (Tekrarlayıcı):** Ağ sinyalinin erişim mesafesini artırır.

## IP ADRESİ VE MAC ADRESİ

### IP Adresi

IP (Internet Protocol) adresi, bir cihazın ağ üzerindeki mantıksal adresidir. Cihazların birbirlerini tanımasını ve veri alışverişi yapmasını sağlar.

IP adresleri iki temel sürüme ayrılır:

- IPv4: 32 bit uzunluğundadır. Örnek: 192.168.1.10
- IPv6: 128 bit uzunluğundadır. Örnek: 2001:db8::1

### MAC Adresi

MAC (Media Access Control) adresi, bir ağ arayüzünü tanımlamak için kullanılan donanım adresidir.

Örnek: 00:1A:2B:3C:4D:5E

IP adresi mantıksal adresleme yaparken MAC adresi yerel ağda donanım arayüzünün tanımlanmasını sağlar.

## PORT NEDİR?

Port, bir cihaz üzerinde çalışan farklı uygulama ve hizmetlerin birbirinden ayrılmasını sağlayan mantıksal iletişim numarasıdır.

Aynı bilgisayarda birden fazla uygulama ağ bağlantısı kullanabilir. Port numaraları, gelen verilerin hangi uygulama veya hizmete yönlendirileceğini belirlemeye yardımcı olur.

Port numaraları 0 ile 65535 arasında değişir.

Yaygın port numaraları:

- 20-21: FTP
- 22: SSH
- 25: SMTP
- 53: DNS
- 80: HTTP
- 443: HTTPS

## DNS (DOMAIN NAME SYSTEM)

DNS, alan adlarını IP adreslerine dönüştüren sistemdir.

Örneğin kullanıcı tarayıcıya www.google.com yazdığında DNS sistemi bu alan adının karşılık geldiği IP adresini bulmaya yardımcı olur.

DNS sayesinde kullanıcıların karmaşık IP adreslerini ezberlemesine gerek kalmaz.

DNS'in temel görevleri:

- Alan adlarını IP adreslerine çevirmek.
- İnternet üzerindeki sunucuların bulunmasını kolaylaştırmak.
- Ağ iletişiminin doğru hedefe yönlendirilmesine yardımcı olmak.

## AĞ PROTOKOLLERİ

Ağ protokolleri, cihazların birbirleriyle nasıl iletişim kuracağını belirleyen kurallar bütünüdür.

- **HTTP:** Web sayfalarının aktarılmasını sağlar.
- **HTTPS:** Web iletişiminin şifrelenmiş ve güvenli şekilde gerçekleştirilmesini sağlar.
- **FTP:** Dosya aktarımı için kullanılır.
- **TCP:** Verilerin güvenilir ve sıralı şekilde iletilmesini sağlar.
- **UDP:** Bağlantı kurmadan veri iletimi gerçekleştirir.
- **IP:** Veri paketlerinin adreslenmesi ve ağlar arasında yönlendirilmesini sağlar.
- **DNS:** Alan adlarını IP adreslerine dönüştürür.
- **DHCP:** Ağdaki cihazlara otomatik IP adresi ve diğer ağ ayarlarını dağıtır.
- **SSH:** Uzak bilgisayarlara güvenli bağlantı kurulmasını sağlar.

## TCP VE UDP PROTOKOLLERİ

TCP ve UDP, taşıma katmanında kullanılan iki temel iletişim protokolüdür.

### TCP (Transmission Control Protocol)

TCP, cihazlar arasında güvenilir veri aktarımı sağlayan bağlantı odaklı bir protokoldür.

Özellikleri:

- Bağlantı kurulmasını gerektirir.
- Verilerin doğru ve sıralı şekilde iletilmesini sağlar.
- Kayıp verilerin yeniden gönderilmesini destekler.
- Veri aktarımında hata kontrolü ve akış kontrolü mekanizmaları bulunur.

Kullanım alanları: Web sayfaları, dosya aktarımı ve e-posta.

### UDP (User Datagram Protocol)

UDP, bağlantı kurmadan veri aktarımı gerçekleştiren bir protokoldür.

Özellikleri:

- Bağlantısız çalışır.
- Daha az iletişim yüküne sahiptir.
- Verilerin ulaşmasını veya sıralı gelmesini garanti etmez.
- Gerçek zamanlı uygulamalarda tercih edilir.

Kullanım alanları: Çevrim içi oyunlar, canlı yayınlar ve sesli iletişim.

### TCP ve UDP Arasındaki Farklar

| Özellik | TCP | UDP |
|---|---|---|
| Bağlantı | Bağlantı odaklı | Bağlantısız |
| Güvenilirlik | Güvenilir aktarım | Teslim garantisi yok |
| Veri sırası | Sıralı | Sıra garantisi yok |
| İletişim yükü | Daha fazla | Daha az |
| Kullanım | Dosya aktarımı | Canlı yayın ve oyun |

## OSI MODELİ

OSI (Open Systems Interconnection), ağ iletişimini yedi farklı katmana ayırarak açıklayan referans modelidir.

OSI modelinin katmanları şunlardır:

1. **Physical (Fiziksel):** Verilerin kablo, elektriksel sinyal veya radyo dalgaları üzerinden iletilmesini sağlar.
2. **Data Link (Veri Bağlantı):** Aynı ağ içerisindeki cihazlar arasında veri aktarımını ve çerçevelemeyi gerçekleştirir.
3. **Network (Ağ):** IP adresleme ve paketlerin ağlar arasında yönlendirilmesiyle ilgilenir.
4. **Transport (Taşıma):** Verilerin uçtan uca aktarılmasını sağlar.
5. **Session (Oturum):** Cihazlar arasındaki iletişim oturumlarını yönetir.
6. **Presentation (Sunum):** Verilerin biçimlendirilmesi, şifrelenmesi ve sıkıştırılmasıyla ilgilenir.
7. **Application (Uygulama):** Kullanıcı uygulamalarının ağ hizmetlerine erişmesini sağlar.

## TCP/IP MODELİ

TCP/IP, internet iletişiminin temelini oluşturan protokol ailesi ve katmanlı ağ modelidir.

Dört temel katmandan oluşur:

1. **Application (Uygulama):** HTTP, HTTPS, DNS ve FTP gibi protokolleri içerir.
2. **Transport (Taşıma):** TCP ve UDP protokollerini kullanarak veri aktarımını gerçekleştirir.
3. **Internet (İnternet):** IP adresleme ve paketlerin yönlendirilmesini sağlar.
4. **Network Access (Ağ Erişimi):** Verilerin fiziksel veya kablosuz ağ ortamından iletilmesini sağlar.

## VERİ PAKETİ YAPISI VE ÇALIŞMA MANTIĞI

Bilgisayar ağlarında gönderilen veriler, ağ üzerinden aktarılabilecek daha küçük parçalara ayrılır. Bu parçalar kullanılan protokole ve katmana göre segment, datagram veya paket olarak adlandırılır.

Bir ağ veri biriminin genel yapısında şu bölümler bulunabilir:

### Header (Başlık)

Verinin kaynağı, hedefi, protokol bilgileri ve kontrol bilgileri gibi verileri içerir.

### Payload (Veri Alanı)

Ağ üzerinden taşınan asıl bilgiyi içerir. Örneğin bir web sayfasının veya dosyanın verileri bu alanda bulunabilir.

### Trailer (Sonlandırıcı)

Bazı veri bağlantısı çerçevelerinde hata tespiti ve kontrol amacıyla kullanılan ek bilgileri içerir.

### Veri Paketinin İletim Aşamaları

1. Gönderilmek istenen veri hazırlanır.
2. Taşıma katmanında TCP veya UDP başlığı eklenir.
3. Ağ katmanında IP başlığı eklenir.
4. Veri bağlantı katmanında çerçeve oluşturulur.
5. Veriler ağ üzerinden hedef cihaza gönderilir.
6. Hedef cihaz gelen verileri katmanlara göre işler.
7. Veri ilgili uygulamaya ulaştırılır.

Bu işleme **Encapsulation (Kapsülleme)** denir.

## VERİ İLETİM YÖNTEMLERİ

Veri iletimi, cihazlar arasında bilginin hangi yönde ve nasıl aktarılacağını ifade eder.

### Simplex

Veri yalnızca tek yönde iletilir. Geleneksel radyo yayını buna örnektir.

### Half Duplex

Veri iki yönde iletilebilir ancak aynı anda değil, sırayla gerçekleşir. Telsiz iletişimi buna örnektir.

### Full Duplex

Veri iki yönde aynı anda iletilebilir. Telefon görüşmeleri buna örnektir.

## AĞ KOMUTLARI VE TEST ARAÇLARI

Ağ bağlantısını kontrol etmek, sorunları tespit etmek ve ağ hakkında bilgi edinmek için çeşitli komutlar kullanılır.

### Ping

Ping, bir cihazın başka bir cihazla ağ üzerinden iletişim kurup kuramadığını kontrol etmek için kullanılır.

Örnek komut:

ping google.com

Ping komutu, hedef cihaza ICMP Echo Request mesajları gönderir ve yanıt alınıp alınmadığını kontrol eder.

Kullanım amaçları:

- Ağ bağlantısını kontrol etmek.
- Yanıt süresini ölçmek.
- Paket kaybını gözlemlemek.

### Traceroute (Windows'ta Tracert)

Traceroute, veri paketinin hedefe ulaşırken geçtiği ağ cihazlarını ve yönlendiricileri göstermeye yarar.

Windows işletim sisteminde kullanılan komut:

tracert google.com

Kullanım amaçları:

- Verilerin izlediği yolu görmek.
- Ağdaki gecikmeleri incelemek.
- Bağlantı sorunlarının hangi aşamada oluştuğunu araştırmak.

### Nslookup

Nslookup, DNS sorgulaması yapmak için kullanılan bir ağ komutudur.

Örnek komut:

nslookup google.com

Bu komut, belirtilen alan adının DNS kayıtlarını sorgulayarak IP adresi gibi bilgileri gösterir.

Kullanım amaçları:

- Alan adının IP adresini öğrenmek.
- DNS sunucusunu kontrol etmek.
- DNS kaynaklı bağlantı sorunlarını araştırmak.

## AĞ GÜVENLİĞİ

Ağ güvenliği, bilgisayar ağlarını yetkisiz erişimlerden, saldırılardan ve veri kayıplarından korumayı amaçlayan yöntemlerin bütünüdür.

Başlıca ağ güvenliği kavramları:

- **Firewall (Güvenlik Duvarı):** Ağ trafiğini belirli kurallara göre kontrol eder.
- **Encryption (Şifreleme):** Verilerin yetkisiz kişiler tarafından okunmasını engellemeye yardımcı olur.
- **VPN:** İnternet üzerinden güvenli ve şifreli bağlantı kurulmasını sağlar.
- **Antivirüs:** Zararlı yazılımları tespit etmeye ve engellemeye yardımcı olur.
- **Kimlik Doğrulama:** Kullanıcının kimliğini doğrular.
- **Yetkilendirme:** Kullanıcının hangi kaynaklara erişebileceğini belirler.
- **DDoS Saldırısı:** Bir sistemi yoğun trafik altında bırakarak hizmet veremez hâle getirmeyi amaçlayan saldırıdır.

## KABLOSUZ AĞ TEKNOLOJİLERİ

Kablosuz ağ teknolojileri, cihazların fiziksel kablo bağlantısı olmadan iletişim kurmasını sağlar.

Başlıca kablosuz ağ teknolojileri şunlardır:

- **Wi-Fi:** Kablosuz yerel ağ bağlantısı sağlar.
- **Bluetooth:** Kısa mesafedeki cihazlar arasında veri aktarımı yapar.
- **NFC:** Çok kısa mesafede kablosuz iletişim sağlar.
- **3G, 4G ve 5G:** Mobil iletişim ve internet erişimi sunan hücresel ağ teknolojileridir.

## İNTERNETİN ÇALIŞMA MANTIĞI

İnternet, dünya genelindeki bilgisayarların ve ağların birbirine bağlanmasını sağlayan küresel bir ağ sistemidir.

Bir kullanıcı tarayıcıya web sitesi adresi yazdığında genel olarak şu işlemler gerçekleşir:

1. Kullanıcı tarayıcıya bir web sitesi adresi girer.
2. DNS sistemi, alan adının karşılık geldiği IP adresini bulur.
3. Kullanıcının cihazı ilgili sunucuyla bağlantı kurar.
4. HTTP veya HTTPS protokolü üzerinden sunucuya istek gönderilir.
5. Sunucu gelen isteği işler.
6. İstenen veriler kullanıcı cihazına gönderilir.
7. Tarayıcı gelen verileri işleyerek web sayfasını görüntüler.

## SONUÇ

Bilgisayar ağları, günümüz teknolojisinin ve internet altyapısının temel bileşenlerinden biridir. Cihazlar arasında iletişim kurulmasını, veri paylaşımını ve bilgiye hızlı erişimi mümkün hâle getirir.

Ağ türleri, topolojiler, ağ donanımları, IP adresleri, portlar, DNS, TCP ve UDP protokolleri, OSI ve TCP/IP modelleri ile veri paketlerinin yapısı bilgisayar ağlarının temel çalışma mantığını oluşturur.

Ping, Traceroute ve Nslookup gibi komutlar ise ağ bağlantılarının kontrol edilmesi ve sorunların tespit edilmesi için kullanılır.

Yazılım geliştirme alanında eğitim alan kişiler için ağ temellerini öğrenmek oldukça önemlidir. Çünkü web uygulamaları, sunucular, veri tabanları ve internet tabanlı yazılımlar bilgisayar ağları üzerinden iletişim kurar.

Bu nedenle ağ teknolojilerini anlamak, yazılım geliştiricilerin daha güvenli, verimli ve işlevsel sistemler geliştirmesine katkı sağlar.





