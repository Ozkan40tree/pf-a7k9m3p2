# vendor/

`tradingview-screener-stub/` — **geçici yer tutucu.** Gerçek `tradingview-screener`
paketi Aralık 2026'da PyPI'dan ve GitHub'dan kaldırıldı. borsapy 0.10/0.11 bu paketi
zorunlu bağımlılık olarak istiyor ve `import borsapy` sırasında yüklüyor; yoksa kurulum
ve import başarısız oluyor. Biz borsapy'nin tarama (scanner) özelliğini kullanmıyoruz,
bu yüzden boş bir yer tutucu yeterli. borsapy bu bağımlılığı kaldırınca bu klasör ve
`requirements.txt`'teki satırı silinebilir. Ayrıntı: CLAUDE.md §12.6.13.
