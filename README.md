# Cümle Lab

İngilizce cümle yapısını Türkçe açıklamalar, rehberli çözümleme ve karışık tekrar ile öğreten modüler bir web uygulaması.

İçerik beş ayrı çalışma ekranında düzenlenmiştir: **Ana Sayfa**, **Öğren**, **Uygula**, **Soru Bankası** ve **AI Analiz**. Üst menüden seçilen ekran dışında kalan bölümler gizlenir; böylece uzun ve karışık bir sayfa akışı oluşmaz.

## Öğrenme modeli

Uygulama ilk üç bölümde sırasıyla `sentence` ile `clause` farkını, ana cümleyi ve yan cümleyi örneklerle açıklar. Bunun üzerine beş basamaklı bir çözüm döngüsü kurar:

1. Çekimli yüklemleri bulma
2. Cümlecik sınırlarını belirleme
3. Cümleciğin büyük cümledeki işlevini tanıma
4. Anlam ve çeviri ilişkisini doğrulama
5. Türleri karıştırarak geri çağırma ve yanlışları yeniden çalışma

Bu sıra, cümlecik türlerini yalnızca bağlaç listeleriyle ezberletmek yerine yapı ve işlev üzerinden öğretir. Yapı bilgisi seçenekleri elemek için kullanılır; son karar anlam ve bağlamla doğrulanır.

## Özellikler

- Noun, adjective ve adverb clause için karşılaştırmalı kavram kartları
- Her cümlede yüklem → sınır → işlev akışıyla rehberli laboratuvar
- Sekiz kazanım bölümüne ayrılmış 64 özgün soru
- Temel kavramlar, ana cümle, yan cümle, cümle anatomisi, üç clause türü ve YDS aktarım testleri
- Başlangıç, sınav ve tüm düzeyler seçenekleri
- Yanlış sorular için otomatik tekrar kuyruğu
- Bölüm bazında başarı göstergeleri
- Beş ana ekran arasında masaüstü ve mobil uyumlu bölüm geçişi
- İlerlemeyi yalnızca tarayıcıdaki `localStorage` alanında saklama
- Kullanıcı hesabı veya derleme adımı gerektirmeme
- Mobil uyum, klavye odağı, azaltılmış hareket ve yüksek karşıtlık desteği

## Gemini cümle analizi

Kendi Cümleni Çözümle bölümü, tarayıcıdan doğrudan Gemini'ye bağlanmaz. İstek önce `netlify/functions/analyze-sentence.mjs` sunucu fonksiyonuna gider. Gerçek API anahtarı yalnızca Netlify ortam değişkeninde tutulur.

Netlify'da:

1. Site panelinde **Site configuration → Environment variables** bölümünü açın.
2. `GEMINI_API_KEY` adlı değişkeni ekleyip Gemini anahtarını değer olarak girin.
3. Kapsamı **All scopes** veya en az **Functions** olarak ayarlayın.
4. Anahtarı kaydedin ve **Deploys → Trigger deploy → Deploy site** ile yeniden dağıtım başlatın.

İsteğe bağlı olarak `GEMINI_MODEL` değişkeniyle model adı değiştirilebilir. Varsayılan değer `gemini-3.8-flash`tır. Bu model için düşük düşünme düzeyi kullanılır; kısa gramer çözümlemelerinde gecikme ve maliyet böylece sınırlanır.

Gerçek anahtarı `index.html`, `.env.example`, GitHub dosyaları veya tarayıcı JavaScript'i içine yazmayın. Netlify ortam değişkeni `VITE_` öneki almamalıdır.

### AI hata mesajları

AI analizi artık Gemini hatalarını tek bir genel `502` mesajına dönüştürmez. Kullanıcı ekranında güvenli ve doğrudan bir neden gösterilir:

- `GEMINI_KEY_ERROR`: Anahtar geçersizdir veya gerekli izne sahip değildir.
- `GEMINI_QUOTA_ERROR`: Günlük kota, hız sınırı veya harcama sınırı dolmuştur.
- `GEMINI_MODEL_ERROR`: `GEMINI_MODEL` değeri geçersizdir.
- `GEMINI_REQUEST_ERROR`: Model, yapılandırılmış çıktı ayarını kabul etmemiştir.
- `GEMINI_TEMPORARY_ERROR` / `GEMINI_TIMEOUT`: Geçici Gemini veya bağlantı sorunudur.

Fonksiyon geçici `429` ve `5xx` hatalarında bir kez yeniden dener. Gemini geçici olarak yanıt vermezse `gemini-3.5-flash-lite` yedeğini kullanmayı dener. Geçersiz model adı otomatik olarak gizlenmez; kullanıcıya `GEMINI_MODEL_ERROR` gösterilir. Netlify ortam değişkenini ekledikten ya da değiştirdikten sonra mutlaka yeni bir deploy başlatın.

## Çalıştırma

`index.html` dosyasını doğrudan açın veya klasörü herhangi bir statik sunucuda yayınlayın.

Örnek:

```bash
python -m http.server 8000
```

Ardından `http://localhost:8000` adresini açın.

## Güvenlik notu

Önceki sürümde istemci tarafına yazılmış bir Gemini API anahtarı bulunuyordu. Bu sürüm gömülü anahtarı kaldırır ve yapay zekâ çağrısını Netlify sunucu fonksiyonu üzerinden yapar. Geçmişte açığa çıkmış anahtar ayrıca sağlayıcı panelinden iptal edilmelidir; Git geçmişinden kodu silmek tek başına anahtarı güvenli hale getirmez.

## İçerik ilkesi

Alıştırma cümleleri uygulama için özgün olarak yazılmıştır. Eklenen kaynak kitapların öğretim sıralaması ve genel yaklaşımı incelenmiş, ancak kitaplardaki soru veya metinler kopyalanmamıştır.
