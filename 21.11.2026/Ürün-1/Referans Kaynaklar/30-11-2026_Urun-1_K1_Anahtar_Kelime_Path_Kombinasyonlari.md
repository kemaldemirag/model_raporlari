# Ürün-1 | K1 için Anahtar Kelime / Kod İfadesi + path: Kombinasyonları

Tarih: 30.11.2026
Durum: Araştırma referansı. Sorgular çalıştırılmadı; sonuçları doğrulanmadı. Fixture, KiCad koşusu veya holdout testi yapılmadı. K1 kararı açık.

## Doğrulanan kök yapılar (GitHub, 30.11.2026)

| Depo | Doğrulanan kök dizin/dosyalar |
|---|---|
| timschmidt/hyperdrc | src/, tests/, docs/, examples/, benches/, Cargo.toml |
| embedded-pro/kicad-bot | src/, tests/, docs/, examples/, scripts/, action.yml, pyproject.toml, .github/ |
| jaseg/gerbonara | src/, tests/, docs/, examples/, Makefile, run-tests.sh, pyproject.toml |

Alt dizinler (ör. src/gerbonara/) ve KiBot, KiCad, in-toto, BoardReadyOps yolları AÇILMADI; aşağıda "doğrulanacak" kabul edilir.

Sözdizimi: GitHub Code Search'te repo:, path:, content: birlikte kullanılır; OR alternatifleri birleştirir; bir sorgudaki koşullar aynı dosyada sağlanır.

## K1 kalemine göre sorgular

### K1-01 / K1-03 Bakır açıklığı ve kart çevresi
```
repo:timschmidt/hyperdrc content:"clearance" path:src/
repo:timschmidt/hyperdrc (content:"outline" OR content:"Edge.Cuts") path:src/
repo:timschmidt/hyperdrc content:"clearance" path:tests/
```

### K1-02 ERC / DRC komutları
```
repo:embedded-pro/kicad-bot (content:"kicad-cli" OR content:"--exit-code-violations") path:src/
repo:embedded-pro/kicad-bot content:"drc" path:tests/
repo:embedded-pro/kicad-bot content:"kicad-cli" path:.github/
repo:embedded-pro/kicad-bot content:"--save-board"
```
Son sorgu: bulunursa salt okunur kaynak ilkesiyle çelişir.

### K1-04 Gerber ve drill
```
repo:jaseg/gerbonara (content:"Excellon" OR content:"ExcellonFile") path:src/
repo:jaseg/gerbonara content:"NPTH" (path:src/ OR path:tests/)
repo:jaseg/gerbonara content:"GerberFile" path:tests/
```

### K1-05 / K1-06 BOM/CPL, DNP, varyant
```
repo:INTI-CMNB/KiBot (content:"dnp" OR content:"DNP") path:docs/
repo:INTI-CMNB/KiBot (content:"variant" OR content:"pos") path:docs/
repo:oaslananka/boardreadyops (content:"CPL" OR content:"BOM") path:tests/
```
BoardReadyOps lisansı PolyForm Noncommercial: yalnız mimari referans, bağımlılık yapılmaz. Yollar doğrulanacak.

### K1-07 / K1-10 Kaynak değişmezliği ve kanıt paketi
```
repo:in-toto/attestation (content:"subject" OR content:"digest") path:spec/
repo:in-toto/attestation content:"sha256" path:examples/
```
Yollar doğrulanacak. Hash ve imza tek başına dosyanın kaynak karttan türetildiğini kanıtlamaz.

### K1-08 / K1-09 Tekrar ve tek komut
```
repo:embedded-pro/kicad-bot (content:"normalize" OR content:"deterministic") (path:src/ OR path:tests/)
repo:embedded-pro/kicad-bot content:"upload-artifact" path:.github/
repo:embedded-pro/kicad-bot content:"action" path:action.yml
```

## Fixture adayı aramaları
```
(content:"DNP" OR content:"dnp") path:*.kicad_pcb
content:"Edge.Cuts" path:*.kicad_pcb
```
AnyShake Explorer K1 fixture olarak kullanılmaz; yalnız K1 sonrası bağımsız holdout (sabit commit dde90ce53811f090137d9a962bde6d7408477aef).

## Kapsam dışı bırakılanlar
Fırın/PID/MAX31865/Modbus/PLC (.st, .mo) sorguları (gofret bağlamı); simulate( ve rosbag2 sorguları (Ürün-3/4); OIP ve OSOlogic yolları (Ürün-1 PCB kapsamı dışı).

## Bulgu kayıt şablonu
```
K1 kalemi:
Sorgu:
Depo + commit:
Bulunan path:
İlgili kod/test ifadesi:
Salt okunur mu:
Lisans:
Çalıştırma kanıtı:
```
Commit ve lisans alanı boş kalan kaynak yalnız araştırma referansıdır; üretim bağımlılığı olarak onaylanmış değildir.
