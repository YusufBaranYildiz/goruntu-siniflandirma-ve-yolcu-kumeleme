# Görüntü Sınıflandırma ve Yolcu Kümeleme

İki farklı veri türünde denetimli ve denetimsiz öğrenme akışlarını bir araya getiren bir bilgisayarlı görü ve analitik projesi. İlk notebook CIFAR-10 görüntüleri için evrişimli sinir ağı eğitirken ikinci notebook havalimanı yolcu trafiğini kümeleme yöntemleriyle inceler.

## Projeler

### CIFAR-10 görüntü sınıflandırması

[cifar10-goruntu-siniflandirma.ipynb](cifar10-goruntu-siniflandirma.ipynb) içinde görüntüler normalize edilir, etiketler one-hot biçimine dönüştürülür ve on sınıflı bir CNN eğitilir. Modelin test doğruluğu `%77,8` seviyesindedir.

Sınıf bazlı sonuçlar nesne grupları arasındaki zorluk farkını gösterir. `automobile` sınıfında F1 skoru `0,89`, `ship` sınıfında `0,86`, `horse` sınıfında `0,83` seviyesindedir. `cat` sınıfı `0,59`, `bird` sınıfı `0,68` ve `dog` sınıfı `0,71` F1 skorlarıyla modelin daha çok zorlandığı gruplar arasındadır.

### San Francisco Havalimanı yolcu kümeleri

[sfo-yolcu-kumeleme.ipynb](sfo-yolcu-kumeleme.ipynb) çalışmasında yolcu trafiği kayıtları temizlenip ölçeklendirilir. KMeans, DBSCAN ve Agglomerative Clustering yöntemleri karşılaştırılır. KMeans için yaklaşık `0,670`, Agglomerative için `0,700`, DBSCAN için `0,505` silhouette skoru elde edilir.

KMeans çözümünde üç küme oluşur. Kayıtların yaklaşık `%87`si tek bir düşük trafikli kümede toplanır. Bu kümenin ortalama yolcu sayısı `11.577`, medyanı ise `7.865` olur. Ortalamanın medyandan belirgin biçimde yüksek olması güçlü sağa çarpık bir dağılımı gösterir. Küçük ama çok yüksek yolcu hacimli diğer iki küme, verinin yoğun kuyruk kısmını oluşturur.

![SFO yolcu trafiği kümeleme grafiği](sfo-kumeleme.png)

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| [cifar10-goruntu-siniflandirma.ipynb](cifar10-goruntu-siniflandirma.ipynb) | CNN eğitimi, test değerlendirmesi ve sınıf bazlı karışıklık analizi |
| [sfo-yolcu-kumeleme.ipynb](sfo-yolcu-kumeleme.ipynb) | Veri temizleme, kümeleme karşılaştırması, silhouette ve elbow analizi |
| [sfo-kumeleme.png](sfo-kumeleme.png) | SFO çalışmasında üretilen kümeleme grafiği |

## Veri Seti

CIFAR-10 görüntüleri çalışma sırasında standart Keras veri yükleyicisiyle indirildiği için ayrıca depoya eklenmedi. Havalimanı çalışması `air-traffic-passenger-statistics.csv` dosyasını depo kökünde bekler. Bu CSV de depoda bulunmaz.

## Kurulum ve Çalıştırma

```powershell
python -m pip install tensorflow pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```
