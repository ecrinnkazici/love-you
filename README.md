# Love Heart ❤️

Python ile yazılmış bir kalp animasyonu. "I love you" ve "Seni seviyorum" yazıları tek tek süzülerek yerine oturur ve birlikte büyük bir kalp oluşturur.

## Gereksinimler

- Python 3
- Tkinter ve Turtle (Python ile birlikte gelir, `pip` kurulumu gerekmez)

Linux'ta Tkinter ayrıca kurulmalı olabilir (Debian/Ubuntu):

```bash
sudo apt install python3-tk
```

## Çalıştırma

Dosya adı `heart.py` varsayılmıştır.

```bash
python heart.py
```

800×800 boyutunda bir pencere açılır. Çıkmak için pencereyi kapatmanız yeterlidir.

## Animasyon Akışı

1. Önce kalbin kenarındaki yazılar, tepeden başlayıp saat yönünde belirir.
2. Ardından iç kısım, dıştan merkeze doğru dolar.
3. Kalp tamamlanınca rastgele yazılar parıldamaya devam eder.

## Ayarlar

Dosyanın başındaki sabitler değiştirilebilir:

| Sabit | Varsayılan | Açıklama |
|---|---|---|
| `SC` | `21` | Kalbin büyüklüğü |
| `OY` | `20` | Kalbin dikey konumu (büyük değer yukarı taşır) |
| `DURATION` | `10` | Yazıların ortaya çıkmaya başlama süresi (yaklaşık, saniye) |
| `TICK` | `16` | Kareler arasındaki bekleme süresi (ms) |
| `ANIM` | `42` | Bir yazının yerine oturma süresi (kare sayısı) |
| `LIFT` | `34` | Yazının ne kadar yukarıdan süzüleceği (piksel) |
| `GAP` | `7` | Yazılar arasındaki yatay boşluk |
| `SIZES` | `(9, 10, 11, 12)` | Kullanılan yazı boyutları |
| `FONT` | `"Arial"` | Yazı tipi |
| `BG` | `"#060208"` | Arka plan rengi |

## Kendi Yazılarınızı Eklemek

`PHRASES` listesini değiştirmeniz yeterli:

```python
PHRASES = ["Seni seviyorum", "İyi ki varsın", "Canım"]
```

Çok uzun ifadeler dar satırlara sığmayabilir ve kalbin şekli bozulabilir.

## Sorun Giderme

Pencere hiç açılmıyor veya hemen kapanıyorsa, dosyanın sonundaki `try / except` bloğu hata mesajını gizliyor olabilir. Hatayı görmek için bu bloğu geçici olarak şununla değiştirin:

```python
cv.after(200, step)
t.done()
```
