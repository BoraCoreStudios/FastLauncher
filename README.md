# ⚡ FastLauncher

Android için Minecraft: Java Edition başlatıcısı. **Beta** sürümdür.

[**APK indir**](https://github.com/BoraCoreStudios/FastLauncher/releases) · [Modrinth](https://modrinth.com/user/BoraCoreStudios) · [CurseForge](https://www.curseforge.com/members/boracorestudios/projects) · [Gizlilik politikası](PRIVACY_POLICY.md)

## Özellikler

- Turuncu–lacivert arayüz, yeni logo ve ana ekran
- Video ayarlarında kolay erişilen Vulkan sürücüsü menüsü (Adreno için kendi AdrenoTools sürücünü ekleyebilirsin)
- Türkçe çeviri eklemeleri
- Tabletlerde dönük ekran sorununa karşı yeni kurulumlarda "Alternatif yüzey işleyicisi" kapalı gelir

## Kurmadan önce

- Dünyalarını yedekle.
- Uyumsuz bir sürücü oyunu çökertebilir. Sorun olursa yerleşik sürücüye dön ve "Sistem Vulkan sürücüsünü kullan" seçeneğini kapat.

## Sorun bildirme

[Issues](https://github.com/BoraCoreStudios/FastLauncher/issues) sayfasında ne yaptığını, cihazını ve Minecraft sürümünü yaz; mümkünse `latestlog.txt` dosyasını ekle. Günlükte kişisel bilgi olmadığını kontrol et.

## Derleme

Her push'ta [`imzali-apk.yml`](.github/workflows/imzali-apk.yml) GitHub Actions üzerinde imzalı APK derler. APK, ilgili çalışmanın **imzali-apk** çıktısından indirilir. FastLauncher'a özel değişikliklerin çoğu derleme sırasında bu dosyadan uygulanır. Mesa kütüphaneleri resmi MojoLauncher APK'sından alınır.

## Lisans ve teşekkür

FastLauncher, [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) tabanlı [MojoLauncher](https://github.com/MojoLauncher/MojoLauncher) projesinden türetilmiştir ve [GNU LGPLv3](LICENSE) ile lisanslanmıştır. Mojang, Microsoft veya MojoLauncher'ın resmi ürünü değildir.

### Üçüncü taraf bileşenler

- [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher): LGPLv3
- Android Support Libraries: Apache 2.0
- [Holy GL4ES](https://github.com/artdeell/gl4es_extra_extra/): MIT
- [OpenJDK](https://github.com/PojavLauncherTeam/openjdk-multiarch-jdk8u): GPLv2
- [GLFW](https://github.com/MojoLauncher/glfw): zlib
- [SDL](https://github.com/MojoLauncher/MojoSDL): zlib
- [LWJGL2-GLFW](https://github.com/MojoLauncher/lwjgl2-glfw): BSD 3-Clause
- [LWJGL3](https://github.com/LWJGL/lwjgl3): BSD 3-Clause
- [mojoexec](https://github.com/MojoLauncher/mojoexec): MIT
- [Mesa](https://gitlab.freedesktop.org/mesa/mesa): MIT
- [pro-grade](https://github.com/pro-grade/pro-grade): Apache 2.0
- [Authlib-Injector](https://github.com/yushijinhun/authlib-injector): AGPL-3.0
- [OpenAL Soft](https://github.com/kcat/openal-soft/): LGPL ve değiştirilmiş PFFFT lisansı
- [Oboe](https://github.com/google/oboe): Apache 2.0
- Minecraft avatarları için [Mineskin](https://mineskin.eu/)
