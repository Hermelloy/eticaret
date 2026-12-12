<img width="756" height="1344" alt="eticaretakis" src="https://github.com/user-attachments/assets/bb39dce2-cc54-4060-b4e9-4b0de043fe4f" />
<img width="756" height="1344" alt="eticaretakis" src="https://github.com/user-attachments/assets/ef86ef8f-79e6-4a0d-ac06-cc76b6d8a3c4" />
# Rapor

**Bilgekağan Okuducu**
**698:**

## 1. UML Sınıf Diyagramı

![UML Sınıf Diyagramı](<img width="1152" height="864" alt="uml" src="https://github.com/user-attachments/assets/1f6a0b85-32ed-4c3f-a46e-9fbbec4d01f5" />
)<img width="1152" height="864" alt="uml" src="https://github.com/user-attachments/assets/a6ba9c5b-aac2-4a33-bde9-c2f249d3cb14" />


## 2. Sınıflar, Özellikleri ve Metotları
classDiagram
    class User {
        -String isim
        -String soyisim
        -int yas
        -String eposta
        -String sifre
        -String adres
        +User()
        +User(String isim, String soyisim, int yas, String eposta, String sifre, String adres)
        +setIsim(String isim) void
        +setSoyisim(String soyisim) void
        +setyas(int yas) void
        +setEposta(String eposta) void
        +setSifre(String sifre) void
        +setAdres(String adres) void
        +getIsim() String
        +getSoyisim() String
        +bilgi() void
    }
    class Urunler {
        -String tur
        -String renk
        -String marka
        -int fiyat
        -int tarih
        -int stok
        +Urunler(String tur, String renk, String marka, int fiyat, int tarih, int stok)
        +setTur(String tur) void
        +setRenk(String renk) void
        +setMarka(String marka) void
        +setFiyat(int fiyat) void
        +setTarih(int tarih) void
        +setStok(int stok) void
        +getTur() String
        +getRenk() String
        +getMarka() String
        +getFiyat() int
        +getTarih() int
        +getStok() int
        +bilgi() void
    }
    class Sepet {
        -Urunler[] urunler
        -int adet
        +ekle(Urunler urun) void
        +listele() void
        +toplam() int
    }
    class Kart {
        -int kartNo
        -String kartIsim
        -int kartGN
        -int kartT
        -int bakiye
        +Kart(int kartNo, String kartIsim, int kartGN, int kartT, int bakiye)
        +getKartNo() int
        +getKartIsim() String
        +getKartGN() int
        +getKartT() int
        +getBakiye() int
        +setKartNo(int kartNo) void
        +setKartIsim(String kartIsim) void
        +setKartGN(int kartGN) void
        +setKartT(int kartT) void
        +setBakiye(int bakiye) void
    }
    class Main {
        +main(String[] args)$ void
    }
    Main ..> User : oluşturur / kullanır
    Main ..> Urunler : oluşturur / kullanır
    Main ..> Sepet : oluşturur / kullanır
    Main ..> Kart : oluşturur / kullanır
    Sepet "1" o-- "0..21" Urunler : içerir


## 3. Sınıflar Arası İlişkiler
Ürünler sınıfı, ürünlerin bilgilerinin depolandığı sınıftır buradan manine ürün bilgisi aktarılır sepet sınıfı kullanıcı tarafından main sınıfından seçilen ürünlerin aktarıldığı sınıftır bu sınıf sepetteki ürün sayısını ve toplam tutarı hesaplama fonksiyonuna sahiptir User sınıfı kullancı bilgilerin depolandığı sınıftır Kart sınıfı kullanıcının kart bilgilerinin depolandığı sınıftır


## 4. Akış Diyagramı (Ürün seçiminden sipariş oluşturmaya)

![Akış Diyagramı]<img width="756" height="1344" alt="eticaretakis" src="https://github.com/user-attachments/assets/9991025f-aff9-46cc-805e-c45d83cb7c79" />


## 5. Soruların Cevapları

**1. Bir ürün ile sepet arasında nasıl bir ilişki olmalıdır?**
oluşturulacak ürünün ilk başta temel sahip olduğu veriler ürünler sınıfında oluşturulur mainden ürün oluşturulur kullanıcıya satın alcağüı ürünleri sepete eklemesi söylenir kullanıcı da program aracılığıyla bunu yapar

**2. Sepet neden doğrudan kullanıcı sınıfının içerisinde tutulmak zorunda değildir?**
çünkü sepet kullanıcı bilgilerine dahil değildir

**3. Sipariş oluşturulduğunda hangi bilgiler saklanmalıdır?**
kart bilgileri kullanıcı bilgileri sipariş durumu ürün bilgileri

**4. Stok kontrolü hangi bileşenin sorumluluğunda olmalıdır?**
ürünler sınıfının çünkü stok ürün bilgilerine dahildir

**5. Ödeme işlemleri neden ayrı bir sınıfta tasarlanabilir?**
ben öyle yapmadım mainde direk yaptım fakat yapılırsa daha güvenli ve pratik olur

**6. Bir ürünün fiyatı değiştiğinde geçmiş siparişlerin fiyatı etkilenmeli midir?**
hayır çünkü geçmiş siparişler o fiyattan satılmamıştır

## 6. Ek Görev (Opsiyonel): İndirim Kuponu
<!-- Hangi sınıfları değiştirirdiniz / eklerdiniz? Neden? -->

