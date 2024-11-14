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



Null olabilecek veriler için kolaylık sağlar. 
![image](https://github.com/user-attachments/assets/3ab5427e-0134-4542-956e-25e2a06c7c1a)
Null güvenliği için !! operatörü ile null olmayan bir değere dönüştürülebilir.


Extension Functions (Genişletme Fonksiyonları)
Kotlin, mevcut sınıflara yeni işlevler eklemeye izin verir:
![image](https://github.com/user-attachments/assets/286930b2-a7fb-47c4-a7e3-282f95d7b0f6)

Veri Sınıfları (Data Classes)
Kotlin, data class yapısı ile veri sınıflarının otomatik olarak equals(), hashCode(), toString() gibi işlevleri sağlamasını kolaylaştırır:
![image](https://github.com/user-attachments/assets/68c4698b-78a5-4c45-823d-cedaa9b411eb)

Koşullu İfadeler
Kotlin’de if ifadeleri tek bir değer döndürebilir, bu sayede if yapısını doğrudan bir değişkene atayabilirsiniz:
![image](https://github.com/user-attachments/assets/5b4b3d46-f038-42f6-9b8b-099b7f920c1e)

Döngüler
Kotlin for, while, ve do-while döngülerini destekler. for döngüsü özellikle koleksiyonlar üzerinde kullanılır:
![image](https://github.com/user-attachments/assets/994d0830-d5c0-435e-b3d8-d8ac4d737605)

Listeleme
Kotlin, liste, küme ve harita gibi koleksiyon yapıları sunar. List, Set ve Map koleksiyonları varsayılan olarak immutabledır (değiştirilemez), ancak mutableListOf, mutableSetOf gibi yapılarla mutable (değiştirilebilir) koleksiyonlar oluşturulabilir.
![image](https://github.com/user-attachments/assets/863c3edc-2e5e-47ec-a9e0-b0057a46121f)

Nesne Yönelimli Özellikler
Kotlin, nesne yönelimli programlama özelliklerini destekler:

Sınıflar: class anahtar kelimesi ile tanımlanır.
Soyut Sınıflar ve Arayüzler: abstract ve interface anahtar kelimeleri ile tanımlanır.
Kalıtım: Kotlin’de sınıflar varsayılan olarak finaldir ve open anahtar kelimesi ile kalıtıma izin verilir.
![image](https://github.com/user-attachments/assets/f2996e24-fa3c-4e24-aa42-d8076276e102)

### Kotlin'in Kullanım Alanları
a. Android Geliştirme
Kotlin, Android uygulama geliştirme için Google tarafından resmi olarak desteklenir. Android’de Kotlin kullanımı Java’ya göre daha az kodla aynı işlemleri yapabilme ve modern özellikler sunması açısından büyük avantaj sağlar.

b. Web Geliştirme
Kotlin/JS sayesinde Kotlin, JavaScript’e dönüştürülerek web geliştirme projelerinde kullanılabilir.

c. Sunucu Tarafı Geliştirme
Kotlin, sunucu tarafında Ktor gibi web çerçeveleriyle kullanılabilir. JVM üzerinde çalışması sayesinde Java’ya benzer bir performans sunar.

d. Native (Yerli) Geliştirme
Kotlin/Native, Kotlin’i Apple cihazları (iOS/macOS) ve diğer platformlar için derleyerek, C++ ve Swift gibi dillere alternatif olarak kullanılmasına imkan tanır.

