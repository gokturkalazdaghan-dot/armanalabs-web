# armanalabs.com

Şirket tanıtım sitesi. Statik HTML/CSS — derleme adımı yok.

## Yayın

GitHub Pages, `main` dalının kökünden yayınlar. Push edilen her şey
canlıya çıkar.

- `CNAME` — özel alan adı (`armanalabs.com`)
- `.nojekyll` — Jekyll işlemesini kapatır; sayfalar zaten hazır HTML

## Kaynak

Bu dizin **elle düzenlenmez**. Kaynak, EVA AI deposundadır:

```
EVA-AI/deploy/site/          site kaynağı
EVA-AI/deploy/logo-hazirla.py    logo varlıklarını üretir
EVA-AI/deploy/site-olustur.py    yasal belgeleri markdown'dan üretir
```

Değişiklik oradan yapılır, buraya kopyalanır. İki kopyayı ayrı ayrı
düzenlemek, ikisinin zamanla ayrışması demektir — özellikle gizlilik
politikasında iki farklı sürümün dolaşması ciddi bir sorun olur.

## Güncelleme

EVA AI deposunda:

```bash
python deploy/site-olustur.py      # yasal belgeler değiştiyse
python deploy/logo-hazirla.py      # logo değiştiyse
```

Sonra bu dizine kopyalayıp push edin.

## Alan adları

```
armanalabs.com        bu depo (GitHub Pages)
legal.armanalabs.com  EVA AI deposu /docs (GitHub Pages)
api.armanalabs.com    uygulama sunucusu (VPS)
```

Uygulamanın yasal belge adresleri `legal.armanalabs.com`'u gösteriyor
ve mağazadaki sürümün içine derlenmiş durumda. O alt alan adı
**çalışmaya devam etmeli**; kapatılırsa yayınlanmış uygulamadaki
bağlantılar kırılır.
