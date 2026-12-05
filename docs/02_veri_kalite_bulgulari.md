# Veri Kalite Bulguları

Kaynak: Online Retail (UCI), 8 sütun, 541.909 satır
Yöntem: Excel filtreleriyle sayım (ham dosyaya dokunulmadı)

| # | Bulgu | Etkilenen satır | Oran | Neden önemli |
|---|---|---|---|---|
| 1 | CustomerID boş | 135.080 | %24,9 | Satışın kime yapıldığı bilinmiyor, müşteri analizi yapılamaz, ERP'de müşteri kaydı zorunlu |
| 2 | İptal faturaları (InvoiceNo "C" ile başlıyor) | 9.288 | %1,7 | Normal satışlarla aynı listede, cirodan düşülmezse ciro şişer |
| 3 | Negatif miktar | 10.624 | %2,0 | İade/iptal ile karışıyor, stok hesabını bozar |
| 4 | Birim fiyatı sıfır | 2.515 | %0,5 | Ürünün değeri belli değil, ciro ve maliyet hesabını yanıltır |
| 5 | Birim fiyatı negatif | 2 | ~%0 | Muhasebe düzeltme kaydı olabilir, normal satışla karışmamalı |
| 6 | Ürün açıklaması boş | 1.454 | %0,3 | ERP'de ürün adı zorunlu, aktarımda hata verir |
| 7 | Tekrarlı satırlar | 3. haftada SQL ile sayılacak | - | Aynı satır iki kez girilmişse ciro şişer |

## Notlar
- Satır sayıları birbirinin üstüne eklenmez. Bir satır birden fazla sorunu aynı anda taşıyabilir
  (örneğin hem iptal faturası hem negatif miktar).
- Negatif miktar sayısı (10.624), iptal fatura sayısından (9.288) fazla. Aradaki fark
  iptal dışı eksili kayıtlar olabilir, SQL aşamasında incelenecek.

## Temizlik için ön kararlar
- Müşteri numarası boş satırlar: ayrı tabloya alınacak, müşteri analizine dahil edilmeyecek.
- İptal faturaları: ayrı tabloya alınacak, ciro hesabında normal satışlardan ayrı tutulacak.
- Fiyatı sıfır veya negatif satırlar: incelenip dışarıda bırakılacak.
- Ürün açıklaması boş satırlar: ürün aktarımında hariç tutulacak ya da StockCode ile eşleşen açıklama aranacak.