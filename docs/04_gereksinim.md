# Gereksinim Listesi

Bu liste, AS-IS sorunlarına (03_as_is_sorunlar.md) ve iki TO-BE diyagramına dayanıyor.

Öncelik seviyeleri: Olmazsa olmaz, Olmalı, Olabilir.

G1. Bir satış çalışanı olarak her siparişte müşteri kaydının zorunlu olmasını istiyorum, böylece kimin aldığı her zaman bilinir.
Öncelik: Olmazsa olmaz
İlgili: AS-IS Sorun 3

G2. Bir satış çalışanı olarak siparişi sistemde standart bir formla girmek ve aynı siparişin tekrar girilmesine karşı uyarı almak istiyorum, böylece eksik ya da çift kayıt oluşmaz.
Öncelik: Olmazsa olmaz
İlgili: AS-IS Sorun 1, 2

G3. Bir satış çalışanı olarak ürün ve fiyatı listeden seçmek istiyorum, böylece elle yazım hatası olmaz.
Öncelik: Olmazsa olmaz
İlgili: AS-IS Sorun 2

G4. Bir satış çalışanı olarak teklifi sistemde hazırlayıp müşteriye göndermek ve kabul edilince tek tıkla siparişe dönüştürmek istiyorum, böylece bilgiyi yeniden yazmam gerekmez.
Öncelik: Olmazsa olmaz
İlgili: TO-BE satış diyagramı

G5. Bir satış çalışanı olarak sipariş girerken ürünün anlık stok miktarını görmek istiyorum, böylece stokta olmayan ürüne söz vermem.
Öncelik: Olmazsa olmaz
İlgili: AS-IS Sorun 4

G6. Bir satış çalışanı olarak iptal edilen siparişlerin ayrı bir durumla izlenmesini istiyorum, böylece iptaller satışlarla karışmaz.
Öncelik: Olmalı
İlgili: AS-IS Sorun 5

G7. Bir depo sorumlusu olarak onaylanan siparişin hazırlık listesinin bana otomatik gelmesini istiyorum, böylece listeyi ayrıca istemem gerekmez.
Öncelik: Olmalı
İlgili: TO-BE satış diyagramı

G8. Bir depo sorumlusu olarak ürünü teslim ettiğimde stoğun otomatik düşmesini istiyorum, böylece stok bilgisi her zaman güncel olur.
Öncelik: Olmazsa olmaz
İlgili: AS-IS Sorun 6

G9. Bir depo sorumlusu olarak tedarikçiden gelen malı teslim aldığımda stoğun otomatik artmasını istiyorum, böylece elle sayı girmem gerekmez.
Öncelik: Olmazsa olmaz
İlgili: TO-BE satın alma diyagramı

G10. Bir satın alma sorumlusu olarak her ürün için minimum ve maksimum stok seviyesi tanımlamak istiyorum. Stok (bekleyen siparişler dahil) minimumun altına düşünce sistem uyarı versin ve eksik miktarı maksimuma kadar tamamlayacak şekilde önersin, böylece ürün bitmeden ve gereğinden fazla almadan sipariş veririm.
Öncelik: Olmalı
İlgili: TO-BE satın alma diyagramı, AS-IS Sorun 4

G11. Bir satın alma sorumlusu olarak tedarikçiye teklif isteği gönderip gelen teklifi sistemde onaylamak istiyorum, böylece satın alma kayıt altında olur.
Öncelik: Olmazsa olmaz
İlgili: TO-BE satın alma diyagramı

G12. Bir satış çalışanı olarak stoğu yetmeyen bir sipariş geldiğinde satın alma sürecini başlatabilmek istiyorum, böylece müşteriyi bekletmeden ürünü temin edebilirim. Bu yol, G10’daki otomatik uyarının yetişemediği durumlar içindir.
Öncelik: Olmalı
İlgili: TO-BE satış diyagramı, G10

G13. Bir muhasebe çalışanı olarak satış faturasının siparişten otomatik hazırlanmasını istiyorum, böylece aynı bilgiyi yeniden yazmam.
Öncelik: Olmazsa olmaz
İlgili: AS-IS Sorun 7

G14. Bir muhasebe çalışanı olarak tedarikçi faturasını teslim alınan mala bağlı girmek istiyorum, böylece fatura ile mal uyuşur.
Öncelik: Olmalı
İlgili: TO-BE satın alma diyagramı

G15. Bir muhasebe çalışanı olarak hangi faturanın ödendiğini ve hangi ödemenin geciktiğini görmek istiyorum, böylece tahsilatı takip edebilirim.
Öncelik: Olmalı
İlgili: AS-IS Sorun 8

G16. Bir yönetici olarak ürün ve müşteri bazlı satış raporu görmek istiyorum, böylece neyin ve kimin ne kadar kazandırdığını bilirim.
Öncelik: Olmalı
İlgili: Vaka tanımı, ERP beklentileri

G17. Bir yönetici olarak cironun iptaller düşülmüş hâlini ve iptalleri ayrı görmek istiyorum, böylece gerçek satışı bilirim.
Öncelik: Olabilir
İlgili: AS-IS Sorun 5, veri kalite bulguları

G18. Bir proje yöneticisi olarak Excel'deki ürün, müşteri ve stok verisinin ERP'ye eksiksiz aktarıldığını doğrulayabilmek istiyorum, böylece eski sistemden veri kaybetmeden geçeriz.
Öncelik: Olmazsa olmaz
İlgili: Veri kalite bulguları, veri göçü

G19. Bir muhasebe çalışanı olarak satış faturasını sistemden müşteriye göndermek istiyorum, böylece faturayı ayrıca hazırlayıp e-postayla yollamam gerekmez.
Öncelik: Olmalı
İlgili: TO-BE satış diyagramı

G20. Bir muhasebe çalışanı olarak tedarikçi faturasının ödemesini sistemde kaydetmek ve hangi tedarikçi faturasının ödendiğini görmek istiyorum, böylece borçlarımı takip ederim.
Öncelik: Olmalı
İlgili: TO-BE satın alma diyagramı