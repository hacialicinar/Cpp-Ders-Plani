Harika! İşte GitHub'a uygun, Markdown formatında hazırlanmış C++ ders planı. Bu dosyayı doğrudan kopyalayıp `README.md` veya `C++-Ders-Plani.md` olarak kaydedebilirsiniz.

---

# 🚀 C++ Ders Planı - 20 Derslik Detaylı Müfredat

Bu repo, sıfırdan başlayarak C++ programlama dilini öğretmek için hazırlanmış 20 derslik kapsamlı bir müfredat içermektedir. Her ders, teorik anlatım, kod örnekleri ve ödevlerle desteklenmiştir.

## 📋 İçindekiler

- [Başlangıç Seviyesi - 1. Modül (Ders 1-5)](#-başlangıç-seviyesi---1-modül-ders-1-5)
  - [Ders 1: Programlamaya Giriş ve İlk Program](#ders-1-programlamaya-giriş-ve-ilk-program)
  - [Ders 2: Değişkenler ve Veri Tipleri](#ders-2-değişkenler-ve-veri-tipleri)
  - [Ders 3: Kullanıcıdan Veri Alma (cin)](#ders-3-kullanıcıdan-veri-alma-cin)
  - [Ders 4: Aritmetik Operatörler](#ders-4-aritmetik-operatörler)
  - [Ders 5: Karşılaştırma ve Mantıksal Operatörler](#ders-5-karşılaştırma-ve-mantıksal-operatörler)
- [Karar Yapıları - 2. Modül (Ders 6-10)](#-karar-yapıları---2-modül-ders-6-10)
  - [Ders 6: if-else Yapısı](#ders-6-if-else-yapısı)
  - [Ders 7: else if ve İç İçe if Kullanımı](#ders-7-else-if-ve-iç-içe-if-kullanımı)
  - [Ders 8: switch-case Yapısı](#ders-8-switch-case-yapısı)
  - [Ders 9: while Döngüsü](#ders-9-while-döngüsü)
  - [Ders 10: for Döngüsü](#ders-10-for-döngüsü)
- [Diziler - 3. Modül (Ders 11-12)](#-diziler---3-modül-ders-11-12)
  - [Ders 11: Tek Boyutlu Diziler](#ders-11-tek-boyutlu-diziler)
  - [Ders 12: Dizilerle İleri İşlemler](#ders-12-dizilerle-i̇leri-işlemler)
- [Fonksiyonlar - 4. Modül (Ders 13-16)](#-fonksiyonlar---4-modül-ders-13-16)
  - [Ders 13: Fonksiyonlara Giriş](#ders-13-fonksiyonlara-giriş)
  - [Ders 14: Parametreler ve Geri Dönüş Değerleri](#ders-14-parametreler-ve-geri-dönüş-değerleri)
  - [Ders 15: Kapsam (Scope) ve Ömür](#ders-15-kapsam-scope-ve-ömür)
  - [Ders 16: Fonksiyonlarla Proje Geliştirme](#ders-16-fonksiyonlarla-proje-geliştirme)
- [İleri Konular - 5. Modül (Ders 17-20)](#-i̇leri-konular---5-modül-ders-17-20)
  - [Ders 17: Diziler ve Fonksiyonlar İleri](#ders-17-diziler-ve-fonksiyonlar-i̇leri)
  - [Ders 18: Karakter Dizileri (string)](#ders-18-karakter-dizileri-string)
  - [Ders 19: Tekrar ve Problem Çözme](#ders-19-tekrar-ve-problem-çözme)
  - [Ders 20: Final Projesi](#ders-20-final-projesi)
- [Kaynaklar](#-kaynaklar)
- [Katkıda Bulunma](#-katkıda-bulunma)
- [Lisans](#-lisans)

---

## 🎯 BAŞLANGIÇ SEVİYESİ - 1. Modül (Ders 1-5)

### Ders 1: Programlamaya Giriş ve İlk Program
**Süre:** 40 dakika

#### 📚 Konular
- Programlama nedir?
- Algoritma kavramı
- C++'ın tarihçesi ve kullanım alanları
- Derleyici (Compiler) vs Yorumlayıcı (Interpreter)

#### 🛠️ Uygulama: İlk Program - "Merhaba Dünya!"

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Merhaba Dunya!" << endl;
    cout << "Ben C++ ogreniyorum.";
    return 0;
}
```

#### 📝 Anlatılacak Terimler
- `#include`: Kütüphane ekleme
- `<iostream>`: Giriş/çıkış kütüphanesi
- `main()`: Programın başlangıç noktası
- `cout`: Console output (ekran çıktısı)
- `endl`: End line (satır sonu)
- `;`: Cümle sonu

#### 🏠 Ödev
- Ekrana 3 satırlık bir şiir yazdıran program yazın
- Adınızı, soyadınızı ve yaşınızı alt alta yazdırın

---

### Ders 2: Değişkenler ve Veri Tipleri
**Süre:** 45 dakika

#### 📚 Konular
- Değişken nedir?
- Veri tipleri: int, double, char, bool
- Değişken tanımlama kuralları

#### 🛠️ Uygulama: Değişken Tanımlama

```cpp
#include <iostream>
using namespace std;

int main() {
    int yas = 15;
    double boy = 1.75;
    char sinif = 'A';
    bool ogrenciMi = true;
    
    cout << "Yas: " << yas << endl;
    cout << "Boy: " << boy << endl;
    cout << "Sinif: " << sinif << endl;
    cout << "Ogrenci mi? " << ogrenciMi << endl;
    
    yas = 16;
    cout << "Yeni yas: " << yas << endl;
    
    return 0;
}
```

#### 📝 Önemli Noktalar
- `int`: Tam sayılar
- `double`: Ondalıklı sayılar
- `char`: Tek karakter (tek tırnak)
- `bool`: Mantıksal değer (true/false)

#### 🏠 Ödev
- Bir dikdörtgenin kısa ve uzun kenarını değişkenlerde saklayıp alanını hesaplayın

---

### Ders 3: Kullanıcıdan Veri Alma (cin)
**Süre:** 40 dakika

#### 📚 Konular
- `cin` ile klavyeden veri okuma
- `>>` operatörü
- Ekrana açıklayıcı mesaj yazma

#### 🛠️ Uygulama: Kişisel Bilgiler

```cpp
#include <iostream>
using namespace std;

int main() {
    string isim;
    int yas;
    
    cout << "Isminiz: ";
    cin >> isim;
    
    cout << "Yasiniz: ";
    cin >> yas;
    
    cout << "Merhaba " << isim << "! " << yas << " yasindasin." << endl;
    
    return 0;
}
```

#### 🛠️ Uygulama: Basit Hesap Makinesi

```cpp
#include <iostream>
using namespace std;

int main() {
    int sayi1, sayi2;
    
    cout << "Birinci sayi: ";
    cin >> sayi1;
    
    cout << "Ikinci sayi: ";
    cin >> sayi2;
    
    int toplam = sayi1 + sayi2;
    cout << "Toplam: " << toplam << endl;
    
    return 0;
}
```

#### ⚠️ Sık Yapılan Hatalar
- `cin`'den sonra `endl` KULLANILMAZ!
- Değişken tipiyle girilen veri tipi uyuşmalı

#### 🏠 Ödev
- Kullanıcıdan iki sayı alıp çarpımını ekrana yazdıran program
- Kullanıcıdan bir dikdörtgenin kenarlarını alıp çevresini hesaplayan program

---

### Ders 4: Aritmetik Operatörler
**Süre:** 45 dakika

#### 📚 Konular
- Temel işlemler: `+`, `-`, `*`, `/`
- Mod alma: `%`
- İşlem önceliği
- Artırma/azaltma: `++`, `--`

#### 🛠️ Uygulama: Dört İşlem

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 3;
    
    cout << "Toplama: " << a + b << endl;
    cout << "Cikarma: " << a - b << endl;
    cout << "Carpma: " << a * b << endl;
    cout << "Bolme: " << a / b << endl;
    cout << "Mod (kalan): " << a % b << endl;
    
    double x = 10.0, y = 3.0;
    cout << "Double bolme: " << x / y << endl;
    
    return 0;
}
```

#### 🛠️ Uygulama: Artırma/Azaltma

```cpp
#include <iostream>
using namespace std;

int main() {
    int sayac = 5;
    
    cout << "Sayac: " << sayac << endl;
    sayac++;
    cout << "Sayac++: " << sayac << endl;
    sayac--;
    cout << "Sayac--: " << sayac << endl;
    
    sayac += 3;
    sayac *= 2;
    
    return 0;
}
```

#### 📝 İşlem Önceliği
1. Parantez içi: `( )`
2. Çarpma/Bölme/Mod: `* / %`
3. Toplama/Çıkarma: `+ -`

#### 🏠 Ödev
- Kullanıcıdan 3 basamaklı bir sayı alıp basamaklarını toplayan program
- Fahrenheit'ı Celcius'a çeviren program: `C = (F-32) * 5/9`

---

### Ders 5: Karşılaştırma ve Mantıksal Operatörler
**Süre:** 40 dakika

#### 📚 Konular
- Karşılaştırma: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Mantıksal: `&&` (ve), `||` (veya), `!` (değil)
- Boolean sonuçlar

#### 🛠️ Uygulama

```cpp
#include <iostream>
using namespace std;

int main() {
    int yas = 18;
    bool ehliyetVarMi = true;
    
    cout << "18 yasinda mi? " << (yas == 18) << endl;
    cout << "18'den buyuk mu? " << (yas > 18) << endl;
    
    bool arabaKullanabilir = (yas >= 18) && ehliyetVarMi;
    cout << "Araba kullanabilir? " << arabaKullanabilir << endl;
    
    bool cocuk = (yas < 18);
    bool yetiskin = !cocuk;
    
    return 0;
}
```

#### 📝 Operatör Tablosu

| Operatör | Anlamı | Örnek | Sonuç |
|----------|--------|-------|-------|
| == | Eşit mi | 5 == 5 | true |
| != | Eşit değil mi | 5 != 3 | true |
| > | Büyük mü | 5 > 3 | true |
| < | Küçük mü | 5 < 3 | false |
| && | VE | true && false | false |
| \|\| | VEYA | true \|\| false | true |
| ! | DEĞİL | !true | false |

#### 🏠 Ödev
- Kullanıcıdan bir sayı alıp hem 2'ye hem 3'e bölünüp bölünmediğini kontrol edin
- Kullanıcıdan not alıp geçerli not olup olmadığını kontrol edin (0-100 arası)

---

## 🔀 KARAR YAPILARI - 2. Modül (Ders 6-10)

### Ders 6: if-else Yapısı
**Süre:** 45 dakika

#### 📚 Konular
- if (eğer) yapısı
- else (değilse) kullanımı
- Blok parantezleri `{ }` önemi

#### 🛠️ Uygulama: Geçti/Kaldı

```cpp
#include <iostream>
using namespace std;

int main() {
    int not;
    
    cout << "Notunuzu girin (0-100): ";
    cin >> not;
    
    if (not >= 50) {
        cout << "Tebrikler! Gectiniz." << endl;
        cout << "Notunuz: " << not << endl;
    } else {
        cout << "Kaldiniz. Gecmis olsun." << endl;
        cout << "Seneye tekrar deneyin." << endl;
    }
    
    return 0;
}
```

#### 🛠️ Uygulama: Tek/Çift Kontrolü

```cpp
#include <iostream>
using namespace std;

int main() {
    int sayi;
    
    cout << "Bir sayi girin: ";
    cin >> sayi;
    
    if (sayi % 2 == 0) {
        cout << sayi << " cift sayidir." << endl;
    } else {
        cout << sayi << " tek sayidir." << endl;
    }
    
    return 0;
}
```

#### ⚠️ Önemli
- `if (sayi = 5)` YANLIŞ! (atama yapar)
- `if (sayi == 5)` DOĞRU! (karşılaştırma yapar)

#### 🏠 Ödev
- Girilen sayının pozitif, negatif veya sıfır olduğunu bulan program
- İki sayıdan büyük olanı bulan program

---

### Ders 7: else if ve İç İçe if Kullanımı
**Süre:** 45 dakika

#### 📚 Konular
- Çoklu koşullar (else if)
- İç içe if yapıları
- Mantıksal operatörlerle alternatif çözümler

#### 🛠️ Uygulama: Harf Notu Hesaplama

```cpp
#include <iostream>
using namespace std;

int main() {
    int not;
    
    cout << "Notunuzu girin (0-100): ";
    cin >> not;
    
    cout << "Harf notunuz: ";
    
    if (not >= 90) {
        cout << "AA" << endl;
    } else if (not >= 80) {
        cout << "BA" << endl;
    } else if (not >= 70) {
        cout << "BB" << endl;
    } else if (not >= 60) {
        cout << "CB" << endl;
    } else if (not >= 50) {
        cout << "CC" << endl;
    } else {
        cout << "FF" << endl;
    }
    
    return 0;
}
```

#### 🛠️ Uygulama: Ehliyet Sınavı

```cpp
#include <iostream>
using namespace std;

int main() {
    int yas;
    char sinavSonuc;
    
    cout << "Yasiniz: ";
    cin >> yas;
    
    if (yas >= 18) {
        cout << "Ehliyet sinav sonucunuz (G/B): ";
        cin >> sinavSonuc;
        
        if (sinavSonuc == 'G' || sinavSonuc == 'g') {
            cout << "Tebrikler! Ehliyet almaya hak kazandiniz." << endl;
        } else {
            cout << "Sinavda basarisiz oldunuz. Tekrar deneyin." << endl;
        }
    } else {
        int bekle = 18 - yas;
        cout << "Ehliyet alamazsiniz. " << bekle << " yil beklemeniz gerekiyor." << endl;
    }
    
    return 0;
}
```

#### 🏠 Ödev
- Vücut Kitle İndeksi hesaplama ve sonuca göre zayıf/normal/şişman yazdırma
- Girilen 3 sayıyı büyükten küçüğe sıralama

---

### Ders 8: switch-case Yapısı
**Süre:** 40 dakika

#### 📚 Konular
- switch-case mantığı
- break ifadesi
- default durumu

#### 🛠️ Uygulama: Basit Hesap Makinesi

```cpp
#include <iostream>
using namespace std;

int main() {
    char islem;
    double sayi1, sayi2;
    
    cout << "Islem secin (+, -, *, /): ";
    cin >> islem;
    
    cout << "Iki sayi girin: ";
    cin >> sayi1 >> sayi2;
    
    switch (islem) {
        case '+':
            cout << "Sonuc: " << sayi1 + sayi2 << endl;
            break;
        case '-':
            cout << "Sonuc: " << sayi1 - sayi2 << endl;
            break;
        case '*':
            cout << "Sonuc: " << sayi1 * sayi2 << endl;
            break;
        case '/':
            if (sayi2 != 0) {
                cout << "Sonuc: " << sayi1 / sayi2 << endl;
            } else {
                cout << "Hata: Sifira bolunemez!" << endl;
            }
            break;
        default:
            cout << "Gecersiz islem!" << endl;
    }
    
    return 0;
}
```

#### 📝 Önemli
- switch sadece int ve char ile çalışır
- Her case sonunda break koymayı unutmayın

#### 🏠 Ödev
- Kullanıcının girdiği iki sayı ile dört işlem yapan program (switch ile)

---

### Ders 9: while Döngüsü
**Süre:** 45 dakika

#### 📚 Konular
- Döngü mantığı
- while döngüsü
- Sonsuz döngü ve kaçınma yolları

#### 🛠️ Uygulama: Sayıları Yazdırma

```cpp
#include <iostream>
using namespace std;

int main() {
    int sayac = 1;
    
    while (sayac <= 5) {
        cout << sayac << ". Merhaba" << endl;
        sayac++;
    }
    
    return 0;
}
```

#### 🛠️ Uygulama: Şifre Kontrolü

```cpp
#include <iostream>
using namespace std;

int main() {
    int sifre;
    int dogruSifre = 1234;
    int deneme = 0;
    int maxDeneme = 3;
    
    while (deneme < maxDeneme) {
        cout << "Sifrenizi girin: ";
        cin >> sifre;
        
        if (sifre == dogruSifre) {
            cout << "Hosgeldiniz!" << endl;
            break;
        } else {
            deneme++;
            int kalan = maxDeneme - deneme;
            if (kalan > 0) {
                cout << "Yanlis sifre! Kalan hakkiniz: " << kalan << endl;
            }
        }
    }
    
    if (deneme == maxDeneme) {
        cout << "Hesabiniz bloke oldu!" << endl;
    }
    
    return 0;
}
```

#### 🏠 Ödev
- Kullanıcı negatif sayı girene kadar girilen sayıların toplamını bulan program
- Bir sayının rakamları toplamını bulan program

---

### Ders 10: for Döngüsü
**Süre:** 45 dakika

#### 📚 Konular
- for döngüsü yapısı
- for vs while karşılaştırması
- Döngü değişkeninin kapsamı

#### 🛠️ Uygulama: Çarpım Tablosu

```cpp
#include <iostream>
using namespace std;

int main() {
    int sayi;
    
    cout << "Carpim tablosu icin sayi girin: ";
    cin >> sayi;
    
    for (int i = 1; i <= 10; i++) {
        cout << sayi << " x " << i << " = " << sayi * i << endl;
    }
    
    return 0;
}
```

#### 🛠️ Uygulama: Toplama ve Ortalama

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    int toplam = 0;
    
    cout << "Kac sayi toplanacak? ";
    cin >> n;
    
    for (int i = 1; i <= n; i++) {
        cout << i << ". sayiyi girin: ";
        int sayi;
        cin >> sayi;
        toplam += sayi;
    }
    
    cout << "Toplam: " << toplam << endl;
    cout << "Ortalama: " << (double)toplam / n << endl;
    
    return 0;
}
```

#### 📝 for vs while
- **for**: Kaç kere döneceğini bildiğimizde
- **while**: Şart sağlandığı sürece

#### 🏠 Ödev
- Girilen bir sayının asal olup olmadığını bulan program
- 1'den 100'e kadar olan sayılardan 3'e ve 5'e bölünenleri yazdıran program

---

## 📊 DİZİLER - 3. Modül (Ders 11-12)

### Ders 11: Tek Boyutlu Diziler
**Süre:** 45 dakika

#### 📚 Konular
- Dizi nedir?
- Dizi tanımlama
- İndeks mantığı (0'dan başlar)

#### 🛠️ Uygulama: Dizi Tanımlama ve Kullanma

```cpp
#include <iostream>
using namespace std;

int main() {
    int notlar[5] = {85, 90, 76, 88, 92};
    
    cout << "Ilk not: " << notlar[0] << endl;
    cout << "Son not: " << notlar[4] << endl;
    
    notlar[2] = 80;
    
    return 0;
}
```

#### 🛠️ Uygulama: Döngü ile Dizi İşlemleri

```cpp
#include <iostream>
using namespace std;

int main() {
    const int BOYUT = 5;
    int sayilar[BOYUT];
    
    cout << BOYUT << " sayi girin:" << endl;
    for (int i = 0; i < BOYUT; i++) {
        cout << i+1 << ". sayi: ";
        cin >> sayilar[i];
    }
    
    cout << "Girilen sayilar: ";
    for (int i = 0; i < BOYUT; i++) {
        cout << sayilar[i] << " ";
    }
    cout << endl;
    
    int toplam = 0;
    for (int i = 0; i < BOYUT; i++) {
        toplam += sayilar[i];
    }
    double ortalama = (double)toplam / BOYUT;
    cout << "Toplam: " << toplam << endl;
    cout << "Ortalama: " << ortalama << endl;
    
    return 0;
}
```

#### ⚠️ Dikkat
- Dizi boyutu sabit olmalı
- İndeks sınırını aşmayın!

#### 🏠 Ödev
- 10 elemanlı bir dizideki en büyük sayıyı bulan program
- Dizideki sayıların ortalamasından büyük olanları yazdıran program

---

### Ders 12: Dizilerle İleri İşlemler
**Süre:** 45 dakika

#### 📚 Konular
- Dizilerde arama
- Minimum/Maksimum bulma
- Dizi sıralama

#### 🛠️ Uygulama: En Büyük ve En Küçük Bulma

```cpp
#include <iostream>
using namespace std;

int main() {
    const int BOYUT = 5;
    int sayilar[BOYUT] = {45, 12, 78, 34, 23};
    
    int enBuyuk = sayilar[0];
    int enKucuk = sayilar[0];
    
    for (int i = 1; i < BOYUT; i++) {
        if (sayilar[i] > enBuyuk) {
            enBuyuk = sayilar[i];
        }
        if (sayilar[i] < enKucuk) {
            enKucuk = sayilar[i];
        }
    }
    
    cout << "En buyuk: " << enBuyuk << endl;
    cout << "En kucuk: " << enKucuk << endl;
    
    return 0;
}
```

#### 🛠️ Uygulama: Kabarcık Sıralama

```cpp
#include <iostream>
using namespace std;

int main() {
    const int BOYUT = 5;
    int sayilar[BOYUT] = {45, 12, 78, 34, 23};
    
    cout << "Siralanmamis dizi: ";
    for (int i = 0; i < BOYUT; i++) {
        cout << sayilar[i] << " ";
    }
    cout << endl;
    
    for (int i = 0; i < BOYUT - 1; i++) {
        for (int j = 0; j < BOYUT - 1 - i; j++) {
            if (sayilar[j] > sayilar[j + 1]) {
                int gecici = sayilar[j];
                sayilar[j] = sayilar[j + 1];
                sayilar[j + 1] = gecici;
            }
        }
    }
    
    cout << "Sirali dizi: ";
    for (int i = 0; i < BOYUT; i++) {
        cout << sayilar[i] << " ";
    }
    cout << endl;
    
    return 0;
}
```

#### 🏠 Ödev
- 10 öğrencinin notlarını diziye alıp sınıf ortalamasını, en yüksek ve en düşük notu bulan program
- Bir diziyi ters çeviren program

---

## 🔧 FONKSİYONLAR - 4. Modül (Ders 13-16)

### Ders 13: Fonksiyonlara Giriş
**Süre:** 45 dakika

#### 📚 Konular
- Fonksiyon nedir?
- Neden fonksiyon kullanırız?
- Fonksiyon yapısı
- void fonksiyonlar

#### 🛠️ Uygulama: Basit Fonksiyonlar

```cpp
#include <iostream>
using namespace std;

void mesajYazdir() {
    cout << "Merhaba, ben bir fonksiyonum!" << endl;
}

void karsilamaYap(string isim) {
    cout << "Hosgeldin, " << isim << "!" << endl;
}

int kareAl(int sayi) {
    return sayi * sayi;
}

int main() {
    mesajYazdir();
    
    karsilamaYap("Ali");
    
    int sonuc = kareAl(5);
    cout << "5'in karesi: " << sonuc << endl;
    
    return 0;
}
```

#### 📝 Fonksiyon Kuralları
- Fonksiyon önce tanımlanır, sonra kullanılır
- return'den sonra fonksiyon biter
- void fonksiyonlarda return yazılmaz

#### 🏠 Ödev
- "Merhaba Dünya" yazan bir fonksiyon yazın ve 3 kere çağırın
- İki sayıyı toplayıp sonucu döndüren bir fonksiyon yazın

---

### Ders 14: Parametreler ve Geri Dönüş Değerleri
**Süre:** 45 dakika

#### 📚 Konular
- Parametre çeşitleri
- Birden fazla parametre
- return ile değer döndürme

#### 🛠️ Uygulama: Matematik Fonksiyonları

```cpp
#include <iostream>
using namespace std;

int topla(int a, int b) {
    return a + b;
}

int carp(int a, int b) {
    return a * b;
}

int usAl(int taban, int us) {
    int sonuc = 1;
    for (int i = 0; i < us; i++) {
        sonuc *= taban;
    }
    return sonuc;
}

int mutlakDeger(int sayi) {
    if (sayi < 0) {
        return -sayi;
    } else {
        return sayi;
    }
}

int main() {
    int x = 10, y = 3;
    
    cout << x << " + " << y << " = " << topla(x, y) << endl;
    cout << x << " * " << y << " = " << carp(x, y) << endl;
    cout << x << "^" << y << " = " << usAl(x, y) << endl;
    cout << "-7'nin mutlak degeri: " << mutlakDeger(-7) << endl;
    
    return 0;
}
```

#### 🛠️ Uygulama: Dizi İşlemleri

```cpp
#include <iostream>
using namespace std;

const int BOYUT = 5;

int diziToplam(int dizi[], int boyut) {
    int toplam = 0;
    for (int i = 0; i < boyut; i++) {
        toplam += dizi[i];
    }
    return toplam;
}

int enBuyukBul(int dizi[], int boyut) {
    int enBuyuk = dizi[0];
    for (int i = 1; i < boyut; i++) {
        if (dizi[i] > enBuyuk) {
            enBuyuk = dizi[i];
        }
    }
    return enBuyuk;
}

int main() {
    int sayilar[BOYUT] = {15, 8, 23, 42, 7};
    
    cout << "Dizi toplami: " << diziToplam(sayilar, BOYUT) << endl;
    cout << "En buyuk eleman: " << enBuyukBul(sayilar, BOYUT) << endl;
    
    return 0;
}
```

#### 🏠 Ödev
- Faktöriyel hesaplayan fonksiyon
- Girilen sayının asal olup olmadığını kontrol eden fonksiyon

---

### Ders 15: Kapsam (Scope) ve Ömür
**Süre:** 40 dakika

#### 📚 Konular
- Yerel değişkenler
- Global değişkenler
- Değişkenlerin görünürlüğü

#### 🛠️ Uygulama

```cpp
#include <iostream>
using namespace std;

int globalSayac = 0;

void fonksiyon1() {
    int yerelSayac = 0;
    
    globalSayac++;
    yerelSayac++;
    
    cout << "Fonksiyon1 - Global: " << globalSayac 
         << ", Yerel: " << yerelSayac << endl;
}

void fonksiyon2() {
    int yerelSayac = 0;
    
    globalSayac++;
    yerelSayac += 5;
    
    cout << "Fonksiyon2 - Global: " << globalSayac 
         << ", Yerel: " << yerelSayac << endl;
}

int main() {
    cout << "Baslangic - Global: " << globalSayac << endl;
    
    fonksiyon1();
    fonksiyon1();
    fonksiyon2();
    
    return 0;
}
```

#### 📝 Önemli
- Global değişkenler: Her yerden erişilir, program boyunca yaşar
- Yerel değişkenler: Sadece kendi bloğunda geçerli, blok bitince yok olur
- Mümkün olduğunca global değişken KULLANMAYIN!

#### 🏠 Ödev
- Global ve yerel değişken kullanımını gösteren küçük bir örnek yazın

---

### Ders 16: Fonksiyonlarla Proje Geliştirme
**Süre:** 45 dakika

#### 📚 Konular
- Fonksiyonları birleştirme
- Modüler programlama
- Proje geliştirme

#### 🛠️ Proje: Öğrenci Not Sistemi

```cpp
#include <iostream>
using namespace std;

const int MAX_OG = 5;

void menuGoster() {
    cout << "\n=== OGRENCI NOT SISTEMI ===" << endl;
    cout << "1. Not gir" << endl;
    cout << "2. Notlari listele" << endl;
    cout << "3. Sinif ortalamasi" << endl;
    cout << "4. En basarili ogrenci" << endl;
    cout << "5. Cikis" << endl;
    cout << "Seciminiz: ";
}

int notGir(int notlar[], int ogrenciSayisi) {
    cout << ogrenciSayisi << " ogrencinin notunu girin:" << endl;
    for (int i = 0; i < ogrenciSayisi; i++) {
        cout << i+1 << ". ogrenci notu: ";
        cin >> notlar[i];
    }
    return ogrenciSayisi;
}

void notListele(int notlar[], int ogrenciSayisi) {
    cout << "\nOgrenci Notlari:" << endl;
    for (int i = 0; i < ogrenciSayisi; i++) {
        cout << i+1 << ". ogrenci: " << notlar[i] << endl;
    }
}

double ortalamaHesapla(int notlar[], int ogrenciSayisi) {
    if (ogrenciSayisi == 0) return 0;
    
    int toplam = 0;
    for (int i = 0; i < ogrenciSayisi; i++) {
        toplam += notlar[i];
    }
    return (double)toplam / ogrenciSayisi;
}

int enBasariliBul(int notlar[], int ogrenciSayisi) {
    if (ogrenciSayisi == 0) return -1;
    
    int enYuksek = 0;
    for (int i = 1; i < ogrenciSayisi; i++) {
        if (notlar[i] > notlar[enYuksek]) {
            enYuksek = i;
        }
    }
    return enYuksek;
}

int main() {
    int notlar[MAX_OG];
    int ogrenciSayisi = 0;
    int secim;
    
    do {
        menuGoster();
        cin >> secim;
        
        switch (secim) {
            case 1:
                ogrenciSayisi = notGir(notlar, MAX_OG);
                break;
                
            case 2:
                if (ogrenciSayisi > 0) {
                    notListele(notlar, ogrenciSayisi);
                } else {
                    cout << "Once not girin!" << endl;
                }
                break;
                
            case 3:
                if (ogrenciSayisi > 0) {
                    double ort = ortalamaHesapla(notlar, ogrenciSayisi);
                    cout << "Sinif ortalamasi: " << ort << endl;
                } else {
                    cout << "Once not girin!" << endl;
                }
                break;
                
            case 4:
                if (ogrenciSayisi > 0) {
                    int indeks = enBasariliBul(notlar, ogrenciSayisi);
                    cout << "En basarili ogrenci: " << indeks+1 
                         << ". ogrenci (Not: " << notlar[indeks] << ")" << endl;
                } else {
                    cout << "Once not girin!" << endl;
                }
                break;
                
            case 5:
                cout << "Program sonlaniyor..." << endl;
                break;
                
            default:
                cout << "Gecersiz secim!" << endl;
        }
    } while (secim != 5);
    
    return 0;
}
```

#### 🏠 Ödev
- Projeye "Geçen öğrenci sayısı" fonksiyonu ekleyin
- Projeye "Not aralığına göre öğrenci listele" fonksiyonu ekleyin

---

## 🚀 İLERİ KONULAR - 5. Modül (Ders 17-20)

### Ders 17: Diziler ve Fonksiyonlar İleri
**Süre:** 45 dakika

#### 📚 Konular
- Fonksiyonlara dizi parametre geçirme
- Dizi boyutunu geçirme önemi
- Referans parametreler

#### 🛠️ Uygulama: Rastgele Sayı Üretici

```cpp
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

void rastgeleDiziDoldur(int dizi[], int boyut, int min, int max) {
    for (int i = 0; i < boyut; i++) {
        dizi[i] = min + rand() % (max - min + 1);
    }
}

void diziIstatistik(int dizi[], int boyut, int& enBuyuk, int& enKucuk, double& ortalama) {
    enBuyuk = dizi[0];
    enKucuk = dizi[0];
    int toplam = 0;
    
    for (int i = 0; i < boyut; i++) {
        if (dizi[i] > enBuyuk) enBuyuk = dizi[i];
        if (dizi[i] < enKucuk) enKucuk = dizi[i];
        toplam += dizi[i];
    }
    ortalama = (double)toplam / boyut;
}

int main() {
    srand(time(0));
    
    const int BOYUT = 10;
    int sayilar[BOYUT];
    
    rastgeleDiziDoldur(sayilar, BOYUT, 1, 100);
    
    cout << "Rastgele dizi: ";
    for (int i = 0; i < BOYUT; i++) {
        cout << sayilar[i] << " ";
    }
    cout << endl;
    
    int enBuyuk, enKucuk;
    double ortalama;
    diziIstatistik(sayilar, BOYUT, enBuyuk, enKucuk, ortalama);
    
    cout << "En buyuk: " << enBuyuk << endl;
    cout << "En kucuk: " << enKucuk << endl;
    cout << "Ortalama: " << ortalama << endl;
    
    return 0;
}
```

#### 🏠 Ödev
- Rastgele sayılarla doldurulmuş bir dizideki çift sayıların toplamını bulan program yazın

---

### Ders 18: Karakter Dizileri (string)
**Süre:** 45 dakika

#### 📚 Konular
- string veri tipi
- string fonksiyonları
- string karşılaştırma

#### 🛠️ Uygulama: String İşlemleri

```cpp
#include <iostream>
#include <string>
using namespace std;

string ilkHarfBuyuk(string isim) {
    if (isim.length() == 0) return isim;
    
    isim[0] = toupper(isim[0]);
    for (int i = 1; i < isim.length(); i++) {
        isim[i] = tolower(isim[i]);
    }
    return isim;
}

int main() {
    string isim = "ahmet";
    string soyisim = "YILMAZ";
    
    string tamIsim = isim + " " + soyisim;
    cout << "Tam isim: " << tamIsim << endl;
    
    cout << "Isim uzunlugu: " << isim.length() << endl;
    cout << "Ismin ilk harfi: " << isim[0] << endl;
    
    isim = ilkHarfBuyuk(isim);
    soyisim = ilkHarfBuyuk(soyisim);
    cout << "Duzenlenmis: " << isim << " " << soyisim << endl;
    
    string email = isim + "." + soyisim + "@okul.edu";
    for (int i = 0; i < email.length(); i++) {
        email[i] = tolower(email[i]);
    }
    cout << "Email: " << email << endl;
    
    return 0;
}
```

#### 🏠 Ödev
- Girilen bir cümledeki kelime sayısını bulan program
- Palindrom kontrolü yapan program

---

### Ders 19: Tekrar ve Problem Çözme
**Süre:** 45 dakika

#### 🛠️ Problem 1: Sayı Tahmin Oyunu

```cpp
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

int main() {
    srand(time(0));
    int hedef = rand() % 100 + 1;
    int tahmin;
    int deneme = 0;
    
    cout << "1-100 arasi bir sayi tuttum. Tahmin et!" << endl;
    
    do {
        cout << "Tahminin: ";
        cin >> tahmin;
        deneme++;
        
        if (tahmin < hedef) {
            cout << "Daha buyuk!" << endl;
        } else if (tahmin > hedef) {
            cout << "Daha kucuk!" << endl;
        } else {
            cout << "Tebrikler! " << deneme << " denemede bildin." << endl;
        }
    } while (tahmin != hedef);
    
    return 0;
}
```

#### 🛠️ Problem 2: ATM Uygulaması

```cpp
#include <iostream>
using namespace std;

int main() {
    int bakiye = 1000;
    int secim, miktar;
    
    do {
        cout << "\n=== ATM ===" << endl;
        cout << "1. Bakiye Sorgula" << endl;
        cout << "2. Para Yatir" << endl;
        cout << "3. Para Cek" << endl;
        cout << "4. Cikis" << endl;
        cout << "Secim: ";
        cin >> secim;
        
        switch (secim) {
            case 1:
                cout << "Bakiyeniz: " << bakiye << " TL" << endl;
                break;
                
            case 2:
                cout << "Yatirilacak miktar: ";
                cin >> miktar;
                if (miktar > 0) {
                    bakiye += miktar;
                    cout << "Yeni bakiye: " << bakiye << " TL" << endl;
                }
                break;
                
            case 3:
                cout << "Cekilecek miktar: ";
                cin >> miktar;
                if (miktar > 0 && miktar <= bakiye) {
                    bakiye -= miktar;
                    cout << "Yeni bakiye: " << bakiye << " TL" << endl;
                } else {
                    cout << "Yetersiz bakiye!" << endl;
                }
                break;
                
            case 4:
                cout << "Iyi gunler..." << endl;
                break;
                
            default:
                cout << "Gecersiz secim!" << endl;
        }
    } while (secim != 4);
    
    return 0;
}
```

---

### Ders 20: Final Projesi
**Süre:** 45 dakika + evde tamamlama

#### 📚 Proje: Öğrenci Not Defteri Sistemi

```cpp
// Öğrencilerin tamamlaması için proje taslağı
#include <iostream>
#include <string>
using namespace std;

const int MAX_OGRENCI = 30;

struct Ogrenci {
    string isim;
    string soyisim;
    int numara;
    int notlar[3];
    double ortalama;
};

void menuGoster() {
    // Menüyü yazdırın
}

void ogrenciEkle(Ogrenci ogrenciler[], int& ogrenciSayisi) {
    // Yeni öğrenci ekleyin
}

void ogrenciListele(Ogrenci ogrenciler[], int ogrenciSayisi) {
    // Tüm öğrencileri listeleyin
}

void ortalamaHesapla(Ogrenci ogrenciler[], int ogrenciSayisi) {
    // Her öğrencinin ortalamasını hesaplayın
}

void sinifOrtalamasiGoster(Ogrenci ogrenciler[], int ogrenciSayisi) {
    // Sınıf ortalamasını gösterin
}

void enBasariliBul(Ogrenci ogrenciler[], int ogrenciSayisi) {
    // En başarılı öğrenciyi bulun
}

int main() {
    Ogrenci ogrenciler[MAX_OGRENCI];
    int ogrenciSayisi = 0;
    int secim;
    
    do {
        menuGoster();
        cin >> secim;
        
        switch (secim) {
            case 1:
                ogrenciEkle(ogrenciler, ogrenciSayisi);
                break;
            case 2:
                ogrenciListele(ogrenciler, ogrenciSayisi);
                break;
            case 3:
                ortalamaHesapla(ogrenciler, ogrenciSayisi);
                break;
            case 4:
                sinifOrtalamasiGoster(ogrenciler, ogrenciSayisi);
                break;
            case 5:
                enBasariliBul(ogrenciler, ogrenciSayisi);
                break;
            case 6:
                cout << "Program sonlaniyor..." << endl;
                break;
            default:
                cout << "Gecersiz secim!" << endl;
        }
    } while (secim != 6);
    
    return 0;
}
```

#### 📝 Proje Gereksinimleri
1. En az 5 farklı fonksiyon kullanılmalı
2. Dizi kullanılmalı
3. Kullanıcı menüsü olmalı
4. Döngüler ve karar yapıları kullanılmalı
5. string işlemleri yapılmalı

#### 🎯 Değerlendirme Kriterleri
- Kod çalışıyor mu? (40 puan)
- Fonksiyonlar doğru kullanılmış mı? (20 puan)
- Kod düzenli ve okunabilir mi? (20 puan)
- Ek özellik var mı? (20 puan)

---

## 📚 KAYNAKLAR

### Öğrenciler İçin
- [cppreference.com](https://www.cppreference.com) - C++ referans sitesi
- [w3schools.com/cpp](https://www.w3schools.com/cpp) - İnteraktif öğrenme
- [hackerrank.com/domains/cpp](https://www.hackerrank.com/domains/cpp) - Alıştırma platformu

### Öğretmenler İçin
- "C++ How to Program" - Deitel & Deitel
- "Programming: Principles and Practice Using C++" - Bjarne Stroustrup
- YouTube: "The Cherno" C++ serisi

---

## 🤝 KATKIDA BULUNMA

Bu ders planına katkıda bulunmak isterseniz:

1. Fork yapın
2. Yeni özellikler ekleyin
3. Pull request gönderin

---

## 📄 LİSANS

Bu proje MIT lisansı ile lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakın.

---

**⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!**

---

Bu `README.md` dosyasını GitHub reposuna ekleyerek ders planınızı düzenli bir şekilde paylaşabilirsiniz. İsterseniz her ders için ayrı `.cpp` dosyaları da oluşturabilir ve `examples/` klasörüne ekleyebilirsiniz.
