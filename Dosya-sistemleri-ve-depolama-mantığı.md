# DOSYA SİSTEMLERİ VE DEPOLAMA MANTIĞI

## 1. Dosya Sistemi Nedir?

Dosya sistemi, bilgisayardaki verilerin depolama aygıtlarında nasıl saklanacağını, düzenleneceğini ve erişileceğini belirleyen yapıdır.

Bilgisayarda oluşturduğumuz fotoğraflar, videolar, belgeler ve programlar dosya sistemi sayesinde düzenli bir şekilde saklanır.

Dosya sistemi temel olarak şu işlemleri gerçekleştirir:

- Dosya oluşturma ve silme
- Dosyaları okuma ve yazma
- Klasör oluşturma ve düzenleme
- Dosyaların depolama alanındaki konumunu belirleme
- Dosya izinlerini ve erişim haklarını yönetme

## 2. Dosya (File) ve Klasör (Folder) Nedir?

### Dosya (File)

Bilgisayarda belirli bir veri veya bilgiyi içeren birimdir.

Örnek:
- fotoğraf.jpg
- rapor.pdf
- program.exe
- notlar.txt

Her dosyanın bir adı, uzantısı ve boyutu bulunabilir.

### Klasör (Folder)

Dosyaları ve diğer klasörleri düzenli bir şekilde saklamak için kullanılan yapıdır.

Örneğin:

- Belgeler
  - Ders Notları
    - bilgisayar_mimarisi.pdf
    - ag_temelleri.pdf

Klasörler sayesinde dosyalara daha kolay ulaşabiliriz.

## 3. Dosya Uzantıları Nedir?

Dosya uzantısı, dosyanın türünü belirtir. Genellikle dosya adının sonunda nokta işaretinden sonra yer alır.

Örnekler:

- .txt → Metin dosyası
- .pdf → PDF belgesi
- .jpg / .png → Görsel dosyası
- .mp3 → Ses dosyası
- .mp4 → Video dosyası
- .exe → Çalıştırılabilir program
- .c → C programlama dili kaynak kodu
- .html → Web sayfası
- .md → Markdown dosyası

Dosya uzantısı, işletim sisteminin dosyayla hangi uygulamanın kullanılabileceğini belirlemesine yardımcı olur.

## 4. Dosya Sistemi Türleri

Farklı işletim sistemlerinde farklı dosya sistemleri kullanılabilir.

### FAT32

- Eski ve yaygın bir dosya sistemidir.
- USB belleklerde ve hafıza kartlarında kullanılabilir.
- Tek bir dosya için maksimum 4 GB boyut sınırı vardır.

### NTFS

- Windows işletim sistemlerinde yaygın olarak kullanılır.
- Büyük dosyaları destekler.
- Dosya izinleri ve güvenlik özellikleri sunar.
- Günlükleme (journaling) özelliğine sahiptir.

### exFAT

- Özellikle USB bellekler ve harici depolama aygıtlarında kullanılır.
- 4 GB üzerindeki dosyaları destekler.
- Farklı işletim sistemleri arasında dosya paylaşımında kullanışlıdır.

### ext4

- Linux işletim sistemlerinde yaygın olarak kullanılan dosya sistemidir.
- Büyük dosya ve depolama alanlarını destekler.
- Günlükleme özelliğine sahiptir.

### APFS

- Apple tarafından geliştirilen dosya sistemidir.
- macOS, iOS ve diğer Apple işletim sistemlerinde kullanılır.
- SSD depolama aygıtları için optimize edilmiştir.

## 5. Depolama Aygıtları Nasıl Çalışır?

Bilgisayarda veriler kalıcı olarak depolama aygıtlarında saklanır.

En yaygın depolama aygıtları şunlardır:

### HDD (Hard Disk Drive)

- Verileri manyetik diskler üzerinde saklar.
- İçerisinde dönen mekanik parçalar bulunur.
- SSD'lere göre genellikle daha yavaştır.
- Yüksek depolama kapasitesini daha uygun maliyetle sunabilir.

### SSD (Solid State Drive)

- Verileri NAND flash bellek üzerinde saklar.
- Hareketli mekanik parça içermez.
- HDD'ye göre çok daha hızlı veri erişimi sağlayabilir.
- Bilgisayarın açılış ve program yükleme sürelerini azaltır.

### USB Bellek

- Flash bellek teknolojisini kullanır.
- Taşınabilir veri depolamak ve aktarmak için kullanılır.

## 6. Veri Depolama Birimleri

Bilgisayarlarda verilerin boyutunu ifade etmek için farklı ölçü birimleri kullanılır.

| Birim | Açıklama |
|---|---|
| Bit (b) | En küçük veri birimi |
| Byte (B) | 8 bitten oluşur |
| KB | Kilobyte |
| MB | Megabyte |
| GB | Gigabyte |
| TB | Terabyte |

Temel ikili hesaplamada:

- 1 Byte = 8 Bit
- 1 KB = 1024 Byte
- 1 MB = 1024 KB
- 1 GB = 1024 MB
- 1 TB = 1024 GB

Not: Depolama üreticileri genellikle 1000 tabanını kullanır. İşletim sistemleri ise bazı durumlarda 1024 tabanını kullanabilir. Bu nedenle satın alınan depolama kapasitesi ile işletim sisteminde görülen kapasite farklı olabilir.

## 7. Dosyalar Depolama Alanına Nasıl Kaydedilir?

Bir dosya bilgisayara kaydedildiğinde işletim sistemi ve dosya sistemi birlikte çalışır.

Genel çalışma sırası şöyledir:

1. Kullanıcı bir dosya oluşturur.
2. İşletim sistemi dosyanın kaydedileceği konumu belirler.
3. Dosya sistemi depolama aygıtında uygun alanı bulur.
4. Dosyanın verileri depolama alanına yazılır.
5. Dosyanın adı, konumu ve diğer bilgileri dosya sistemi tarafından kaydedilir.

Dosya sistemi, dosyanın fiziksel olarak nerede bulunduğunu takip ederek daha sonra erişilmesini sağlar.

## 8. Dosya Metadata (Üst Veri) Nedir?

Metadata, bir dosyanın içeriğinden ziyade dosyanın kendisi hakkındaki bilgileri ifade eder.

Örnek metadata bilgileri:

- Dosya adı
- Dosya boyutu
- Oluşturulma tarihi
- Son değiştirilme tarihi
- Dosya türü
- Dosya izinleri
- Dosyanın sahibi

Örneğin bir fotoğrafın kendisi görüntü verisidir. Fotoğrafın adı, boyutu ve oluşturulma tarihi ise metadata bilgileridir.

## 9. Dosya İzinleri ve Erişim Kontrolü

Dosya izinleri, hangi kullanıcıların bir dosyaya veya klasöre hangi işlemleri yapabileceğini belirler.

Temel dosya izinleri:

- Read (Okuma): Dosyanın içeriğini görüntüleme.
- Write (Yazma): Dosyayı değiştirme veya üzerine veri yazma.
- Execute (Çalıştırma): Dosyayı program olarak çalıştırma.

Özellikle Linux sistemlerinde bu izinler önemli bir yer tutar.

Örneğin bir kullanıcıya yalnızca okuma izni verilmişse bu kullanıcı dosyanın içeriğini görebilir ancak değiştiremez.

## 10. Dosya Sistemi Günlükleme (Journaling) Nedir?

Journaling, dosya sisteminde yapılacak değişikliklerin önceden bir günlük alanına kaydedilmesi yöntemidir.

Bu yöntem, bilgisayarın aniden kapanması veya elektrik kesintisi yaşanması durumunda dosya sisteminin tutarlılığını korumaya yardımcı olur.

NTFS ve ext4 gibi dosya sistemleri günlükleme özelliğini kullanır.

## 11. Disk Bölümlendirme (Partition) Nedir?

Disk bölümlendirme, fiziksel bir depolama aygıtının birden fazla mantıksal bölüme ayrılması işlemidir.

Örneğin 1 TB kapasiteli bir disk şu şekilde bölünebilir:

- C: 400 GB
- D: 600 GB

Bu bölümler ayrı sürücüler gibi kullanılabilir.

Disk bölümlendirme sayesinde:
- İşletim sistemi ve kişisel dosyalar ayrı bölümlerde tutulabilir.
- Farklı dosya sistemleri kullanılabilir.
- Depolama alanı daha düzenli yönetilebilir.

## 12. Dosya Silme İşlemi Nasıl Gerçekleşir?

Bir dosya silindiğinde çoğu dosya sisteminde dosyanın verileri hemen fiziksel olarak yok edilmez.

Genellikle dosyanın dosya sistemi tarafından kullanılan kayıtları kaldırılır ve kapladığı alan yeniden kullanılabilir olarak işaretlenir.

Bu nedenle üzerine yeni veri yazılmadığı sürece bazı silinmiş dosyaların kurtarılması mümkün olabilir.

SSD'lerde TRIM gibi teknolojiler, silinen verilerin bulunduğu alanların yönetilmesine yardımcı olur.

## 13. Dosya Sistemi ile İşletim Sistemi Arasındaki İlişki

İşletim sistemi, bilgisayarın donanım ve yazılım kaynaklarını yöneten temel yazılımdır.

Dosya sistemi ise işletim sisteminin depolama alanını düzenlemek ve dosyalara erişmek için kullandığı yapılardan biridir.

Örneğin:

- Kullanıcı bir dosya açmak ister.
- İşletim sistemi dosya sistemine başvurur.
- Dosyanın depolama aygıtındaki konumu bulunur.
- Veriler depolama aygıtından okunur.
- Dosya kullanıcıya veya ilgili programa sunulur.

Bu süreç sayesinde kullanıcılar depolama aygıtlarının fiziksel çalışma detaylarıyla uğraşmadan dosyalarını kullanabilir.

## 14. Sonuç

Dosya sistemleri ve depolama mantığı, bilgisayarların verileri düzenli, güvenli ve erişilebilir şekilde saklamasını sağlayan temel yapılardır.

HDD ve SSD gibi depolama aygıtları verileri fiziksel olarak saklarken dosya sistemleri bu verilerin nasıl düzenleneceğini ve yönetileceğini belirler.

Dosya sistemlerini öğrenmek; işletim sistemleri, bilgisayar mimarisi, veri yönetimi ve yazılım geliştirme konularını anlamak açısından önemlidir.
## 15. NTFS – ext4 – APFS Dosya Sistemlerinin Karşılaştırılması

NTFS, ext4 ve APFS farklı işletim sistemlerinde kullanılan dosya sistemleridir. Her biri verilerin depolanmasını, düzenlenmesini ve erişilmesini sağlar.

### NTFS (New Technology File System)

Windows işletim sisteminin yaygın olarak kullandığı dosya sistemidir.

- Windows ile uyumludur.
- Büyük dosyaları ve yüksek depolama kapasitelerini destekler.
- Dosya ve klasör izinlerini yönetebilir.
- Journaling (günlükleme) özelliğine sahiptir.
- Dosya sıkıştırma ve şifreleme gibi özellikler sunar.

### ext4 (Fourth Extended Filesystem)

Linux işletim sistemlerinde yaygın olarak kullanılan dosya sistemidir.

- Linux sistemleri için geliştirilmiştir.
- Büyük dosyaları ve diskleri destekler.
- Journaling özelliğine sahiptir.
- Dosya erişiminde inode yapısını kullanır.
- Performans ve kararlılık açısından yaygın olarak tercih edilir.

### APFS (Apple File System)

Apple tarafından geliştirilen ve özellikle SSD depolama aygıtları için optimize edilen dosya sistemidir.

- macOS, iOS ve diğer Apple işletim sistemlerinde kullanılır.
- SSD depolama için optimize edilmiştir.
- Şifreleme desteği sunar.
- Snapshot özelliği sayesinde dosya sisteminin belirli bir andaki durumunu saklayabilir.
- Copy-on-Write (Yazmadan Önce Kopyalama) yaklaşımını kullanır.

### Dosya Sistemlerinin Karşılaştırılması

| Özellik | NTFS | ext4 | APFS |
|---|---|---|---|
| Yaygın kullanım | Windows | Linux | Apple sistemleri |
| Journaling | Var | Var | Klasik journaling yerine Copy-on-Write yaklaşımı |
| Şifreleme | Destekler | Ek araçlarla | Destekler |
| SSD optimizasyonu | Destekler | Destekler | Özellikle optimize edilmiştir |
| Inode | Kullanmaz | Kullanır | Kullanmaz |

Not: Her dosya sisteminin kendine özgü teknik yapıları vardır. Bu nedenle özellikler yalnızca tabloda verilen maddelerle sınırlı değildir.

## 16. Blok Yapısı (Block Structure) Nedir?

Blok yapısı, depolama aygıtlarında verilerin belirli büyüklükteki alanlara ayrılarak saklanması mantığıdır.

İşletim sistemleri verileri doğrudan tek tek bitler halinde yönetmek yerine belirli büyüklükteki bloklar üzerinden yönetir.

### Blok (Block) Nedir?

Blok, dosya sisteminin verileri depolamak ve düzenlemek için kullandığı temel birimlerden biridir.

Örneğin bir dosya sistemi 4 KB blok boyutu kullanıyorsa veriler 4 KB'lık alanlar üzerinden tahsis edilebilir.

Örnek:

Bir dosyanın boyutu 10 KB olsun.

Blok boyutu 4 KB ise:

- 1. blok = 4 KB
- 2. blok = 4 KB
- 3. blok = 2 KB veri + 2 KB kullanılmayan alan

Bu dosya toplamda 3 blok kullanır ve 12 KB alan tahsis edilmiş olur.

### Sektör (Sector) Nedir?

Sektör, disklerin veri depolamak için kullandığı fiziksel veya mantıksal adreslenebilir birimdir.

HDD'lerde geleneksel olarak 512 Byte sektörler kullanılmıştır. Modern disklerde 4096 Byte (4 KB) fiziksel sektörler de yaygındır.

### Blok ve Sektör Arasındaki Fark

- Sektör, depolama aygıtının adreslenebilir veri birimidir.
- Blok, dosya sisteminin veri tahsisinde kullandığı birimdir.

Dosya sistemi blokları bir veya birden fazla sektör içerebilir.

### Cluster (Küme) Nedir?

Cluster, özellikle Windows dosya sistemlerinde kullanılan ve bir veya daha fazla sektörden oluşabilen veri tahsis birimidir.

Örneğin 4 KB boyutunda bir cluster, 4 KB veri alanı tahsis edebilir.

Dosyanın boyutu tahsis biriminden küçük olsa bile dosya için en az bir tahsis birimi ayrılabilir.

## 17. HDD ve SSD Çalışma Prensipleri

HDD ve SSD, bilgisayarlarda verileri kalıcı olarak saklamak için kullanılan iki farklı depolama teknolojisidir.

### HDD (Hard Disk Drive) Nasıl Çalışır?

HDD, verileri manyetik diskler üzerinde saklayan mekanik bir depolama aygıtıdır.

Çalışma prensibi:

1. HDD içerisinde manyetik kaplı dönen diskler bulunur.
2. Diskler belirli bir hızda döner.
3. Okuma/yazma kafası disk yüzeyindeki verileri okur veya yazar.
4. Veriler manyetik alan değişimleriyle saklanır.
5. İşletim sistemi ihtiyaç duyduğu verileri diskten alır.

HDD'nin içerisinde hareketli parçalar bulunması nedeniyle fiziksel darbelere karşı SSD'lerden daha hassastır.

### HDD'nin Avantajları

- Genellikle daha uygun maliyetlidir.
- Yüksek depolama kapasitesi sunar.
- Büyük miktarda veriyi saklamak için kullanılabilir.

### HDD'nin Dezavantajları

- SSD'lere göre daha yavaştır.
- Mekanik parçalar içerir.
- Çalışırken ses ve titreşim oluşturabilir.
- Fiziksel darbelere karşı hassastır.

### SSD (Solid State Drive) Nasıl Çalışır?

SSD, verileri NAND Flash bellek hücrelerinde elektriksel yük seviyeleriyle saklayan bir depolama aygıtıdır.

HDD'den farklı olarak hareketli mekanik parçalar içermez.

Çalışma prensibi:

1. Veriler NAND Flash bellek hücrelerine kaydedilir.
2. SSD kontrolcüsü (Controller), veri okuma ve yazma işlemlerini yönetir.
3. İstenen veriler elektriksel sinyaller aracılığıyla okunur.
4. Veriler gerektiğinde belleğe yazılır veya silinir.
5. İşletim sistemi bu verilere erişir.

SSD kontrolcüsü, verilerin hangi bellek hücrelerinde tutulacağını ve yazma işlemlerinin nasıl dağıtılacağını yönetir.

### SSD'nin Avantajları

- Yüksek veri okuma ve yazma hızı sunar.
- Mekanik parça içermez.
- Daha sessiz çalışır.
- Daha düşük erişim gecikmesine sahiptir.
- Fiziksel darbelere karşı genellikle daha dayanıklıdır.

### SSD'nin Dezavantajları

- Aynı kapasitedeki HDD'lere göre genellikle daha pahalıdır.
- NAND Flash bellek hücrelerinin sınırlı yazma-silme ömrü vardır.
- Veri yönetimi için kontrolcü ve özel algoritmalara ihtiyaç duyar.

### HDD ve SSD Karşılaştırması

| Özellik | HDD | SSD |
|---|---|---|
| Teknoloji | Manyetik depolama | NAND Flash |
| Hareketli parça | Var | Yok |
| Hız | Daha düşük | Daha yüksek |
| Ses | Ses çıkarabilir | Sessiz |
| Darbe dayanıklılığı | Daha hassas | Genellikle daha dayanıklı |
| Erişim süresi | Daha uzun | Daha kısa |
| Maliyet | Genellikle daha düşük | Genellikle daha yüksek |

### HDD ve SSD Arasındaki Temel Fark

HDD, verileri dönen manyetik diskler üzerinde saklarken SSD, verileri elektronik bellek hücrelerinde saklar.

Bu nedenle SSD'ler mekanik hareket gerektirmeden verilere erişebilir ve genellikle HDD'lerden çok daha hızlı çalışır.