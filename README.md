## net-cloud
Simulasi jaringan _cloud computing_ dengan skema dua _site_ (kantor pusat dan cabang) yang terhubung ke _data center cloud_ melalui VPN, dengan _firewall_ dan zona DMZ.

## Alat
Simulasi ini dijalankan menggunakan aplikasi Cisco Packet Tracer 9.0 (https://www.netacad.com/cisco-packet-tracer)

## Topologi
Berikut adalah topologinya:
![Topologi](images/topologi.png)

## Perangkat
| Peran | Perangkat |
|---|---|
| Router site dan cloud edge | 1941 |
| Router ISP | 2911 |
| Firewall | ASA 5506X |
| Switch | 2960 |
| Server | Web, DNS, App-DB |

## Pengalamatan
| Jaringan | Subnet |
|---|---|
| LAN site HQ | 192.168.10.0/24 |
| LAN site BR | 192.168.20.0/24 |
| Tunnel HQ | 10.255.1.0/30 |
| Tunnel BR | 10.255.2.0/30 |
| CR-EDGE ke ASA | 172.16.0.0/30 |
| ASA ke LB | 172.16.10.0/29 |
| DMZ servers | 172.16.11.0/24 |
| Internal | 172.16.20.0/24 |

## _Tech_ yang digunakan
| Teknologi | Keterangan |
|---|---|
| OSPF | Router saling memberi tahu jaringan yang bisa dijangkau (dipisah menjadi _underlay_ di jalur ISP dan _overlay_ di atas tunnel). |
| GRE | Membungkus paket ke dalam paket untuk membentuk jalur _tunnel_ antar-site. |
| IPsec | Mengenkripsi paket GRE agar trafik aman melewati jaringan publik. |
| ASA | Mengatur _traffic_ berdasarkan aturan zona (`outside`, `dmz`, `inside`)|
| DMZ | DMZ yaitu zona yang memungkinkan akses terhadap server dari luar tanpa membuka jaringan internal. |
| ACL | Daftar aturan _traffic_ untuk menyaring akses masuk dan keluar di firewall maupun penentuan trafik VPN. |
| NTP | Layanan sinkronisasi jam antarperangkat jaringan. |
| Syslog | Layanan mengumpulkan pesan kejadian (_log_) dari banyak perangkat ke satu tempat terpusat. |
| SNMP | Membaca informasi dan memantau perangkat jaringan dari jarak jauh. |
| DNS | Mengubah nama host menjadi alamat IP. |
| SSH | Koneksi akses manajemen ke router dari jarak jauh secara terenkripsi. |
| DHCP | Layanan membagi alamat IP, _gateway_, dan DNS secara otomatis ke perangkat klien yang tersambung. |

## Alur _traffic_
### 1. Akses web dari PC (HQ ke web server)
![Akses web dari PC](images/Akses%20web%20dari%20PC.jpg)
Saat PC-A1 mengakses web server di DMZ, paket dienkapsulasi dan dienkripsi oleh Router HQ (GRE + IPsec) sebelum melewati jaringan publik (ISP 1 → ISP 3), lalu didekripsi kembali di CR-EDGE. Setelah itu, paket melewati inspeksi ASA Firewall (aturan ACL OUTSIDE_IN) dan diteruskan oleh LB-RTR menuju Web-1 (172.16.11.11).

### 2. Komunikasi antar site (PC-A1 ke PC-B1)
![Komunikasi antar-branch](images/Komunikasi%20antar-branch.jpg)
Paket dari PC-A1 melewati tunnel 1 menuju CR-EDGE (di atas jalur ISP 1 – ISP 3), lalu diteruskan melalui tunnel 2 menuju Router BR (di atas jalur ISP 3 – ISP 2) hingga sampai ke PC-B1.

## Pengujian yang dilakukan
  * PC BR akses web melalui alamat IP
    ![PC BR akses web](images/PC%20BR%20akses%20web.png)

  * PC HQ akses web melalui nama domain
    ![PC HQ akses web](images/PC%20HQ%20akses%20web.png)

  * PC HQ tidak bisa mengakses App-DB
    ![PC akses DB](images/Akses%20DB.png)
    
  * PC BR ping PC HQ
    ![PC BR ping PC HQ](images/PC%20BR%20ping%20PC%20HQ.png)

## Kendala
| Teknologi | Keterangan |
|---|---|
| _Load Balancer_ dengan NAT rotary di LB | _Command_ ditolak, sehingga LB hanya sebagai _gateway_ DMZ |
| DNS round robin | Hanya mengembalikan _record_ yang terakhir didaftarkan |
| Log dari ASA ke Syslog server | _Command_ **_logging_** ditolak, aktifitas _firewall_ dipantau dari _hit count_ di **show access-list** |

## Known Issue & Troubleshooting
### Akses web gagal setelah file .pkt dibuka ulang
* Umumnya PC-A langsung bisa mengakses web, sedangkan PC-B gagal—atau sesekali keduanya gagal bersamaan setelah file baru dimuat ulang.
* Pada simulasi GRE over IPsec di Cisco Packet Tracer, _state_ `crypto map` terkadang _stuck_ saat file `.pkt` dibuka ulang. Karena `CR-EDGE` melayani dua _peer_ IPsec sekaligus pada satu interface (`CMAP 10` untuk `R-HQ` dan `CMAP 20` untuk `R-BR`), simulator biasanya berhasil menaikkan sesi pertama (`R-HQ`) sementara sesi kedua (`R-BR`) tertinggal. Akibatnya, paket GRE terblokir dan _neighbor_ **OSPF Process 2** gagal naik ke status `FULL`.
* Masuk ke CLI **`R-BR`** lalu lepas dan pasang kembali `crypto map CMAP` pada interface WAN (`GigabitEthernet0/1`) untuk memaksa negosiasi ISAKMP ulang:
```text
   configure terminal
   interface GigabitEthernet0/1
   no crypto map CMAP
   crypto map CMAP
   end
