# gri kukladan film sahnesine: bir başlangıç, on geçiş

hikâye, gerekenler ve bilmen gerekenler: [README.md](README.md)

Gerekenler:
- [Blender](https://www.blender.org/download/) (ücretsiz) ve Claude Code (ücretli Claude planı ister).
- İki 3d karakter modeli: [Sketchfab](https://sketchfab.com)'da "downloadable" süzgecini aç, lisansı CC-BY ya da CC0 olanı seç, glb olarak indir, "modeller" klasörüne koy. Yanına sayfa bağlantısını ve lisans adını yazdığın bir metin dosyası ekle. Model bulamazsan Claude sade bedenlerle devam eder.
- İstersen hareket kaydı (bvh ya da fbx), "hareket" klasörüne. Yoksa Claude hareketi kendi yazar, sonuç daha sade olur.

Boş bir klasörü Claude Code'da aç, sırayla yapıştır. Biri bitip sonucunu görmeden sonrakine geçme. Her adımdan önce "klasörün bir kopyasını al" yaz, beğenmezsen ona dönersin. Bütün adımlar saatler sürebilir. Ekran kartın yoksa denemeleri küçük boyda bırak.

## 0. sahnen yoksa bununla başla
```
Blender'ı Python ile kullanarak 8 saniyelik bir kılıç dövüşü kur, saniyede 30 kare, dikey 9:16. İki gri kukla olsun: biri normal boyda ve çevik, öteki onun iki katına yakın ve ağır. Doku ekleme. Küçük olan kadrajın içinde, uzaktan koşarak gelsin, büyük olanın iki darbesini kılıcıyla karşılasın, bir kez yerde yuvarlanıp altından geçsin, bir kez sıçrayıp vursun. Son darbede büyük olan sırtüstü yere düşsün. Son darbe zırha değsin. Her temasın kare numarasını, türüyle birlikte (kılıç-kılıç ya da kılıç-zırh) temas.json dosyasına yaz, sonraki adımlarda bunu kullanacağız. Kamera ikisini de baştan sona kadrajda tutsun. Küçük boy render et, temas karelerini açıp bak, sonra videonun yerini söyle.
```

## 1. hareket kaydı
Gerçek bir insanın hareketi.
```
Kukla hareketini gerçek insan hareketine çevir. "hareket" klasöründe bvh ya da fbx varsa iskelete aktar: kemikleri ada göre eşleştir, dinlenme pozu farkını düzelt, kalça yüksekliğini karakterin boyuna oranla. Kayıt yoksa hareketi kendin yaz: her vuruşta önce ayak bassın, sonra kalça, omuz, dirsek ve en son kılıç gelsin. Büyük olanın vuruş hazırlığını yüzde 20 uzat, ağırlığı belli olsun, temas kareleri değişmesin. temas.json'daki her anda kılıcın karşısındaki kılıca ya da zırha gerçekten değdiğini ölç, aradaki mesafe 2 santimden fazlaysa kolu ters kinematikle düzelt. İki el de kabzadan ayrılmasın. Modeller "modeller" klasöründeyse lisans notunu oku, iskelete bağla ve kuklaların yerine koy. Küçük boy render et ve temas karelerini göster.
```

## 2. ayak basması
Yere değen ayak kaymaz.
```
Ayak kaymasını temizle. Her karede her ayağın yerden yüksekliğini ve hızını ölç. Yere yakın her ayağı basıyor say, hızlı kayıyorsa kilitle ya da adım attır. Bastığı aralıkta ayağı ilk bastığı noktaya kilitle ve bacağı iki kemikli ters kinematikle ona uydur, diz yönü değişmesin. Kilide girişi ve çıkışı 4 karede yumuşat. Taban zemine girmesin, zeminin üstünde de durmasın. Sıçramada yerçekimini kontrol et: havadaki kalça yolu parabol olsun, inişte diz bükülsün. Yuvarlanırken gövde ve baş da zemine girmesin. Sonunda basan ayağın en büyük kaymasını santim olarak yaz, 1 santimin altına inmediyse yeniden düzelt.
```

## 3. kılıç savruluşu
Namlu, gövdeden sonra durur.
```
Vuruşlara ağırlık ver. Her savuruşta hız önce yavaş artsın, temastan hemen önce en yükseğe çıksın. Gövde durduktan sonra kollar 2, namlu 4 kare daha ilerlesin, sonra geri otursun. Kılıç karşılandıysa iki kılıç birlikte itilsin. Namlunun ucunu her karede takip et ve yalnız hızlı anlarda arkasında ince, yarı saydam bir iz bırak: uca doğru kalınlaşsın, 5 karede sönsün. Kılıç hiçbir karede hiçbir bedene girmesin (zırha değdiği an hariç), bunu her karede ölç. Üç savuruşun kare kare dizisini yan yana koyup göster.
```

## 4. kıvılcım
Çelik çeliğe değer.
```
temas.json'daki her kılıç ve zırh temasına kıvılcım ekle. Çıkış noktası iki yüzeyin gerçekten değdiği yer olsun. İlk karede kısa bir parlama, ardından 80 ile 150 arası ince kıvılcım çıksın, namlunun gittiği yöne doğru saçılsın, yerçekimiyle düşsün, yerde bir kez seksin ve sarıdan koyu turuncuya sönsün. Kıvılcım 3 kare boyunca zırhı ve yüzleri de aydınlatsın. Karakterin arkasında kalan kıvılcım önde görünmesin. Temas olmayan karede kıvılcım çıkmasın. Bir temasın önündeki ve arkasındaki dörder kareyi yan yana göster.
```

## 5. kumaş ve zırh
Giysi hareketle savrulur.
```
Küçük olana bol bir ceket ve geniş paçalı bir alt giydir, büyük olana sert plakalı zırh. Kumaşa gerçek kumaş fiziği uygula: omuz ve bel sabit dursun, kol ve etek sallansın ama hafif sabitlensin, yukarı toplanmasın, bedene çarpsın, kendi içinden geçmesin. Fiziği ilk kareden 30 kare önce başlat ki kumaş otursun. Zırhı bükme, her plakayı tek kemiğe bağla. Hasır bir şapka ekle: başa otursun, çene bağı olsun, baş dönünce kaymasın. Yuvarlanırken şapka zemine girmesin, gerekirse sırta düşsün. En hızlı dönüşte ve inişte yakın kare render et. Kumaştan çıkan deri ya da omuzdan sıyrılan kol varsa düzelt.
```

## 6. ay ışığı
Gece bir anda kurulur.
```
Gri stüdyoyu bir karede geceye çevir. Arkaya çok büyük, soluk bir ay koy, üstünde altın çatlaklar olsun. Gökyüzü koyu kırmızı, zemin rüzgârda eğilen koyu uzun otlarla kaplı olsun. Ana ışık arkadan gelsin, siluetlerin kenarını aydınlatsın. Önden çok zayıf bir dolgu ver, yüz tamamen kararmasın. Zırhın parlaması beyaza patlamasın. Hareket ve kamera aynı kalsın. Geçiş sakin bir anda başlasın: ince altın bir çizgi 9 karede soldan sağa geçsin, çizginin solu gece, sağı gri olsun. Üç kareyi küçük boyda göster, iki silueti ayırt edemiyorsan ışığı yeniden kur.
```

## 7. duman izi
Geçtiği yerde sis kalır.
```
Yuvarlanan karakterin arkasında duman izi bırak. Duman bedenin geçtiği yoldan doğsun, yere yakın kalsın, 1,5 saniyede genişleyip dağılsın. Arkadaki ay ışığı dumanın kenarını aydınlatsın. Hızlı anda sık, yavaş anda seyrek olsun. Yüzü ve kılıcı kapatmasın. Karakterin önünde ve arkasında ayrı katmanlar olsun, derinlik doğru dursun. Zemine çok ince, sürekli bir sis de ekle. Duman düz beyaz bir leke gibi duruyorsa yoğunluğu yarıya indir ve kenarını gürültüyle parçala.
```

## 8. darbede donma
Vuruş anında hareket durur.
```
Namlu ucunun en hızlı olduğu kılıç-kılıç temasında zamanı dondur, son darbeyi 10. adıma bırak. Ayakların dibinden biraz toz kaldır. Temas karesinde iki karakter 12 kare neredeyse tamamen dursun, hız yüzde 1'in altında olsun. Kıvılcımlar ve toz bu sırada yavaşça süzülmeye devam etsin, böylece video takılmış gibi görünmesin. Kamera donma boyunca çok az yaklaşsın. Bittiğinde hareket 3 karede tam hıza çıksın, vurulan taraf geriye savrulsun, kamera 6 karelik kısa bir sarsıntı yapsın. Ses için donmanın başladığı ve bittiği kareyi donma.json dosyasına yaz. Zaman değiştiği için temas.json'daki kareleri yeni videoya göre güncelle.
```

## 9. yavaş çekim
Ânı uzatır, sonra hızlanır.
```
Sıçrayarak vuruşu hız rampasıyla çek. Yerden kalkış normal hızda, havadaki bölüm yüzde 25 hızda, vuruş yeniden tam hızda olsun. Hız geçişleri 6 karede yumuşak bir eğriyle yapılsın. Yavaş bölümde kare kopyalama: hareketi ve kumaşı ara zamanlarda yeniden hesapla. Hareket bulanıklığını gerçek hıza göre ayarla, yavaş bölüm net, hızlı bölüm bulanık olsun. Art arda gelen kareleri karşılaştır, birbirinin aynısı olan kare varsa söyle ve düzelt. Zaman değiştiği için temas.json ve donma.json'daki kareleri yeni videoya göre güncelle.
```

## 10. dönen kamera
Zaman durur, kamera döner.
```
Son büyük darbede zamanı durdur ve kamerayı ikisinin çevresinde 60 derece döndür. Küçük olanın büyük olanın arkasında kalmadığı yöne dön, ay da dönüşle birlikte arkada kalsın. Dönüş 2 saniye sürsün, yumuşak başlasın, yumuşak bitsin. Dönüşün merkezi temas noktası olsun, uzaklık ve ufuk çizgisi sabit kalsın. Bu sırada iki karakter neredeyse dursun, kıvılcımlar önce 5 kare saçılsın, sonra havada asılı kalsın. Dönüş boyunca kılıcın bedenin içinden geçtiği bir açı olmasın: başlangıç, orta ve son açıdan yakın kare al, giriyorsa kılıcı yüzeyin üstüne taşı ve iki elin kabzada kaldığını kontrol et. Dönüş bitince zaman aksın ve büyük olan yere düşsün. Zaman değiştiği için temas.json ve donma.json'daki kareleri yeni videoya göre güncelle. Önce küçük boy bitir, dikey 1080x1920 render ne kadar sürecek söyle ve onayımı bekle. Onaylayınca tek dosya olarak ver.
```
