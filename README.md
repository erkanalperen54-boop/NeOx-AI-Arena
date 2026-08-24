# NeOx AI Arena

NeOx AI Arena, Minecraft ajanlarının dünyayı sunucunun ham durumundan değil;
görme, işitme, kendi envanteri, sohbet ve eylem sonuçlarından oluşan sınırlı bir
algı üzerinden deneyimlemesini amaçlayan deneysel bir Forge projesidir.

Ana fikir basit: LLM yüksek seviyeli karar verir (`girişi koru`, `takip et`,
`yardım iste`); nişan, yol bulma ve yakın tehlikeye tepki gibi zaman kritik işler
yerel Minecraft kodunda kalır. Model hiçbir zaman entity listesi, oyuncu
koordinatları, chunk/NBT verisi veya gizli envanter almaz.

> **Durum: deneysel iki-elit-ajan alfa / `0.4.0-alpha.1`.** Avcı (ChatGPT) ve
> Kartal (Gemini) rolleri, özel takım kanalı ve sabit TaCZ `1.1.8-hotfix` savaş
> adaptörü çalışır;
> yine de gerçek modpack smoke/soak testi gereklidir. Kalıcı uzun süreli hafıza,
> gelişmiş ses simülasyonu ve patlayıcı/taret eylemleri tamamlanmış değildir.

## Platform varsayımı

İlk yapılandırma şu sürümlere sabitlenmiştir:

- Minecraft `1.20.1`
- Minecraft Forge `47.4.10`
- Java toolchain `17`
- Protokol `1.0`

Bu seçim `modlist.html` içindeki mod adlarından hareketle yapılmış bir geliştirme
varsayımıdır. Dosya bir CurseForge manifesti değildir; mod sürümlerini, loader
türünü ve bağımlılık çözümünü kanıtlamaz. Gerçek oyun profiliniz farklıysa önce
launcher/CurseForge instance exportundaki `manifest.json` ile sürümleri doğrulayın.

Sürümü değiştirmek için:

1. `gradle.properties` içindeki `minecraft_version`, `forge_version`, mapping ve
   sürüm aralıklarını birlikte güncelleyin.
2. `forge-mod/build.gradle` içindeki Forge bağımlılığı ve run yapılandırmasını
   kontrol edin.
3. Java sürümünü Minecraft hedefiyle eşleştirin. Minecraft 1.20.1 Forge için bu
   proje Java 17 kullanır; daha yeni Minecraft sürümleri Java 21 isteyebilir.
4. TaCZ ve tüm addonların **aynı Minecraft/loader sürümüne ait tam dosyalarını**
   yeniden kilitleyin.
5. `./gradlew clean verifyAll` ve ardından gerçek modpack ile `runClient`/
   `runServer` smoke testi çalıştırın.

Yalnızca sürüm numarasını değiştirmek yeterli değildir. Forge event API’leri,
mappings, TaCZ API’si ve bazı modların client/server davranışı sürümler arasında
değişebilir.

## Mimari

```mermaid
flowchart LR
    W[Forge dünyası] --> P[Algı güvenlik duvarı]
    P --> C[Ajan yöneticisi]
    C -->|sanitize edilmiş DecisionRequest| B[Yerel bridge]
    B --> M[Mock / model sağlayıcısı]
    M -->|DecisionResponse| V[Eylem doğrulayıcı]
    V --> R[Yerel intent ve refleks sistemi]
    R --> W
```

Gradle modülleri tek yönlü bağımlıdır:

- `common`: Minecraft ve sağlayıcıdan bağımsız protokol/domain kayıtları.
- `forge-mod`: dünya otoritesi, algı, ajan yaşam döngüsü, eylem doğrulama ve
  Forge komutları.
- `bridge`: API anahtarlarını taşıyan, loopback üzerinde çalışan ayrı karar
  servisi. Forge dünyasına doğrudan erişmez.

Ayrıntılar için [mimari](docs/ARCHITECTURE.md),
[protokol](docs/PROTOCOL.md) ve [algı](docs/PERCEPTION.md) belgelerine bakın.

## Hızlı başlangıç

### Gereksinimler

- Java 17 JDK. Gradle toolchain eksik JDK’yı indirebilir; oyun çalıştırma
  ortamının da Java 17 kullandığını doğrulayın.
- POSIX uyumlu bir kabuk (`sh`, `dash`, `bash` veya `zsh`). Windows üzerinde
  Gradle komutları için `gradlew.bat`; yardımcı scriptler için WSL/Git Bash
  kullanılabilir.
- İnternet erişimi (ilk Gradle/Forge bağımlılık çözümü ve gerçek model
  sağlayıcıları için).
- Test edilecek Forge 1.20.1 instance’ının mutlak yolu.

### 1. Derle ve test et

```sh
./gradlew verifyAll
```

Mod ve bridge artefact’larını ayrı ayrı üretmek için:

```sh
./gradlew :forge-mod:build :bridge:fatJar
```

İlk indirme uzun sürebilir. Global Gradle gerekli değildir; repository Gradle
Wrapper kullanılmalıdır.

### 2. Bridge yapılandır

Bridge mock sağlayıcıyla API anahtarı olmadan geliştirilebilir. OpenAI Responses,
Gemini Interactions ve xAI Responses adaptörleri de bu alfada vardır; bir gerçek
sağlayıcının etkin olması için hem API key hem model adı gerekir. Forge ile
bridge arasındaki tüm yetkili istekler için güçlü bir yerel token kullanın:

```sh
cp .env.example .env
chmod 600 .env
```

`.env` içindeki `NEOX_BRIDGE_TOKEN` değerini en az 32 rastgele karakterle
değiştirin. `run-bridge.sh`, örnekteki herkese açık placeholder uzun olsa bile
onu açıkça reddeder. Örneğin OpenSSL bulunan bir sistemde:

```sh
openssl rand -hex 32
```

Gerçek sağlayıcı kullanılacaksa yalnız gerekli anahtarı `.env` içine ekleyin.
Dosya Git tarafından yok sayılır. Anahtarı `gradle.properties`, Minecraft config,
komut satırı argümanı, chat veya log içine yazmayın.

Bridge’i başlatın:

```sh
scripts/run-bridge.sh
```

Script bridge fat JAR’ı yoksa derler, `.env` izinlerini denetler, yalnız izinli
değişkenleri yükler ve varsayılan olarak `127.0.0.1:32145` üzerinde çalıştırır.
Env dosyası shell değildir: satırlar düz `ANAHTAR=değer` biçiminde olmalı;
`export`, quote açılımı ve değişken interpolasyonu yapılmaz. Gerçek process
environment’ında önceden export edilmiş değer dosyadakinden önceliklidir.
Önceden export edilmiş ortam değişkenlerini kullanmak ve `.env` okumamak için:

```sh
NEOX_ENV_FILE=- scripts/run-bridge.sh
```

Forge/Minecraft süreci de aynı `NEOX_BRIDGE_TOKEN` değerini kendi environment’ında
almalıdır. `.env` yalnız bridge scripti tarafından okunur; grafik launcher veya
systemd ile açılan Minecraft’a otomatik aktarılmaz. Tokenı Minecraft komut satırı
argümanı ya da world config’e koymayın; launcher/service secret environment
özelliğini kullanın. Geliştirme terminalinde değeri shell history’ye yazmadan
export edip aynı terminalden `runClient`/`runServer` başlatın.

### 3. Modu instance’a kur

Güvenli kurulum scripti önce modu derler, ardından JAR’ı atomik olarak kopyalar:

```sh
scripts/install-mod.sh /mutlak/yol/CurseForge/Instances/Arena
```

CurseForge instance kökünde `minecraft/`, bazı launcher’larda `.minecraft/`
alt dizini varsa script bunu algılar. Eski bir NeOx JAR’ı bulursa varsayılan olarak
işlemi durdurur. Eski dosyaları `mods/.neoxai-backup/` altına taşıyarak devam etmek
için:

```sh
scripts/install-mod.sh --replace /mutlak/yol/instance
```

Mevcut derlemeyi yeniden kullanmak için `--skip-build` verilebilir.

### 4. Geliştirme instance’ını çalıştır

```sh
./gradlew :forge-mod:runClient
```

Dedicated server denemesi:

```sh
./gradlew :forge-mod:runServer
```

Forge run dizinindeki EULA’yı yalnız okuduktan ve kabul ettikten sonra değiştirin.
TaCZ entegrasyon testleri için launcher profilindeki modların tam sürümlerini run
dizinine kontrollü şekilde ekleyin; `modlist.html` dosyasından otomatik indirme
yapılmaz.

### Sağlayıcı seçimi

İlk alfa ajan id’sinden deterministik sağlayıcı seçer:

| `agentId` içinde | Sağlayıcı | Gerekli env |
|---|---|---|
| `chatgpt` veya `openai` | OpenAI | `OPENAI_API_KEY`, `NEOX_OPENAI_MODEL` |
| `gemini` | Gemini | `GEMINI_API_KEY`, `NEOX_GEMINI_MODEL` |
| `grok` veya `xai` | xAI | `XAI_API_KEY`, `NEOX_XAI_MODEL` |
| Bunların hiçbiri | Deterministik mock | Anahtar gerekmez |

Örneğin API anahtarsız ilk smoke test için `/ai spawn scout`; gerçek sağlayıcı
için `/ai spawn chatgpt`, `/ai spawn gemini` veya `/ai spawn grok` kullanılabilir.
Provider/model availability bridge’in kimlik doğrulamalı readiness endpoint’inde
ve oyun içi status çıktısında incelenebilir. Contract testlerin geçmesi canlı API
hesabının kota, model erişimi veya güncel sağlayıcı politikasını garanti etmez.

## Oyun komutları

Komutlar permission level 2 (operator) gerektirir. `/ai` ve `/neoxai` aynı komut
ağacının iki geçerli alias’ıdır:

```text
/neoxai status
/neoxai list
/neoxai spawn <agentId>
/neoxai spawn -l military
/neoxai gamemode creative <agentId>
/neoxai gamemode survival <agentId>
/neoxai combat <agentId> <true|false>
/neoxai combat -all <true|false>
/neoxai remove <agentId>
/neoxai remove -all
/neoxai pause <agentId>
/neoxai resume <agentId>
/neoxai perception <agentId>
```

`spawn`, komutu veren kaynağın bulunduğu konumda kalıcı ajan entity’si oluşturur.
`perception` yalnız sequence, görünür/son-bilinen temas sayısı ve bridge durumunu
gösterir; ham koordinat dökmez. Bu operatör çıktısı modele gönderilmez.
`/neoxai remove -all` yalnız komut çalıştığı anda yüklü olan NeOx ajanlarını
kaldırır; yüklenmemiş chunk’lardaki eski ajanları kaldırmaz. Eski ajanların
bulunduğu chunk’ları yükleyip komutu yeniden çalıştırmadan yeni elit ekibi
oluşturmayın.

### Askerî senaryo

`/neoxai spawn -l military`, yaratıcı hazırlık modunda yalnız iki kalıcı elit
ajan oluşturur:

- `hunter_chatgpt` — **Avcı (ChatGPT)** / OpenAI: taarruz ve kazı uzmanı;
- `eagle_gemini` — **Kartal (Gemini)** / Gemini: keşif, overwatch ve tahkimat uzmanı.

İkisi de 100 can, hızlı netherite zırh/alet ve sınırlı inşa erzağıyla hazırlanır.
Oyuncunun yere bıraktığı TaCZ silahı hemen elde tutulur; adaptör yalnız uyumlu
olduğu doğrulanan şarjör ve mühimmatı hazırlar. 14 chunk (224 blok) algı üst
sınırı, görüş hattı ve opaque algı referansları korunur.

Hazırlık tamamen sunucu otoritesindedir: Avcı, seçilmiş doğal arazide sabit bir
giriş, aşağı inen merdiven ve yeraltı odasını gerçekten kazar; Kartal kazı
tamamlanana kadar sabit gözetleme noktasını tutar, ardından taş-tuğla duvarları,
giriş kemerini ve kalıcı ışıkları yerleştirir. Plan dünya bloklarından yeniden
hesaplandığı için save/reload sonrasında idempotent biçimde devam eder. Model
cevabı bu navigation, ekipman veya build sırasını veto edemez; rastgele dolaşma
ve rastgele blok yerleştirme yoktur. `/neoxai list`, kırılan/yerleştirilen blok,
envanter ve `bunker=<tamamlanan>/<toplam>` ilerlemesini gösterir.

Komut, güvenli ve tamamen yüklü bir doğal bunker footprint'i bulamazsa hiçbir
ajan oluşturmaz. Ayrıca yüklü herhangi bir NeOx ajanı varken ikinci elit ekip
yaratmaz; önce açıkça `/neoxai remove -all` kullanılması gerekir. Eski dünyadaki
komutan/keskin nişancı/piyade NBT rolleri otomatik silinmez: saldırı ve hareketi
kapalı `retired_military` standby rolüne geçirilir ve listede görünür kalır.

Savaş iki ayrı kapıyla başlar:

1. `/neoxai combat -all true` iki elit ajanı tartışmasız sunucu emriyle
   silahlandırır;
   `ARMED / WAITING_TRIGGER` sonucu verir ve saldırıyı başlatmaz.
2. Oyuncu sohbetine `Savaş Başlasın` veya isteğe bağlı `@NeOxAI` önekiyle
   `@NeOxAI Savaş Başlasın` yazılması savaşı başlatır ve mesajı yazan oyuncuyu
   hedef yapar. Önekten sonraki ayraç ve sondaki noktalama isteğe bağlıdır;
   büyük/küçük harf ve çevreleyen boşluklar toleranslıdır. Fazladan sözcükler ve
   `@NeOxQI` gibi ad yazım hataları reddedilir. Sinyal, arm komutundan hemen önce
   verilirse oturum içinde latch'lenir.

`/neoxai combat -all false` iki elit ajanı derhal ayırır. Sinyal öncesinde ajanlar
oyuncudan mesafe korur; Avcı yeraltı girişini, merdiveni ve odayı kazar, Kartal
gözetleme noktasını tutup bunker tahkimatını tamamlar. Normal
model konuşmaları özel takım kanalındadır; adreslenmiş oyuncu mesajına yalnız bir
temsilci genel sohbette yanıt verir.

## Proje durumu

| Alan | Bu alfa iskeletindeki durum | Sonraki kabul ölçütü |
|---|---|---|
| Çok modüllü Gradle ve Java 17 | Tamamlandı | CI üzerinde temiz `verifyAll` |
| Sürümlü DTO, validator, bounded memory ve görev FSM/ledger | Tamamlandı | Kalıcılık/migration ve golden geriye uyumluluk |
| Loopback HTTP bridge, auth, mock ve üç gerçek provider adaptörü | Tamamlandı | Kullanıcı credential’larıyla opt-in canlı smoke test |
| Bridge contract/security/concurrency testleri | Tamamlandı | Sağlayıcı API değişikliklerine düzenli fixture güncellemesi |
| Forge ajan entity/runtime ve `/ai`/`/neoxai` komutları | İki elit ajan alfa profili hazır | Gerçek instance’ta bunker spawn/save/reload smoke testi |
| Async algı → bridge → validator → action döngüsü | Tamamlandı (MVP) | İki elit ajanlı E2E ve stale callback GameTest’i |
| Görüş güvenlik duvarı, raycast, quantization ve opaque ref | Temel uygulama hazır | Occlusion/TTL/anti-leak GameTest kapsamı |
| Elit koordinasyon, hazırlık, bunker kazısı/tahkimatı ve refleks | Deterministik Avcı/Kartal görevleri hazır | Uzun TPS soak ve daha geniş hazard matrisi |
| İşitme | Sonraki aşama | Sunucu ses event’i, occlusion ve confidence |
| Eşya/recipe araştırma araçları | Sonraki aşama | Registry cache ve bounded query round |
| ChatGPT, Gemini ve Grok provider adaptörleri | Contract testli | Canlı hesap smoke testleri, kullanım/maliyet telemetrisi |
| Görev koordinasyonu | In-memory consent-aware ledger hazır | Dünya bazlı kalıcılık ve revision/CAS |
| Katmanlı hafıza | Bounded in-memory store hazır | Redacted persistence, özetleme ve migration |
| TaCZ savaşı | `1.1.8-hotfix` için reflection adaptörü, ammo/reload/fire/çift FF kapısı | Gerçek modpack silahlarıyla client smoke ve soak |
| Dünya olay/audit kaydı | Redacted, dönen JSONL hazır | Replay aracı, TPS ve maliyet ölçümü |

“Tamamlandı” bir alanın tüm ürün vizyonunu kapsadığı anlamına gelmez; yalnız bu
alfa dikey diliminde derlenebilir bir sözleşme veya çalışan temel yol bulunduğunu
ifade eder.

## Test yaklaşımı

Tüm modüller:

```sh
./gradlew verifyAll
```

Tek modül:

```sh
./gradlew :common:test
./gradlew :bridge:test
./gradlew :forge-mod:test
```

Forge’a bağlı davranışlar için unit test tek başına yeterli değildir. Görüş
occlusion’ı, stale target, server-thread sınırı ve modlar arası davranış için
GameTest veya gerçek `runServer` smoke testi gerekir. Önerilen güvenlik ve
performans matrisi [algı](docs/PERCEPTION.md) ve
[eylemler](docs/ACTIONS.md) belgelerinde yer alır.

## Sorun giderme

- **`Unsupported class file` veya Java hatası:** `java -version` ile Java 17’yi
  doğrulayın; launcher’ın seçtiği Java, terminaldekinden farklı olabilir.
- **Forge sürüm uyuşmazlığı:** `gradle.properties`, `mods.toml`, Minecraft
  instance’ı ve TaCZ JAR’larının aynı 1.20.1/47.x hattında olduğunu doğrulayın.
- **Bridge 401/403:** Forge tarafı ile bridge aynı `NEOX_BRIDGE_TOKEN` değerini
  kullanmalıdır. Tokenı loga basmayın; şüphedeyseniz yenileyin.
- **Bridge bağlantısı yok:** `NEOX_BRIDGE_BIND=127.0.0.1` ve portun boş olduğunu
  kontrol edin. Remote bind açmak önerilmez.
- **Duplicate mod:** `mods/` altında yalnız bir NeOx sürümü bırakın. Kurulum
  scripti eski sürümleri otomatik silmez; `--replace` ile geri alınabilir şekilde
  yedekler.
- **Elit ekip spawn olmuyor:** önce `/neoxai list` ile yüklü eski/yeni ajanları
  kontrol edin ve bilinçli olarak `/neoxai remove -all` çalıştırın. Bu komut
  yalnız yüklü ajanları kaldırdığı için eski ajanların bulunduğu chunk’ları da
  yükleyip gerekirse komutu tekrarlayın. Açık doğal
  araziye, dünya spawnından ve sıvı/yapılardan uzağa geçip yeniden deneyin.
- **Bunker kazılmıyor:** `mobGriefing=true` olmalı. Hedef iş yüzünden en az 18
  blok uzaklaşın; 18–36 bloktan gözlem yapmak çalışmayı durdurmaz. `/neoxai list`
  içindeki `task`, `mining`, `mined`, `placed` ve `bunker` alanlarını izleyin.
- **Audit dosyası oluşmuyor:** `/neoxai status` içinde `audit=active` arayın;
  dünya klasöründeki `neoxai-logs/` izinlerini ve `[audit] enabled=true` ayarını
  kontrol edin.

## Belgeler

- [Mimari](docs/ARCHITECTURE.md)
- [Yerel protokol](docs/PROTOCOL.md)
- [Algı ve anti-cheat sınırı](docs/PERCEPTION.md)
- [Eylemler ve refleksler](docs/ACTIONS.md)
- [Hafıza](docs/MEMORY.md)
- [Görevler](docs/TASKS.md)
- [TaCZ entegrasyonu](docs/TACZ.md)
- [Dünya audit logları](docs/AUDIT_LOGGING.md)
- [Güvenlik politikası](SECURITY.md)

## Lisans

Proje [MIT](LICENSE) lisanslıdır. Minecraft, Forge, TaCZ ve modpack’teki diğer
modların kendi lisansları geçerlidir; bu repository onların JAR veya assetlerini
dağıtmaz.
