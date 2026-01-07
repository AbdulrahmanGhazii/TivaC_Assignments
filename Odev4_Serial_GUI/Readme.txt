# Serial Port Haberleşme Arayüzü (GUI)

Bu proje, SharpDevelop IDE kullanılarak C# dili ile geliştirilmiş bir Windows Forms uygulamasıdır. Bilgisayar ile Tiva C arasında UART protokolü üzerinden karşılıklı veri transferi (Data Transfer) sağlar.

## ⚙️ Çalışma Mantığı

Uygulama, `System.IO.Ports` kütüphanesini kullanarak seri port üzerinden haberleşir.

### 1. Veri Gönderme (PC -> Tiva C)
- Kullanıcı, arayüzdeki metin kutusuna (TextBox) göndermek istediği veriyi yazar.
- "btnsynctime" (Send) butonuna basıldığında, veri UART hattı üzerinden mikrodenetleyiciye iletilir.

### 2. Veri Alma (Tiva C -> PC)
- Mikrodenetleyiciden gönderilen veriler (String/Char/int) arayüz tarafından dinlenir (DataReceived Event).
- Gelen veriler, arayüzdeki görüntüleme ekranına  anlık olarak yazdırılır.

## 🛠️ Geliştirme Ortamı
- IDE: SharpDevelop
- Programlama Dili:C# (Windows Forms Application)
- Haberleşme Ayarları:** 9600 Baud Rate