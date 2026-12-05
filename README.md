# Excel’den ERP’ye Geçiş

Bu proje, stok ve sipariş takibini Excel’de yapan küçük bir toptan satış şirketinin ERP sistemine geçişini konu alıyor. Şirket kurgusal, veri ise gerçek bir şirketin satış kayıtlarından oluşuyor.

## Projede yaptıklarım
- Mevcut ve hedef iş süreçlerini BPMN ile çiziyorum
- Gereksinimleri çıkarıyorum
- Veriyi PostgreSQL’de SQL ile temizliyorum
- Temizlenen veriyi Odoo ERP’ye aktarıyorum
- Aktarımın doğruluğunu C# ile yazdığım bir araçla kontrol ediyorum
- Satış verisi için Power BI raporu hazırlıyorum

## Veri
Online Retail veri seti (UCI Machine Learning Repository) kullanıldı. İlk incelemede satırların yaklaşık dörtte birinde müşteri numarasının boş olduğunu gördüm, iptal faturaları ve negatif miktarlar da var. Bu kayıtlar projenin veri temizleme kısmında ele alınıyor. Ham veri repoya eklenmedi, buradan indirilebilir:
https://archive.ics.uci.edu/dataset/352/online+retail

## Durum
Proje devam ediyor. Tamamlanan çalışmalar docs klasöründe, yenileri ekledikçe burası da güncelleniyor.
