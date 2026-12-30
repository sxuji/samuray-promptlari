# altı prompt

Gerekenler:
- [Blender](https://www.blender.org/download/) (ücretsiz) ve Claude Code (ücretli Claude planı ister).
- 1. geçiş için iki 3d model. [Sketchfab](https://sketchfab.com)'da "downloadable" süzgecini aç, lisansı CC-BY ya da CC0 olanı seç, glb olarak indir, "modeller" klasörüne koy. Yanına modelin sayfa bağlantısını ve lisans adını yazdığın bir metin dosyası ekle.
- 2. geçiş için istersen hazır hareket kaydı (fbx ya da bvh), "hareket" klasörüne. Yoksa Claude hareketi kendi yazar, sonuç daha sade olur.

Boş bir klasörü Claude Code'da aç, sırayla yapıştır. Biri bitip sonucunu görmeden sonrakine geçme. Her adımdan önce "klasörün bir kopyasını al" yaz, beğenmezsen ona dönersin. Ekran kartın zayıfsa render uzun sürer, denemeleri küçük boyda yaptır.

## 0. sahnen yoksa bununla başla
```
Blender'ı Python ile kullanarak 8 saniyelik basit bir kılıç dövüşü sahnesi kur. İki karakter olsun: biri normal boyda, öteki onun iki katına yakın. Hepsi düz gri kutulardan olsun, doku ve ışık ekleme. Büyük olan üç kez vursun, küçük olan karşılasın. Sonunda küçük olan bacağına bir kesik atsın, büyük olan dizinin üstüne düşsün. Kamera ikisini de dikey kadrajda görsün. Bitince küçük boy bir video render et, kareleri açıp bak, sonra bana yerini söyle.
```

## 1. gerçek model
Kutular gider, dokulu karakterler gelir.
```
Gri kutuları gerçek modellerle değiştir. İki modeli "modeller" klasörüne koydum. Önce her birinin yanındaki lisans notunu oku: ticari kullanıma izin yoksa dur ve söyle, isim yazmak gerekiyorsa kaynak.txt dosyasına yazılacak satırı ekle. Sonra modelleri sahnenin ölçüsüne getir ve iskelete bağla. Modelde iskelet yoksa kendin kur, elinde kılıç yoksa kendin modelle, belindeyse eline ver. Zırh gibi sert parçaları bükme, her plakayı tek kemiğe bağla. Kumaş ve deri yumuşak bağlansın. Eller kılıcın sapını gerçekten sarsın, parmaklar havada kalmasın. Kamera ve vuruşların zamanı aynı kalsın. Bitince ellerden, omuzlardan ve dizlerden yakın kare render edip bak, iç içe geçen yer varsa düzelt. Vuruş karelerinde kılıcın bedene ya da yüze girip girmediğine de bak.
```

## 2. gerçek hareket
Vuruşun ağırlığı bedene geçer.
```
Hareketi kukla gibi olmaktan çıkar. "hareket" klasöründe bvh ya da fbx hareket kaydı varsa onu iskelete aktar, yoksa kendin yaz. Her vuruşta önce ayak bassın, sonra kalça, sonra omuz, en son kılıç gelsin. Darbeyi karşılayan yarım adım gerilesin, dizleri kırılsın. Yere basan ayak kaymasın. Sonra yalnız eteğe gerçek kumaş fiziği uygula: bele sabit dursun, bacaklara çarpsın, zırh plakalarının dışına çıkmasın, buruşup yukarı toplanmasın. Bitince aynı kareyi önden ve yandan küçük boy render et, yürüyen ayakları ve kılıcın bedene girip girmediğini kontrol et.
```

## 3. ışık
Düz sahne geceye döner.
```
Sahneyi geceye al. Arkadan ve yukarıdan soğuk bir ay ışığı vur, karakterlerin kenarı karanlıktan ayrılsın. Yandan sıcak bir fener ışığı ekle. Önden yalnız çok zayıf bir dolgu olsun, yüz tamamen kararmasın. Her şeyi aydınlatma, gölge kalsın. Zırhın parlaması beyaza patlamasın, ayna gibi parlayıp kararıyorsa pürüzlülüğünü artır. Kamera ve hareket aynı kalsın. Bitince üç kare render et: ikisinin de siluetini küçük ekranda ayırt edemiyorsan ışığı yeniden kur.
```

## 4. yağmur
Hava görünür olur, zemin ıslanır.
```
Sağanak yağmur ekle. Damlalar gerçek boyutta ve ince olsun, yakındaki bulanık, uzaktaki silik kalsın, karakterin arkasındaki damla önünden geçmesin. Damlalar en çok ışığın önünde görünsün. Zemini ıslat: su birikintisi net, kalan taş bulanık yansıtsın, birikintide damla halkaları olsun. Zırhın, şapkanın ve omzun üstünde küçük sıçramalar olsun. Kumaş ıslanınca koyulaşsın ama plastik gibi parlamasın. Uzaktaki ağaçlar sisin içinde kaybolsun. Bitince bir kare render edip bak: yağmur çizgi film gibi kalın ya da kar gibi benekli duruyorsa incelt. Taş zemin kar gibi beyaz parlıyorsa koyulaştır.
```

## 5. darbe
Vuruş hissedilir, zırh çatlar.
```
Vuruşları ağırlaştır. Kılıçlar değdiği anda görüntü üç kare neredeyse dursun, sonra devam etsin. Temas noktasından kıvılcım saçılsın, yer çekimiyle düşsün ve çevresini bir an aydınlatsın. Kamera kısa ve sert sarsılsın, yarım saniyede sönsün. Vurulan taraf geriye savrulsun. Her büyük darbede karşılayanın kameraya bakan omzu, son kesikte de düşenin bacak zırhı çatlasın. Çatlak kıl gibi ince olsun, bir sonraki darbede büyüsün. Çatlağın içi altın gibi parlasın. Ekranı beyaza boyama. Bitince darbe anının önündeki ve arkasındaki beşer kareyi yan yana koyup bak.
```

## 6. film kamerası
Oyun görüntüsü gider, film karesi gelir.
```
Görüntüyü sinema kamerasından çıkmış gibi yap. Lensi 35 ile 50 mm arasına al, arka planı hafif bulanıklaştır, netlik hep dövüşün üstünde kalsın. Hızlı hareketlere gerçek hareket bulanıklığı ver. Büyük olanı düşüren son kesiği ağır çekime al, kamerayı yavaşça yaklaştır, ikisi de kadrajda kalsın. Gölgeleri hafif maviye, sıcak ışıkları turuncuya çek, siyahları tamamen kapatma, çok ince gren ekle. Önce küçük boy bitir, dikey 1080x1920 render ne kadar sürecek söyle ve onayımı bekle. Bitince ilk, orta ve son kareyi açıp bak, onaylayınca 1080x1920 videoyu tek dosya olarak ver.
```
