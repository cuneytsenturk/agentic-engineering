# Agentic Engineer Yol Haritası (12 hafta)

Bu harita hem rehberin yazım sırasıdır hem de senin öğrenme planın. Her hafta: önce resmi sayfaları oku, sonra o haftanın dersini **Claude Code ile birlikte** yaz. Bir konuyu başkasına anlatabiliyorsan öğrenmişsindir.

## Seviye 1: Kullanıcı (Hafta 1–4)

| Hafta | Konu | Okunacak resmi sayfalar | Bitirme ölçütü |
|---|---|---|---|
| 1 | Agentic döngü, araçlar | overview, how-claude-code-works | Ders 01'i okudun, alıştırmaları yaptın |
| 2 | Kurulum, ilk oturum, komutlar | quickstart, commands, interactive-mode | Ders 02'yi yazdın |
| 3 | CLAUDE.md, hafıza, `.claude` klasörü | memory, claude-directory | Kendi projen için iyi bir CLAUDE.md'n var |
| 4 | İzinler, kontrol noktaları, oturumlar | permission-modes, permissions, checkpointing, sessions, context-window | `/context` çıktısını okuyup yorumlayabiliyorsun |

## Seviye 2: Güçlü kullanıcı (Hafta 5–8)

| Hafta | Konu | Okunacak resmi sayfalar | Bitirme ölçütü |
|---|---|---|---|
| 5 | En iyi pratikler, iş akışları | best-practices, common-workflows | Bir hatayı "doğrulama komutu vererek" çözdürdün |
| 6 | Skill'ler | skills, features-overview | Bu depodaki `/yeni-ders` skill'ini geliştirdin |
| 7 | Subagent'lar, worktree, paralel iş | sub-agents, worktrees, agent-teams | İki dersi paralel oturumlarda yazdırdın |
| 8 | Hook'lar | hooks-guide, hooks | Markdown dosyaları kaydedilince otomatik kontrol eden bir hook kurdun |

## Seviye 3: Agentic engineer (Hafta 9–12)

| Hafta | Konu | Okunacak resmi sayfalar | Bitirme ölçütü |
|---|---|---|---|
| 9 | MCP | mcp-quickstart, mcp | GitHub MCP ile issue'ları Claude'a yönettirdin |
| 10 | Plugin'ler | plugins (overview, create, components) | Bu depoyu bir plugin olarak paketledin |
| 11 | Headless, CI/CD | headless, github-actions | PR'larda Türkçe yazım kontrolü yapan bir Action kurdun |
| 12 | Agent SDK | agent-sdk/overview ve alt sayfaları | Resmi dokümanda değişen sayfaları bulup "güncellenecek dersler" issue'su açan küçük bir ajan yazdın |

## Agentic engineer zihniyeti

Kod yazan kişiden, **kod yazan sistemi tasarlayan** kişiye geçiş:

1. **Görevi değil, doğrulamayı tarif et.** "Düzelt" yerine "şu test geçene kadar düzelt".
2. **Kuralları prompt'a değil, sisteme koy.** Tekrar eden talimat → CLAUDE.md. İstisnasız kural → hook. Tekrar eden iş akışı → skill.
3. **Bağlamı bütçe gibi yönet.** Ağır keşif işlerini subagent'a ver, ana oturumu temiz tut.
4. **Paralelleştir.** Bağımsız işler için worktree + birden fazla oturum.
5. **Ölç.** Ajanın neyi yanlış yaptığını not al, bir sonraki seferde sisteme kural olarak ekle.
