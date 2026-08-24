# Güvenlik Politikası

NeOx AI Arena erken alfa durumundadır. Bu belge hem API anahtarlarının korunması
hem de “model dünyayı yalnız duyuları üzerinden görür” güvenlik özelliği için
tehdit sınırını tanımlar.

## Desteklenen sürümler

| Sürüm | Güvenlik güncellemesi |
|---|---|
| `main` / `0.1.x-alpha` | En iyi gayretle |
| Daha eski snapshot ve yerel forklar | Desteklenmiyor |

Henüz kararlı sürüm veya geriye dönük güvenlik yaması taahhüdü yoktur. Bir
deney dünyasını açmadan önce yedek alın.

## Güvenlik hedefleri

Sistem şu özellikleri korumayı hedefler:

1. Model sağlayıcısına yalnız izinli, kayıplı algı projeksiyonu gönderilir.
2. Mutlak koordinat, entity UUID/id, chunk/NBT, gizli envanter ve komut geçmişi
   model protokolüne doğrudan girmez.
3. Bir model kararı Minecraft dünyasında uygulanmadan önce sunucu tarafında,
   güncel dünya durumuyla doğrulanır.
4. API anahtarları Forge modunda, world save’de, repository’de veya normal
   loglarda tutulmaz; yalnız yerel bridge sürecinde bulunur.
5. Eski, tekrar oynatılmış veya başka dünya/ajana ait kararlar reddedilir.
6. Bridge varsayılan olarak yalnız loopback arayüzünde ve paylaşılan güçlü bir
   token ile dinler.

Bu hedef “model hiçbir zaman yaklaşık konum çıkaramaz” garantisi değildir. Bir
ajan gördüğü yönleri, geçen süreyi ve kendi hareketlerini kullanarak tahminde
bulunabilir. Güvence; gizli durumun doğrudan verilmemesi ve tüm eylemlerin
otoritatif doğrulamadan geçmesidir.

## Güven sınırları

- **Forge dünyası güvenilir otoritedir.** Kesin konum ve entity kimliği yalnız
  burada yaşar.
- **Algı güvenlik duvarı güvenilir kod tabanıdır.** Dış DTO üretmeden önce
  menzil, görüş konisi, raycast, görünürlük ve TTL uygular.
- **Yerel bridge sınırlı güvenilir aracıdır.** Secret taşır ancak dünyaya doğrudan
  erişmez; yalnız sürümlü protokol alıp verir.
- **Model sağlayıcısı ve model çıktısı güvenilmezdir.** Çıktı bir öneridir, komut
  değildir.
- **Oyuncu chat’i ve modlardan gelen metin güvenilmez girdidir.** Prompt
  injection içerebilir.
- **Diğer modlar güvenlik sınırının dışındadır.** Bir coremod/mixin dünya veya
  network verisini sızdırabilir; NeOx bunu bütünüyle engelleyemez.

## Başlıca tehditler ve kontroller

| Tehdit | Zorunlu kontrol |
|---|---|
| API anahtarının Git/log/chat’e sızması | `.env` ignore, `0600` izin, redaction, anahtarın yalnız bridge’te okunması |
| Koordinat/UUID’nin DTO veya hata metnine sızması | Dışarı özel DTO’lar, opaque `perceptRef`, anti-leak golden/property testleri |
| Oyuncu chat’inden prompt injection | Chat’i veri delimiter’ı içinde tutma, tool allowlist, tüm eylemleri server-side doğrulama |
| Sahte veya replay bridge cevabı | Bearer token, `requestId`, `worldSessionId`, observation sequence ve TTL |
| Başka ajanın hedef referansını kullanma | Ajan kapsamlı handle registry; agent/world eşleşmesi |
| Modelin görülmeyen hedefe saldırması | Güncel perception evidence, range/visibility/friendly-fire kontrolü |
| Bridge’in LAN/Internet’e açılması | `127.0.0.1` bind; açık opt-in olmadan remote bind yok |
| İstek seli, API maliyeti veya TPS düşüşü | Ajan başına tek in-flight, global limit, timeout, backoff, tick/raycast bütçesi |
| Secret’ın exception dump’ına girmesi | Header/body redaction; provider cevabını ve env’i ham loglamama |
| Zararlı `.env` içeriğinin shell çalıştırması | `run-bridge.sh` dosyayı source/eval etmez; yalnız izinli anahtarları düz değer olarak okur |
| Bağımlılık/supply-chain riski | Wrapper ve bağımlılık sürümlerini pinleme; CI; yayın öncesi checksum/dependency review |

## Güvenli kurulum

1. `.env.example` dosyasını `.env` olarak kopyalayın ve iznini sınırlayın:

   ```sh
   cp .env.example .env
   chmod 600 .env
   ```

2. En az 32 rastgele karakterli, yalnız bu instance için kullanılan bir
   `NEOX_BRIDGE_TOKEN` üretin.
3. Yalnız kullandığınız sağlayıcının API anahtarını ekleyin. Aynı anahtarı başka
   servislerle paylaşmayın; mümkünse harcama/rate limit koyun.
4. `NEOX_BRIDGE_BIND=127.0.0.1` değerini koruyun. Docker/VM içinden erişim için
   bridge’i `0.0.0.0` üzerinde açmak yerine loopback port forwarding veya yerel
   proxy ile karşılıklı kimlik doğrulama kullanın.
5. `.env`, `logs/`, crash report, world save ve config dosyalarını paylaşmadan
   önce secret ve kişisel chat içeriği açısından inceleyin.
6. Sunucuyu ayrı, düşük yetkili bir işletim sistemi kullanıcısıyla çalıştırın.

Env dosyası düz `ANAHTAR=değer` formatındadır; script dosyayı shell olarak source
etmez. `export`, command substitution ve quote açılımı desteklenmez. Minecraft
süreci shared tokenı ayrıca güvenli process environment’ından almalıdır.

`scripts/run-bridge.sh`, group/other tarafından okunabilen env dosyasını ve
loopback dışı bind’i ve `.env.example` içindeki bilinen placeholder tokenı
varsayılan olarak reddeder. Bu kontroller bridge’in kendi uygulama doğrulamasının
yerine geçmez; savunma katmanıdır.

## API anahtarı olayı

Bir anahtarın sızdığından şüpheleniyorsanız:

1. İlgili sağlayıcı panelinden anahtarı derhal iptal edin.
2. Yeni anahtar ve yeni `NEOX_BRIDGE_TOKEN` üretin.
3. Git geçmişi, CI artefact’ı, log ve crash reportlarını inceleyin. Dosyayı son
   commit’ten silmek geçmişten silmez.
4. Sağlayıcı kullanım/maliyet kayıtlarında beklenmedik istek arayın.
5. Olay koordinat veya world verisi sızıntısı içeriyorsa etkilenen deney
   kayıtlarını güvenilmez sayın.

## Log ve deney verisi

Güvenli audit kaydı kararın kendisini değil şu bilgileri önceliklendirir:

- protokol ve persona sürümü;
- opaque istek/ajan kimliği;
- sanitize edilmiş observation;
- istenen action tipi ve validator sonucu;
- süre, token/maliyet toplamı ve hata sınıfı.

Authorization header, API anahtarı, ham provider request/response, kesin dünya
konumu, entity UUID/NBT ve gereksiz chat geçmişi kaydedilmemelidir. Hata mesajları
modele güvenli failure code vermeli; `BlockPos` veya stack trace göndermemelidir.

## Güvenlik testi asgari seti

- Her serialize `DecisionRequest` içinde `x`, `y`, `z`, `pos`, `uuid`,
  `entityId`, `nbt` ve `chunk` alanlarının yokluğunu denetleyen test.
- Duvar arkası, görüş konisi dışı ve menzil dışı entity GameTest’leri.
- Başka ajan, başka world session, süresi dolmuş ref ve eski observation response
  reddi.
- Bozuk/çok büyük JSON, bilinmeyen action, timeout ve 429 davranışı.
- Loglarda sentinel API key bulunmadığını doğrulayan test.
- Friendly-fire, mühimmat, menzil ve refleks önceliği testleri savaş eklenmeden
  önce zorunludur.

## Açıkça kapsam dışı

- Zararlı veya tamamen ele geçirilmiş Minecraft sunucusu/işletim sistemi.
- Aynı JVM’de çalışan kötü niyetli üçüncü taraf modun veri okuması.
- Modelin izinli gözlemlerden akıl yürüterek yaklaşık dünya bilgisi çıkarması.
- Sağlayıcının kendi altyapı ve veri saklama politikaları.
- İnternet üzerinden bridge servisi barındırma. Mevcut protokol bunun için
  tasarlanmamıştır.

## Güvenlik açığı bildirme

Koordinat/secret sızıntısı, action validator bypass, yetkisiz bridge erişimi veya
uzaktan kod çalıştırma şüphesini herkese açık issue içinde PoC ve anahtarla
paylaşmayın. Repository barındırıcısının **Security / private vulnerability
reporting** kanalını kullanın; bu kanal yoksa maintainer ile özel bir kanal
oluşturun.

Rapora etkilenen commit/sürüm, yeniden üretme adımları, beklenen-gözlenen sonuç ve
zararı göstermeye yetecek kadar redacted kanıt ekleyin. Gerçek API anahtarı,
oyuncu kişisel verisi veya indirilebilir zararlı world eklemeyin.
