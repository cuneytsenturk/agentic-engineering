# Bu depo için Claude Code talimatları

Bu depo, Claude Code için özgün Türkçe bir öğrenme rehberidir. Resmi dokümantasyonun çevirisi DEĞİLDİR.

## Yazım kuralları (istisnasız)

- Resmi dokümantasyondan cümle, paragraf veya tablo kopyalama ya da satır satır çevirme. Kavramı oku, anla, kendi cümlelerinle ve kendi örneklerinle Türkçe anlat.
- Her dersin sonunda "Resmi kaynaklar" başlığı altında ilgili code.claude.com sayfalarına bağlantı ver.
- Teknik bir iddiayı (komut adı, ayar anahtarı, sürüm, kısayol) yazmadan önce resmi sayfadan doğrula. Emin değilsen yazma, `<!-- DOĞRULA -->` notu bırak.
- Terimler için SOZLUK.md'yi kullan. Sözlükte olmayan yeni bir terim çıkarsa önce sözlüğe ekle.
- Komutlar, dosya adları, ayar anahtarları İngilizce kalır ve `kod` biçiminde yazılır.
- Hitap: "sen" dili, samimi ama teknik olarak kesin.

## Ders şablonu

Yeni ders eklerken `/yeni-ders` skill'ini kullan. Her ders şu bölümleri içerir:
1. Bu derste ne öğreneceksin
2. Kavram (özgün anlatım + benzetme)
3. Uygulama (adım adım, gerçek komutlarla)
4. Alıştırmalar (en az 3)
5. Sık yapılan hatalar
6. Resmi kaynaklar

## Dosya düzeni

- Dersler: `rehber/NN-kisa-baslik.md` (Türkçe karakter yok, küçük harf, tire)
- Yeni ders eklenince README.md içindekiler tablosunu güncelle.
