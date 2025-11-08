Soru1

mergeArrays isminde generic bir fonksiyon oluşturdum. Fonksiyonun görevi, iki ayrı türdeki diziyi kabul edip, onları tek bir çatı altında toplamaktır. Fonksiyonun döndürdüğü sonuç (T | U)[] tipinde birleşik bir dizidir.

Soru2

Car ve Truck isminde iki sınıf tasarladım. useVehicle fonksiyonunda, gelen nesnenin hangi sınıfa ait olduğunu anlamak için in operatörü ile bir "type guard" (tip koruyucusu) kullandım. Bu kontrol sonucunda eğer nesne bir Truck ise, loadCargo() metodunu da ekstradan çağırıyor.

Soru3

Bir Logger sınıfı yazdım ve bu sınıfın içine logHistory adında private (özel) bir değişken ekledim. Bu sayede log kayıtlarına dışarıdan direkt müdahale edilmesini engelledim. Kayıtlara erişim, yalnızca getHistory() metodu aracılığıyla kontrollü bir şekilde sağlanıyor.

Soru4

getProperty adında generic bir fonksiyon hazırladım. Bu fonksiyon, bir nesne (T tipinde) ve o nesnenin anahtarlarından birini (keyof T tipinde) parametre olarak alıyor. Geriye de o anahtara karşılık gelen değeri (T[K] tipinde) döndürüyor.

Soru5

search fonksiyonu için iki ayrı kullanım senaryosu (overload) belirledim. Eğer fonksiyona number tipinde bir ID verilirse, tek bir User nesnesi dönüyor. Eğer string tipinde bir isim verilirse, o isme uyan bir User dizisi (User[]) dönüyor. Bu iki imzayı da destekleyen ana fonksiyon implementasyonu aşağıdadır.

Soru6

Generic bir MemoryCache sınıfı tasarladım. Bu sınıf, Map veri yapısını temel alarak çalışıyor ve set(), get() ile clear() metotlarını içeriyor. Bu sayede basit bir bellek içi önbellek mekanizması oluşturdum.

Soru7

updateUser isimli bir fonksiyon yazdım. Bu fonksiyon, bir kullanıcının tüm bilgilerini değil, sadece istenen kısımlarını güncellemek için kullanılıyor. Bunu sağlamak için Partial<User> tipinden faydalandım. Güncelleme sonrası fonksiyon, dışarıdan değiştirilemez bir Readonly<User> nesnesi döndürüyor.

Soru8

sum adında bir fonksiyon tanımladım. Bu fonksiyon, rest operatörü (...nums: number[]) sayesinde belirsiz sayıda sayıyı parametre olarak alabiliyor. Gelen tüm sayıları toplamak için dizilerde kullanılan reduce() metodunu kullandım.

Soru9

Shape adında bir abstract (soyut) sınıf oluşturdum ve içine getArea() adında soyut bir metot ekledim. Daha sonra Circle (Daire) sınıfını bu Shape sınıfından türettim. Circle sınıfı, getArea() metodunu kendine özgü ($\pi \cdot r^2$ formülünü kullanarak) bir alan hesaplaması yapacak şekilde "override" etti (ezdi).

Soru10

MathHelper isminde bir yardımcı sınıf yazdım. İçerisindeki PI değişkenini ve calculateCircumference() metodunu static olarak tanımladım. Bu yaklaşım sayesinde, sınıfın bir "new" ile örneğini (instance) oluşturmaya gerek kalmadan, doğrudan MathHelper.PI gibi çağırabiliyoruz.

Soru11

UnwrapPromise<T> adında özel bir tip (utility type) oluşturdum. Bu tip, kendisine verilen T tipini kontrol ediyor: Eğer T bir Promise ise, o Promise'in çözümlendiğinde döneceği tipi (içindeki değeri) alıyor. Eğer Promise değilse, T tipine dokunmuyor. (Örn: Promise<number>'ı number yapar).

Soru12

Bir fonksiyondan dönen değeri tespit edebilmek için GetReturnType<T> adında bir tip yazdım. Bu, TypeScript'in hazır ReturnType<T> tipinin çalışma prensibini taklit ediyor ancak sıfırdan kodlandı. infer anahtar kelimesini kullanarak fonksiyonun dönüş tipini yakalayıp bu tipi sonuç olarak döndürüyor.

Soru13

CreateGetters<T> isminde, bir nesne tipini alıp onu "getter" metotlarına dönüştüren bir tip yazdım. (Örneğin, id alanı getId() metoduna dönüşüyor). Bu dönüşümü gerçekleştirmek için keyof ile anahtarları gezdim, Template Literal ve Capitalize tiplerini kullanarak metot isimlerini oluşturdum.

Soru14

DeepReadonly<T> adında bir tip oluşturdum. Bu tip, TypeScript'in standart Readonly<T>'sinden farklı olarak, bir nesnenin sadece en üst seviyesini değil, iç içe (nested) bulunan tüm alt nesnelerini de readonly (salt okunur) hale getiriyor. Böylece objenin hiçbir katmanı değiştirilemiyor.

Soru15

PickByValueType<T, V> isminde bir tip yazdım. Bu tipin amacı, bir T nesnesi içinden sadece belirli bir V tipine (veya tiplerine) uyan özellikleri seçmektir. Örneğin, V olarak string verilirse, nesnenin sadece string olan alanlarını alıp yeni bir tip oluşturuyor.

Soru16

UserID ve PostID adında iki ayrı tip oluşturdum. Temelde ikisi de string olmasına rağmen, "Branding" (Markalama) tekniğini kullanarak bunları birbirinden ayırdım. Bu sayede, kod içinde UserID beklenen bir yere yanlışlıkla PostID atanmasını engelleyerek tip güvenliğini artırdım.

Soru17

FilterUnion<T, U> adında, bir "union" (birleşim) tipinden bazı elemanları filtrelemek için bir tip yazdım. (T extends U ? never : T) mantığıyla, T union'ı içindeki U'ya uyan tipleri never yaparak etkisiz hale getiriyor ve böylece onları birleşimden çıkarmış oluyor.

Soru18

LastParameter<T> adında, bir fonksiyonun imzasını alıp o fonksiyonun en son parametresinin tipini döndüren bir tip oluşturdum. Fonksiyonun kaç parametre aldığı fark etmeksizin, infer kullanarak son parametreyi yakalayıp tipini döndürüyor.


Soru19

Flatten<T> adında bir tip tanımladım. Bu tipin görevi, eğer T bir dizi tipi (örn: number[]) ise, o dizinin içindeki eleman tipini (number) döndürmek. Eğer T bir dizi değilse (örn: string), o zaman tipe dokunmadan string olarak geri döndürmek.

Soru20

ParseRouteParams<T> adında karmaşık bir tip oluşturdum. Bu tip, /users/:id gibi bir "template literal" string alıyor ve bunu { id: string } gibi bir nesne tipine dönüştürüyor. Bunu başarmak için, Template Literal tipleri ile Recursive (Özyineli) tipleri bir arada kullandım; string'i parçalayarak :param ile ifade edilen kısımları yakalayıp bir nesneye dönüştürdüm.