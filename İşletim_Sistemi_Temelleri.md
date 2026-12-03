# İŞLETİM SİSTEMİ TEMELLERİ 

## Giriş

İşletim sistemi, bilgisayar donanımı ile kullanıcı ve uygulamalar arasında iletişim sağlayan temel sistem yazılımıdır. Bilgisayarın kaynaklarını yönetir, programların çalışmasını sağlar ve sistemin düzenli bir şekilde kullanılmasına yardımcı olur.

İşletim sistemleri; bilgisayarların yanı sıra akıllı telefonlarda, tabletlerde, sunucularda ve birçok elektronik cihazda kullanılmaktadır.

## İşletim Sistemi Örnekleri

Günümüzde yaygın olarak kullanılan işletim sistemleri şunlardır:

- **Windows:** Microsoft tarafından geliştirilen, kişisel bilgisayarlarda yaygın olarak kullanılan işletim sistemidir.
- **macOS:** Apple tarafından Mac bilgisayarlar için geliştirilen işletim sistemidir.
- **Linux:** Açık kaynaklı, özellikle sunucularda ve yazılım geliştirme alanında yaygın kullanılan işletim sistemidir.
- **Android:** Akıllı telefon ve tabletlerde kullanılan işletim sistemidir.
- **iOS:** Apple tarafından iPhone cihazları için geliştirilen işletim sistemidir.

## İşletim Sisteminin Temel Görevleri

İşletim sisteminin temel görevleri aşağıdaki gibidir:

### İşlemci Yönetimi (CPU Management)

İşlemcinin hangi programlara ne kadar süreyle hizmet vereceğini düzenler.

### Bellek Yönetimi (Memory Management)

RAM kullanımını kontrol eder ve çalışan programlara gerekli bellek alanını ayırır.

### Dosya Yönetimi (File Management)

Dosya ve klasörlerin oluşturulmasını, saklanmasını, düzenlenmesini ve silinmesini sağlar.

### Aygıt Yönetimi (Device Management)

Klavye, fare, yazıcı ve disk gibi donanım birimlerinin çalışmasını ve iletişimini yönetir.

### Güvenlik ve Koruma (Security)

Kullanıcı hesaplarını, erişim izinlerini ve sistem kaynaklarının güvenliğini kontrol eder.

### Kullanıcı Arayüzü (User Interface)

Kullanıcının bilgisayarla etkileşim kurmasını sağlar.

### Hata Yönetimi

Sistemde meydana gelen hataların tespit edilmesine ve yönetilmesine yardımcı olur.

## İşletim Sisteminin Temel Bileşenleri

İşletim sistemi birçok farklı bileşenden oluşur.

### Çekirdek (Kernel)

İşletim sisteminin en temel bölümüdür. İşlemci, bellek ve donanım kaynaklarının yönetilmesini sağlar.

### Aygıt Sürücüleri (Drivers)

İşletim sisteminin donanım aygıtlarıyla iletişim kurmasını sağlayan yazılımlardır.

### Dosya Sistemi (File System)

Verilerin depolama aygıtlarında nasıl saklanacağını, düzenleneceğini ve erişileceğini belirler.

### Sistem Çağrıları (System Calls)

Uygulamaların işletim sistemi tarafından sunulan hizmetlerden yararlanmasını sağlayan mekanizmalardır.

### Kabuk (Shell)

Kullanıcı ile işletim sistemi arasında komutlar aracılığıyla iletişim kurulmasını sağlar. Komut satırı veya grafik arayüz biçiminde olabilir.

## İşletim Sistemi Türleri

İşletim sistemleri kullanım amaçlarına ve özelliklerine göre farklı türlere ayrılır:

- **Tek kullanıcılı işletim sistemleri:** Bir kullanıcının kullanımına yönelik sistemlerdir.
- **Çok kullanıcılı işletim sistemleri:** Birden fazla kullanıcının sistem kaynaklarından yararlanmasını sağlar.
- **Çok görevli işletim sistemleri (Multitasking):** Birden fazla programın çalışmasını yönetir.
- **Gerçek zamanlı işletim sistemleri (Real-Time):** Belirli zaman sınırları içerisinde yanıt verilmesi gereken sistemlerde kullanılır.
- **Dağıtık işletim sistemleri:** Birden fazla bilgisayarın kaynaklarını ortak bir sistem kapsamında yönetir.
- **Gömülü işletim sistemleri:** Belirli bir cihazın veya görevin çalışmasını sağlamak amacıyla tasarlanır.

## Süreç ve İş Parçacığı (Process & Thread)

### Süreç (Process)

Süreç, çalışmakta olan bir programın işletim sistemi tarafından yürütülen örneğidir.

Her süreç kendisine ait bir bellek alanına ve sistem kaynaklarına sahiptir.

### İş Parçacığı (Thread)

İş parçacığı, bir süreç içerisinde çalışan en küçük işlem akışlarından biridir.

Bir süreç birden fazla iş parçacığına sahip olabilir. Aynı süreçteki iş parçacıkları, süreç kaynaklarını ve belleğini paylaşabilir.

### Process ve Thread Arasındaki Farklar

| Process | Thread |
|---|---|
| Çalışan program örneğidir. | Süreç içerisindeki işlem akışıdır. |
| Kendine ait adres alanı bulunur. | Aynı süreçteki diğer thread'lerle adres alanını paylaşır. |
| Oluşturulması ve yönetilmesi genellikle daha maliyetlidir. | Oluşturulması ve yönetilmesi genellikle daha az maliyetlidir. |
| Süreçler arası iletişim daha karmaşık olabilir. | Aynı süreçteki thread'ler daha kolay iletişim kurabilir. |

**Örnek:** Bir internet tarayıcısında birden fazla sekme açılması durumunda tarayıcı, sekmeleri ve diğer görevleri yönetmek için birden fazla süreç ve iş parçacığı kullanabilir.

## RAM ve Sanal Bellek

### RAM (Random Access Memory)

Bilgisayarda çalışan programların ve işlemlerin geçici olarak tutulduğu bellektir. Elektrik kesildiğinde RAM içerisindeki veriler kaybolur.

### Sanal Bellek (Virtual Memory)

İşletim sisteminin fiziksel RAM kapasitesini yönetmek ve programların bellek ihtiyaçlarını karşılamak için depolama alanından da yararlanmasını sağlayan mekanizmadır.

Sanal bellek, RAM'in doğrudan yerine geçmez. Depolama aygıtlarının hızı RAM'e göre daha düşüktür.

## Kullanıcı Modu ve Çekirdek Modu

İşletim sistemleri güvenliği sağlamak amacıyla farklı çalışma modları kullanır.

### Kullanıcı Modu (User Mode)

Uygulamaların sınırlı yetkilerle çalıştığı moddur. Uygulamalar donanım kaynaklarına doğrudan ve sınırsız erişemez.

### Çekirdek Modu (Kernel Mode)

İşletim sistemi çekirdeğinin çalıştığı, donanım ve sistem kaynaklarına geniş erişim yetkisi bulunan moddur.

Bu iki mod, sistem güvenliğini ve kararlılığını korumaya yardımcı olur.

## Önyükleme (Booting)

Önyükleme, bilgisayarın açılması ve işletim sisteminin çalışmaya başlaması sürecidir.

Önyükleme aşamaları genel olarak şu şekildedir:

1. Bilgisayarın güç düğmesine basılır.
2. BIOS veya UEFI donanımın başlangıç işlemlerini gerçekleştirir.
3. Önyükleyici (Bootloader) işletim sisteminin yüklenmesini başlatır.
4. İşletim sisteminin çekirdeği belleğe yüklenir.
5. Sistem hizmetleri başlatılır ve kullanıcı oturumu açılır.

## BIOS/UEFI ve İşletim Sistemi Arasındaki Fark

**BIOS (Basic Input/Output System)** ve **UEFI (Unified Extensible Firmware Interface)** bilgisayarın açılış sürecinde görev yapan ürün yazılımlarıdır.

BIOS/UEFI donanımın başlatılmasını ve işletim sisteminin yüklenmesini sağlar. İşletim sistemi ise bilgisayar açıldıktan sonra donanım kaynaklarını ve uygulamaları yönetir.

## Kernel (Çekirdek) Nedir?

Kernel, işletim sisteminin en temel bileşenidir. Bilgisayarın donanım kaynakları ile yazılımlar arasındaki iletişimi sağlar ve sistemin çalışmasını yönetir.

Kernel'in temel görevleri şunlardır:

- İşlemci kullanımını yönetmek.
- Bellek yönetimini gerçekleştirmek.
- Çalışan süreçleri kontrol etmek.
- Donanım aygıtlarıyla iletişimi sağlamak.
- Sistem kaynaklarının güvenli ve verimli kullanılmasını sağlamak.

Örneğin, bilgisayarda aynı anda müzik dinlerken internet tarayıcısını kullanıyorsak kernel, çalışan süreçlerin ve donanım kaynaklarının yönetilmesine yardımcı olur.

## Process ve Thread Arasındaki Fark

### Süreç (Process)

Süreç, çalışmakta olan bir programın işletim sistemi tarafından yürütülen örneğidir.

Her süreç kendisine ait bir bellek alanına ve sistem kaynaklarına sahiptir.

### İş Parçacığı (Thread)

İş parçacığı, bir süreç içerisinde çalışan en küçük işlem akışlarından biridir.

Bir süreç birden fazla iş parçacığına sahip olabilir. Aynı süreçteki iş parçacıkları, süreç kaynaklarını ve belleğini paylaşabilir.

### Process ve Thread Arasındaki Farklar

| Process | Thread |
|---|---|
| Çalışan program örneğidir. | Süreç içerisindeki işlem akışıdır. |
| Kendine ait adres alanı bulunur. | Aynı süreçteki diğer thread'lerle adres alanını paylaşır. |
| Oluşturulması ve yönetilmesi genellikle daha maliyetlidir. | Oluşturulması ve yönetilmesi genellikle daha az maliyetlidir. |
| Süreçler arası iletişim daha karmaşık olabilir. | Aynı süreçteki thread'ler daha kolay iletişim kurabilir. |

**Örnek:** Bir internet tarayıcısında farklı görevlerin yürütülmesi için birden fazla süreç ve iş parçacığı kullanılabilir.

## Bellek Yönetimi Nasıl Yapılır?

Bellek yönetimi (Memory Management), işletim sisteminin RAM ve diğer bellek kaynaklarını düzenlemesi ve kontrol etmesidir.

İşletim sistemi, çalışan programların ihtiyaç duyduğu belleği ayırır, kullanımını takip eder ve ihtiyaç kalmadığında belleği serbest bırakır.

Bellek yönetiminin temel görevleri şunlardır:

- Programlara gerekli bellek alanını ayırmak.
- Kullanılan bellek alanlarını takip etmek.
- Boş bellek alanlarını yönetmek.
- Programların birbirlerinin bellek alanlarına izinsiz erişmesini engellemek.
- Gerektiğinde sanal bellek kullanmak.

### Bellek Yönetimi Yöntemleri

** Bölümleme (Partitioning):**

Belleğin belirli bölümlere ayrılarak süreçlere tahsis edilmesidir. Sabit veya değişken boyutlu bölümler kullanılabilir.

**Sayfalama (Paging):**

Sanal bellek, sayfa adı verilen sabit boyutlu parçalara ayrılır. Fiziksel RAM ise çerçeve adı verilen sabit boyutlu alanlardan oluşur. Sayfalar bu çerçevelere yerleştirilir.

**Segmentasyon (Segmentation):**

Programın kod, veri ve yığın gibi farklı mantıksal bölümlere ayrılarak yönetilmesidir. Segmentlerin boyutları birbirinden farklı olabilir.

**Sanal Bellek (Virtual Memory):**

RAM'in yetersiz kaldığı durumlarda işletim sisteminin depolama alanından yararlanarak bellek yönetimini sürdürmesidir.

## CPU Zamanlayıcıları (CPU Scheduling) Nedir?

CPU zamanlama, işletim sisteminin çalışmaya hazır süreçler arasından hangisinin işlemciyi ne zaman kullanacağını belirlemesidir.

İşlemci aynı anda sınırlı sayıda işlem yürütebildiği için süreçlerin işlemci kullanım sırasının düzenlenmesi gerekir.

CPU zamanlamasının amaçları şunlardır:

- İşlemcinin verimli kullanılmasını sağlamak.
- Süreçlerin bekleme süresini azaltmak.
- Programların yanıt verme süresini iyileştirmek.
- İşlemlerin adil bir şekilde yürütülmesini sağlamak.

### CPU Zamanlama Algoritmaları

**FCFS (First Come First Served):**

İlk gelen süreç, ilk olarak çalıştırılır. Süreçler geliş sırasına göre işlemciyi kullanır.

**SJF (Shortest Job First):**

Çalışma süresi en kısa olan süreç öncelikli olarak çalıştırılır.

**Round Robin (RR):**

Her sürece belirli bir zaman dilimi (Time Quantum) ayrılır. Sürenin sonunda süreç tamamlanmamışsa işlemciyi bırakır ve sıranın sonuna geçer.

**Priority Scheduling (Öncelik Zamanlaması):**

Süreçler öncelik değerlerine göre çalıştırılır. Önceliği daha yüksek olan süreçlere öncelik verilir.

### CPU Zamanlama Örneği

Bir bilgisayarda üç farklı süreç olduğunu düşünelim:

- P1: 5 milisaniye
- P2: 3 milisaniye
- P3: 2 milisaniye

FCFS algoritmasında süreçlerin geliş sırası P1, P2 ve P3 ise işlem sırası da bu şekilde olur.

SJF algoritmasında ise en kısa süreç önce çalıştırılır. Bu durumda sıralama P3, P2 ve P1 olur.

Bu algoritmalar, işlemci kaynaklarının farklı yöntemlerle yönetilmesini sağlar.

## Sonuç

İşletim sistemleri, bilgisayarların çalışmasını sağlayan en önemli sistem yazılımlarından biridir. Donanım kaynaklarının yönetilmesi, programların çalıştırılması, bellek ve dosya işlemlerinin düzenlenmesi gibi birçok önemli görevi yerine getirir.

Kernel, süreç yönetimi, iş parçacıkları, bellek yönetimi ve CPU zamanlama gibi kavramlar işletim sisteminin çalışma mantığını anlamak açısından oldukça önemlidir.

İşletim sistemlerinin temel yapısını anlamak; bilgisayar mimarisi, yazılım geliştirme, bilgisayar donanımı ve sistem programlama gibi alanlarda ilerlemek için önemli bir temel oluşturur.

**Sonuç olarak**, işletim sistemi olmadan modern bilgisayarların kullanıcı ve uygulamalar için sunduğu işlevlerin düzenli ve verimli şekilde gerçekleştirilmesi mümkün değildir.