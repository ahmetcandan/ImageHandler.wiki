Projeyi çalıştırmadan önce Solition içerisindeki GenerateDBScript.sql dosyasını Sql Management Studio üzerinde çalıştırmayı ve Web.config dosyasındaki connectionString'i kendinize makinenize göre ayarlamayı unutmayın.

Proje Database'de byte array şeklinde tutulan resimlerin Asp.Net HttpHandler ile gösterilmesini sağlar.
İlk defa bir request alınıyorsa eğer, resim database'den okunarak gösterilir ve diske .jpeg uzantılı olarak kaydedilir.
İlk request'den sonra gelen her request'lerde image database'den okumak yerine file system'den okunarak gösterilir.
Eğer ki dosya dizininden resimleri silerseniz tekrardan ilk request'miş gibi database'den okuyacaktır.

Bir resmin son güncel hali ImageHandler'dan gelmesini istiyorsanız bir image update olduğunda gidip dizinden de silerseniz ImageHandler tekrardan database'den okuyarak son halini getirecektir.
