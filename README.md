# gri kukladan film sahnesine: on prompt

aynı dövüş, arada on geçiş var. her geçiş için bir prompt.

![on geçişten on kare](on-gecis.jpg)

sırasıyla: hareket kaydı, ayak basması, kılıç savruluşu, kıvılcım, kumaş ve zırh, ay ışığı, duman izi, darbede donma, yavaş çekim, dönen kamera.

**promptlar burada: [promptlar.md](promptlar.md)**

## ne lazım

- [blender](https://www.blender.org/download/), ücretsiz.
- claude code. ücretli claude planı ister.
- istersen iki 3b model: biri küçük karakter, biri büyük. [sketchfab](https://sketchfab.com)'da "downloadable" süzgecini aç, lisansı cc by ya da cc0 olanı seç, glb olarak indir. model yoksa claude sade bedenlerle devam eder.
- istersen hareket kaydı (bvh ya da fbx). yoksa claude hareketi kendi yazar, sonuç daha sade olur.

## nasıl kullanılır

1. boş bir klasör aç. içine "modeller" ve "hareket" adında iki klasör koy, indirdiklerini oraya at. her modelin yanına sayfa bağlantısını ve lisansını yazdığın bir metin dosyası ekle.
2. klasörü claude code'da aç. sahnen yoksa 0 numaralı promptla başla.
3. 1'den 10'a sırayla yapıştır. her kutunun sağ üstünde kopyalama düğmesi var.
4. biri bitip sonucunu görmeden sonrakine geçme. her adımdan önce "klasörün bir kopyasını al" yaz, beğenmezsen ona dönersin.

## bilmen gerekenler

- sonuç videodakinin aynısı çıkmaz. videodaki sahne aynı on adımla, ama gerçek hareket kaydı, hazır modeller ve çok daha fazla deneme ve düzeltmeyle yapıldı.
- promptları modelsiz ve hareket kayıtsız, küçük boyda denedik. 2, 4, 6, 7 ve 8 tam çalıştı. 0, 1, 3, 5, 9 ve 10 kısmen çalıştı, en çok kılıcın bedene girmesi ve kumaş uğraştırdı. takılan cümleleri sonradan düzelttik, düzeltilmiş hâlini yeniden denemedik.
- bütün adımlar saatler sürebilir. ekran kartın yoksa 1080x1920 render ayrıca saatler alır, denemeleri küçük boyda yap.
- cc by lisanslı model kullanırsan paylaşırken modeli yapanın adını yazman gerekiyor.

## videoda kullanılanlar

ikisi de [cc by 4.0](https://creativecommons.org/licenses/by/4.0/), ikisinde de değişiklik yapıldı (iskelet, kılıç, malzeme):

- ["Knight (Final)"](https://sketchfab.com/3d-models/knight-final-6234171380f14c77b3d89efe973e9fab), Daniel Gryningstjerna (dangry)
- ["Japanese Clothes"](https://sketchfab.com/3d-models/japanese-clothes-a87d993c197749e3a243fac636f23485), Takeru (takeru1124)

beden ve iskelet: [mpfb2 / makehuman](https://github.com/makehumancommunity/mpfb2), cc0.

hareket: The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.

sesler: freesound'dan cc0 lisanslı gerçek kayıtlar.

takıldığın yer olursa instagram'dan yaz: [@batuhan.artificial](https://www.instagram.com/batuhan.artificial/)

ilk sürümdeki altı prompt: [eski/](eski/)
