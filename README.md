# 🗄️ Kurumsal Dijital Arşiv (DA) - Modern Dosya Gezgini Entegrasyonu

*Not: Gizlilik politikaları ve veri güvenliği gereği bu projeye ait kaynak kodlar paylaşılmamıştır. Aşağıda projenin mimari yaklaşımı ve çözülen mühendislik problemleri detaylandırılmıştır.*

## 📌 Proje Özeti
Bu vaka çalışması, kurumsal düzeyde kullanılan köklü bir "Dijital Arşiv" sisteminin modernizasyon sürecini kapsamaktadır. Projenin temel amacı, çok katmanlı mimariye sahip eski nesil bir sisteme, modern, hızlı ve kullanıcı dostu bir dosya gezgini arayüzü entegre etmektir. 

## 🛠️ Kullanılan Teknolojiler
* **Arka Yüz (Backend):** Java EE (Jakarta EE)
* **Ön Yüz (Frontend):** JSF (JavaServer Faces), PrimeFaces
* **Mimari Yapı:** Çok Katmanlı Mimari

## 🎯 Karşılaşılan Problemler ve Geliştirilen Çözümler

### 1. Mimari Kısıtlamalar ve Veri İletimi
* **Problem:** Mevcut sistem, eski nesil bir katmanlı mimari üzerine kuruluydu. Sisteme yeni bir arayüz bileşeninin eklenmesi, katmanlar arası veri iletiminde darboğaz yaratma ve mevcut işleyişi bozma riski taşıyordu.
* **Çözüm:** Çok katmanlı yapı dikkatlice incelenerek modifiye edildi. Arka yüz (Java EE) ile ön yüz (JSF) arasındaki veri akışı optimize edildi. Sistemin temel iş mantığına dokunulmadan, sadece yeni arayüzü besleyecek bağımsız servis katmanları geliştirildi.

### 2. Arayüz Modernizasyonu ve Kullanıcı Deneyimi
* **Problem:** Kullanıcıların on binlerce belge arasında dosya arama, klasörleme ve yönetme işlemleri, sayfa yenilenmesini gerektiren hantal bir arayüz üzerinden yürütülüyordu ve bu durum iş süreçlerini yavaşlatıyordu.
* **Çözüm:** PrimeFaces kütüphanesinin sunduğu gelişmiş bileşenler kullanılarak yeni bir arayüz prototipi geliştirildi. Modern işletim sistemlerindeki dosya yöneticilerine benzer, asenkron (arka planda) çalışan, ağaç yapısında klasörleme sunan ve yüksek performanslı bir arayüz sisteme başarıyla entegre edildi.

### 3. Mevcut Veritabanına Sorunsuz Entegrasyon
* **Problem:** Geliştirilen yeni dosya gezgininin, kurumun yıllardır kullandığı karmaşık veritabanı yapısı ve arşivleme kurallarıyla tam uyumlu çalışması gerekiyordu.
* **Çözüm:** Java EE tarafında yazılan yeni metodlar sayesinde, eski arşiv verileri modern ön yüze uygun formatta modellendi. Böylece kullanıcılar mevcut arşiv verilerine çok daha hızlı ve yenilikçi bir ekrandan erişim sağladı.

