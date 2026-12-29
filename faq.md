# Navlungo Global API: Sık Sorulan Sorular

> 🇬🇧 [English](./en/faq.md)

Store API ve Shipping API için en sık gelen sorular. Alanların tam listesi için [Store API](./store-api/README.md) ve [Shipping API](./shipping-api/README.md) dokümanlarına bakın.

- **Başlangıç:** [1](#s1) · [2](#s2) · [3](#s3) · [4](#s4) · [5](#s5)
- **Token ve yetki:** [6](#s6) · [7](#s7)
- **Teklif ve fiyat:** [8](#s8) · [9](#s9) · [10](#s10) · [11](#s11) · [12](#s12) · [13](#s13)
- **Gümrük ve vergi:** [14](#s14) · [15](#s15) · [16](#s16) · [17](#s17) · [18](#s18)
- **Gönderi verisi:** [19](#s19) · [20](#s20) · [21](#s21) · [22](#s22)
- **Etiket ve takip:** [23](#s23) · [24](#s24) · [25](#s25) · [26](#s26)
- **Gönderi sonrası:** [27](#s27) · [28](#s28) · [29](#s29) · [30](#s30) · [31](#s31) · [32](#s32)

## Başlangıç

<a name="s1"></a>
### 1. Store API mi, Shipping API mi kullanmalıyım?

| İhtiyaç | API | Yetkilendirme |
|---|---|---|
| Tüm gönderileri kendi tek hesabınızdan, sunucudan sunucuya oluşturmak | Shipping API | `client_credentials` |
| Müşterilerinizin kendi Navlungo hesaplarını platformunuza bağlaması | Store API | `authorization_code` + PKCE |

Store API client'ı ile `client_credentials` token'ı alınamaz.

<a name="s2"></a>
### 2. Test ortamına nasıl başlarım?

1. QA'da yeni bir hesap açın: Store API için `https://qa.navlungo.com`, Shipping API için `https://ship-qa.navlungo.com`. Canlı hesabınız QA'da çalışmaz.
2. Kayıt olduğunuz e-posta adresini Navlungo'ya iletin. QA'da doğrulama mesajları gelmeyebilir; hesabınızı biz doğrularız.
3. Store API kullanacaksanız callback (redirect) URL'inizi de iletin. Test için `http://localhost:8000/callback` gibi bir adres olabilir. Shipping API'de redirect URL gerekmez.
4. Client bilgilerinizi Navlungo iletir. `client_secret` yalnızca bir kez paylaşılır, güvenli bir yerde saklayın.

QA hafta içi geceleri ve hafta sonları kapalıdır.

<a name="s3"></a>
### 3. Canlıya nasıl geçerim?

1. QA'da akışı tamamlayın. Store API: token, mağaza, teklif, `ship`. Shipping API: token, `rates`, `shipments`.
2. Canlı hesabınızda e-posta, telefon ve kimlik doğrulamasını tamamlayın.
3. Canlı hesabınızın e-posta adresini, Store API için canlı redirect URL'inizi de iletin. Canlı client bilgileri QA'dan ayrıdır.
4. Adresleri değiştirin; endpoint yolları aynı kalır.

| | QA | Canlı |
|---|---|---|
| API | `api-qa.navlungo.com` | `api.navlungo.com` |
| Store API onay ekranı | `qa.navlungo.com/authorize` | `navlungo.com/authorize` |
| Shipping API token | `identity-qa.navlungo.com` | `identity.navlungo.com` |

QA'daki mağazalar canlıya taşınmaz, yeniden oluşturmanız gerekir. Taşıyıcı etiketi adımı canlıya geçiş için şart değildir.

<a name="s4"></a>
### 4. Birden fazla satıcı veya çıkış adresi için yapıyı nasıl kurmalıyım?

- **Shipping API:** Gönderici adresini her `rates` isteğinde gönderirsiniz. Mağaza gerekmez.
- **Store API, satıcıların kendi hesabı varsa:** Her satıcı onay ekranından geçer. Her biri için ayrı refresh token saklarsınız.
- **Store API, satıcıların hesabı yoksa:** Her satıcı veya çıkış adresi için kendi hesabınızda ayrı mağaza açın ve `storeId` değerini kendi kaydınızla eşleyin.

Fiyatlar, mağazanın bağlı olduğu hesabın fiyat listesinden gelir.

<a name="s5"></a>
### 5. Redirect URL'imi değiştirebilir miyim?

Evet. Yeni adresi ve ortamı (QA veya canlı) bize iletin; aynı `client_id` ve `client_secret` ile devam edersiniz. İstekte `redirect_uri` parametresi yoktur, yönlendirme kayıtlı adrese yapılır. Onay isteğine eklediğiniz `state` gibi parametreler callback adresinize geri döner.

## Token ve yetki

<a name="s6"></a>
### 6. Token alırken neden hata alıyorum?

**Store API**
- `code_challenge` değeri, `code_verifier`'ın SHA-256 özetinin standart base64 halidir (base64url değil). Token isteğinde `code_verifier`'ın özetlenmemiş halini gönderin.
- İsteği `application/x-www-form-urlencoded` olarak gönderin. `client_id` ve `client_secret` form gövdesinde olmalıdır, Basic header'da değil.
- "Giriş bilgileri hatalı veya eksik" mesajı; kodun yanlış, süresi dolmuş veya kullanılmış olduğunu ya da `code_verifier`'ın eşleşmediğini gösterir. Kod tek kullanımlık ve kısa ömürlüdür.

**Shipping API**
- `invalid_client`: `client_id` veya `client_secret` yanlış.
- `invalid_scope`: istediğiniz scope client'ınıza tanımlı değil.
- `401 Authentication/InvalidScope`: token'da bu endpoint'in scope'u yok.
- `401 Authentication/InvalidClaim`: client'ınızda gereken yetki yok.

QA bilgileri canlıda, canlı bilgiler QA'da çalışmaz.

<a name="s7"></a>
### 7. Token ne kadar geçerli, nasıl yenilerim?

- **Shipping API:** 3600 saniye. Refresh token yoktur; süre dolunca aynı istekle yeni token alın.
- **Store API:** Süre, yanıttaki `expires_in` alanındadır. `offline_access` scope'u ile aldığınız refresh token'ı saklayın ve `grant_type=refresh_token` ile yenileyin.

Yenileme isteği 5xx veya zaman aşımı ile biterse tekrar deneyin. Tekrarlanan 400 yanıtında kullanıcıdan bağlantıyı yeniden kurmasını isteyin.

Shipping API client'ınıza sonradan eklenen bir yetki, yalnızca yeni alınan token'da geçerli olur.

## Teklif ve fiyat

<a name="s8"></a>
### 8. Teklif almadan gönderi oluşturabilir miyim? Taşıyıcıyı nasıl seçerim?

Hayır, her gönderi için önce teklif alınır. Taşıyıcıyı, istediğiniz teklifi seçerek belirlersiniz: Store API'de `quoteReference`, Shipping API'de `rateId`. İstekte taşıyıcı filtresi yoktur; istemediğiniz taşıyıcıları yanıttan kendiniz eleyin.

<a name="s9"></a>
### 9. Teklif ne kadar geçerli? Kullanmazsam ücret çıkar mı?

- Tekliflerin belirli bir geçerlilik süresi yoktur. Gönderi oluşturulurken teklif yeniden doğrulanır. Geçersizse yeni teklif almanız gerekir (Shipping API'de `rateselectionfailed.error`).
- Teklif almak ücretsizdir. Her teklif isteği hesabınızda bir kayıt açar. Kullanmadığınız kayıtları iptal etmeniz gerekmez.
- Gönderi ücreti, paket depomuzda ölçülüp onaylandıktan sonra ödenir. Depoya ulaşmadan iptal ettiğiniz gönderi için ücret alınmaz.

<a name="s10"></a>
### 10. Müşterime göstereceğim toplam fiyatı nasıl hesaplarım?

Toplam = taşıma fiyatı + `isRequired: true` olan hizmetler + sizin seçtiğiniz hizmetler.

| | Taşıma fiyatı | Ek hizmet fiyatı |
|---|---|---|
| Store API | `quotes[].price` | `additionalServices[].priceAmount` |
| Shipping API | `rates[].price` | `services[].price` |

DDP dahil hiçbir ek hizmet taşıma fiyatının içinde değildir. Shipping API'de gönderi oluşturulduktan sonra toplam, `totalPrice` alanında döner.

Ödeme sayfasında canlı fiyat göstermek için `POST api/shipping/v1/rates` kullanabilirsiniz.

<a name="s11"></a>
### 11. Yalnızca ülke ve ağırlıkla fiyat alabilir miyim?

Hayır. Alıcı adresi, paket ve ürün bilgileri gerekir. Shipping API'de gönderici adresini de gönderirsiniz.

<a name="s12"></a>
### 12. Fiyat neden panelden, beklediğimden veya ilk tekliften farklı?

- **QA:** Test fiyatları gerçek değildir. Karşılaştırmayı canlıda yapın.
- **Hacimsel ağırlık:** Gerçek ağırlık ile hacimsel ağırlıktan (en × boy × yükseklik / 5000, cm) büyük olan esas alınır. Bazı hizmetlerde bölen farklıdır.
- **Panel:** Panel, hesabınızın o an yararlandığı indirimleri ekleyebilir. "Hızlı Fiyat Hesapla" ise gönderiye özel kısıtları uygulamaz.
- **Sonradan değişim:** Depo ölçümü farklı çıkarsa, gümrük yeniden değerlendirme yaparsa veya gönderide değişiklik yapılırsa fiyat değişebilir.

Güncel fiyatı Store API'de `GET api/shipments/v1/{reference}`, Shipping API'de `GET api/shipping/v1/shipments?reference=` ile okuyabilirsiniz.

<a name="s13"></a>
### 13. Beklediğim taşıyıcı teklifi neden gelmiyor?

Teklifler hesabınızdaki fiyat listelerine ve gönderinin özelliklerine göre döner; iki hesap farklı sonuç alabilir.

**THY/Widect için AB'de ek kurallar vardır:**
- Taşıma ücreti ile mal bedelinin toplamı 150 EUR'nun altındaysa IOSS numarası gerekir ([16](#s16)).
- Bu toplam 150 EUR veya üzerindeyse THY Eco Express, IOSS olsa bile sunulmaz.
- Mal bedeli 5 EUR'nun altındaysa teklif gelmez.

AB dışındaki ülkelerde IOSS gerekmez. Bu kurallara uyduğu halde teklif gelmiyorsa `searchId` değerini bize iletin.

## Gümrük ve vergi

<a name="s14"></a>
### 14. Ek hizmetleri nasıl seçerim? "Required but not selected" hatası nedir?

Teklifte `isRequired: true` dönen **her** hizmetin kodunu, küçük harfle ve aynen gönderin. Alan adı Store API'de `selectedAdditionalServices`, Shipping API'de `selectedServices`'tir.

```json
{
  "searchId": "<searchId>",
  "quoteReference": "<quoteReference>",
  "selectedAdditionalServices": ["customs-tax-duty", "customs-handling-fee"]
}
```

Bu, Store API için bir örnektir. Sabit bir liste kullanmayın; kodları her seferinde teklif yanıtından okuyun.

| Kod | Açıklama |
|---|---|
| `ddp` | Varış vergilerini gönderici öder |
| `customs-tax-duty` | AB Ek Gümrük Vergisi |
| `customs-handling-fee` | AB Gümrük Elleçleme Bedeli |
| `insurance` | Sigorta |
| `atr` | ATR belgesi |

- Zorunlu hizmet eksikse gönderi oluşmaz. Store API bazı durumlarda yalnızca `quoteselectionfailed.error` döner; önce zorunlu hizmetleri kontrol edin.
- Teklifte bulunmayan bir hizmeti seçerseniz gönderiye eklenmez ve hata dönmez.

<a name="s15"></a>
### 15. DDP neyi kapsar, ne zaman zorunludur?

DDP seçildiğinde varış ülkesinin gümrük vergisi ve KDV'sini gönderici öder. DDP seçilmezse gönderi DDU çıkar ve vergiler alıcıdan istenir.

- **ABD:** DDP genellikle zorunludur.
- **AB:** DDP, UPS ve FedEx tekliflerinde sunulur. IOSS numarası varsa ve mal bedeli 150 EUR'nun altındaysa zorunludur. IOSS varsa KDV satışta tahsil edilmiş sayılır ve DDP tutarına eklenmez.
- **Diğer ülkeler:** Sunulup sunulmadığını ve zorunlu olup olmadığını teklif yanıtı belirler.

AB'de `customs-tax-duty` ve `customs-handling-fee` DDP'nin içinde değildir, ayrı satırlardır:

| Kod | Ne zaman eklenir | Nasıl hesaplanır |
|---|---|---|
| `customs-tax-duty` | Mal bedeli 150 EUR altındaki, evrak olmayan gönderiler; UPS, FedEx, PTT ve THY/Widect (B2B hariç) | Her farklı GTİP + menşe ülke çifti için |
| `customs-handling-fee` | Mal bedelinden bağımsız olarak AB gönderileri (Widect B2B hariç) | Her farklı GTİP için |

Güncel tutarlar teklif yanıtında döner.

<a name="s16"></a>
### 16. IOSS numarasını nasıl gönderirim?

- **Store API:** Numarayı mağazaya kaydedin: `POST /stores/v2/{id}/ioss`, `iossNumber` alanı (`IM` + 10 karakter). Siparişte gönderilen IOSS teklifte dikkate alınmaz. Farklı numaralar için farklı mağaza açın. eBay, Etsy ve Wish mağazalarına numara eklenemez.
- **Shipping API:** `rates` isteğindeki `iossNumber` alanını kullanın.

Kayıt yalnızca sonraki gönderileri etkiler; tanımladıktan sonra yeni teklif alın.

<a name="s17"></a>
### 17. Hangi GTİP / HS kodunu göndermeliyim?

- **ABD:** 10 haneli ABD HTS kodu. Kod, ABD tarife listesinde birebir bulunmalıdır. [hts.usitc.gov](https://hts.usitc.gov/) veya [Navlungo hesaplama sayfası](https://navlungo.com/amerika-gumruk-vergisi-hesaplama) üzerinden arayabilirsiniz.
- **Diğer ülkeler:** 12 haneli Türkiye GTİP kodu.
- **Evrak:** ABD için `4819.60.00.00`, diğer ülkeler için `481960`.

Ürün kodlarını noktalı veya noktasız gönderebilirsiniz.

Hata kodları: Store API `Store/OrderInsertion/InvalidHsCode`, Shipping API `createshipment.invalidgtipcodesareexist.error`.

<a name="s18"></a>
### 18. Menşe ülkeyi ve diğer vergi numaralarını nasıl gönderirim?

- **Menşe, Shipping API:** Her üründe `originCountry` alanı (ör. `"TR"`).
- **Menşe, Store API:** Üründe menşe alanı yoktur; mağaza adresinin ülkesi kullanılır. Ürünlerinizin menşei farklıysa Shipping API kullanın.
- **İngiltere VAT, Norveç VOEC ve İsviçre vergi numarası:** Şu an ayrı bir alan yoktur.

## Gönderi verisi

<a name="s19"></a>
### 19. Adres hatalarını nasıl düzeltirim?

- `state`: ABD, Kanada ve Avustralya için eyalet **kodu** gönderin (`"NY"`, `"New York"` değil). Diğer ülkelerde göndermeyin.
- `city`: Mahalle veya banliyö değil, bağlı olduğu şehir.
- `firstLine`: 10–30 karakter. Devamını `secondLine` ve `thirdLine` alanlarına yazın (en fazla 30'ar karakter).
- Posta kodunu ülkenin biçiminde gönderin (ör. `PE28 4GH`).
- Türkiye'de il ve ilçe adlarını [listedeki](./store-api/city-town.md) yazımla gönderin.
- Türkiye göndericisi: bireyselde 11 haneli TCKN, kurumsalda 10 haneli VKN.
- `phoneCode`: `+` ile başlamalıdır (`"+90"`). `Value is invalid for Field: 'code'` hatası bu alandan gelir; tüm adreslerdeki değeri kontrol edin.
- Shipping API'de alıcı telefonu zorunlu değildir; gönderirseniz `phoneCode` da gerekir.

Gönderici ve alıcı aynı ülkedeyse `shipment.fromanddestinationcountrycannotbesame.error` alırsınız. Bu gönderiler için client'ınızda `can_create_domestic_shipments` yetkisi gerekir.

<a name="s20"></a>
### 20. Paket, evrak ve gönderi türü kuralları nelerdir?

- **Ürün açıklaması:** En az 15 karakter ve en az 3 kelime. Shipping API'de en fazla 500 karakter; Store API'de 105 karakteri aşmamanızı öneririz.
- **`document`:** Tek paket, en fazla 0,25 kg, tek ürün, `quantity: 1`, `unitPrice: 1`.
- **`envelope`:** Paket başına en fazla 3 kg.
- **`box`:** Ölçüler zorunludur.
- Bir gönderide tek paket tipi ve en fazla 50 paket olabilir. Çuval için paket tipi yoktur.
- **`shipmentType`:** `sales`, `sample`, `gift`, `micro-export`. Beyannameli ihracat gönderilerini panelden oluşturun.
- **Para birimi:** `EUR`, `USD`, `TRY`, `GBP`, `CAD`, `SAR`. Bu alan ürünün beyan değeri içindir; teklifin para birimi hesabınızın fiyat listesinden gelir.

<a name="s21"></a>
### 21. Aynı `orderReference` ile tekrar sipariş oluşturabilir miyim?

Hayır, her sipariş için benzersiz bir değer kullanın. `1001` gibi kısa numaralar yerine firmanıza özel bir ön ek ekleyin (ör. `FIRMA-1001`). Teklifi seçilmiş bir referansı yeniden kullanırsanız `Store/OrderInsertion/OrderAlreadyExists` hatası alırsınız.

Mağazanızı Navlungo'ya ayrıca bağladıysanız aynı siparişi hem API'den hem panelden göndermeyin; iki ayrı gönderi oluşur.

<a name="s22"></a>
### 22. Konşimentoda gönderici olarak kim görünür?

| | Gönderici adresi | Fatura adresi |
|---|---|---|
| Store API | `storeAddress` | `invoiceAddress` |
| Shipping API | `senderShippingAddress` | `senderInvoiceAddress` |

Navlungo faturası, fatura adresine göre kesilir. Konşimentoda görünen ad taşıyıcıya göre değişir: UPS ve FedEx gönderici adresini, DHL fatura adresini kullanır; THY/Widect'te gönderici olarak Navlungo görünür.

## Etiket ve takip

<a name="s23"></a>
### 23. Pakete hangi etiketi yapıştırmalıyım?

Paketi depomuza gönderirken taşıyıcı etiketi gerekmez. Depo barkodunu siz üretirsiniz:

1. Gönderi oluşturma yanıtındaki değerleri alın: Store API'de `cargoLabels`, Shipping API'de `packageLabels` (ör. `"458213-1"`, `"458213-2"`).
2. Her değer için **Code128** barkodlu bir etiket basın.
3. Her pakete kendi etiketini yapıştırın.

Tasarım serbesttir, barkod okunabilir olmalıdır. Hazır PDF dönen bir endpoint yoktur.

<a name="s24"></a>
### 24. Taşıyıcı etiketini neden oluşturamıyor veya indiremiyorum?

Bu işlemler ayrı yetki ister ve varsayılan olarak kapalıdır. Yetki için bizimle iletişime geçin.

| | Etiket oluşturma | Etiket dosyasını indirme |
|---|---|---|
| Store API | Kullanıcı hesabında early tracking izni | Kullanıcı hesabında etiket indirme izni |
| Shipping API | `can_create_labels` | `can_download_labels` |

Store API'de izinler client'a değil, her satıcının Navlungo hesabına tanımlanır.

| Hata | Ne yapmalı |
|---|---|
| `shipperdoesnothaveearlytrackingpermission.error` | Hesapta early tracking izni yok. İzin tanımlanınca aynı token ile deneyebilirsiniz. |
| `userdoesnothavepermissiontodownloadlabel.error` | Etiket indirme izni yok. İzin tanımlanınca yeni token alın. |
| `earlytrackingnotenabled.earlytrackingnotenabled.error` | Seçtiğiniz teklif erken takibi içermiyor. Etiket depoda oluşur; daha önce gerekiyorsa başka bir teklifle yeni gönderi oluşturun. |
| `shipmentservicetypeisnotallowedforearlytracking.error` | `navlungo-bundle` hizmetinde erken etiket yoktur. |
| `earlytrackingserviceerrors.invalidintegrationorshipment.error` | Taşıyıcı veya bölge erken etikete uygun değil. |
| `lastmilefailure.error` | Taşıyıcı isteği reddetti. Adres ve telefonu kontrol edin. |
| `record.already.exists` (Store API) | Gönderinin taşıyıcı numarası zaten var. Tekrar denemeyin, numarayı takip yanıtından okuyun. |
| `ratenotselected.error` (Shipping API) | Önce `createShipment` ile teklif seçin. |

Shipping API'de etiket zaten varsa `created: false` ile mevcut değerler döner. PTT gönderilerinde etiket dosyası dönmez.

<a name="s25"></a>
### 25. Taşıyıcının takip numarası yerine neden NVL… görüyorum?

`NVL` ile başlayan numara Navlungo takip numarasıdır. Taşıyıcının numarası `lastMileTrackingNumber` alanındadır ve ayrı yetki ister (Shipping API'de `can_access_last_mile_tracking`).

- Numara, taşıyıcı etiketi oluşunca atanır: ya depoda ya da etiketi önceden oluşturduğunuzda.
- Yetki yoksa Shipping API'de alan yanıtta yer almaz. Store API etiket yanıtında ise aynı alanda NVL numarası dönebilir.
- Yetki yeni tanımlandıysa yeni token alın.

<a name="s26"></a>
### 26. Gönderileri nasıl takip ederim? Webhook var mı?

Webhook yoktur; durumu belirli aralıklarla sorgulayın.

| | Detay | Takip hareketleri |
|---|---|---|
| Store API | `GET api/shipments/v1/{reference}` | `GET api/shipments/v1/{reference}/tracking` |
| Shipping API | `GET api/shipping/v1/shipments?reference=` | `GET api/shipping/v1/shipments/{reference}/tracking` |

- `reference`, Navlungo gönderi numarasıdır. Store API'de `ship` yanıtındaki `shipmentReference` değeridir. NVL numarasından bulmak için `NVL` ve baştaki sıfırları çıkarın: `NVL000000458213` → `458213`.
- `checkpoints` en yeniden en eskiye sıralıdır. Durumları karşılaştırırken boşlukları ve büyük/küçük harfi yok sayın (`In Transit` = `InTransit`).
- Teklif seçiminden hemen sonra `trackingnotfound.error` dönebilir; kısa süre sonra tekrar deneyin.
- Shipping API, panelden oluşturduğunuz gönderileri de okur.
- Tarih aralığıyla listeleme, taşıyıcı numarasıyla sorgulama ve Navlungo dışı kargoların takibi yoktur.
- Shipping API'de sipariş numarası veya not alanı yoktur. Kendi sipariş numaranızı `reference` ile eşleyip saklayın.

## Gönderi sonrası

<a name="s27"></a>
### 27. Gönderiyi iptal edebilir veya değiştirebilir miyim?

- **İptal:** Paket depoya ulaşmadan önce mümkündür. Store API: `POST api/shipments/v1/{shipmentId}/void`. Shipping API: `POST api/shipping/v1/shipments/{reference}/void`.
- **Taşıyıcı etiketi:** İptalden sonra daha önce aldığınız etiketi kullanmayın. Taşıyıcıdaki kaydın da iptal edildiği her taşıyıcı için garanti değildir.
- **Değişiklik:** Adres gibi bilgileri değiştiren bir endpoint yoktur. Paket depoya ulaşmadıysa iptal edip yeniden oluşturabilir veya bizimle iletişime geçebilirsiniz.

<a name="s28"></a>
### 28. API'den kurye çağırabilir miyim?

Evet. Gönderi oluşturmak kuryeyi otomatik çağırmaz; ayrı bir istek gerekir.

| | Endpoint | Gönderi alanı |
|---|---|---|
| [Shipping API](./shipping-api/pickup.md#createPickup) | `POST api/shipping/v1/pickups` | `shipmentReferences` |
| [Store API](./store-api/pickup.md#createPickup) | `POST api/shipments/v1/pickups` | `shipmentIds` |

- **Scope:** Shipping API'de oluşturma ve iptal için `shipping_pickups_write`, listeleme için `shipping_pickups_read` gerekir. Store API'de ek scope gerekmez.
- **Gönderiler:** Bir talepte en fazla 50 gönderi olabilir. Teklifleri seçilmiş olmalı; iptal edilmiş, depoya ulaşmış veya başka bir talebe eklenmiş olmamalıdır.
- **Gün ve saat:** Toplama 10:00–15:00 arasında yapılır. Pazar günü, [resmi tatil](./shipping-api/pickup.md#overview) ve geçmiş tarih seçilemez. Aynı gün için talep Türkiye saatiyle 09:00'dan önce açılmalıdır.
- **`pickupDate`:** Saat dilimi farkı göndermeyin. `2026-11-10T00:00:00+03:00` bir gün önce (9 Kasım) olarak işlenir; `10.11.2026 00:00` gönderin.
- **Adres:** Toplama hizmeti verilen bir bölgede olmalıdır. Bazı şehirlerde minimum ağırlık veya adet koşulu vardır.

<a name="s29"></a>
### 29. Fatura gibi belgeleri nasıl yüklerim?

1. Belge isteğini gönderin: Store API `POST api/shipments/v1/{shipmentId}/documents`, Shipping API `POST api/shipping/v1/shipments/{reference}/documents`.
2. Dönen adrese dosyayı **5 dakika içinde** yükleyin. Shipping API'de `PUT` kullanın ve yanıttaki `contentType` değerini `Content-Type` başlığı olarak gönderin.

e-Arşiv için 16 karakterlik fatura numarası ve tarih gerekir. Belgeleri paket depoya ulaşmadan önce de yükleyebilirsiniz. Belge tipleri [değer listelerindedir](./shipping-api/README.md#valueLists).

<a name="s30"></a>
### 30. ETGB veya proformayı API'den indirebilir miyim?

- **ETGB:** Evet, teslim edilmiş gönderilerde `etgb/download-url` endpoint'i ile. Shipping API'de bağlantı 2 dakika geçerlidir. Bazen yalnızca `etgbNumber` döner.
- **Proforma:** Hayır. Proforma, gönderdiğiniz ürün bilgilerinden hazırlanır.

<a name="s31"></a>
### 31. API'den iade etiketi oluşturabilir miyim?

Store API'de, aşağıdaki koşulların hepsi sağlanıyorsa evet: [`POST api/shipments/v1/{shipmentId}/return-label`](./store-api/shipment.md#createReturnLabel)

- Gönderi Almanya, Hollanda, Belçika veya Avusturya'ya gitmiş olmalı.
- Taşıyıcı THY/Widect olmalı.
- Hesapta iade etiketi izni olmalı.

Shipping API'de iade endpoint'i yoktur. Diğer durumlarda gönderi numarasıyla bizimle iletişime geçin.

<a name="s32"></a>
### 32. İstek sınırları nedir?

Sınır aşılınca `429` ve `too.many.requests` döner.

| İşlem | Shipping API (10 sn) | Store API |
|---|---|---|
| Teklif | 10 | |
| Gönderi oluşturma | 5 | |
| Gönderi detayı | 20 | 20 / 10 sn |
| Takip | 20 | 20 / 10 sn |
| Etiket | 3 | 3 / 10 sn |
| İade etiketi | | 3 / 10 sn |
| Belge | 5 | 1 / 2 sn |
| ETGB | 5 | 5 / 10 sn |
| İptal | 5 | 2 / 1 sn |
| Kurye talebi oluşturma | 5 | 5 / 10 sn |
| Kurye talebi iptali | 5 | 5 / 10 sn |
| Kurye taleplerini listeleme | 20 | 5 / 10 sn |

---

Cevabı burada bulamadıysanız [destek@navlungo.com](mailto:destek@navlungo.com) adresine yazın. Ortamı (QA veya canlı), isteğin tarih ve saatini, `reference` veya `searchId` değerini ve aldığınız hata yanıtını ekleyin. `client_secret` veya token göndermeyin.
