Kotlin, 2011 yılında JetBrains tarafından geliştirilmiş modern, statik olarak yazılan bir programlama dilidir. Java Virtual Machine (JVM) üzerinde çalışır ve ayrıca JavaScript ile Native kod üretme desteği de sunar. 2017'de Google, Kotlin'i Android uygulama geliştirme için resmi olarak desteklenen bir dil olarak duyurdu. Kotlin, özellikle modern yazılım geliştirme için pratik özellikler sunarak Java'ya bir alternatif olarak görülmektedir.

Uygulama yapmak için javanın karşısında alternatif bir seçim sunar. Daha modern bir dildir ve Java karşısında yazım kolaylığı sağlar. Intellij Idea ile kolayca kullanabilirsiniz.

### Kotlin Özellikleri

![image](https://github.com/user-attachments/assets/2547b5bd-60f1-4100-83a4-3a1b0bf5fe70)

Kotlin statik yazılan bir dildir. Değişken türleri derleme sırasında belirlenir. val ve var şeklinde 2 farklı tanımlama vardır. 
val: Sabit bir değişken tanımlar. Atandıktan sonra değeri değiştirilemez.
var: Değişken bir tanım sağlar. Değeri atanıp güncellenebilir.

![image](https://github.com/user-attachments/assets/fca511c1-a27a-4c97-82ca-0e21f0921f37)

Veri tiplerinin kullanımı.

![image](https://github.com/user-attachments/assets/c2db48ba-5327-49bc-add8-af1d2ff7b829)

Matematik işlemlerinde kolaylık sağlar.

![image](https://github.com/user-attachments/assets/1c629cd7-bcea-4068-871b-e9050750e3b1)

If Else kullanımı.

![image](https://github.com/user-attachments/assets/fee4fa8c-d213-4128-ab1d-21e0f877b0c4)

For basitleştirilmiş kullanımı.
![image](https://github.com/user-attachments/assets/19b1c8a8-0e09-4768-968c-73ba8d2ee55f)


Null olabilecek veriler için kolaylık sağlar. 
![image](https://github.com/user-attachments/assets/0a007a35-bd9a-4801-8b94-81b6e7fef168)
Null güvenliği için !! operatörü ile null olmayan bir değere dönüştürülebilir.


Extension Functions (Genişletme Fonksiyonları)
Kotlin, mevcut sınıflara yeni işlevler eklemeye izin verir:

![image](https://github.com/user-attachments/assets/bbfaf523-62e7-4111-8f95-44f00cc1f150)

Veri Sınıfları (Data Classes)
Kotlin, data class yapısı ile veri sınıflarının otomatik olarak equals(), hashCode(), toString() gibi işlevleri sağlamasını kolaylaştırır:

![image](https://github.com/user-attachments/assets/ed3cb98d-c537-4e72-a5b7-a3463e787001)

Koşullu İfadeler
Kotlin’de if ifadeleri tek bir değer döndürebilir, bu sayede if yapısını doğrudan bir değişkene atayabilirsiniz:

![image](https://github.com/user-attachments/assets/a97d331a-e8dc-4d11-bab1-b943bfdb81f1)

Döngüler
For döngüsünün örnek kullanımlarından biri:

![image](https://github.com/user-attachments/assets/1e337215-dce7-4ab5-983d-c79159fe59d8)

Listeleme
Kotlin, liste, küme ve harita gibi koleksiyon yapıları sunar. List, Set ve Map koleksiyonları varsayılan olarak immutabledır (değiştirilemez), ancak mutableListOf, mutableSetOf gibi yapılarla mutable (değiştirilebilir) koleksiyonlar oluşturulabilir.

![image](https://github.com/user-attachments/assets/9f8dbd4b-eef4-422c-bb9f-be68ca991760)
![image](https://github.com/user-attachments/assets/cfe4f500-457d-4195-8589-7e6cf0bf9486)


Nesne Yönelimli Özellikler
Kotlin, nesne yönelimli programlama özelliklerini destekler:

Sınıflar: class anahtar kelimesi ile tanımlanır.
Soyut Sınıflar ve Arayüzler: abstract ve interface anahtar kelimeleri ile tanımlanır.
Kalıtım: Kotlin’de sınıflar varsayılan olarak finaldir ve open anahtar kelimesi ile kalıtıma izin verilir.

![image](https://github.com/user-attachments/assets/4f7c54d5-d92f-4c3d-9610-a8faa34854d5)

![image](https://github.com/user-attachments/assets/f6c70063-2999-458b-95c2-6e8c5bf138a9)


### Kotlin'in Kullanım Alanları
a. Android Geliştirme
Kotlin, Android uygulama geliştirme için Google tarafından resmi olarak desteklenir. Android’de Kotlin kullanımı Java’ya göre daha az kodla aynı işlemleri yapabilme ve modern özellikler sunması açısından büyük avantaj sağlar.

b. Web Geliştirme
Kotlin/JS sayesinde Kotlin, JavaScript’e dönüştürülerek web geliştirme projelerinde kullanılabilir.

c. Sunucu Tarafı Geliştirme
Kotlin, sunucu tarafında Ktor gibi web çerçeveleriyle kullanılabilir. JVM üzerinde çalışması sayesinde Java’ya benzer bir performans sunar.

d. Native (Yerli) Geliştirme
Kotlin/Native, Kotlin’i Apple cihazları (iOS/macOS) ve diğer platformlar için derleyerek, C++ ve Swift gibi dillere alternatif olarak kullanılmasına imkan tanır.

