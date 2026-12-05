# Statik Yönlendirme Laboratuvarı (Static Routing Lab)

## Genel Bakış

Bu proje, **statik yönlendirme (static routing)** pratiği yapmak için bir Cisco Packet Tracer laboratuvar dosyası (`Static_Routing_Lab.pkt`) içerir.

Statik yönlendirme, router'ların doğrudan bağlı olmadıkları ağlara paket iletebilmesi için rotaların manuel olarak yapılandırılması işlemidir.

## Laboratuvar Hedefleri

- Router'ların farklı ağlar arasında paketleri nasıl ilettiğini anlamak.
- Router'lar üzerinde statik rotalar yapılandırmak.
- Yönlendirme tablolarını (routing table) incelemek.
- Ağ cihazları arasında uçtan uca bağlantıyı doğrulamak.
- Yönlendirme ve bağlantı sorunlarını gidermek.

## Proje Dosyası

| Dosya | Açıklama |
|---|---|
| `Static_Routing_Lab.pkt` | Cisco Packet Tracer ağ simülasyon dosyası |

## Yapılandırma İş Akışı

1. `Static_Routing_Lab.pkt` dosyasını Cisco Packet Tracer ile açın.
2. Ağ topolojisini inceleyin; router'ları, switch'leri, uç cihazları ve bağlı ağları belirleyin.
3. Her cihaz arayüzünde yapılandırılmış IP adresi ve alt ağ maskesini (subnet mask) kontrol edin.
4. Her router üzerinde gerekli statik rotaları yapılandırın.
5. Yönlendirme tablosunu şu komutla kontrol edin:

   ```text
   show ip route
## Topoloji ve Adresleme Notları


Gerçek topoloji ve IP adresleme bilgileri için asıl kaynak .pkt dosyasıdır. Packet Tracer dosyasından güvenilir şekilde çıkarılamadığı için bu detaylar burada belgelenmemiştir.

Laboratuvarı açtıktan sonra bu bölümü tamamlayın:

Router'lar: Router adlarını ve bağlı oldukları ağları ekleyin.

LAN ağları: Her LAN ağını ve alt ağ maskesini ekleyin.

WAN / Router'lar arası bağlantılar: Bağlantı ağ adreslerini ve arayüz IP'lerini ekleyin.

Statik rotalar: Her router'da yapılandırılan hedef ağı ve sonraki atlama (next-hop) adresini kaydedin.

Bağlantı testleri: Kaynak, hedef ve ping sonucunu kaydedin.