# Ders 01: Claude Code nedir? Agentic döngü

## Bu derste ne öğreneceksin

- Claude Code'u bir "kod tamamlama aracından" ayıran şey
- Agentic döngünün üç aşaması
- Claude'un elindeki araç türleri ve projende nelere erişebildiği
- Güvenlik ağı: kontrol noktaları ve izin modları
- Claude'la "emir vererek" değil "görev devrederek" çalışmak

## Kavram

### Sohbet botu ile ajan arasındaki fark

Bir sohbet botuna "testlerim neden kırılıyor?" diye sorarsan, sana tahminler yazar. Kodunu görmez, testi çalıştıramaz.

Claude Code ise bir **ajandır**. Aynı soruyu sorduğunda testleri kendisi çalıştırır, hata çıktısını okur, ilgili dosyayı bulur, düzeltir ve testi yeniden çalıştırıp sonucu kontrol eder. Farkı yaratan şey **araçlardır**: dil modeli düşünür, araçlar iş yapar. Modelin etrafında araçları sağlayan ve modelin gördüğü bağlamı yöneten katmana **koşum katmanı** (harness) denir. Claude Code tam olarak budur.

Benzetme: Model, çok bilgili ama elleri bağlı bir mühendis. Claude Code o elleri çözüp önüne bir terminal, bir dosya sistemi ve bir tarayıcı koyuyor.

### Agentic döngü: Topla → Yap → Doğrula

Claude bir görevi üç aşamalı bir döngüde yürütür:

1. **Bağlam topla.** Dosyaları arar, okur, git geçmişine bakar.
2. **Eylem yap.** Dosyayı düzenler, komut çalıştırır.
3. **Sonucu doğrula.** Testi, derlemeyi veya kontrolü çalıştırır.

Aşamalar kesin çizgilerle ayrılmaz. Basit bir soru yalnızca birinci aşamayı gerektirir, zor bir hata ise döngüyü defalarca döndürür. Her araç çağrısının sonucu bir sonraki adımı belirler.

**Sen de döngünün içindesin.** Claude çalışırken istediğin an araya girebilirsin.

### Claude'un araç kutusu

| Tür | Örnek kullanım |
|---|---|
| Dosya işlemleri | Okumak, düzenlemek, yeni dosya oluşturmak |
| Arama | Dosya adına göre bulmak, içerikte regex ile aramak |
| Çalıştırma | Shell komutları, testler, `git` |
| Web | Hata mesajını aramak, dokümantasyon çekmek |
| Kod zekâsı | Düzenlemeden sonra tip hatalarını görmek (ek plugin gerekir) |

Bunların üzerine skill, MCP, hook ve subagent ile yeni yetenekler eklenir. Onları ilerideki derslerde göreceğiz.

### `claude` yazdığında neye erişir?

Bir klasörde `claude` komutunu çalıştırdığında Claude şunları görür:

- O klasör ve alt klasörlerindeki **dosyalar**
- **Terminalin**: senin çalıştırabildiğin her komut
- **Git durumu**: dal, commit'lenmemiş değişiklikler, son commit'ler
- **CLAUDE.md**: projeye özel talimatların (Ders 03)
- **Otomatik hafıza**: önceki oturumlarda öğrendiği tercihlerin
- Kurduğun **eklentiler** (MCP sunucuları, skill'ler, subagent'lar)

Tek dosyaya bakan satır içi asistanlardan farkı burada: Claude bütün projeyi görüp birden fazla dosyada koordineli değişiklik yapabilir.

### Güvenlik ağı

**Kontrol noktaları:** Claude düzenlediği dosyaların anlık görüntüsünü alır. `Esc` tuşuna iki kez basarak önceki bir duruma dönebilirsin. Dikkat: Bu yalnızca dosya değişikliklerini kapsar. Veritabanına yazmak, deploy etmek gibi dış dünyayı etkileyen işler geri alınamaz.

**İzin modları:** `Shift+Tab` ile modlar arasında geçiş yaparsın. Kabaca: her şeyi soran bir mod, dosya düzenlemelerini sormadan yapan bir mod, önce plan çıkaran bir mod ve riskli işlemleri arka planda bir sınıflandırıcıyla engelleyen otomatik bir mod var. Ayrıntıları Ders 04'te inceleyeceğiz.

### Emir verme, görev devret

Yetenekli bir iş arkadaşına iş verir gibi yaz: amacı ve bağlamı ver, detayları ona bırak.

❌ Kötü:
```text
src/odeme/kart.ts dosyasını aç, 42. satırdaki if'i değiştir.
```

✅ İyi:
```text
Kartının son kullanma tarihi geçmiş kullanıcılar ödeme adımında takılıyor.
İlgili kod src/odeme/ altında. Sorunu bul ve düzelt, sonra testleri çalıştır.
```

İlk deneme tutmazsa baştan başlama, düzelt: "Hayır, sorun oturum yönetiminde." Claude çalışırken yazıp `Enter`'a basarsan mesajın kuyruğa girer ve sıradaki adımdan önce okunur.

## Uygulama

1. Herhangi bir projenin kök klasöründe `claude` çalıştır.
2. Şunu sor: `Bu proje ne işe yarıyor? Ana bileşenleri ve aralarındaki ilişkiyi anlat.`
3. Claude'un hangi araçları hangi sırayla çağırdığını izle. Bu, döngünün "bağlam topla" aşamasıdır.
4. `/context` yaz ve bağlam penceresinde nelerin yer kapladığına bak.

## Alıştırmalar

1. **Döngüyü gözlemle:** Projende küçük bir hata yarat (bir testi bozacak şekilde). Claude'a yalnızca "testler kırılıyor, düzelt" de. Topla, yap ve doğrula adımlarını not et.
2. **Araya gir:** Claude bir görev üzerinde çalışırken `Esc`'ye bas, sonra farklı bir yön ver.
3. **Geri sar:** Claude'a bir dosyada değişiklik yaptır, sonra `Esc` + `Esc` ile geri al.
4. **Kendine öğret:** Claude'a "hook'ları nasıl kurarım?" diye sor. Claude Code kendi kullanımını da anlatabilir.

## Sık yapılan hatalar

- **Fazla talimat vermek:** Hangi dosyayı okuyacağını söylemene gerek yok. Amacı söyle.
- **Doğrulama yolu vermemek:** "Düzelt" yerine "şu komut başarılı olana kadar düzelt" de.
- **Kontrol noktasına güvenip dış sistemlere dokunmak:** Geri sarma veritabanını geri getirmez.

## Resmi kaynaklar

- [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [Overview](https://code.claude.com/docs/en/overview)
- [Tools reference](https://code.claude.com/docs/en/tools-reference)
- [Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Checkpointing](https://code.claude.com/docs/en/checkpointing)
