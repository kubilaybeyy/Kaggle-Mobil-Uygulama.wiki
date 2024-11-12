``# Derin Öğrenme ve Kaggle Kütüphanesine Giriş.

Derin öğrenmede Kaggle ve kütüphanesi en çok kullanılan yaklaşım yöntemlerinden biridir. https://www.kaggle.com, sitesinde sınırsız içerik bulunmaktadır.

Kaggle ve Mobil uygulamalarda kullanılan kotlin dili son derece uyumludur. O yüzden bu ikili mobil projelerde fazla sorun çıkarmaz. 

Derin öğrenme modelleri ile çalışırken, verilerin ön işlenmesi, modele doğru bir şekilde sunulması ve öğrenme sürecinin etkin bir şekilde yönetilmesi gereklidir. Ayrıca, modelin mobil bir platformda çalıştırılacak olması durumunda, cihazların sınırlı işlemci gücü ve bellek kapasitesi gibi faktörler de göz önünde bulundurulmalı ve modelin performans optimizasyonları yapılmalıdır. Projede kullanılacak veri seti belirlenirken, veri sayısı, sınıf dengesi, kalite ve çeşitlilik gibi unsurlar incelenmeli; ardından veriler, eğitilecek modelin yapısına uygun olacak şekilde ölçeklendirilip işlenmelidir.

Öncelikle Derin Öğrenmenin nasıl kullanıldığı ne yapılması gerektiğini python dilinde basitçe inceleyelim. 

tensorflow (tf): Derin öğrenme modeli oluşturmak, veri işlemek ve GPU’yu yönetmek için kullanılan ana kütüphane.
numpy: Matematiksel işlemler ve diziler üzerinde çalışmak için kullanılır.
matplotlib.pyplot (plt): Görselleştirme yapabilmek için.
json: JSON dosyalarını okumak veya yazmak için.
warnings: Uyarıları bastırmak veya yönetmek için kullanılır.


`import pandas as pd `
`import tensorflow as tf\n`
`import numpy as np\n`
`import matplotlib.pyplot as plt`
`import json`
`import warnings`

Devamında random bir seed atanır opsiyonel ardı ardına çalıştırmada sorun yaşanmasın diye.

`seed = 6745`
`tensorflow.random.set_seed(seed)`
`np.random.seed(seed)`
`# Turn off warnings for cleaner looking notebook`
`warnings.simplefilter('ignore')`
