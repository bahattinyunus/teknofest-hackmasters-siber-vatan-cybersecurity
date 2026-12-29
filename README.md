# 🛡️ Teknofest HackMasters: İleri Seviye Siber Güvenlik ve Ofansif Sızma Testi Platformu

![HackMasters Banner](https://img.shields.io/badge/Status-Active%20Development-success?style=for-the-badge&logo=shield&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Security](https://img.shields.io/badge/Security-Red%20Team%20Operations-red?style=for-the-badge&logo=kalilinux&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge&logo=open-source-initiative&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Cross--Platform-lightgrey?style=for-the-badge&logo=linux&logoColor=black)

## 🌟 Detaylı Proje Vizyonu ve Felsefesi

**Teknofest HackMasters**, sıradan bir siber güvenlik aracı deposu olmanın çok ötesindedir; Türkiye'nin dijital sınırlarını koruyacak, ulusal siber savunma doktrinine hakim ve teknik açıdan üstün yeteneklere sahip **"Siber Vatan"** muhafızlarını yetiştirmek amacıyla titizlikle tasarlanmış kapsamlı bir eğitim, simülasyon ve operasyon platformudur. Bu proje, siber uzayın bir savaş alanı haline geldiği günümüz dünyasında, yerli ve milli siber güvenlik kabiliyetlerimizi en üst seviyeye çıkarmayı hedeflerken, aynı zamanda katılımcılarına ofansif (Red Team) ve defansif (Blue Team) güvenlik metodolojilerini pratik uygulamalarla öğretmeyi amaçlayan bir akademi niteliği taşımaktadır. Depo içerisinde yer alan her bir kod satırı, her bir dokümantasyon parçası ve geliştirilen her bir modül, Türkiye'nin teknolojik bağımsızlık mücadelesine ve Milli Teknoloji Hamlesi vizyonuna doğrudan hizmet edecek şekilde kurgulanmıştır.

Amacımız, sadece teknik araçlar (exploit scriptleri, tarayıcılar, analizörler) sağlamak veya popüler güvenlik açıklarını göstermek değildir; asıl gayemiz, etik hackerlık felsefesini içselleştirmiş, analitik düşünme yeteneği gelişmiş, kriz anlarında soğukkanlılıkla karar verebilen ve karmaşık siber tehditleri proaktif bir yaklaşımla bertaraf edebilen nitelikli insan kaynağını ekosisteme kazandırmaktır. HackMasters, katılımcılarını birer "script kiddie" olmaktan kurtarıp, ağ protokollerinin derinliklerine inebilen, işletim sistemi mimarisine hakim ve zafiyetlerin kök nedenlerini analiz edebilen gerçek birer siber güvenlik uzmanına dönüştürmeyi vaat etmektedir.

## 🚀 Kapsamlı Teknik Özellikler ve Modüller

Bu platform, modüler bir mimari üzerine inşa edilmiş olup, her biri belirli bir siber güvenlik disiplinine odaklanan özelleştirilmiş araçlar ve dökümanlar bütünüdür. Aşağıda projenin mevcut ve planlanan temel bileşenlerinin detaylı teknik açıklamaları yer almaktadır:

*   **🔍 Gelişmiş Akıllı Port ve Servis Tarayıcı (`src/scanner.py`):**
    Bu modül, sadece açık portları listelemekle kalmaz, aynı zamanda hedef sistem üzerinde çalışan servislerin versiyonlarını (Banner Grabbing), işletim sistemi parmak izlerini (OS Fingerprinting) ve potansiyel yapılandırma hatalarını tespit etmek için gelişmiş TCP/IP soket programlama tekniklerini kullanır. Standart `nmap` taramalarına alternatif olarak geliştirilen bu araç, özellikle Python'un `socket` ve `scapy` kütüphanelerinin gücünü kullanarak, güvenlik duvarlarını (Firewall) ve saldırı tespit sistemlerini (IDS/IPS) atlatma (Evasion) tekniklerini simüle etmek amacıyla özelleştirilebilir paket manipülasyonu yetenekleriyle donatılacaktır.
    
*   **📚 Derinlemesine Metodoloji Dokümantasyonu (`docs/methodology.md`):**
    Siber güvenlikte başarının anahtarı, disiplinli ve standartlara uygun bir çalışma metodolojisidir. Bu dokümantasyon seti, PTES (Penetration Testing Execution Standard) ve OWASP (Open Web Application Security Project) standartlarını temel alarak, bir sızma testinin tüm yaşam döngüsünü en ince ayrıntısına kadar ele alır. Keşif (Reconnaissance) aşamasındaki pasif bilgi toplama tekniklerinden (OSINT), aktif tarama stratejilerine; Zafiyet Analizi (Vulnerability Assessment) süreçlerinden, İstismar (Exploitation) ve Yetki Yükseltme (Privilege Escalation) adımlarına; son olarak da izleri temizleme ve profesyonel raporlama süreçlerine kadar her adım, gerçek dünya senaryoları ve vaka analizleriyle zenginleştirilerek sunulmaktadır.
    
*   **🛡️ Otomatize Zafiyet Analiz ve Sömürü Modülleri (Geliştirme Aşamasında):**
    Projenin ilerleyen fazlarında, yaygın web uygulama zafiyetlerini (SQL Injection, Cross-Site Scripting - XSS, Cross-Site Request Forgery - CSRF, Remote Code Execution - RCE) ve ağ tabanlı güvenlik açıklarını (SMB Ghost, EternalBlue vb.) otomatik olarak tespit edip raporlayabilen, hatta kontrollü ortamlarda bu zafiyetleri doğrulama (Proof of Concept - PoC) yeteneğine sahip modüller entegre edilecektir. Bu modüller, Fuzzing teknikleri ve statik/dinamik kod analizi (SAST/DAST) yöntemlerini harmanlayarak yüksek doğruluk oranına sahip sonuçlar üretmeyi hedefler.
    
*   **📊 Profesyonel Raporlama ve Tehdit İstihbaratı Şablonları:**
    Bir siber güvenlik uzmanının en önemli yetkinliklerinden biri, teknik bulguları hem teknik ekiplere hem de üst yönetime anlaşılır bir dille aktarabilmesidir. HackMasters platformu, CVSS (Common Vulnerability Scoring System) skorlama sistemine tam uyumlu, risk seviyelerini renk kodlarıyla görselleştiren, yönetici özetleri ve teknik detay ekleri içeren endüstri standardında rapor şablonları sunar.

## 🛠️ Detaylı Kurulum ve Yapılandırma Rehberi

Projeyi yerel geliştirme ortamınızda (Local Environment) sorunsuz bir şekilde çalıştırmak ve geliştirmeye başlamak için aşağıdaki adımları sırasıyla ve dikkatlice uygulamanız gerekmektedir. Proje, platform bağımsız (Cross-Platform) olarak tasarlanmış olup Windows, Linux ve macOS işletim sistemlerinde çalışabilir:

1.  **Deponun Klonlanması:**
    Öncelikle, kaynak kodları yerel diskinize indirmek için Git versiyon kontrol sistemini kullanmalısınız. Terminal veya Komut İstemi'nizi açın ve aşağıdaki komutu girin:
    ```bash
    git clone https://github.com/bahattinyunus/teknofest_hackmasters.git
    ```

2.  **Proje Dizinine Geçiş:**
    İndirme işlemi tamamlandıktan sonra, proje kök dizinine geçiş yapın:
    ```bash
    cd teknofest_hackmasters
    ```

3.  **Sanal Ortamın (Virtual Environment) Hazırlanması:**
    Bağımlılıkların sistem genelindeki Python paketleriyle çakışmasını önlemek için izole bir sanal ortam oluşturulması şiddetle tavsiye edilir (Best Practice):
    ```bash
    python -m venv venv
    ```
    
    Oluşturulan sanal ortamı aktif hale getirmek için işletim sisteminize uygun komutu kullanın:
    *   **Windows için:**
        ```powershell
        .\venv\Scripts\activate
        ```
    *   **Linux ve macOS için:**
        ```bash
        source venv/bin/activate
        ```

4.  **Bağımlılıkların Yüklenmesi:**
    Projenin çalışması için gerekli olan üçüncü parti kütüphaneleri (ileride requirements.txt dosyasına eklenecektir) pip paket yöneticisi aracılığıyla yükleyin:
    ```bash
    # (Mevcut sürümde harici bağımlılık bulunmamaktadır, ileride eklenecektir)
    # pip install -r requirements.txt
    ```

## 💻 Kapsamlı Kullanım Senaryoları ve Örnekler

### Temel Port Tarama Operasyonu
Geliştirdiğimiz `scanner.py` aracı, komut satırı argümanlarını (Command Line Arguments) dinamik olarak işleyerek esnek bir kullanım sunar. Aracı çalıştırmak için aşağıdaki yapıyı kullanabilirsiniz:

```bash
python src/scanner.py <hedef_ip_veya_domain> [opsiyonel_parametreler]
```

**Senaryo 1: Standart Tarama**
Bir hedef sistemin en yaygın kullanılan portlarını (FTP, SSH, HTTP, HTTPS vb.) hızlıca taramak için:
```bash
python src/scanner.py 192.168.1.10 --ports 21 22 80 443 3389
```
Bu komut, belirtilen IP adresindeki kritik servis portlarının durumunu kontrol eder ve sonuçları ekrana basar.

**Senaryo 2: Genişletilmiş Ağ Analizi (Gelecek Özellik)**
(Geliştirme aşamasında) Belirli bir IP aralığını (CIDR notasyonu ile) taramak ve sonuçları bir JSON dosyasına kaydetmek için planlanan kullanım:
```bash
python src/scanner.py 192.168.1.0/24 --output results.json --thread 10
```

## 🗺️ Proje Yol Haritası (Roadmap) ve Gelecek Vizyonu

HackMasters projesi, sürekli yaşayan ve gelişen bir organizma gibi tasarlanmıştır. Önümüzdeki dönemde hayata geçirilmesi planlanan kritik kilometre taşları şunlardır:

- [x] **Faz 1: Temel Altyapı:** Proje iskeletinin oluşturulması, temel tarama araçlarının kodlanması ve metodoloji dokümantasyonunun hazırlanması (Tamamlandı).
- [ ] **Faz 2: Web Güvenliği Modülü:** SQL Injection, XSS ve LFI/RFI gibi yaygın web zafiyetlerini tespit eden özelleştirilmiş 'crawler' ve analiz motorlarının geliştirilmesi.
- [ ] **Faz 3: Raporlama ve Otomasyon:** Tarama sonuçlarını analiz edip otomatik olarak PDF ve HTML formatında profesyonel raporlar üreten modülün entegrasyonu.
- [ ] **Faz 4: Grafik Arayüz (GUI):** Komut satırı kullanımına aşina olmayan kullanıcılar için PyQt veya Electron tabanlı modern bir kullanıcı arayüzünün tasarlanması.
- [ ] **Faz 5: Yapay Zeka Desteği:** Makine öğrenmesi algoritmaları kullanarak ağ trafiğindeki anomalileri tespit eden ve potansiyel saldırıları proaktif olarak engelleyen AI modülünün Ar-Ge çalışmaları.

## 🧑‍💻 Geliştirici ve Mimar Hakkında

Bu proje, teknolojiye gönül vermiş, ulusal siber güvenlik kapasitemizin artırılması gerektiğine inanan ve bu uğurda akademik ve teknik birikimini seferber eden bir vizyoner tarafından geliştirilmektedir.

**Bahattin Yunus Çetin**
*   **Profesyonel Unvan:** IT Architect & Cybersecurity Researcher
*   **Akademik Durumu:** Trabzon Of Teknoloji Fakültesi'nde, mühendislik disiplini ile yoğrulmuş bir üniversite öğrencisi.
*   **Uzmanlık Alanları:** Ağ Güvenliği, Web Uygulama Güvenliği, Bulut Mimarileri (Cloud Architecture), DevSecOps ve Sistem Programlama.
*   **GitHub Profili:** [bahattinyunus](https://github.com/bahattinyunus) - Açık kaynak dünyasına katkılarını ve diğer projelerini buradan inceleyebilirsiniz.
*   **LinkedIn Profili:** [bahattinyunus](https://www.linkedin.com/in/bahattinyunus/) - Profesyonel ağ ve kariyer geçmişi için bağlantı kurabilirsiniz.

> "Siber alemde güvenlik bir varış noktası değil, sürekli devam eden bir yolculuktur. En büyük güvenlik açığı ihmalkar bir insan, en güçlü savunma ise bilinçli ve eğitimli bir zihindir."

## 🤝 Katkıda Bulunma ve Topluluk Kuralları

Açık kaynak felsefesine yürekten inanıyoruz ve projeye yapacağınız her türlü katkı bizim için paha biçilemez değerdedir. İster bir yazım hatasını düzeltin, ister yeni bir exploit modülü ekleyin; katkılarınız Siber Vatan'ın inşasında bir tuğla olacaktır. Lütfen değişiklik yapmadan önce projenin kod standartlarını ve etik kurallarını içeren `CONTRIBUTING.md` dosyasını dikkatlice inceleyiniz. Pull Request (PR) süreçlerinde kod kalitesi, dokümantasyon ve testler titizlikle incelenmektedir.

## 📜 Lisans ve Yasal Uyarı

Bu proje, yazılımın özgürce kullanılmasına, değiştirilmesine ve dağıtılmasına olanak tanıyan **MIT Lisansı** (LICENSE dosyasında detayları mevcuttur) ile lisanslanmıştır.

**⚠️ Yasal Uyarı:** Bu depoda yer alan tüm araçlar, scriptler ve bilgiler, **sadece eğitim, araştırma ve izinli sızma testleri (Authorized Penetration Testing)** amaçlıdır. Bu araçların, izniniz olmayan sistemlere karşı kullanılması (siber saldırı), Türk Ceza Kanunu ve uluslararası yasalar kapsamında suç teşkil etmektedir. Geliştirici, araçların kötü niyetli kullanımından doğabilecek hiçbir hukuki ve cezai sorumluluğu kabul etmez. Etik değerlere bağlı kalın ve yeteneklerinizi iyilik için kullanın.

---
<div align="center">
  <sub>🇹🇷 Milli Teknoloji Hamlesi ve Siber Vatan'ın isimsiz kahramanlarına ❤️ ve ☕ ile geliştirildi. 🇹🇷</sub>
</div>
