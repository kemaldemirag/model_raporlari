# Ürün-1 | K1 GitHub Arama Bulguları

Tarih: 30.11.2026
Kapsam: 30-11-2026_Urun-1_K1_Anahtar_Kelime_Path_Kombinasyonlari.md dosyasındaki sorguların bir kısmının GitHub'da çalıştırılması.
Durum: Araştırma referansı. Fixture, KiCad koşusu veya holdout testi yapılmadı. K1 kararı açık. Commit ve lisans sabitlenmedi.

## Yöntem notu
Bağlayıcının search_code aracı content: niteleyicisini desteklemiyor. Terimler düz yazıldı; repo: ve path: kullanıldı. Arama varsayılan dal indeksini görür; tam kaynak taraması değildir. Toplam 8 search_code sorgusu ve 1 dizin okuma (hyperdrc src/) çalıştırıldı.

## Sonuçlar

| K1 | Depo | Sorgu | Sonuç |
|---|---|---|---|
| K1-02 | embedded-pro/kicad-bot | kicad-cli, path:src | 3 dosya: src/kicad_bot/verify.py, cli.py, __init__.py |
| K1-02 | embedded-pro/kicad-bot | exit-code-violations | 1 dosya: README.md (kodda geçmez, yalnız belgelenmiş) |
| K1-02 | embedded-pro/kicad-bot | save-board | 0 sonuç |
| K1-04 | jaseg/gerbonara | NPTH | 18 sonuç. Kod: src/gerbonara/excellon.py, layers.py, layer_rules.py, cad/primitives.py. Test verisi: tests/resources/easyeda/Gerber_Drill_NPTH.DRL, tests/resources/kicad-x2-tests/x2ap/Flashpads-NPTH.drl, tests/resources/kicad-x2-tests/x2noap/Flashpads-NPTH.drl |
| K1-07/10 | in-toto/attestation | sha256, path:spec | 11 sonuç. spec/v1/digest_set.md, spec/v1/resource_descriptor.md, spec/predicates/release.md, scai.md, reference.md ve diğerleri |
| K1-05/06 | INTI-CMNB/KiBot | dnp, path:docs | 0 sonuç (docs/ yolu yanlış olabilir) |
| K1-01/03 | timschmidt/hyperdrc | clearance (iki deneme) | 0 sonuç, her ikisinde incomplete_results: true. "Yok" anlamına gelmez. |

## HyperDRC src/ dizin okuması (dosya adları; içerik okunmadı)
src/checks/ (dizin), src/geometry/ (dizin), src/kicad/ (dizin), excellon.rs, gerber_metadata.rs, ipc356.rs, assembly_policy.rs, package_policy.rs, waiver.rs, junit.rs, sarif.rs, html_report.rs, report.rs, kicad.rs, kicad_dru.rs, kicad_markers.rs.
clearance kuralının hangi dosyada olduğu bilinmiyor; önce src/checks/ listelenmeli.

## Önceki dosyaya etkisi
- kicad-bot: src/ kodu kicad-cli kullanıyor; verify.py en ilgili aday.
- Gerbonara: excellon.py ve layer_rules.py K1-04 için ilk bakılacak dosyalar; NPTH test dosyaları fixture fikri verir.
- in-toto: spec/ yolu doğrulandı; spec/v1/digest_set.md K1-07 hash sözleşmesine en yakın.
- KiBot: docs/ tahmini doğrulanamadı; kök dizin listelenmeli.
- HyperDRC: src/ yapısı doğrulandı; tests/ kod araması çalıştırılamadı.

## Çalıştırılmayanlar
BoardReadyOps, .kicad_pcb fixture aramaları, K1-08/09 sorguları (normalize, upload-artifact, action.yml).
