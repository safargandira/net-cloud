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
| OSPF | Router saling memberi tahu jaringan yang bisa dijangkau. |
| GRE | Membungkus paket ke dalam paket. |
| IPsec | Mengenkripsi paket GRE. |
| ASA + DMZ | Mengatur _traffic_ berdasarkan aturan zona, DMZ yaitu zona yang memungkinkan akses terhadap server dari luar. |
| ACL | Daftar aturan _traffic_. |
| NTP | Layanan jam. |
| Syslog | Layanan mengumpulkan pesan kejadian dari banyak perangkat ke satu tempat. |
| SNMP | Membaca informasi perangkat dari jauh. |
| DNS | Mengubah nama host menjadi alamat IP. |
| SSH | Koneksi ke router jarak jauh. |
| DHCP | Layanan membagi alamat IP ke perangkat yang tersambung. |

## Alur _traffic_
### 1. Akses web dari PC (HQ ke web server)
![Akses web dari PC](images/Akses%20web%20dari%20PC.jpg)

### 2. Komunikasi antar site (PC-A1 ke PC-B1)
![Komunikasi antar-branch](images/Komunikasi%20antar-branch.jpg)

## Pengujian yang dilakukan
  * PC BR akses web melalui alamat IP
    ![PC BR akses web](images/PC%20BR%20akses%20web.png)

  * PC HQ akses web melalui nama domain
    ![PC HQ akses web](images/PC%20HQ%20akses%20web.png)

  * PC HQ tidak bisa mengakses App-DB
    
  * PC BR ping PC HQ
    ![PC BR ping PC HQ](images/PC%20BR%20ping%20PC%20HQ.png)

## Kendala
| Teknologi | Keterangan |
|---|---|
| _Load Balancer_ dengan NAT rotary di LB | _Command_ ditolak, sehingga LB hanya sebagai _gateway_ DMZ |
| DNS round robin | Hanya mengembalikan _record_ yang terakhir didaftarkan |
| Log dari ASA ke Syslog server | _Command_ **_logging_** ditolak, aktifitas _firewall_ dipantau dari _hit count_ di **show access-list** |

