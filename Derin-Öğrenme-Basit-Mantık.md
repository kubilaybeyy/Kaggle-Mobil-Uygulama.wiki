## Derin Öğrenme ve Kaggle Kütüphanesine Giriş.

Derin öğrenmede Kaggle ve kütüphanesi en çok kullanılan yaklaşım yöntemlerinden biridir. https://www.kaggle.com, sitesinde sınırsız içerik bulunmaktadır.

Kaggle ve Mobil uygulamalarda kullanılan kotlin dili son derece uyumludur. O yüzden bu ikili mobil projelerde fazla sorun çıkarmaz. 

Derin öğrenme modelleri ile çalışırken, verilerin ön işlenmesi, modele doğru bir şekilde sunulması ve öğrenme sürecinin etkin bir şekilde yönetilmesi gereklidir. Ayrıca, modelin mobil bir platformda çalıştırılacak olması durumunda, cihazların sınırlı işlemci gücü ve bellek kapasitesi gibi faktörler de göz önünde bulundurulmalı ve modelin performans optimizasyonları yapılmalıdır. Projede kullanılacak veri seti belirlenirken, veri sayısı, sınıf dengesi, kalite ve çeşitlilik gibi unsurlar incelenmeli; ardından veriler, eğitilecek modelin yapısına uygun olacak şekilde ölçeklendirilip işlenmelidir.

Öncelikle Derin Öğrenmenin nasıl kullanıldığı ne yapılması gerektiğini python dilinde basitçe inceleyelim. Eklememiz gerekiyor windowsta tensorflow artık desteklenmemektedir. Eski sürümlerini araştırarak kurulması gerekiyor. Tensorflow desteğine linux sistemlerinden devam ediyor.
Basit bir Kullanım gösterimi.


![image](https://github.com/user-attachments/assets/a8c30d0a-9287-40ed-be86-80fe7f11605f)

tensorflow (tf): Derin öğrenme modeli oluşturmak, veri işlemek ve GPU’yu yönetmek için kullanılan ana kütüphane.
numpy: Matematiksel işlemler ve diziler üzerinde çalışmak için kullanılır.
matplotlib.pyplot (plt): Görselleştirme yapabilmek için.
json: JSON dosyalarını okumak veya yazmak için.
warnings: Uyarıları bastırmak veya yönetmek için kullanılır.


Devamında random bir seed atanır opsiyonel ardı ardına çalıştırmada sorun yaşanmasın diye.

![image](https://github.com/user-attachments/assets/90d952ef-f387-4b08-8141-328477d82b52)

Eğer Test, Train yapacağınız verileri önceden belirlemek istiyorsanız ayırma işlemi yapılır. Modelin yavaş çalışıp yapılan deneme sürelerini uzatmasın diye fotoğraflara yeniden boyutlama yapılır. Bu işlem optimizasyona dahildir.

![image](https://github.com/user-attachments/assets/c24b56f0-7ee4-4203-9e31-43ce8bfaf1f3)

Daha sonra istenilen modele geçilir yada biraz daha ileri gidilmek istenirse kendi modelinizi oluşturabilirsiniz.
### VGG19
![image](https://github.com/user-attachments/assets/846af4a0-8753-4f13-80b4-d36f9568bb48)

VGG19: VGG19 modeli, özellikle görüntü sınıflandırma için çok kullanılan bir konvolüsyonel sinir ağıdır. keras.applications modülünden çağırılır.
input_shape=(224,224,3): Giriş boyutları (224, 224, 3) olarak belirlenmiştir, bu da modelin 224x224 boyutunda ve 3 renk kanalına (RGB) sahip görüntülerle çalışacağını belirtir.
weights='imagenet': Model, ImageNet üzerinde önceden eğitilmiş ağırlıklarla başlatılır. Bu, modelin birçok temel görüntü özelliğini zaten öğrenmiş olduğu anlamına gelir.
include_top=False: VGG19 modelinin üst katmanları, yani sınıflandırma katmanları hariç tutulur. Bu, yalnızca özellik çıkarma katmanlarını bırakır ve üzerine yeni sınıflandırma katmanları eklemeye olanak tanır.

Bu döngü, VGG19 modelindeki tüm katmanları dondurur. Böylece, model eğitilirken bu katmanların ağırlıkları değişmez. Bu strateji, modelin önceden öğrendiği özellikleri koruyarak yeni sınıflandırma katmanlarını eğitmeye odaklanmak için kullanılır.

Flatten(): VGG19 modelinin çıktısını düzleştirir (vektör haline getirir). Bu işlem, konvolüsyonel katmanlardan gelen iki boyutlu özellik haritasını, sınıflandırma katmanlarına girdi olarak verilmek üzere tek boyutlu hale getirir.

Dense(4, activation='softmax'): Son katman, modelin sınıflandıracağı sınıf sayısına göre ayarlanır. Burada 4 sınıf olduğunu varsayarak, Dense katmanı dört çıkış birimiyle tanımlanmıştır.
activation='softmax': softmax aktivasyon fonksiyonu, dört çıkış biriminin her birine 0 ile 1 arasında bir olasılık değeri atar ve toplamda 1 olacak şekilde normalleştirir. Bu, çok sınıflı sınıflandırma görevleri için yaygın olarak kullanılan bir aktivasyon fonksiyonudur.

Model(inputs=vgg.input, outputs=prediction): Yeni bir model oluşturulur. VGG19 modelinin girişini (vgg.input) kullanır ve sınıflandırma katmanında verilen çıkışları (prediction) üretir.
modelvgg.summary(): Modelin özetini ekrana yazdırır. Bu, modelin katman sayısını, her katmandaki parametre sayısını ve toplam parametre sayısını gösterir.
Bu kod, özellik çıkarma için önceden eğitilmiş VGG19 modelini kullanarak, yeni sınıflandırma katmanları ekleyip, dört sınıfa ayrılan bir görüntü sınıflandırma modeli oluşturur.

![image](https://github.com/user-attachments/assets/2a000495-86b7-4234-a8ad-cd0be9bd8432)

modelvgg.evaluate ifadesi, modelvgg modelini validation_dataset veri kümesi üzerinde değerlendirir ve belirli değerlendirme ölçütleri döndürür. 
loss: Modelin tahminlerindeki hata oranıdır loss kayıp olarak nitelendirilir ve yüksek loss yüksek kayıp yüksek hata anlamına gelir.

auc: AUC, modelin sınıflandırma doğruluğunu gösterir ve 1’e yakın bir değer, yüksek bir ayırt ediciliği işaret eder.

accuracy: Modelin doğruluk oranını temsil eder.

### ResNet50
![image](https://github.com/user-attachments/assets/31835814-db7b-4b43-9f64-0ccab34a8f4d)
ResNet50 modeli, çok katmanlı bir konvolüsyonel sinir ağıdır ve görüntü sınıflandırma gibi görevlerde oldukça etkilidir ve genellikle kullanılır.
VGG19 ile aynı şekilde kullanabiliyorsunuz ikisindede yapacağınız işleme göre doğruluk oranını yükseltmek için yapabilceğiniz birsürü eklenti var. Mesela fotoğraflar üzerinde işlem yaptığınızda eğer fotoğrafta çıkarım yapması gereken yere odaklayabilirseniz fotoğrafı keserek ayar çekerek. Model daha yüksek verimler alır. Onun haricinde fotoğraflar konusunda modelin doğruluğunu yükseltmek için yapabilceğiniz filtreler var. Bu filtreleri sırayla deneyip modelinizin sonuçlarını inceleyebilirsiniz. Dikkat edilmesi gerekenlerden konulardan biri de kırpma ve yeniden boyutlandırma işlemidir. Genelde datasetteki fotoğrafların çözünürlükleri, boyutları farklıdır o yüzden bir işlem yaparken fotoğrafların genelini incelemek gerekir.

**Doğruluğu yükseltebilecek birkaç ayar:**


**Döndürme (Rotation):** Görüntüleri çeşitli açılarla döndürerek modelin farklı açılardaki nesneleri tanıyabilmesini sağlar.

**Çevirme (Flipping):** Görüntüleri yatay veya dikey olarak çevirme modelin doğruluğunu yükseltebilir.

**Ölçeklendirme (Scaling):** Görüntü boyutlarını değiştirerek modelin nesnelerin boyutuna karşı duyarlılığını artırma. Bu özellik eğer düşük ölçekleme yaparsanız modelin hızını da yükseltir model daha hızlı öğrenir.
Parlaklık ve Kontrast Ayarlama: Görüntülerin parlaklık ve kontrastını değiştirerek çeşitli ışık koşullarında modelin doğruluğunu artırma.

**Gürültü Eklemek (Adding Noise):** Hafif gürültü eklemek, modele farklı durumlarda daha dayanıklı hale getirebilir.

**Önceden Eğitilmiş Modeller (Pre-trained Models):** ResNet, VGG, Inception, EfficientNet gibi ImageNet üzerinde eğitilmiş modelleri kullanmak, özellik çıkarma konusunda daha iyi sonuçlar verir.

**Transfer Öğrenme (Transfer Learning):** Önceden eğitilmiş bir modelin son katmanlarını çıkararak kendi veri kümeniz için yeniden eğitin. Bu, küçük veri kümelerinde bile iyi sonuçlar almanızı sağlar.

**Öğrenme Oranı (Learning Rate):** Modelin eğitimi sırasında ağırlıkların güncellenme hızını kontrol eder. Doğru öğrenme oranı, hızlı ve doğru bir şekilde yakınsama sağlar.

**Batch Size:** Batch boyutunu ayarlayarak daha stabil ve hızlı eğitim sağlayabilirsiniz. Küçük batch’ler genel olarak daha iyi genelleme yapabilirken, büyük batch’ler eğitimi hızlandırır.


**Epoch Sayısı:** Fazla epoch aşırı öğrenmeye neden olabilir, az epoch ise modelin yeterince öğrenmemesine yol açabilir. Doğru epoch sayısını early stopping ile belirleyebilirsiniz.

**Step Decay:** Belli epoch sayısından sonra öğrenme oranını düşürür. Step Decay, eğitim sırasında belirli bir hızla yakınsama sağlayıp, ardından daha küçük adımlarla daha hassas bir minimum noktaya ulaşmak istendiğinde kullanılır.
![image](https://github.com/user-attachments/assets/035603f5-1097-4bb7-8706-33e2966f2052)

**Exponential Decay:** Modelin sürekli ve kademeli bir şekilde daha küçük adımlarla yakınsama sağlamasına yardımcı olur. Özellikle büyük veri kümelerinde veya aşamalı olarak daha küçük adımlarla optimuma ulaşılması gereken durumlarda kullanılır. Kullanımı Step Decay ile aynıdır.

**Reduce on Plateau:** Modelin performansı belli bir noktada durursa öğrenme oranını düşürür.

**Dropout:* *Eğitim sırasında rastgele nöronları devre dışı bırakarak modelin fazla bağımlı olmasını engeller.

**L2 Düzenleme (Weight Decay):** Ağır ağırlıkların etkisini sınırlar, bu da aşırı öğrenmeyi azaltır.

**DataSet Geliştirme:** Modelin doğruluğunu artırmanın en doğrudan yollarından biri daha büyük ve çeşitli bir veri kümesi kullanmaktır. Veri kümenizi 
genişleterek, modelin daha farklı örnekler görmesini sağlayabilir ve genel performansını artırabilirsiniz.

**Renk Kanalları:** Renk alanındaki özellikler veya tek renk kanallarında analiz yapmak performans iyileştirebilir.

**Kenar Algılama:** Kenar algılama teknikleri (örneğin, Sobel veya Canny filtresi), nesneleri sınıflandırmada ek bilgi sağlayabilir.
Görüntü piksellerini normalleştirmek (örneğin, 0-1 aralığına getirmek veya ortalamayı çıkarmak) modelin daha stabil bir şekilde öğrenmesine yardımcı olur. Ayrıca modelin hızlı ve kararlı bir yakınsama sağlaması için verilerin belirli bir dağılıma sahip olması önerilir.
Modeli farklı doğrulama ve test veri kümeleri üzerinde test etmek, doğruluğunu gerçek veri üzerindeki performansına göre ayarlamanıza olanak tanır. Özellikle çapraz doğrulama (cross-validation) ile modeli daha iyi bir şekilde değerlendirebilirsiniz.

