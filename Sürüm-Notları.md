## Gelecek Sürüm Planları

* Oyuncu tablosu doldururken başvuru mesajından sürükle bırak yapılarak hızlı doldurma sağlanabilir.
* Steam Kimliği girerken kimliğe göre otomatik adres oluşturması konusunda çalışılabilir.
* Yazılım diğer tablolara göre adapte edilecek.
* Puan durumuna göre puan tablosu otomatik olarak sıralanabilecek.

## v0.8 - 19 Ağustos 2018

* HTMLAgilityPack başvurusu güncellendi.
* Yazılım puan tablosuna adapte edildi, konuda bulunan puan tabloları yazılıma aktarılıyor.
* Her tablo kendine ait DataGridView üzerinde görülecek.
* Grup oyuncularını oyuncu tablosundaki verilere göre güncelleştirme mümkün.
* Oyuncu tablosunda takım değiştirildiğinde otomatik olarak arma da değiştiriliyor.
* Oyuncu tablosunu düzenlerken oluşan hatalar düzeltildi.
* Tabloları ve satırlarını algılama ve parçalama algoritmasında önemli ölçüde iyileştirme yapıldı, büyük bir bölümü kendi sınıflarına taındı.

## v0.6 - 5 Ağustos 2018

* Oyuncular tablosuna var olmayan bir oyuncu eklenebiliyor ve var olan bir oyuncu silinebiliyor.
* Ufak değişiklikler yapıldı.

## v0.3 - 4 Ağustos 2018

* Yazılım sadece organizasyona ait HTML kodlarının bulunduğu mesajda çalışıyor.
* Mesaj sahibi bilgisi, önemsiz olduğu kabul edilerek artık alınmıyor.
* Yazılım oyuncular tablosuna adapte edildi, buna göre oyuncular tablosunu algıladığı zaman bu tablodaki bilgileri bir BindingSource nesnesine aktarıyor.
* ComboBox yardımıyla düzenlenmek istenen tablo seçiliyor ve seçilen tablo DataGridView kontrolüne aktarılıyor.
* DataGridView aracılığıyla düzenlenen HTML kodu, panoya kopyala butonu yardımıyla panoya kopyalanıyor. Ardından çıkan MessageBox penceresi aracılığıyla isteğe bağlı olarak favori tarayıcıda mesaj düzenleme alanını açabiliyor.

## v0.1 - 3 Ağustos 2018

* Herhangi bir mesaja ait HTML kodu, ilgili mesajın numarası yazılıma girilerek alınabiliyor.
* Yukarıdaki HTML koduyla birlikte mesajı kimin yazdığının bilgisi de alınabiliyor.