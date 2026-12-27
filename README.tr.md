# Crypto Terminal Demo

[![Live demo](https://img.shields.io/badge/live-demo-E8761F)](https://episode-lab.github.io/Crypto-terminal-demo/)
![Platform: Telegram Mini App](https://img.shields.io/badge/Platform-Telegram_Mini_App-26A5E4)
![Markets: futures | spot](https://img.shields.io/badge/Markets-futures_%7C_spot-lightgrey)
![Languages: EN | RU](https://img.shields.io/badge/languages-EN_%7C_RU-blue)

**Crypto Terminal, kripto yatırımcıları için bir SaaS aracıdır.** Bir ticker girersiniz, zaman ufkunu seçersiniz ve **SCAN** düğmesine basarsınız. Terminal; giriş bölgesi, hedefler, stop ve ikinci bir senaryo içeren hazır bir işlem kurulumu hesaplar ve bunu grafikte gösterir. Telegram içinde çalışır. Hiçbir şey kurmazsınız.

**Topluluklar için hazır kurulumlar.** Crypto Terminal hazır işlem kurulumları sunar. Herhangi bir topluluğa günlük bot olarak veya zamanlamaya göre paylaşım yapan bot olarak entegre edilebilir. Entegrasyon anlaşmayla yapılır.

**Platform:** Telegram Mini App + sunucu arka ucu (Python, FastAPI, PostgreSQL, Docker) + istemci kodu (JavaScript, HTML, CSS). Ayrıntılar [Kullanılan teknolojiler](#kullanılan-teknolojiler) bölümündedir. Tam sürüm yalnızca anlaşmayla sunulur. İletişim: **epiai.lab [at] gmail.com**.

**[▶ Terminali aç: grafiğe git](https://episode-lab.github.io/Crypto-terminal-demo/)**

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Türkçe** · [Español](README.es.md)

[Episode Lab](https://episode-lab.github.io) parçasıdır

> **Sorumluluk reddi.** Crypto Terminal bir analiz aracıdır. Çıktısı finansal tavsiye değildir ve kâr vaadi değildir. Kripto para ile işlem yapmak, sermaye kaybı dahil yüksek risk taşır. Bu sayfadaki canlı demo, gerçek sinyaller değil, **rastgele veriler** kullanır. Ürünü kendi sorumluluğunuzda kullanırsınız.

[![Crypto Terminal: sonuç kartı ve grafik. Terminali açmak için tıklayın.](docs/img/terminal-results.png)](https://episode-lab.github.io/Crypto-terminal-demo/)

## Ekran görüntüleri

Çalışan terminalin ekran görüntüleri (test modu, telefon boyutu): giriş formu, grafik, analiz ve algoritmik özet.

<p><img src="docs/img/real-1-form.png" width="24%" alt="Terminal formu"> <img src="docs/img/real-2-chart.png" width="24%" alt="Grafik"> <img src="docs/img/real-3-analysis.png" width="24%" alt="Analiz"> <img src="docs/img/real-4-summary.png" width="24%" alt="Algoritmik özet"> </p>

Canlı demo sayfası rastgele veriler kullanır. Bu ekran görüntüleri terminalin gerçek arayüzünü gösterir.

## Nasıl bir ürün

Crypto Terminal, **kendi kendine yeten bir SaaS ürünüdür**. Tamamen Telegram içinde, bir Telegram uygulaması (Mini App) olarak yaşar. Kendini kendisi satar:

- Ödemeleri otomatik olarak, **kripto parayla** ve **Telegram Stars** ile kabul eder.
- Kendi kullanıcı hesaplarını tutar: bakiye, yüklemeler ve tarama geçmişi.
- Erişimi satmak ve kullanıcılara hizmet vermek için sahibinden elle iş gerektirmez.

## Amaç

Grafikleri, emir defterlerini ve göstergeleri elle okumak saatler alır. Crypto Terminal bu rutini tek bir taramaya indirir. Amaç, yatırımcının zamanından tasarruf etmek ve riski gösterilmiş, açık ve düzenli bir işlem planı sunmaktır; böylece yatırımcı kararı verebilir.

## Nasıl kullanılır

1. Terminali Telegram'da açın.
2. Bir ticker yazın, örneğin BTC.
3. Quick analysis veya Deep analytics seçin.
4. Scalp, Intraday, Swing veya uzun vadeli seçin.
5. **SCAN** düğmesine basın ve kurulumu grafikte okuyun: giriş bölgesi, hedefler, stop, alternatif senaryo.
6. Gerekirse **Lines** ve **Box** görünümleri arasında geçiş yapın.

## Ne yapar

| Adım | Ne yaparsınız | Ne elde edersiniz |
|---|---|---|
| 1. Varlık | Bir ticker yazın, örneğin BTC, XRP, SUN. Terminal USDT'yi kendisi ekler. | Varlık için bir vadeli işlem veya spot piyasa. Tüm vadeli işlem ve spot modları kullanılabilir. |
| 2. Mod | Quick analysis (0.5 kredi, yaklaşık 50 sent) veya Deep analytics (1.0 kredi, yaklaşık 1 dolar). | Quick: kripto para için kısa bir özet. Deep: grafik, kurulum ve yazılı açıklama içeren tam özet. |
| 3. Ufuk | Scalp (1–5 dk), Intraday (15 dk–1 sa), Swing (4 sa–1 gün) veya uzun vadeli. | Tarzınıza uyan kurulum. |
| 4. Tarama | **SCAN** düğmesine basın. | Giriş bölgesi, üç hedef, stop, olasılık, alternatif senaryo. |

## Ana bölümler

| Bölüm | Ayrıntılar |
|---|---|
| Nicel çekirdek | Çoklu zaman dilimi analizi, hacim ve akış, osilatör uyumsuzlukları, likidite bölgeleri, oynaklık (ATR), Hurst üssü, korku ve açgözlülük endeksi. |
| Makro filtre | Sonuç, Bitcoin ve Ethereum bağlamını dikkate alır. |
| İki görünüm | **Lines** limit emirler için. **Box** risk ve getiri oranını bir bakışta gösterir. |
| Ticker kontrolü | Terminal, ticker'ı büyük borsaların USDT piyasalarıyla karşılaştırarak kontrol eder. Yanlış ticker kredi harcatmaz. |
| Krediler | Yalnızca tamamlanan taramalar için ödeme yaparsınız. Bakiye ve yükleme profildedir. |
| Ödeme | Otomatik. Telegram Stars veya kripto para. |
| Kullanıcı hesapları | Terminal her kullanıcı için bakiye ve geçmiş tutar. |
| Destek | Uygulama içinde yapay zekâ asistanı. |
| Diller | İngilizce ve Rusça. |

## Canlı demo

[Demo sayfası](https://episode-lab.github.io/Crypto-terminal-demo/), terminalin nasıl çalıştığını ve çıktısının neye benzediğini gösterir: form, grafik, analiz ve özet. **Arka uç bağlı değildir.** Demoda strateji mantığı, özgün strateji geliştirmesi ve varlık hareketlerinin olasılık değerlendirmesi yoktur. Tüm veriler **rastgeledir** ve güncel BTC fiyatı etrafında oluşturulur. Sayfa bir YouTube yayını için hazırlandı. EN ve RU anahtarı sağ üst köşededir.

## Kullanılan teknolojiler

| Katman | Teknoloji |
|---|---|
| İstemci | Telegram Mini App (HTML, CSS, JavaScript), TradingView grafikleri |
| Arka uç | Python, FastAPI |
| Veri | PostgreSQL |
| Dağıtım | Docker, nginx |
| Ödemeler | Telegram Stars ve kripto ödemeleri (otomatik) |
| Yapay zekâ | Yazılı açıklama ve asistan için OpenRouter üzerinden dil modeli |
| Piyasa verileri | Herkese açık borsa API'leri |

## Durum: görüşmeye açık

Kod **hazırdır ve aktif çalışma altındadır**. **Henüz yayımlanmamıştır.** Uzmanları bunu bizimle görüşmeye davet ediyoruz. Birlikte ürünü geliştirebilir ve başlatabiliriz.

Aradığımız kişiler:

- geliştiriciler (Python, Telegram Mini Apps);
- nicel analiz ve işlem uzmanları;
- ürünü satın almak, lisanslamak veya birlikte geliştirmek isteyen ortaklar.

## İletişim

Bu sayfa kısa bir genel bakıştır. Tam ayrıntılar burada **yayımlanmamıştır**: Telegram botu, sunucu, kaynak kodu, erişim ve fiyatlar. Görüşmek için **epiai.lab [at] gmail.com** adresine yazın.

## Lisans

Tüm hakları saklıdır. Demo sayfası görüntüleme amacıyla yayımlanmıştır.

> **Çeviri hakkında.** Bu sayfa bir yapay zekâ modeli tarafından çevrilmiştir ve hata içerebilir. Bir hata fark ederseniz epiai.lab [at] gmail.com adresine yazın veya [GitHub'da bir kayıt açın](https://github.com/Episode-lab/Crypto-terminal-demo/issues) ve hatanın yerini belirtin.
