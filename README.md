# cws: C sayfalarıyla çalışan HTTP/3 web sunucusu

`public/` dizinindeki `.c` dosyaları PHP dosyaları gibi çalışır: sunucu bir sayfa
istendiğinde kaynağın değişip değişmediğine bakar (varsayılan en fazla 60 saniyede
bir, OPcache'in `revalidate_freq` ayarı gibi), değiştiyse arka planda derler ve yeni
sürümü yükler. Sayfalar `web.h` içindeki PHP tarzı yardımcıları kullanır
(`get()`, `post()`, `cookie()`, `echo()`, `json_send()` ...).

- **HTTP/3 (QUIC)** UDP üzerinden, **HTTPS/1.1** TCP üzerinden aynı portta. HTTPS
  yanıtları `Alt-Svc` başlığı taşır; tarayıcı bunu görünce HTTP/3'e geçer.
- **Sertifika** yoksa sunucu açılışta kendi yerel sertifika otoritesini (CA) ve
  sunucu sertifikasını üretir, kendisi kullanır. Let's Encrypt gibi dış bir
  sertifika verilirse onu kullanır ve dosya yenilendiğinde yeniden başlatmadan yükler.
- **Düz HTTP** portu HTTPS'e yönlendirir ve Let's Encrypt doğrulama dosyalarını sunar.

## Kurulum (Debian / Ubuntu)

```sh
sudo apt install build-essential pkg-config libgnutls28-dev curl xz-utils
make deps      # ngtcp2 ve nghttp3'ü resmî sürüm arşivlerinden ./deps altına derler
make           # ./cws oluşur
```

`make deps` sisteme bir şey kurmaz; her şey proje içindeki `deps/` dizinine gider.
Dağıtımınızdaki `libngtcp2-dev` en az 1.x ise `make deps` adımını atlayabilirsiniz
(Ubuntu 24.04'teki 0.12 sürümü eski). Diğer bir kurulum yeri için `make H3_PREFIX=/yol`.

HTTP/3 testleri için ngtcp2'nin örnek istemcisini de derlemek isterseniz:
`sudo apt install libev-dev && ISTEMCI=1 sh scripts/deps.sh` (istemci `deps/bin/gtlsclient`).

## Çalıştırma

```sh
./cws --dev          # geliştirme: değişiklikler 1 sn içinde, derleme hataları tarayıcıda
./cws                # üretim: değişiklik kontrolü 60 sn'de bir
```

Ardından https://localhost:8443 adresini açın. İlk açılışta `sertifika/` dizini
oluşur:

| Dosya | Ne işe yarar |
|---|---|
| `sertifika/ca.pem` | Yerel sertifika otoritesi. Tarayıcıya güvenilir olarak eklenecek dosya bu. |
| `sertifika/ca-anahtar.pem` | CA'nın özel anahtarı (0600). Paylaşmayın. |
| `sertifika/sunucu.pem`, `sunucu-anahtar.pem` | Sunucunun kullandığı sertifika (397 gün). Süresi 30 günden az kalınca ya da `--hosts` değişince kendiliğinden yenilenir. |

Tarayıcının uyarı vermemesi için `ca.pem`'e güvenin:

```sh
# sistem geneli (curl, wget ...)
sudo cp sertifika/ca.pem /usr/local/share/ca-certificates/cws-yerel.crt && sudo update-ca-certificates
# Chrome / Chromium: Ayarlar > Gizlilik ve güvenlik > Güvenlik > Sertifikaları yönet > Yetkililer > İçe aktar
# Firefox: Ayarlar > Gizlilik ve Güvenlik > Sertifikaları göster > Yetkililer > İçe aktar
```

Tarayıcılar HTTP/3'e ancak sertifikaya güvendikten ve `Alt-Svc` başlığını bir kez
gördükten sonra geçer; ilk istek HTTPS/1.1 ile gelir, sonrakiler HTTP/3 ile.
Sayfaların alt bilgisinde hangi protokolle geldiği yazar. Chrome'da hemen denemek
için: `google-chrome --origin-to-force-quic-on=localhost:8443 https://localhost:8443`.

Başka bir ad ya da IP için: `./cws --hosts "ornek.local,192.168.1.20"`.

### Komut satırı seçenekleri

| Seçenek | Varsayılan | Açıklama |
|---|---|---|
| `-r, --root` | `public` | Site dizini |
| `-p, --port` | `8443` | HTTPS + HTTP/3 portu (TCP ve UDP) |
| `-H, --http-port` | `8080` | Düz HTTP; HTTPS'e yönlendirir, `0` kapatır |
| `-b, --bind` / `-6, --bind6` | `0.0.0.0` / `::` | Dinlenecek adresler (`-6 ""` IPv6'yı kapatır) |
| `-w, --workers` | çekirdek sayısı | İşçi süreç sayısı |
| `-t, --revalidate` | `60` (dev: `1`) | Kaynak değişikliği kontrol aralığı, saniye |
| `-d, --dev` | kapalı | Geliştirme kipi |
| `-l, --access-log` | kapalı | Her isteği yaz |
| `-c, --cert` / `-k, --key` | yok | Dış sertifika (ör. Let's Encrypt) |
| `-C, --cert-dir` | `sertifika` | Otomatik sertifika dizini |
| `-n, --hosts` | `localhost,127.0.0.1,::1` | Otomatik sertifikadaki adlar |
| `-a, --acme-dir` | `acme` | `/.well-known/acme-challenge/` dosyaları |
| `--cache` | `.cws-cache` | Derlenmiş sayfalar |
| `--cc`, `--cflags` | `cc`, `-O2 -g0 -pipe` | Sayfa derleyicisi ve bayrakları |
| `--libs` | boş | Sayfalara bağlanacak kütüphaneler, ör. `"-lsqlite3 -lm"` |
| `--no-precompile` | | Açılışta sayfaları önceden derleme |
| `--max-body` | 8 MB | En büyük istek gövdesi |

## Sayfa yazma

```c
/* public/merhaba.c  ->  https://localhost:8443/merhaba?ad=Aytaç */
#include "web.h"

PAGE(merhaba) {
    const char *ad = get("ad");
    echo("<h1>Merhaba %s</h1>", ad ? ad : "dünya");   /* %s otomatik HTML kaçışlı */
}
```

Adres eşleme: `/merhaba` → `merhaba.c` ya da `merhaba.chtml`; `/` ile biten adres →
`index.c`, `index.chtml`, `index.html`. Diğer dosyalar (css, js, resim, html)
statik olarak sunulur. `.c`, `.h`, `.chtml` kaynakları ve adı `.` ile başlayan
dosyalar hiçbir zaman sunulmaz.

### web.h özeti

| Konu | Fonksiyonlar |
|---|---|
| İstek | `method()`, `path()`, `query_string()`, `get(ad)`, `get_int(ad, vars)`, `post(ad)`, `post_int`, `param(ad)` (önce POST), `cookie(ad)`, `req_header("user-agent")`, `body(&uzunluk)`, `client_ip()`, `protocol()`, `is_post()`, `now_ms()` |
| Yanıt | `status(404)`, `header("X-Ad: değer")`, `content_type("text/plain")`, `set_cookie(ad, değer, saniye)`, `redirect(url)` |
| Çıktı | `echo(fmt, ...)` (%s kaçışlı), `raw(fmt, ...)` (kaçışsız), `echo_s(metin)`, `write_raw(veri, n)`, `esc(metin)`, `url_encode(metin)` |
| Bellek | `alloc(n)`, `sdup(s)`, `sfmt(fmt, ...)`, `str_new/str_cat/str_catf`: istek bitince kendiliğinden silinir, `free()` gerekmez |
| JSON | `json_obj()`, `json_arr()`, `json_set_str/int/num/bool/null`, `json_set`, `json_push_*`, `json_encode`, `json_send` |

Çerezler `Path=/; HttpOnly; Secure; SameSite=Lax` ile gönderilir.

### Ortak başlıklar

`public/_sablon.h` gibi bir başlığı sayfalardan `#include "_sablon.h"` ile
kullanabilirsiniz. Sunucu derleyicinin bağımlılık listesini tutar; başlık
değişince onu kullanan tüm sayfalar yeniden derlenir.

### .chtml şablonları

PHP'ye benzer söz dizimi; sunucu şablonu C'ye çevirip derler:

```
<?top #include "_sablon.h" ?>          dosyanın başına giden C (include, yardımcılar)
<?c for (int i = 0; i < 3; i++) { ?>   sayfa fonksiyonu içinde C
  <li><?= ad ?></li>                    kaçışlı metin (echo_s)
  <li><?=%d sayi ?></li>                printf biçimi ile
<?c } ?>
```

Örnek: `public/urunler.chtml`. Derleme hataları `.chtml` dosyasının satır
numarasıyla gösterilir.

### Bilinmesi gerekenler

- Sayfalar sunucu sürecinin içinde yerel kod olarak çalışır; bu yüzden çok hızlıdır
  ama bir sayfadaki bellek hatası o işçi süreci düşürür (ana süreç işçiyi hemen
  yeniden başlatır). `public/` dizinine yalnızca güvendiğiniz kodu koyun.
- Global değişkenler her işçide ayrıdır ve sayfa yeniden derlenince sıfırlanır.
  Kalıcı veri için çerez, dosya ya da veritabanı kullanın.
- Üretim kipinde kaynak değişince, yeni sürüm derlenirken eski sürüm hizmet vermeye
  devam eder; derleme hata verirse eski sürüm kalır ve hata günlüğe yazılır.
  Geliştirme kipinde istek yeni derlemeyi bekler ve hata tarayıcıda gösterilir.

## Gerçek alan adı ve Let's Encrypt

Bu proje Let's Encrypt'e kendi başına kayıt olmaz; bunun için yaygın ve güvenilir
`certbot` aracını kullanın. cws, doğrulama dosyalarını düz HTTP portundan sunar ve
yenilenen sertifikayı 30 saniye içinde kendiliğinden yükler.

1. Alan adınızın DNS kaydı sunucuyu göstersin. Güvenlik duvarında **TCP 80, TCP 443
   ve UDP 443** açık olsun (HTTP/3 için UDP 443 şart).
2. Sunucuyu 80/443'te başlatın (otomatik sertifika ile):
   ```sh
   sudo setcap cap_net_bind_service=+ep ./cws     # root olmadan 80/443 dinlemek için
   ./cws -p 443 -H 80 -a /srv/cws/acme --hosts ornek.com
   ```
3. Sertifikayı alın (webroot yöntemi, sunucu çalışırken):
   ```sh
   sudo apt install certbot
   sudo certbot certonly --webroot -w /srv/cws/acme -d ornek.com -d www.ornek.com
   ```
4. cws'yi bu sertifikayla çalıştırın:
   ```sh
   ./cws -p 443 -H 80 -a /srv/cws/acme \
         -c /etc/letsencrypt/live/ornek.com/fullchain.pem \
         -k /etc/letsencrypt/live/ornek.com/privkey.pem
   ```
   `privkey.pem` yalnızca root tarafından okunabilir. cws'yi root olmayan bir
   kullanıcıyla çalıştırıyorsanız, certbot'a dosyaları kopyalayan bir yenileme
   kancası ekleyin (ör. `/etc/letsencrypt/renewal-hooks/deploy/cws.sh` içinde
   `install -o cws -m 600 $RENEWED_LINEAGE/privkey.pem /srv/cws/tls/` gibi) ve
   `-c/-k` ile o kopyaları gösterin.
5. Yenileme: certbot kendi zamanlayıcısıyla sertifikayı yeniler; cws dosyanın
   değiştiğini görür ve yeni bağlantılarda yeni sertifikayı kullanır, yeniden
   başlatma gerekmez.

`scripts/cws.service` bir systemd hizmet örneğidir.

## Mimari ve performans

- **Kütüphaneler:** QUIC için [ngtcp2](https://github.com/ngtcp2/ngtcp2), HTTP/3
  için [nghttp3](https://github.com/ngtcp2/nghttp3), TLS için **GnuTLS**. curl'ün
  HTTP/3 desteği de bu ikiliyi kullanır; saf C'dir ve hem QUIC hem TCP tarafında
  ve sertifika üretiminde tek bir TLS kütüphanesi yeter.
- **Süreç modeli:** ana süreç sertifikayı hazırlar ve sayfaları önceden derler;
  her çekirdek için bir işçi açar. İşçiler `SO_REUSEPORT` ile aynı portu dinler,
  kilit ve iş parçacığı yoktur; her biri tek bir `epoll` döngüsüdür.
- **UDP:** alımda `UDP_GRO`, gönderimde `UDP_SEGMENT` (GSO) ile tek sistem
  çağrısında çok paket; ECN ve yol MTU keşfi açık.
- **Yanıtlar:** statik dosyalar `mmap` ile bellekte tutulur, kopyalanmadan gönderilir;
  `ETag`/`Last-Modified` ile 304 döner. Sayfa çıktısı tek tampona yazılır ve o
  tampondan doğrudan gönderilir.
- **Sayfa yükleme:** her sayfa `.cws-cache/<kaynak>-<sürüm>.so` olarak derlenir;
  sürüm, kaynağın ve include ettiği başlıkların değişiklik bilgisinden hesaplanır.
  Derleme ayrı bir süreçte yürür (`pidfd` ile beklenir, döngü durmaz), işçiler
  aynı derlemeyi dosya kilidiyle paylaşır. Eski sürüm, onu kullanan istek
  bitmeden kaldırılmaz.

### Ölçüm (bu projeyi hazırlarken)

4 çekirdekli bir bulut sanal makinesinde, istemci ve sunucu aynı makinede
(loopback), `./cws -w 2`:

| Test | Sonuç |
|---|---|
| HTTP/3, 8 bağlantı × 5000 istek, JSON sayfası (`/api/zaman`) | ~300.000 istek/sn |
| HTTP/3, aynı test, ana sayfa (`/`) | ~310.000 istek/sn |
| HTTP/3, aynı test, `.chtml` şablonu (`/urunler`) | ~290.000 istek/sn |
| HTTPS/1.1 (TLS 1.3), h2load 32 bağlantı, JSON sayfası | ~220.000 istek/sn |
| 20 MB dosya, tek HTTP/3 bağlantısı | ~0,04 sn |

İstekler aynı bağlantı üzerinde çoklanıyor ve ağ gecikmesi yok; gerçek ağda
sayılar daha düşük olur. Kendi makinenizde: `sh test/hiz_h3.sh` (HTTP/3) ve
`h2load --h1 -n 40000 -c 32 https://localhost:8443/` (HTTPS/1.1).

## Testler

```sh
./cws --dev &
sh test/dene.sh                      # HTTPS/1.1 ve (gtlsclient varsa) HTTP/3 işlev testleri
GTLSCLIENT=deps/bin/gtlsclient sh test/hiz_h3.sh https://localhost:8443/ 8 5000
```

## Kapsam dışı / sınırlar

- TCP tarafında HTTP/2 yok: HTTPS/1.1 + `Alt-Svc` ile HTTP/3'e yönlendirme var.
- Yerleşik veritabanı yardımcısı ve sunucu tarafı oturum yok (sayaç örneği çerez kullanır).
  Sayfalar istediği C kütüphanesini kullanabilir; bağlamak için `--libs "-lsqlite3"` gibi.
- `multipart/form-data` (dosya yükleme) ayrıştırması yok; ham gövde `body()` ile okunabilir.
  `Transfer-Encoding: chunked` istek gövdeleri desteklenmez.
- Sıkıştırma (gzip/br) ve `Range` istekleri yok.
- Yerleşik ACME istemcisi yok (certbot ile, yukarıdaki gibi).
- Birden çok işçi varken QUIC bağlantı göçü (istemcinin IP/port değiştirmesi)
  desteklenmez; istemci yeni bağlantı açar. 0-RTT kapalı.
- Yalnızca Linux.

## Dosyalar

```
src/        sunucu kaynakları (quic.c HTTP/3, tcp.c HTTPS/1.1, pages.c derleme/yükleme,
            chtml.c şablon çevirici, static.c statik dosyalar, cert.c sertifikalar, web.c API)
include/    web.h (sayfaların kullandığı API)
public/     örnek site: index.c, merhaba.c, form.c, sayac.c, urunler.chtml, api/zaman.c,
            api/yanki.c, hakkinda.html, css/, js/, logo.svg
scripts/    deps.sh (ngtcp2/nghttp3 derleme), cws.service (systemd örneği)
test/       dene.sh (işlev testleri), hiz_h3.sh (HTTP/3 hız ölçümü)
```
