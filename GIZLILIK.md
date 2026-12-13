# Gizlilik Notu / Privacy Notice

Son güncelleme / Last updated: 2026-12-13

## Türkçe

**Kısaca:** Database Helper verilerinizi bilgisayarınızda işler. Program kullanım istatistiği, reklam ya da izleme
verisi toplamaz ve geliştiriciye hiçbir veri göndermez. Geliştirici olarak kişisel verilerinizi işlemiyoruz.

**Program internete yalnızca şu durumlarda, sizin isteğinizle bağlanır:**

| Durum | Ne gönderilir | Nereye |
|---|---|---|
| **Güncellemeleri denetle** düğmesine bastığınızda | Yalnızca son sürüm bilgisi istenir; veriniz gönderilmez | GitHub (bu depo) |
| Güncellemeyi indirip kurmayı seçtiğinizde | Kurulum dosyası indirilir; imzası doğrulanmadan kurulmaz | GitHub (bu depo) |
| Yapay zeka asistanını açıp kendi anahtarınızı girdiğinizde | Sorunuz ve tablonun özeti (sütun adları, istatistikler, örnek satırlar). TC kimlik, IBAN, kart, telefon, e-posta gibi kişisel veriler gönderilmeden önce maskelenir; gönderilecek metni önceden görebilirsiniz | Seçtiğiniz sağlayıcı (Google, Anthropic ya da OpenAI) — o sağlayıcının kendi gizlilik koşulları geçerlidir |
| Yerel yapay zeka (Ollama) | Hiçbir şey internete gitmez | Kendi bilgisayarınız |
| Bir veritabanı sunucusuna bağlandığınızda | Yazdığınız sorgu | Sizin belirttiğiniz sunucu |
| Raporu e-postayla gönderdiğinizde | Rapor ve seçtiğiniz ekler | Sizin SMTP sunucunuz ve alıcılarınız |
| Panoyu yerel ağda paylaştığınızda | Panonun o anki hâli | Yalnızca aynı yerel ağdaki, şifreyi bilen kişiler (internete açılmaz) |

**Bilgisayarınızda saklananlar:** ayarlar (dil, Uzman Modu), kaydettiğiniz projeler, otomatik kayıt, veritabanı
önbelleği ve program günlüğü `%LOCALAPPDATA%\DatabaseHelper` ve Belgeler klasörünüzde durur. Veritabanı ve SMTP
parolaları düz metin olarak saklanmaz (SMTP parolası Windows'un şifreleme hizmetiyle korunur). Program günlüğüne
verinizin içeriği yazılmaz. Programı kaldırıp bu klasörleri silerek her şeyi temizleyebilirsiniz.

**Hata bildirimleri:** GitHub'da açtığınız bildirimler herkese açıktır. Lütfen kişisel ya da gizli veri, parola
veya anahtar paylaşmayın.

**İletişim:** [GitHub Issues](https://github.com/gokman3/DatabaseHelper/issues).

## English

**In short:** Database Helper processes your data on your computer. The program collects no usage statistics,
advertising or tracking data and sends nothing to the developer. As the developer, we do not process your personal
data.

**The program connects to the internet only in these cases, at your request:**

| Case | What is sent | Where |
|---|---|---|
| When you press **Check for updates** | Only the latest version information is requested; your data is not sent | GitHub (this repository) |
| When you choose to download and install an update | The installer is downloaded; it is not installed unless its signature is verified | GitHub (this repository) |
| When you turn on the AI assistant with your own key | Your question and a summary of the table (column names, statistics, sample rows). Personal data such as Turkish ID numbers, IBANs, cards, phone numbers and e-mail addresses are masked before sending; you can preview the text first | The provider you choose (Google, Anthropic or OpenAI) — that provider's own privacy terms apply |
| Local AI (Ollama) | Nothing goes to the internet | Your own computer |
| When you connect to a database server | The query you write | The server you specify |
| When you send a report by e-mail | The report and the attachments you choose | Your SMTP server and your recipients |
| When you share the dashboard on the local network | The current state of the dashboard | Only people on the same local network who know the password (not exposed to the internet) |

**Stored on your computer:** settings (language, Expert Mode), projects you save, autosave, database cache and the
program log are kept in `%LOCALAPPDATA%\DatabaseHelper` and your Documents folder. Database and SMTP passwords are not
stored in plain text (the SMTP password is protected with Windows encryption). The program log does not contain the
contents of your data. Uninstall the program and delete these folders to remove everything.

**Bug reports:** issues you open on GitHub are public. Please do not share personal or confidential data, passwords
or keys.

**Contact:** [GitHub Issues](https://github.com/gokman3/DatabaseHelper/issues).
