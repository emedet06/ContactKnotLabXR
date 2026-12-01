# ContactKnotLab XR · Kontakt Düğüm Laboratuvarı

[![Lisans: MIT](https://img.shields.io/badge/lisans-MIT-blue.svg)](LICENSE)

Odanın her noktasında küçük bir düzlem var. Kaleminiz yalnızca bulunduğu düzlemin içinde ilerleyebiliyor. Bu kısıtla bir düğüm çizdiğinizde elinizde bir **Legendrian düğüm** olur.

ContactKnotLab XR, R³ üzerindeki kontakt yapıları ve Legendrian düğümleri elle deneyimlemek için tarayıcıda çalışan bir laboratuvardır. Masaüstünde, VR gözlükte ve karma gerçeklikte (passthrough AR) çalışır. KnotLab XR'ın kardeşidir: düğüm tanıma ve polinom motorunu ondan alır.

![Sağ yonca: kontakt düzlemleri, ön izdüşüm (arkada), Lagrange izdüşümü (altta) ve düzlemler boyunca itilmiş kopya K′](docs/kontakt-itme.png)

**Tek bir HTML dosyası.** Sunucu, kurulum ya da derleme gerekmez. Bütün hesaplar tarayıcıda yapılır.

---

## Neler yapabilirsiniz

- **İki kontakt yapı.**
  - **Sıkı:** ξ<sub>std</sub> = ker(dz − y dx).
  - **Aşırı bükümlü:** ξ<sub>OT</sub> = ker(cos r dz + r sin r dθ).

  Düzlemler odayı doldurur. Renkleri eğimlerini gösterir: yatay düzlemler camgöbeği, dik düzlemler kehribar renklidir. *Yalnız bir doğru boyunca* seçeneği düzlemlerin dönüşünü tek bir doğru üzerinde gösterir:
  - ξ<sub>std</sub>'de y ekseni boyunca düzlemler dönerek dikleşir.
  - ξ<sub>OT</sub>'de eksenden dışarı giden bir ışın boyunca düzlemler durmadan döner ve r = π'de yeniden yataylaşır.
- **Legendrian kalem.** Elinizi (VR) ya da fareyi (masaüstü) nereye götürürseniz götürün, kalem yalnızca bulunduğu düzlemin içinde ilerler.
  - Kalemin ucunda o noktadaki düzlem (sarı disk) ve yasak yön (kırmızı ok) görünür.
  - Elinizi yasak yöne götürürseniz kalem gelmez. O yönde ilerlemek için düzlemlerin dönmesinden yararlanarak küçük döngüler çizmeniz gerekir. Legendrian yaklaştırma teoremindeki zikzakların sezgisi budur.
  - *Kapat*, son noktayı ilk noktaya Legendrian bir yolla bağlar. Böyle bir yol her zaman vardır (Chow–Rashevskii); burada atış yöntemiyle bulunur.
- **Ön izdüşümünü çiz.** Arkadaki tahtaya kapalı bir eğri çizin.
  - Dikey teğetler kasplara çevrilir ve eğri y = dz/dx ile 3B'ye kaldırılır. Bu, ön izdüşümünden Legendrian düğüme giden standart yoldur.
  - Kesişimlerde hangi ipliğin önde olduğunu siz seçmezsiniz: eğimi küçük olan iplik öndedir.
  - Eğimler odayı taşıracak kadar büyükse (x, y, z) ↦ (x, λy, λz) ölçeklemesi uygulanır. Bu dönüşüm kontakt yapıyı korur.
- **Kaspların nasıl oluştuğu.** Her kasp hem 3B eğri üzerinde hem tahtada işaretlenir: yeşil yukarı, turuncu aşağı kasp.
  - Kasptan tahtaya giden ışın, o noktada eğriye teğettir. Orada teğet ∂y yönündedir, yani dx = 0 ve dz = y·dx = 0; gölge durup geri döner.
  - *İzdüşüm ışınları* seçeneği gölgenin bütün eğri için nasıl oluştuğunu gösterir.
- **Kontakt çerçevesi ve tb.** *K'yi düzlemler boyunca it*, K'yi iki yoldan birinde iter:
  - *düzlem içinde*: kontakt düzlemleri içinde, K'ye dik yönde;
  - *düzleme dik*: ξ<sub>std</sub>'de ∂z (Reeb alanı) yönünde.

  Mor kopya K′ ile K arasındaki mor şerit, kontakt çerçevesini gösterir. tb = lk(K, K′), Gauss bağlantı integraliyle hesaplanır. ∂z itmesinde K′ ön izdüşümde yalnızca yukarı kayar; tahtada K ile K′ arasındaki kesişimler ± ile işaretlenir ve işaretlerin yarısı tb'yi verir. *Kontakt şeridi* seçeneği K boyunca kontakt düzlemlerinden kesilmiş şeridi gösterir.
- **Dönme sayısı rot.** rot, teğet vektörün kontakt düzlemleri içinde kaç tur döndüğüdür. Düzlem alanının küresel bir çatısına göre ölçülür:
  - ξ<sub>std</sub>'de çatı ∂y'dir.
  - ξ<sub>OT</sub>'de çatı s = cos θ e<sub>r</sub> − sin θ (cos r e<sub>θ</sub> − sin r e<sub>z</sub>) alınır. Bu alan eksen üzerinde de pürüzsüzdür ve hiç sıfır olmaz.
- **Düğüm tipi ve Bennequin.**
  - Düğüm KnotLab'ın motoruyla tanınır (Jones, Alexander, imza).
  - Cinsi ve KnotInfo'daki en büyük tb değeri gösterilir.
  - Bennequin eşitsizliği tb + |rot| ≤ 2g − 1 denetlenir. Aşırı bükümlü diskin kenarı (tb = 0, rot = 1) bu eşitsizliği bozar; ξ<sub>OT</sub>'nin sıkı olmadığı buradan görülür.
  - tb + rot'un tek olduğu da her düğümde denetlenir.
- **VR ve karma gerçeklik.**
  - Sol tarafta bir menü paneli, sağda değişmezler paneli bulunur.
  - Sağ tetik kalemle çizer ya da tahtaya ön izdüşüm çizer. *Tut / döndür* aracında tetik, her araçta da kavrama tuşu sahneyi tutup çevirir.
  - El takibinde çimdik tetik gibi çalışır.

![Aşırı bükümlü yapı: z = 0, r ≤ π diski, radyal yaprakları ve kenarı; Bennequin eşitsizliği bozuluyor](docs/asiri-bukumlu-disk.png)

## Hesaplananlar ve nasıl

Her değişmez birden çok yoldan hesaplanır ve sonuçların uyuşup uyuşmadığı ekranda gösterilir.

| Değişmez | Yol | Ayrıntı |
|---|---|---|
| tb | İtme | K′ = K + ε·v. v ya düzlem içinde K'ye dik birim vektördür (N × T) ya da düzleme dik vektördür. tb = lk(K, K′), çokgenler için kesin Gauss integraliyle (katı açılar) hesaplanır. ε, K'nin birbirine komşu olmayan iki parçası arasındaki en kısa uzaklığın (doğru parçası–doğru parçası, ızgarayla) 0,3 katından kısa tutulur; böylece K′ K'ye değmez. |
| tb | Ön izdüşüm (ξ<sub>std</sub>) | tb = w − ½·(kasp sayısı). Kesişimde eğimi küçük olan iplik öndedir. |
| tb | Lagrange izdüşümü (ξ<sub>std</sub>) | tb = xy-izdüşümünün yazımı. |
| rot | Çatı | Teğetin, düzlemin dα yönüyle ölçülen açısının toplam değişimi / 2π. |
| rot | Ön izdüşüm (ξ<sub>std</sub>) | rot = ½(D − U). Kasp, y bu kasptan geçerken artıyorsa ve kasp sağdaysa aşağıdır, solda ise yukarıdır. |
| rot | Lagrange izdüşümü (ξ<sub>std</sub>) | rot = xy-teğetinin dönme sayısı. |

- **Legendrian olma:** Ekranda en büyük |α(T)|/|T| gösterilir.
- **Kalem:** Her adımı orta nokta kuralıyla kendi düzlemine izdüşürür (ikinci mertebe). El ne kadar hareket ettiyse o kadar ilerler; geri dönüşleri reddeder, çünkü pürüzsüz bir eğri kendi üstüne dönemez.
- **Kalemle çizilip kapatılan eğriler (ξ<sub>std</sub>):** Bu eğriler Lagrange izdüşümünden kesin olarak yeniden kurulur: (x, y) biraz düzgünleştirilir, z = z₀ + ∫ y dx yeniden hesaplanır. ∮ y dx'in küçük kapanma hatası, y'yi dx ≠ 0 olan yerlerde azıcık kaydırarak giderilir. Sonuç tam Legendrian ve kapalı bir eğridir. Çözünürlüğün altındaki zikzaklar ve iki ipliğin neredeyse değdiği yerler de düzeltilir. İki iplik 0,01'den yakın kalırsa ekranda uyarı çıkar.

## Doğrulama

| Ne | Sonuç |
|---|---|
| Hazır Legendrian düğümler: uçan daire, S₊, S₋, sağ yonca, zikzaklı sol yonca, Hopf bağı | tb ve rot üç yoldan da aynı çıkıyor. Düğümsüz: tb −1, rot 0. S₊: tb −2, rot +1. S₋: tb −2, rot −1. Sağ yonca: 3₁, tb 1 (KnotInfo'daki en büyük değer), rot 0. Sol yonca: m(3₁), tb −8, rot 3. Hopf bağı: her bileşende tb −1, rot 0, lk 1. |
| Aşırı bükümlü diskin kenarı | tb = 0, rot = 1; Bennequin bozuluyor. |
| Rastgele elle çizilmiş gibi ön izdüşümler | 40 / 40: tb ve rot üç yoldan aynı, tb + rot tek. |
| Elle çizilmiş gibi kalem yolları (ξ<sub>std</sub> ve ξ<sub>OT</sub>, 72 Hz, titrek ve süzülmüş) | 40 / 40'ta tb + rot tek. ξ<sub>std</sub>'deki 20 yolun 18'inde üç yol aynı sonucu veriyor. Kalan ikisinde iki iplik 10⁻³'ten yakın geçiyor ve uygulama bunu uyarıyla bildiriyor. |
| Kapatma | Uçlar arasındaki hata 10⁻⁹'dan küçük. Kapanan eğride en büyük |α(T)|/|T| 10⁻⁵ ile 10⁻³ arasında. |
| VR (IWER öykünücüsü, Quest 3) | Menü düğmeleri, kalemle çizme ve kapatma, hazır düğümler ve ξ<sub>OT</sub>. |

## Çalıştırma

`index.html` dosyasını açın. GitHub Pages'te yayınlarsanız VR ve AR, HTTPS üzerinden doğrudan çalışır. Quest Browser ve WebXR destekli Chrome'da denendi.

## Sınırlamalar

- Ön izdüşüm ve Lagrange izdüşümü formülleri yalnızca ξ<sub>std</sub> için geçerlidir. ξ<sub>OT</sub>'de tb itmeyle, rot çatıyla hesaplanır.
- Düğüm tipi, sadeleştirilmiş diyagram 16 kesişime kadarsa tanınır.
- En büyük tb değerleri KnotInfo'dan gelir ve 10 kesişime kadar olan asal düğümleri kapsar.
- Legendrian Reidemeister hamleleri ve Legendrian izotopi sınıflandırması (örneğin Chekanov–Eliashberg değişmezleri) yoktur.

## Kaynaklar

- J. B. Etnyre, Legendrian and transversal knots, *Handbook of Knot Theory*, Elsevier, 2005, 105–185 (ön ve Lagrange izdüşümü, tb = w − ½c, rot = ½(D − U), kesişimde eğimi küçük olan öndedir, kararlılaştırma, Legendrian yaklaştırma).
- J. B. Etnyre, Introductory lectures on contact geometry, *Proc. Sympos. Pure Math.* 71 (2003), 81–107.
- H. Geiges, *An Introduction to Contact Topology*, Cambridge University Press, 2008.
- D. Bennequin, Entrelacements et équations de Pfaff, *Astérisque* 107–108 (1983), 87–161.
- Y. Eliashberg, Contact 3-manifolds twenty years since J. Martinet's work, *Ann. Inst. Fourier* 42 (1992), 165–192 (Bennequin eşitsizliğinin sıkı yapılardaki biçimi; aşırı bükümlü disk).
- Y. Eliashberg, Classification of overtwisted contact structures on 3-manifolds, *Invent. Math.* 98 (1989), 623–637.
- W. Chongchitmate, L. Ng, An atlas of Legendrian knots, *Experimental Mathematics* 22 (2013), 26–37.
- L. Ng, Maximal Thurston–Bennequin number of two-bridge links, *Algebr. Geom. Topol.* 1 (2001), 427–434; On arc index and maximal Thurston–Bennequin number, arXiv:math/0612356.
- C. Livingston, A. H. Moore, KnotInfo: Table of Knot Invariants (en büyük Thurston–Bennequin sayıları).
- K. Klenin, J. Langowski, Computation of writhe in modeling of supercoiled DNA, *Biopolymers* 54 (2000), 307–317 (çokgenler için kesin Gauss integrali).
- W.-L. Chow (1939), P. K. Rashevskii (1938): kontakt dağılımında her iki nokta yatay (Legendrian) bir yolla birleştirilebilir.

### Benzer çalışmalar

- *Knoty* (Heidelberg HEGL; S. Stein): Legendrian düğümleri ve kontakt yapıları Python'da 3B olarak çizer, SVG ön izdüşümlerinden düğüm kurar.

ContactKnotLab XR bunlardan farklı olarak düzlemler içinde kalan bir kalemle elle çizmeyi, kaspların ve itilmiş kopyanın canlı gösterimini, aşırı bükümlü yapıyı ve VR/AR'yi bir araya getirir.

## Lisans ve atıf

MIT lisansı. Düğüm tanıma, polinom ve geometri motoru [KnotLab XR](../knotlab-xr)'dan alınmıştır (aynı lisans).
