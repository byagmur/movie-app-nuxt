# Movie App (Nuxt 3)

[TMDB](https://www.themoviedb.org/) API'sini kullanan, Nuxt 3 ile geliştirilmiş film ve dizi keşif uygulaması.

## Ekran Görüntüleri

### Ana Sayfa (Popüler ve En Çok Puan Alan Filmler)
![Ana sayfa](docs/screenshots/home.jpg)

### Diziler
![Diziler](docs/screenshots/tv.jpg)

### Arama
![Arama](docs/screenshots/search.jpg)

### Detay Sayfası
![Detay](docs/screenshots/detail.jpg)

### Karanlık Mod
![Karanlık mod](docs/screenshots/dark.jpg)

## Özellikler

- Popüler ve en çok puan alan film / dizi listeleri (carousel)
- Film ve dizi arasında geçiş
- Arama modalı ve sayfalama (pagination)
- Detay sayfası (özet, puan, yıl, süre, fragman)
- Açık / koyu tema

## Teknolojiler

- [Nuxt 3](https://nuxt.com/) + Vue 3
- [Nuxt UI](https://ui.nuxt.com/)
- [Pinia](https://pinia.vuejs.org/)
- [Swiper](https://swiperjs.com/)
- TMDB API

## Kurulum

```bash
pnpm install
```

Proje kök dizininde bir `.env` dosyası oluşturup TMDB bilgilerinizi ekleyin
([TMDB API ayarları](https://www.themoviedb.org/settings/api) sayfasındaki **API Read Access Token** gerekir):

```env
NUXT_TMDB_API_KEY=<api-key>
NUXT_TMDB_TOKEN=<api-read-access-token>
```

## Çalıştırma

```bash
pnpm dev       # geliştirme sunucusu: http://localhost:3000
pnpm build     # production build
pnpm preview   # build'i önizleme
pnpm lint      # eslint
```
