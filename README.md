## net-cloud
Simulasi jaringan bertema cloud computing: dua site (kantor pusat dan cabang) terhubung ke data center cloud lewat VPN, dengan firewall, zona DMZ.

## Tools
Simulasi ini dijalankan menggunakan aplikasi Cisco Packet Tracer 9.0

## Topologi
Berikut adalah topologinya:
![Topologi](images/topologi.png)

## Device
| Peran | Perangkat |
|---|---|
| ... | ... |

## Addressing
| Jaringan | Subnet |
|---|---|
| ... | ... |

## Tech yang digunakan
## Alur _traffic_
### 1. Akses web dari PC (HQ ke web server)
![Akses web dari PC](images/Akses%20web%20dari%20PC.jpg)

### 2. Komunikasi antar site (PC-A1 ke PC-B1)
![Komunikasi antar-branch](images/Komunikasi%20antar-branch.jpg)

## Pengujian yang dilakukan
  * PC BR akses web melalui alamat IP
  * PC HQ akses web melalui nama domain
  * PC HQ tidak bisa mengakses App-DB
  * PC BR ping PC HQ
