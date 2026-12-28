# düz sahneyi filme çeviren altı prompt

aynı dövüş, arada altı katman var. her katman için bir prompt.

![düz halinden son haline sekiz kare](alti-gecis.jpg)

soldan sağa: düz hali, gerçek model, gerçek hareket, ışık, yağmur, darbe, film kamerası, son hali.

**promptlar burada: [promptlar.md](promptlar.md)**

## ne lazım

- [blender](https://www.blender.org/download/), ücretsiz.
- claude code. ücretli claude planı ister.
- 1. prompt için iki 3b model: biri küçük karakter, biri büyük. [sketchfab](https://sketchfab.com)'da "downloadable" süzgecini aç, lisansı cc by ya da cc0 olanı seç, glb olarak indir.

## nasıl kullanılır

1. boş bir klasör aç, içine "modeller" adında bir klasör koy, indirdiğin modelleri oraya at. her modelin yanına sayfa bağlantısını ve lisansını yazdığın bir metin dosyası ekle.
2. klasörü claude code'da aç. sahnen yoksa 0 numaralı promptla başla.
3. 1'den 6'ya sırayla yapıştır. her kutunun sağ üstünde kopyalama düğmesi var.
4. biri bitip sonucunu görmeden sonrakine geçme. her adımdan önce "klasörün bir kopyasını al" yaz, beğenmezsen ona dönersin.

## bilmen gerekenler

- sonuç videodakinin birebir aynısı çıkmaz, her seferinde biraz farklı yapıyor.
- videodaki sahne bu promptlardan önce, aynı altı adımla ama çok daha fazla deneme ve düzeltmeyle yapıldı.
- bütün adımlar bir iki saat sürebilir. ekran kartın yoksa 1080x1920 render bir günü geçebilir, küçük boyda bırak.
- biz promptları küçük boyda baştan sona denedik, tam boy videoyu bu denemede işlemedik.
- cc by lisanslı model kullanırsan paylaşırken modeli yapanın adını yazman gerekiyor.

## videodaki modeller

ikisi de [cc by 4.0](https://creativecommons.org/licenses/by/4.0/), ikisinde de değişiklik yapıldı (iskelet, kılıç, malzeme, çatlaklar):

- ["Knight (Final)"](https://sketchfab.com/3d-models/knight-final-6234171380f14c77b3d89efe973e9fab), Daniel Gryningstjerna (dangry)
- ["Japanese Clothes"](https://sketchfab.com/3d-models/japanese-clothes-a87d993c197749e3a243fac636f23485), Takeru (takeru1124)

beden ve iskelet: [mpfb2 / makehuman](https://github.com/makehumancommunity/mpfb2), cc0.

takıldığın yer olursa instagram'dan yaz: [@batuhan.artificial](https://www.instagram.com/batuhan.artificial/)
