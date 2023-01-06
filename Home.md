## MedAX Setup Plan

Chart of Accounts --> Ana hesaplar manuel girildikten sonra diğer detay hesaplar Excel üzerinden data girilecek, publish olacak

Ledger

1. Fiscal Calendar
2. Account Currency - Reporting Currency
3. Account Currency Exchange Rate Type
4. Account Structure --> Yeni bir structure oluşturuyoruz - MedAX-AS , Segment(Financial Dimensions) ekliyoruz - Dimension ayarları yapılacak

Ledger Journal Type

Tax 

Customer Accounts

Inventory - Muhasebe Bağlantıları(Inv. Posting) - Inventory Journals - Item Groups / Item Models


18.11.2022 

General Ledger Setup için account structure oluşturmamız gerekiyor. Account structure için hangi main accountlara hangi financial dimensions kullanılması gerekiyorsa onların tespit edilmesi gerekiyor

Tespit edilen boyutlar Financial Dimensions kısmında yaratılacak ve sonra main accountlara segment olarak eklenecek. 

Dynamics 365'te finansal boyutlar kullanılmaktadır. Bu sayede yapılan işlemler ile ilgili raporların daha detaylı bilgi içermesi sağlanmaktadır. MedAX programında kullanılması gereken finansal boyutlar Companies kısmında belirtilmiştir. İlk defa MedAX programı için gereken ledger içerisinde account structure oluşturulmalıdır. Bunları oluştururken yapılacak herbir mali hareketin hangi ana hesapları ve hangi finansal boyutları kullanması gerektiğini bu account structure içerisinde setup ını yapıyoruz. Bu nedenle hangi ana hesaplarda hangi finansal boyutun olacağı müşteri-danışman tarafından tespit edilmesi gerekmektedir. Müşteri finansal raporlarında neleri incelemek istiyorsa account structure buna göre dizayn edilmelidir. 

General Ledger kısmında financial dimensions belirlenmelidir. Bunun için istenen dimensionlar tek tek oluşturulması gerekmektedir. Boyutlar iki türlü oluşturulmaktadır. İlki tablolardaki veriler kullanılarak oluşturulmaktadır, ikincisi ise custom olarak oluşturulmaktadır. Tüm dimensions lar belirlendikten sonra account structure dizayn edilebilmektedir. Dimensionlar belirlenmeden dimension içermesi gereken account structure oluşturulamaz. Account structure oluştururken dimensions lar add segment kısmı ile eklenebilmektedir. Belirlenen ana hesap aralığı için en fazla 10 ayrı financial dimensions eklenebilmektedir. 

Account structure da yapıyı belirlerken ana hesap numaraları 100000..199999 gibi gösterilmektedir. Burada eklenen segment veya boyutun zorunlu olmaması durumunda "" bu işareti kullanıyoruz. Eğer zorunluysa bir şey belirtmeye gerek yok.  Segment veya boyutun her bir elemanı belirtilen ana hesaplar ile ilişkilendirilecekse * kullanıyoruz. Spesifik olarak mesela departman boyutunu düşünelim. Bu boyuta bağlı 10 dan 30 kadar departman olduğunu düşünelim. Bunlardan 23 ile 25 arası ilişkilendirilecek ise * 'ın yerine 23..25 olarak belirtiyoruz









