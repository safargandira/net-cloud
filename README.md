## net-cloud
Simulasi jaringan cloud computing dengan skema dua site (kantor pusat dan cabang) yang terhubung ke data center cloud melalui VPN, dengan firewall dan zona DMZ.

## Alat
Simulasi ini dijalankan menggunakan aplikasi Cisco Packet Tracer 9.0 (https://www.netacad.com/cisco-packet-tracer)

## Topologi
Berikut adalah topologinya:
![Topologi](images/topologi.png)

## Perangkat
| Peran | Perangkat |
|---|---|
| ... | ... |

## Pengalamatan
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
    ![PC BR akses web](images/PC%20BR%20akses%20web.png)

  * PC HQ akses web melalui nama domain
    ![PC HQ akses web](images/PC%20HQ%20akses%20web.png)

  * PC HQ tidak bisa mengakses App-DB
    
  * PC BR ping PC HQ
    ![PC BR ping PC HQ](images/PC%20BR%20ping%20PC%20HQ.png)

## Kendala
