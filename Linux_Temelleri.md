# LINUX TEMELLERİ

## 1. Linux Nedir?

Linux, açık kaynak kodlu ve Unix benzeri bir işletim sistemi çekirdeğidir. Linux çekirdeğini kullanan işletim sistemi dağıtımları Ubuntu, Debian, Fedora ve Arch Linux gibi sistemlerdir.

Linux; sunucularda, yazılım geliştirme ortamlarında, ağ sistemlerinde ve gömülü cihazlarda yaygın olarak kullanılmaktadır.

### Linux'un Temel Özellikleri

- Açık kaynak kodludur.
- Çok kullanıcılı çalışma desteği sunar.
- Aynı anda birden fazla işlemi çalıştırabilir.
- Güvenlik ve dosya izinleri mekanizmasına sahiptir.
- Terminal üzerinden yönetilebilir.
- Farklı donanımlarda çalışabilir.

## 2. Linux Dosya Sistemi ve Dizin Yapısı

Linux'ta dosyalar ve klasörler hiyerarşik bir yapıda tutulur. Tüm dosya sistemi kök dizin olarak adlandırılan `/` üzerinden başlar.

Temel dizinler:

| Dizin | Açıklama |
|---|---|
| `/` | Ana kök dizindir. |
| `/home` | Kullanıcıların kişisel dosyalarını içerir. |
| `/root` | Root kullanıcısının kişisel dizinidir. |
| `/etc` | Sistem yapılandırma dosyalarını içerir. |
| `/bin` | Temel sistem komutlarını içerir. |
| `/var` | Günlük kayıtları ve değişken verileri tutar. |
| `/tmp` | Geçici dosyaları içerir. |
| `/usr` | Programları ve kütüphaneleri içerir. |
| `/dev` | Aygıt dosyalarını içerir. |

## 3. Linux Terminal Komutları

Terminal, kullanıcıların işletim sistemine metin tabanlı komutlar göndererek işlem yapmasını sağlayan arayüzdür.

Terminal aracılığıyla dosya oluşturma, silme, taşıma, arama ve sistem yönetimi gibi işlemler gerçekleştirilebilir.

### 3.1. Temel Terminal Komutları

| Komut | Görevi |
|---|---|
| `ls` | Dosya ve klasörleri listeler. |
| `cd` | Dizinler arasında geçiş yapar. |
| `pwd` | Mevcut dizinin konumunu gösterir. |
| `mkdir` | Yeni klasör oluşturur. |
| `rmdir` | Boş klasörü siler. |
| `touch` | Yeni dosya oluşturur. |
| `cp` | Dosya veya klasör kopyalar. |
| `mv` | Dosya taşır veya yeniden adlandırır. |
| `rm` | Dosya veya klasör siler. |
| `cat` | Dosya içeriğini görüntüler. |
| `clear` | Terminal ekranını temizler. |

Örnek kullanımlar:

```bash
ls
```
Bulunulan dizindeki dosyaları listeler.

```bash
cd Belgeler
```
Belgeler klasörüne geçiş yapar.

```bash
mkdir Projeler
```
Projeler adında yeni klasör oluşturur.

```bash
touch notlar.txt
```
notlar.txt adında yeni bir dosya oluşturur.

### 3.2. Dosya Arama Komutu (grep)

`grep`, dosyaların içerisinde belirli kelime veya ifadeleri aramak için kullanılır.

Örnek:

```bash
grep "Linux" notlar.txt
```

Bu komut, notlar.txt dosyasının içerisinde Linux kelimesini arar ve eşleşen satırları gösterir.

### 3.3. Sistem İzleme Komutu (top)

`top`, sistemde çalışan işlemleri ve kaynak kullanımını gerçek zamanlı olarak görüntüler.

```bash
top
```

Bu komut sayesinde:

- CPU kullanım oranı,
- RAM kullanımı,
- Çalışan işlemler,
- İşlemciyi kullanan programlar takip edilebilir.

### 3.4. Diğer Faydalı Komutlar

```bash
whoami
```
Oturum açmış kullanıcının adını gösterir.

```bash
df -h
```
Disk alanı kullanımını gösterir.

```bash
free -h
```
RAM ve bellek kullanımını gösterir.

## 4. Paket Yönetimi (APT / Pacman / DNF)

Linux'ta programları yüklemek, güncellemek ve kaldırmak için paket yöneticileri kullanılır.

Paket yöneticileri, yazılımların kurulmasını ve gerekli bağımlılıkların yönetilmesini sağlar.

Linux dağıtımlarına göre farklı paket yöneticileri kullanılmaktadır.

| Paket yöneticisi | Kullanıldığı dağıtımlar |
|---|---|
| APT | Ubuntu, Debian |
| Pacman | Arch Linux |
| DNF | Fedora |

### 4.1. APT

APT, Debian tabanlı Linux dağıtımlarında kullanılan paket yöneticisidir.

```bash
sudo apt update
```
Paket listelerini günceller.

```bash
sudo apt upgrade
```
Kurulu paketleri günceller.

```bash
sudo apt install firefox
```
Firefox programını yükler.

```bash
sudo apt remove firefox
```
Firefox programını kaldırır.

### 4.2. Pacman

Pacman, Arch Linux ve Arch tabanlı dağıtımlarda kullanılan paket yöneticisidir.

```bash
sudo pacman -Syu
```
Sistemi ve paketleri günceller.

```bash
sudo pacman -S firefox
```
Firefox programını yükler.

```bash
sudo pacman -R firefox
```
Firefox programını kaldırır.

### 4.3. DNF

DNF, Fedora ve bazı RPM tabanlı Linux dağıtımlarında kullanılan paket yöneticisidir.

```bash
sudo dnf upgrade
```
Paketleri günceller.

```bash
sudo dnf install firefox
```
Firefox programını yükler.

```bash
sudo dnf remove firefox
```
Firefox programını kaldırır.

### 4.4. Sudo Nedir?

`sudo`, bir komutun yönetici yetkileriyle çalıştırılmasını sağlar. Sistem genelinde değişiklik yapmak ve program yüklemek gibi işlemlerde kullanılır.

## 5. Linux Dosya İzinleri

Linux'ta dosyalara kimlerin erişebileceği, dosyaları okuyabileceği, değiştirebileceği veya çalıştırabileceği izinlerle belirlenir.

Üç temel dosya izni vardır:

| İzin | Açıklama | Sayısal Değer |
|---|---|---|
| Read (r) | Okuma izni | 4 |
| Write (w) | Yazma izni | 2 |
| Execute (x) | Çalıştırma izni | 1 |

### 5.1. Kullanıcı Grupları

Linux'ta dosya izinleri üç farklı kullanıcı grubu için belirlenir:

- **User (u):** Dosyanın sahibi olan kullanıcı.
- **Group (g):** Dosyanın ait olduğu grup.
- **Others (o):** Diğer tüm kullanıcılar.

### 5.2. chmod Komutu

`chmod`, dosya ve klasörlerin izinlerini değiştirmek için kullanılır.

Örnek:

```bash
chmod 755 dosya.sh
```

Bu komutun anlamı:

- Dosya sahibi: Okuma, yazma ve çalıştırma.
- Grup: Okuma ve çalıştırma.
- Diğer kullanıcılar: Okuma ve çalıştırma.

Sayısal izinlerin hesaplanması:

| Sayı | İzin |
|---|---|
| 7 | Okuma + Yazma + Çalıştırma |
| 6 | Okuma + Yazma |
| 5 | Okuma + Çalıştırma |
| 4 | Sadece Okuma |
| 3 | Yazma + Çalıştırma |
| 2 | Sadece Yazma |
| 1 | Sadece Çalıştırma |
| 0 | Hiçbir izin yok |

Örneğin 755 izninde:

- İlk 7 dosya sahibini,
- İkinci 5 grubu,
- Üçüncü 5 diğer kullanıcıları ifade eder.

### 5.3. Dosya İzinlerini Görüntüleme

```bash
ls -l
```

Bu komut dosyaların izinlerini, sahiplerini ve dosya boyutlarını görüntüler.

Örnek:

```text
-rwxr-xr--
```

Bu ifade dosya sahibinin tüm izinlere sahip olduğunu, grubun okuma ve çalıştırma, diğer kullanıcıların ise yalnızca okuma iznine sahip olduğunu gösterir.

## 6. Linux Servis Yönetimi (systemctl)

Linux'ta servisler, arka planda çalışan ve işletim sisteminin belirli görevlerini yerine getiren programlardır.

Örneğin:

- Ağ bağlantılarını yönetmek.
- SSH bağlantılarını sağlamak.
- Web sunucularını çalıştırmak.
- Sistem günlüklerini kaydetmek.

Systemd kullanan Linux dağıtımlarında servisleri yönetmek için `systemctl` komutu kullanılır.

### 6.1. Temel systemctl Komutları

**Servisin durumunu görüntüleme:**

```bash
systemctl status ssh
```
SSH servisinin çalışıp çalışmadığını gösterir.

**Servisi başlatma:**

```bash
sudo systemctl start ssh
```
SSH servisini başlatır.

**Servisi durdurma:**

```bash
sudo systemctl stop ssh
```
SSH servisini durdurur.

**Servisi yeniden başlatma:**

```bash
sudo systemctl restart ssh
```
SSH servisini yeniden başlatır.

**Sistem açılışında otomatik başlatma:**

```bash
sudo systemctl enable ssh
```
SSH servisinin sistem açıldığında otomatik başlamasını sağlar.

**Otomatik başlamayı devre dışı bırakma:**

```bash
sudo systemctl disable ssh
```
Servisin sistem açılışında otomatik başlamasını engeller.

## 7. Linux'ta Kullanıcı ve Yönetici Mantığı

Linux çok kullanıcılı bir işletim sistemidir. Her kullanıcının kendisine ait erişim yetkileri ve izinleri bulunmaktadır.

İki temel kullanıcı türü vardır:

**Normal Kullanıcı:** Günlük işlemleri gerçekleştirir ve sınırlı yetkilere sahiptir.

**Root Kullanıcısı:** Sistemin tamamı üzerinde yönetici yetkilerine sahiptir. Dosyaları değiştirebilir, program yükleyebilir ve sistem ayarlarını düzenleyebilir.

Root yetkileri dikkatli kullanılmalıdır. Yanlış komutlar sistem dosyalarına zarar verebilir.

## 8. Linux'un Yazılım Geliştirmedeki Önemi

Linux, yazılım geliştirme alanında yaygın olarak kullanılan işletim sistemlerinden biridir.

Başlıca kullanım alanları:

- Web sunucularının yönetimi.
- Python, C, C++ ve Java geliştirme ortamları.
- Git ve GitHub gibi sürüm kontrol sistemleri.
- Docker ve konteyner teknolojileri.
- Siber güvenlik ve ağ yönetimi.
- Bulut sistemleri ve sunucu yönetimi.

Linux terminali sayesinde geliştiriciler projelerini derleyebilir, çalıştırabilir, dosyalarını yönetebilir ve uzak sunuculara bağlanabilir.

## 9. Linux Öğrenirken İncelenmesi Gereken Ek Konular

Linux temellerini daha kapsamlı öğrenmek için aşağıdaki konular da önemlidir:

1. **Bash Scripting:** Terminal komutlarıyla otomatik işlemler oluşturma.
2. **SSH:** Uzak bilgisayarlara güvenli bağlantı kurma.
3. **Process Management:** Çalışan işlemleri yönetme.
4. **Environment Variables:** Ortam değişkenlerinin çalışma mantığı.
5. **Symbolic Links:** Dosya ve klasörlere sembolik bağlantılar oluşturma.
6. **Cron Jobs:** Belirli zamanlarda otomatik komut çalıştırma.

## 10. Genel Değerlendirme

Linux, açık kaynaklı yapısı, güçlü terminal araçları ve güvenlik mekanizmaları sayesinde yazılım geliştirme dünyasında önemli bir yere sahiptir.

Linux öğrenirken terminal komutlarını, paket yönetimini, dosya izinlerini ve servis yönetimini anlamak temel bir başlangıç oluşturur. Bu konuların uygulamalı olarak öğrenilmesi, işletim sistemlerinin çalışma mantığını kavramaya ve yazılım geliştirme becerilerini ilerletmeye yardımcı olur.