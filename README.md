### Merhaba, ben Ahmet 👋

İstanbul'da last mile teslimat operasyonunda çalışıyorum: e-ticaret ve perakende markalarının siparişleri, kurye koordinasyonu, SLA takibi ve raporlama. Python'u kendi kendime öğrendim; operasyonda her gün tekrar eden işleri kodla otomatikleştiriyorum. Şu an veri analitiği ve yapay zekâ entegrasyonu tarafına yöneliyorum.

---

#### 🎭 [maskeli](https://github.com/ahmettalha69/maskeli)

Çalışanlar müşteri bilgisi olan Excel'leri rapor yaptırmak için ChatGPT'ye gönderiyor; KVKK açısından bu bir risk. maskeli, Türkçe belgelerdeki isim, TC, telefon, IBAN gibi kişisel verileri dosyanın biçimini bozmadan `[KISI_1]` gibi yer tutucularla değiştiriyor, yapay zekânın cevabına da gerçek değerleri geri koyuyor. Her şey bilgisayarda, internetsiz çalışıyor.

- Excel, Word, PowerPoint, PDF ve CSV; formüller, biçimler ve tablolar yerinde kalıyor
- TC, VKN, IBAN ve kart numaraları kontrol hanesiyle doğrulanıyor; "Deniz kenarı" ya da "Gül Kurusu Çay" maskelenmiyor
- Terminal bilmeyenler için sürükle-bırak masaüstü paneli (Maskeli.exe), geliştiriciler için Python API ve komut satırı
- Kaynakta tek bir ağ kütüphanesi yok; bunu her sürümde testler doğruluyor (85 test, Windows ve Linux)
- Çekirdekte sıfır bağımlılık, PyPI'de yayında: `pip install maskeli`

[Repo](https://github.com/ahmettalha69/maskeli) · [PyPI](https://pypi.org/project/maskeli/)

#### 🛵 [Motor çıkar mı?](https://ahmettalha69.github.io/motor-cikar-mi/)

Kar ve fırtına günlerinde valilikler motokuryelerin trafiğe çıkışını yasaklıyor; duyurular 81 ayrı sitede dağınık. Bu açık kaynak sistem hepsini 15 dakikada bir tarıyor ve hangi ilde yasak ya da kar tatili olduğunu tek sayfada gösteriyor. Operasyon ekibi kullanıyor.

- Türkçe resmi duyurulardan başlangıç ve bitişi çıkaran kural tabanlı ayrıştırıcı ("07.12.2026 Pazartesi 00.00 ile 08.12.2026 Salı 08.00 saatleri arasında", "ikinci bir açıklamaya kadar")
- Valilik siteleri + haber kaynakları; resmi ve teyitsiz bilgi ayrı gösteriliyor
- Sunucusuz: GitHub Actions + GitHub Pages, maliyeti 0 TL
- Gerçek duyurulardan yazılmış 50+ test

[Repo](https://github.com/ahmettalha69/motor-cikar-mi) · [Canlı sayfa](https://ahmettalha69.github.io/motor-cikar-mi/)

#### 🎣 [Rastgele İstanbul](https://ahmettalha69.github.io/rastgele-istanbul/)

İstanbul'da olta atanların sabah bülteni. Sayfayı açan tek bir cevap görüyor: "Rastgele!", "Rüzgârı arkana al." ya da "Bugün evde otur."

- Rüzgâr balıkçıların bildiği adlarla (Poyraz, Lodos, Karayel…); 24 saatlik ve 7 günlük görünüm
- Yedi bilinen mera için rüzgârın kıyıya yüzünden mi, sırtından mı vurduğu
- 14 balık için bol olduğu aylar, takım ve yem; yasal boy ve yasaklar Resmî Gazete'deki tebliğden
- Denizcilerin eski fırtına takvimi ve tahminle karşılaştırması
- Tamamen tarayıcıda çalışıyor: Open-Meteo'nun açık verisi, sunucu yok, maliyeti 0 TL

[Repo](https://github.com/ahmettalha69/rastgele-istanbul) · [Canlı sayfa](https://ahmettalha69.github.io/rastgele-istanbul/)

#### 🧰 Operasyon için yaptıklarım

İş için yazdığım araçlar; kodları paylaşılmıyor:

- **Raporlama programı** (Python, pandas, openpyxl, SQLite): haftalık operasyon raporunu ~40 dakikadan ~3 dakikaya indirdi
- **Canlı SLA takibi** (Playwright): gecikme riski olan siparişler için anlık uyarı
- **Sipariş giriş botu**: Excel'deki siparişleri web paneline tek tek giriyor
- **Teslimat doğrulama** (Tesseract OCR): teslim fotoğraflarından bilgiyi otomatik okuyor
- **Kurye takip uygulaması** (React, Supabase): firmalardan paket toplayan kuryeler için mobil web uygulaması

#### 🎮 Oyunlar

- **Paket Yetiştir**: İstanbul sokaklarında geçen 3B mobil kurye oyunu (Godot 4, Android). Şehir, trafik ve müzik kodla üretiliyor; üç mini oyun var. Yakında Google Play'de.
- **Ashen Katana**: Godot ile geliştirdiğim aksiyon-Metroidvania, erken aşamada.

#### 🛠️ Kullandıklarım

**Her gün:** Python (pandas, openpyxl, Playwright, requests, BeautifulSoup), Excel, GitHub Actions
**Projelerde:** React, Supabase, Godot / GDScript
**Öğreniyorum:** SQL, BigQuery, n8n; Google Cloud Associate Data Practitioner sınavına hazırlanıyorum

---

<details>
<summary><b>In English</b></summary>

I work in last-mile delivery operations in Istanbul for e-commerce and retail brands: order tracking, courier coordination, SLA monitoring and reporting. I'm a self-taught Python developer who automates the repetitive parts of operations, and I'm moving toward data analytics and AI integration.

**Featured:** [maskeli](https://github.com/ahmettalha69/maskeli) masks Turkish personal data (KVKK) in Excel, Word, PowerPoint and PDF files locally, before they are sent to AI tools. It keeps the formatting intact, restores the real values in the AI's answer, never touches the network, and ships on PyPI with a drag-and-drop desktop app.

[Motor çıkar mı?](https://ahmettalha69.github.io/motor-cikar-mi/) is an open-source tracker that scans all 81 Turkish governorships every 15 minutes and shows where motorcycle couriers are banned from traffic (snow, storms) and where schools are closed. It runs serverless on GitHub Actions and Pages and is used by an operations team.

[Rastgele İstanbul](https://ahmettalha69.github.io/rastgele-istanbul/) is a morning bulletin for Istanbul's shore anglers: wind by the old fishermen's names, which spots are sheltered today, what's running this month, and legal size limits. It runs entirely in the browser on Open-Meteo's open data.

**At work:** a reporting app that cut the weekly report from ~40 to ~3 minutes, live SLA alerts, an order-entry bot, OCR-based delivery confirmation, and a courier pickup tracking app.

**Games:** *Paket Yetiştir*, a 3D mobile courier game set in Istanbul (Godot 4, Android, coming to Google Play), and *Ashen Katana*, an action-Metroidvania in early development.

</details>

[LinkedIn](https://www.linkedin.com/in/ahmettalhadeliloglu)
