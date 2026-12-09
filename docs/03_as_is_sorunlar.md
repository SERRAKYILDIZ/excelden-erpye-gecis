# AS-IS Sürecindeki Sorunlar

Bu liste, AS-IS diyagramındaki adımlara göre hazırlandı.

1. Sipariş e-postayla geliyor (adım: Siparişi e-postayla gönder). Standart bir form yok, eksik bilgi fark edilmeden Excel’e girilebilir.

2. Siparişler elle Excel’e giriliyor (adım: Siparişi Excel’e gir). Yazım hatası ve aynı siparişin iki kez girilmesi riski var.

3. Müşteri numarası boş kalabiliyor (adım: Müşteri numarası var mı?). Kimin aldığı bilinmiyor. Veride satırların %24,9’unda müşteri numarası boş.

4. Stok bilgisi eski olabilir (adım: Stoğu Excel’den kontrol et). Excel’deki stok, depodaki gerçek sayıyla uyuşmayabilir.

5. İptaller satışlarla karışıyor (adım: Müşteriye bilgi ver). İptal ayrı izlenmiyor, ciro olduğundan yüksek görünür. Veride 9.288 iptal faturası var.

6. Stok güncellemesi elle ve sonradan yapılıyor (adım: Stok Excel’ini güncelle). Unutulabilir ya da yanlış yazılabilir.

7. Fatura elle hazırlanıyor (adım: Faturayı elle hazırla). Aynı bilgi yeniden yazılıyor, hata ve gecikme riski var.

8. Ödemeler Excel’de takip ediliyor (adım: Ödemeyi Excel’e işle). Hangi faturanın ödendiği ve geciken ödemeler kolay görülmüyor.
