# Kripto Avcısı — Piyasa Radarı

Telefon odaklı, kurulabilir web uygulaması (PWA).

## Bu ilk paket neleri içerir?
- Binance Spot USDT pariteleri: halka açık Binance API'sinden fiyat ve 24 saatlik hacim/değişim.
- Binance Spot canlı alarm prototipi: WebSocket üzerinden yaklaşık 1 dakikalık momentum + 24 saatlik hacim/değişim eşikleri.
- Binance Alpha: herkese açık liste endpoint'i tarayıcıdan denenir; Binance tarafındaki endpoint/CORS değişikliklerinde çalışmayabilir.
- BIST: takip listesi yerel olarak tutulur. Bu pakette canlı BIST fiyatı veya BIST AL/SAT sinyali yoktur; veri sağlayıcısı bağlanmadan uydurma veri gösterilmez.
- Takip listesi bu cihazın tarayıcı depolamasında tutulur.
- PWA manifesti ve uygulama kabuğu önbelleği.

## GitHub Pages ile yayınlama
1. Dosyaları `borsa-kripto-avci` deposunun kök dizinine yükleyin.
2. GitHub deposunda **Settings → Pages** bölümünü açın.
3. **Deploy from a branch** seçin.
4. Branch olarak `main`, folder olarak `/(root)` seçip kaydedin.
5. Yayınlandıktan sonra adres `https://karaarslanhasan60.github.io/borsa-kripto-avci/` biçiminde olur.

## Android'e uygulama gibi ekleme
Yayın adresini Chrome'da açın → sağ üst menü → **Uygulamayı yükle** veya **Ana ekrana ekle**.

## Şeffaflık ve sınırlar
- Bu sürüm otomatik emir göndermez; Binance hesabı/API anahtarı istemez.
- Sinyaller kesin AL/SAT talimatı değildir. Şu anki alarm, kısa dönem momentum ve 24 saatlik hacim/değişim filtresidir; tam RSI/MACD/EMA ve haber/sosyal medya puanlaması henüz tamamlanmış değildir.
- Tarayıcı tabanlı canlı tarama için uygulamanın açık kalması gerekir. Gerçek arka plan taraması ve uygulama kapalıyken push bildirimleri sonraki sunucu/Worker aşamasında kurulacaktır.
- BIST canlı verisi için lisanslı veya kullanımına izin verilen bir sağlayıcı gerekir.
- Bu uygulama yatırım tavsiyesi değildir.
