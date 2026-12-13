# Database Helper

**Kod yazmadan veri temizleme, analiz ve raporlama — Windows masaüstü programı.**
Excel, CSV ve veritabanı tablolarınızı yükleyin; temizleyin, analiz edin, grafiğe ve rapora dönüştürün.
Verileriniz bilgisayarınızdan çıkmaz.

[English below](#english)

## ⬇️ İndir

**[Son sürümü indirin (Releases)](https://github.com/gokman3/DatabaseHelper/releases/latest)** →
`DatabaseHelper-<sürüm>-Kurulum.exe` dosyasını indirip çalıştırın.

- Windows 10 / 11, 64 bit. Python ya da başka bir program kurmanız gerekmez.
- Yönetici izni istemez; program kendi kullanıcı klasörünüze kurulur.
- Program ücretsizdir. İleride yeni sürümlerde bazı özellikler ücretli olabilir.

### "Windows kişisel bilgisayarınızı korudu" uyarısı

Program henüz bir kod imzalama sertifikasıyla imzalanmadığı için Windows kurulum dosyasını ilk açtığınızda bir uyarı
gösterebilir. Bu uyarı programın zararlı olduğu anlamına gelmez; Windows'un yeni ve henüz yaygınlaşmamış programlar
için gösterdiği bir uyarıdır. İndirdiğiniz dosyanın bu sayfadan geldiğinden emin olun.

| 1. **Ek bilgi**'ye tıklayın | 2. **Yine de çalıştır**'a tıklayın |
|---|---|
| ![SmartScreen uyarısı](ekran/smartscreen-1.png) | ![Yine de çalıştır](ekran/smartscreen-2.png) |

## ✨ Neler yapabilirsiniz?

- **Veri yükleme:** CSV (ayıraç ve Türkçe karakter kodlaması otomatik), Excel (sayfa seçimiyle), SQLite, Parquet;
  SQL Server, PostgreSQL ve MySQL sunucularına salt okunur bağlantı; e-Fatura / e-Arşiv XML ve banka ekstreleri.
- **Temizleme ve dönüştürme:** eksik ve yinelenen değerler, tip dönüştürme, "İstanbul / istanbul" gibi yazım
  farklarını birleştirme, hesaplanan sütunlar, gruplama ve pivot, tablo birleştirme (DÜŞEYARA). Her işlem önce
  önizlenir, her adım geri alınabilir.
- **Keşif ve analiz:** otomatik veri özeti ve kalite karnesi, etkileşimli grafikler ve pano, zaman ve metin
  analizi, istatistik testleri, etki analizi ("bu ay neden düştü?"), makine öğrenmesi, iki tablo arasında mutabakat.
- **Uzman Modu:** veri modeli ve tablo ilişkileri, ölçüler ve zaman karşılaştırmaları, regresyon, gelişmiş ANOVA,
  ölçek analizi, takvim tablosu.
- **Raporlama:** biçimli Excel, PDF analiz raporu, kendi Excel şablonunuza yazma, tek dosyalık HTML pano, panoyu
  yerel ağda şifreli paylaşma, zamanlanmış raporlar ve e-postayla gönderme.
- **Yapay zeka asistanı (isteğe bağlı):** kendi anahtarınızla Google Gemini, Anthropic Claude ya da OpenAI; ya da
  bilgisayarınızda çalışan yerel model (Ollama). Siz açmadıkça kapalıdır.
- **Türkçe ve İngilizce arayüz.**

## 📸 Ekran görüntüleri

| | |
|---|---|
| ![Hoş geldiniz penceresi](ekran/01-karsilama.png) **İlk açılış:** dil seçimi ve örnek veriyle başlama | ![Veri tablosu](ekran/02-veri.png) **Veri:** yükleme, özet kartları ve düzenlenebilir tablo |
| ![Veri temizleme](ekran/03-temizlik.png) **Veri Temizleme:** kalite özeti ve eksik değer raporu | ![Pano](ekran/04-pano.png) **Pano:** grafikler tek sayfada, HTML olarak paylaşma |
| ![Etki analizi](ekran/05-etki.png) **Etki Analizi:** sonucu en çok etkileyen sütunlar | ![Regresyon](ekran/06-regresyon.png) **Uzman Modu:** regresyon ve varsayım kontrolleri |

## 🔒 Gizlilik

Verileriniz bu bilgisayarda işlenir; program kullanım istatistiği ya da veri toplamaz. Ayrıntılar:
[GIZLILIK.md](GIZLILIK.md).

## 🐞 Hata bildirimi ve öneriler

**[Yeni bildirim açın](https://github.com/gokman3/DatabaseHelper/issues/new/choose)**. Programdaki
**ℹ️ Hakkında → Hata bildir** düğmesi de buraya getirir. Lütfen kişisel ya da gizli veri paylaşmayın.

## 📄 Lisans

Database Helper kapalı kaynaklı, ücretsiz bir programdır; kullanım koşulları: [LISANS.md](LISANS.md). Programın
kullandığı açık kaynak bileşenlerin lisansları programın içinde (**ℹ️ Hakkında → Açık kaynak lisansları**) yer alır.

---

## English

**Data cleaning, analysis and reporting without code — a Windows desktop app.**
Load your Excel, CSV and database tables; clean, analyse, chart and report on them. Your data never leaves your
computer.

### ⬇️ Download

**[Download the latest release](https://github.com/gokman3/DatabaseHelper/releases/latest)** → download and run
`DatabaseHelper-<version>-Kurulum.exe`.

- Windows 10 / 11, 64-bit. No Python or other software needed.
- No administrator rights required; installs into your own user folder.
- The program is free. Some features may become paid in future versions.

**"Windows protected your PC":** the program is not yet signed with a code-signing certificate, so Windows may show
a blue warning on first launch. Click **More info → Run anyway**. This does not mean the program is harmful; Windows
shows it for new programs that are not yet widely used. Make sure the file you downloaded comes from this page. See the two
screenshots in the Turkish section above.

### ✨ Features

Loading CSV / Excel / SQLite / Parquet, read-only database connections and Turkish e-Invoice / bank statement
files; cleaning and transforming with preview and undo; automatic data summary, interactive charts and dashboard,
time and text analysis, statistical tests, impact analysis, machine learning and reconciliation; Expert Mode
(data model, measures, regression, ANOVA, scale analysis, calendar table); formatted Excel, PDF and HTML reports,
templated Excel, scheduled reports by e-mail; an optional AI assistant (your own Gemini, Claude or OpenAI key, or a
local Ollama model). Turkish and English interface. Screenshots: [see above](#-ekran-görüntüleri).

### 🔒 Privacy · 🐞 Feedback · 📄 License

Your data is processed on this computer; the program collects no usage statistics or data
([GIZLILIK.md](GIZLILIK.md)). Report bugs and ideas via
[a new issue](https://github.com/gokman3/DatabaseHelper/issues/new/choose) — please do not share personal or
confidential data. Database Helper is free, closed-source software; terms of use: [LISANS.md](LISANS.md).
