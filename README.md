[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/aRvIU2lf)
| Name           | NRP        | Kelas     |
|---------------:|-----------:|:---------:|
| Christina Tan  | 5025241060 | B         |


## Put your topology config image here!

![](/img/topologi.jpg)

## Put your GNS3 Project file here!

[File Praktikum Final Jarkom](/Final%20Praktikum.gns3project)

<br>

## Soal 1

> Menggunakan metode VLSM, buatlah pembagian subnet untuk masing-masing gedung dengan cara yang seefisien mungkin!

> _Using the VLSM method, create subnets for each building as efficiently as possible!_

**Answer:**

- Screenshot

  ![](/img/1c.jpg)

  Pembagian subnet

  ![](/img/1a.jpg)

  Perhitungan subnetting dengan VLSM

  ![](/img/1b.jpg)

  Diagram/Tree VLSM

  ![](/img/tabelsubnetting.jpg)

  Tabel Subnetting

  <br>

- Explanation

  Untuk subnetting saya berdasarkan switch, jadinya terdapat 8 subnet + 1 subnet Router Fianchetto - Router Smith-Morra. Subnet terbesar yaitu /19 yang dimiliki Client-Group-3, Blackmar-Diemer, dan Smith-Morra eth1 (total hostnya adalah 5001 sehingga /19 dibutuhkan karena bisa menampung hingga 8190 host). Subnet terkecil yaitu /30 yang dimiliki oleh  Router Fianchetto eth1 dan Router Smith-Morra eth0 (total hostnya adalah 2 sehingga /30 dibutuhkan karena bisa menampung 2 host).

<br>

## Soal 2

> Konfigurasi semua router agar bisa terhubung ke semua jaringan. Gunakan static routing dan uji dengan melakukan ping dari **Budapest** ke **Alekhine** dan dari **Ponziani** ke **Sicilian**!

> _Configure all routers to connect to all networks. Use static routing and perform testing by pinging from **Budapest** to **Alekhine** and from **Ponziani** to **Sicilian**!_

**Answer:**

- Screenshot

  ![](/img/2a.jpg)

  Ping dari Budapest ke Alekhine

  ![](/img/2b.jpg)

  Ping dari Ponziani ke Sicilian

- Explanation

  Untuk soal ini, saya konfigurasikan static routing untuk semua node, termasuk node DHCP juga. Berikut konfigurasi tiap node:

    Ponziani:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.129
    netmask 255.255.255.192
    gateway 10.105.41.128
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf```

  RuyLopez:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.130
    netmask 255.255.255.192
    gateway 10.105.41.128
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

  Lucena:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.128
    netmask 255.255.255.192

auto eth1
iface eth1 inet static
    address 10.105.41.209
    netmask 255.255.255.248
    gateway 10.105.41.208
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
    post-up sysctl -w net.ipv4.ip_forward=1
    
    up ip route add 10.105.41.0/25 via 10.105.41.210
    up ip route add 10.105.41.192/28 via 10.105.41.210
    up ip route add 10.105.40.0/24 via 10.105.41.210
    up ip route add 10.105.41.216/29 via 10.105.41.210
    up ip route add 10.105.0.0/19 via 10.105.41.208
    up ip route add 10.105.32.0/21 via 10.105.41.208
    up ip route add 10.105.41.224/30 via 10.105.41.208
```

  Zwsichenzug:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.210
    netmask 255.255.255.248
    gateway 10.105.41.208

auto eth1
iface eth1 inet static
    address 10.105.41.217
    netmask 255.255.255.248
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
    post-up sysctl -w net.ipv4.ip_forward=1
    
    up ip route add 10.105.41.128/26 via 10.105.41.209
    up ip route add 10.105.41.0/25 via 10.105.41.216
    up ip route add 10.105.41.192/28 via 10.105.41.216
    up ip route add 10.105.40.0/24 via 10.105.41.216
    up ip route add 10.105.0.0/19 via 10.105.41.208
    up ip route add 10.105.32.0/21 via 10.105.41.208
    up ip route add 10.105.41.224/30 via 10.105.41.208
```

  Petrov:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.218
    netmask 255.255.255.248
    gateway 10.105.41.216
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

  Zugzwang:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.216
    netmask 255.255.255.248
    gateway 10.105.41.217

auto eth1
iface eth1 inet static
    address 10.105.41.0
    netmask 255.255.255.128

auto eth2
iface eth2 inet static
    address 10.105.41.192
    netmask 255.255.255.240

auto eth3
iface eth3 inet static
    address 10.105.40.0
    netmask 255.255.255.0
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
    post-up sysctl -w net.ipv4.ip_forward=1
    
    up ip route add 10.105.41.128/26 via 10.105.41.217
    up ip route add 10.105.41.208/29 via 10.105.41.217
    up ip route add 10.105.0.0/19 via 10.105.41.217
    up ip route add 10.105.32.0/21 via 10.105.41.217
    up ip route add 10.105.41.224/30 via 10.105.41.217
```

  Sicilian:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.1
    netmask 255.255.255.128
    gateway 10.105.41.0
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

  Caro-Kann:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.193
    netmask 255.255.255.240
    gateway 10.105.41.192
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

  Alekhine:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.194
    netmask 255.255.255.240
    gateway 10.105.41.192
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

  Slav:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.40.1
    netmask 255.255.255.0
    gateway 10.105.40.0
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

  Fianchetto:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.208
    netmask 255.255.255.248

auto eth1
iface eth1 inet static
    address 10.105.41.225
    netmask 255.255.255.252
    gateway 10.105.41.224
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
    post-up sysctl -w net.ipv4.ip_forward=1
    
    up ip route add 10.105.41.128/26 via 10.105.41.209
    up ip route add 10.105.41.0/25 via 10.105.41.210
    up ip route add 10.105.41.192/28 via 10.105.41.210
    up ip route add 10.105.40.0/24 via 10.105.41.210
    up ip route add 10.105.41.216/29 via 10.105.41.210
    up ip route add 10.105.32.0/21 via 10.105.41.224
    up ip route add 10.105.0.0/19 via 10.105.41.224
```

  Smith-Morra:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.41.224
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 10.105.0.0
    netmask 255.255.224.0

auto eth2
iface eth2 inet dhcp

auto eth3
iface eth3 inet static
    address 10.105.32.0
    netmask 255.255.248.0
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
    post-up sysctl -w net.ipv4.ip_forward=1
    
    up ip route add 10.105.41.128/26 via 10.105.41.225
    up ip route add 10.105.41.208/29 via 10.105.41.225
    up ip route add 10.105.41.0/25 via 10.105.41.225
    up ip route add 10.105.41.192/28 via 10.105.41.225
    up ip route add 10.105.40.0/24 via 10.105.41.225
    up ip route add 10.105.41.216/29 via 10.105.41.225
```

  Blackmar-Diemer:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.0.1
    netmask 255.255.224.0
    gateway 10.105.0.0
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

  Stafford:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.32.1
    netmask 255.255.248.0
    gateway 10.105.32.0
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

  Budapest:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 10.105.32.2
    netmask 255.255.248.0
    gateway 10.105.32.0
    
    up echo nameserver 10.105.41.193 > /etc/resolv.conf
    up echo nameserver 10.105.41.194 >> /etc/resolv.conf
    up echo nameserver 8.8.8.8 >> /etc/resolv.conf
```

Saya membuat `script.sh` pada Router Smith-Morra untuk mengaktifkan ip forwarding dan iptables MASQUARADE. Berikut isinya:

```bash
#!/bin/bash
  echo "Mengaktifkan IP Forwarding"
  sysctl -w net.ipv4.ip_forward=1

  if [ -f /etc/sysctl.conf ]; then
      sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf
      grep -q "net.ipv4.ip_forward=1" /etc/sysctl.conf || echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
  else
      echo "File /etc/sysctl.conf tidak ditemukan, membuat baru"
      echo "net.ipv4.ip_forward=1" > /etc/sysctl.conf
  fi

  sysctl -p

  echo "Memastikan iptables terinstall..."
  if ! command -v iptables &> /dev/null; then
      apt update && apt install iptables -y
  fi

  echo "Menambahkan aturan NAT (MASQUERADE) untuk keluar ke internet"
  iptables -t nat -F
  iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE

  echo "Menyimpan aturan iptables agar tidak hilang setelah reboot"
  apt install iptables-persistent -y
  netfilter-persistent save
  netfilter-persistent reload

  echo "Menguji koneksi ke 8.8.8.8..."
  ping -c 3 8.8.8.8
```

Lalu, jalankan `chmod +x script.sh` dan jalankan `bash script.sh`.

<br>

Untuk Router lainnya (Fianchetto, Lucena, Zwsichenzug, Zugzwang), saya membuat `script.sh` juga sebagai berikut:
```bash
#!/bin/bash

echo "Mengaktifkan IP Forwarding..."
sysctl -w net.ipv4.ip_forward=1

if [ -f /etc/sysctl.conf ]; then
    echo "Mengatur IP Forwarding permanen di /etc/sysctl.conf..."
    sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf
    grep -q "net.ipv4.ip_forward=1" /etc/sysctl.conf || echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
else
    echo "File /etc/sysctl.conf tidak ditemukan, membuat baru..."
    echo "net.ipv4.ip_forward=1" > /etc/sysctl.conf
fi

echo "Menerapkan perubahan sysctl..."
sysctl -p

echo "Memastikan iptables terpasang..."
if ! command -v iptables &> /dev/null; then
    echo "Mengupdate repository..."
    apt update
    echo "Menginstall iptables..."
    apt install iptables -y
fi

echo "Membersihkan tabel iptables..."
iptables -F
iptables -t nat -F
iptables -X

echo "Memasang iptables-persistent agar aturan disimpan..."
apt install iptables-persistent -y
netfilter-persistent save
netfilter-persistent reload

echo "Menguji koneksi ke internet (ping 8.8.8.8)..."
ping -c 3 8.8.8.8 || echo "Ping gagal, periksa routing atau gateway."

echo "Konfigurasi router selesai."
```

Lalu, jalankan `chmod +x script.sh` dan jalankan `bash script.sh`. Sekarang, tiap node sudah mempunyai koneksi ke internet.

<br>

## Soal 3

> Berikan seluruh client (**Blackmar-Diemer, Budapest,** dan **Stafford**) IP secara dinamis dari DHCP. Range IP dibebaskan, namun tunjukkan bahwa mereka mendapatkan IP secara dinamis!

> _Assign all clients (**Blackmar-Diemer, Budapest,** and **Stafford**) dynamic IP addresses via DHCP. You may use any IP range you would like, but prove that they receive IP addresses dynamically!_

**Answer:**

- Screenshot

  ![](/img/3a.jpg)

  Blackmar-Diemer mendapat IP dinamis dari RuyLopez

  ![](/img/3b.jpg)

  Budapest mendapat IP dinamis dari Ponziani

  ![](/img/3c.jpg)

  Stafford mendapat IP dinamis dari RuyLopez

- Explanation

  Pada soal ini, saya sekalian mengerjakan soal nomor 4. Ganti seluruh konfigurasi client dhcp.
  Saya juga set up MAC address tetap agar tidak berubah-ubah saat dijalanin, sehingga konfigurasinya seperti ini:

 Stafford:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp

    post-up echo "nameserver 10.105.41.193" > /etc/resolv.conf
    post-up echo "nameserver 10.105.41.194" >> /etc/resolv.conf
    post-up echo "nameserver 8.8.8.8" >> /etc/resolv.conf
    post-up ip route add default via 10.105.32.0
```

  Budapest:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp

    post-up echo "nameserver 10.105.41.193" > /etc/resolv.conf
    post-up echo "nameserver 10.105.41.194" >> /etc/resolv.conf
    post-up echo "nameserver 8.8.8.8" >> /etc/resolv.conf
    post-up ip route add default via 10.105.32.0
```

  Blackmar-Diemer:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp

    post-up echo "nameserver 10.105.41.193" > /etc/resolv.conf
    post-up echo "nameserver 10.105.41.194" >> /etc/resolv.conf
    post-up echo "nameserver 8.8.8.8" >> /etc/resolv.conf
    post-up ip route add default via 10.105.0.0
```

  Slav:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
    hostname Slav
    post-up ip link set eth0 address 02:42:a0:3d:04:00
    post-up echo "nameserver 10.105.41.193" > /etc/resolv.conf
    post-up echo "nameserver 10.105.41.194" >> /etc/resolv.conf
    post-up echo "nameserver 8.8.8.8" >> /etc/resolv.conf
    post-up ip route add default via 10.105.40.0
```

  Sicilian:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
    hostname Sicilian
    post-up ip link set eth0 address 02:42:17:5f:81:00
    post-up echo "nameserver 10.105.41.193" > /etc/resolv.conf
    post-up echo "nameserver 10.105.41.194" >> /etc/resolv.conf
    post-up echo "nameserver 8.8.8.8" >> /etc/resolv.conf
    post-up ip route add default via 10.105.41.0
```

  Lalu, saya membuat `setup-dhcp.sh` pada dhcp master (Ponziani) sebagai berikut:
```bash
#!/bin/bash

echo "=== Setup DHCP Server Master (Ponziani) ==="

echo "1. Update repository & install dhcp server"
apt-get update -y
apt-get install -y isc-dhcp-server

echo "2. Konfigurasi /etc/default/isc-dhcp-server"
cat > /etc/default/isc-dhcp-server << 'EOF'
INTERFACESv4="eth0"
INTERFACESv6=""
EOF

echo "3. Konfigurasi /etc/dhcp/dhcpd.conf dengan failover"
cat > /etc/dhcp/dhcpd.conf << 'EOF'
# DHCP Server Configuration (Master - Ponziani)
authoritative;

default-lease-time 600;
max-lease-time 7200;

# Deklarasi failover peer dengan slave (RuyLopez)
failover peer "dhcp-failover" {
    primary;                        # master
    address 10.105.41.129;          # IP Ponziani (master)
    port 647;                       # Port default DHCP failover
    peer address 10.105.41.130;     # IP RuyLopez (slave)
    peer port 647;
    max-response-delay 60;
    max-unacked-updates 10;
    mclt 1800;
    split 128;
    load balance max seconds 3;
}

# SUBNET BLOCKS (kosong untuk relay agent)
subnet 10.105.41.128 netmask 255.255.255.192 {}
subnet 10.105.41.192 netmask 255.255.255.240 {}
subnet 10.105.41.208 netmask 255.255.255.248 {}
subnet 10.105.41.216 netmask 255.255.255.248 {}
subnet 10.105.41.224 netmask 255.255.255.252 {}

# Subnet untuk Budapest dan Stafford (10.105.32.0/21)
subnet 10.105.32.0 netmask 255.255.248.0 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.32.10 10.105.32.50;
        option routers 10.105.32.0;
        option domain-name-servers 10.105.41.193, 10.105.41.194;
    }
}

# Subnet untuk Slav (10.105.40.0/24)
subnet 10.105.40.0 netmask 255.255.255.0 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.40.10 10.105.40.50;
        option routers 10.105.40.0;
        option domain-name-servers 10.105.41.193, 10.105.41.194;
    }
}

# Subnet untuk Sicilian (10.105.41.0/25)
subnet 10.105.41.0 netmask 255.255.255.128 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.41.10 10.105.41.50;
        option routers 10.105.41.0;
        option domain-name-servers 10.105.41.193, 10.105.41.194;
    }
}

# Subnet untuk Blackmar-Diemer (10.105.0.0/19)
subnet 10.105.0.0 netmask 255.255.224.0 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.0.10 10.105.0.50;
        option routers 10.105.0.0;
        option domain-name-servers 10.105.41.193, 10.105.41.194;
    }
}

# HOST STATIC
host Slav {
    hardware ethernet 02:42:a0:3d:04:00;
    fixed-address 10.105.40.15;
}

host Sicilian {
    hardware ethernet 02:42:17:5f:81:00;
    fixed-address 10.105.41.15;
}
EOF

echo "4. Restart DHCP Server"
service isc-dhcp-server restart

echo "5.  Cek status dhcpd"
service isc-dhcp-server status

echo "=== DHCP MASTER PONZIANI SELESAI ==="
```

  Lalu, saya membuat `setup-dhcp.sh` pada dhcp slave (RuyLopez) sebagai berikut:
```bash
#!/bin/bash

echo "=== Setup DHCP Server Slave (RuyLopez) ==="

echo "1. Update repository & install dhcp server"
apt-get update -y
apt-get install -y isc-dhcp-server

echo "2. Konfigurasi /etc/default/isc-dhcp-server"
cat > /etc/default/isc-dhcp-server << 'EOF'
INTERFACESv4="eth0"
INTERFACESv6=""
EOF

echo "3. Konfigurasi /etc/dhcp/dhcpd.conf dengan failover"
cat > /etc/dhcp/dhcpd.conf << 'EOF'
# DHCP Server Configuration (Slave - RuyLopez)
authoritative;

default-lease-time 600;
max-lease-time 7200;

# Deklarasi failover peer dengan master (Ponziani)
failover peer "dhcp-failover" {
    secondary;                         # slave
    address 10.105.41.130;             # IP RuyLopez (slave)
    port 647;
    peer address 10.105.41.129;        # IP Ponziani (master)
    peer port 647;
    max-response-delay 60;
    max-unacked-updates 10;
    load balance max seconds 3;
}

# SUBNET BLOCKS (kosong untuk relay agent)
subnet 10.105.41.128 netmask 255.255.255.192 {}
subnet 10.105.41.192 netmask 255.255.255.240 {}
subnet 10.105.41.208 netmask 255.255.255.248 {}
subnet 10.105.41.216 netmask 255.255.255.248 {}
subnet 10.105.41.224 netmask 255.255.255.252 {}

# Subnet untuk Budapest dan Stafford (10.105.32.0/21)
subnet 10.105.32.0 netmask 255.255.248.0 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.32.10 10.105.32.50;
        option routers 10.105.32.0;
        option domain-name-servers 10.105.41.193, 10. 105.41.194;
    }
}

# Subnet untuk Slav (10.105.40.0/24)
subnet 10.105.40.0 netmask 255.255.255.0 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.40.10 10.105.40.50;
        option routers 10.105.40.0;
        option domain-name-servers 10.105.41.193, 10.105.41.194;
    }
}

# Subnet untuk Sicilian (10.105.41.0/25)
subnet 10.105.41.0 netmask 255.255.255.128 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.41.10 10.105.41.50;
        option routers 10.105.41.0;
        option domain-name-servers 10.105.41.193, 10. 105.41.194;
    }
}

# Subnet untuk Blackmar-Diemer (10.105.0.0/19)
subnet 10.105.0.0 netmask 255.255.224.0 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.0.10 10.105.0.50;
        option routers 10.105.0.0;
        option domain-name-servers 10.105.41.193, 10. 105.41.194;
    }
}

# HOST STATIC
host Slav {
    hardware ethernet 02:42:a0:3d:04:00;
    fixed-address 10.105.40.15;
}

host Sicilian {
    hardware ethernet 02:42:17:5f:81:00;
    fixed-address 10.105.41.15;
}
EOF

echo "4. Restart DHCP Server"
service isc-dhcp-server restart

echo "5. Cek status dhcpd"
service isc-dhcp-server status

echo "=== DHCP SLAVE RUYLOPEZ SELESAI ==="
```

  Lalu, saya buat `setup-relay.sh` di dhcp relay juga.

  Lucena:
```bash
#!/bin/bash

echo "=== Setup DHCP Relay Agent (Lucena) ==="

apt-get update -y
apt-get install -y isc-dhcp-relay

cat > /etc/default/isc-dhcp-relay << 'EOF'
SERVERS="10.105.41.129 10.105.41.130"
INTERFACES="eth0 eth1"
OPTIONS=""
EOF

echo "=== Verifikasi file /etc/default/isc-dhcp-relay ==="
cat /etc/default/isc-dhcp-relay

/etc/init.d/isc-dhcp-relay restart

echo "=== Cek process ==="
ps aux | grep dhcrelay | grep -v grep

echo "=== Cek port 67 (DHCP) ==="
netstat -tuln | grep 67

echo "=== SETUP SELESAI ==="
```

  Zwsichenzug:
```bash
#!/bin/bash

echo "=== Setup DHCP Relay Agent (Zwsichenzug) ==="

apt-get update -y
apt-get install -y isc-dhcp-relay

cat > /etc/default/isc-dhcp-relay << 'EOF'
SERVERS="10.105.41.129 10.105.41.130"
INTERFACES="eth0 eth1"
OPTIONS=""
EOF

echo "=== Verifikasi file /etc/default/isc-dhcp-relay ==="
cat /etc/default/isc-dhcp-relay

/etc/init.d/isc-dhcp-relay restart

echo "=== Cek process ==="
ps aux | grep dhcrelay | grep -v grep

echo "=== Cek port 67 (DHCP) ==="
netstat -tuln | grep 67

echo "=== SETUP SELESAI ==="
```

  Zugzwang:
```bash
#!/bin/bash

echo "=== Setup DHCP Relay Agent (Zugzwang) ==="

apt-get update -y
apt-get install -y isc-dhcp-relay

cat > /etc/default/isc-dhcp-relay << 'EOF'
SERVERS="10.105.41.129 10.105.41.130"
INTERFACES="eth0 eth1 eth2 eth3"
OPTIONS=""
EOF

echo "=== Verifikasi file /etc/default/isc-dhcp-relay ==="
cat /etc/default/isc-dhcp-relay

/etc/init.d/isc-dhcp-relay restart

echo "=== Cek process ==="
ps aux | grep dhcrelay | grep -v grep

echo "=== Cek port 67 (DHCP) ==="
netstat -tuln | grep 67

echo "=== SETUP SELESAI ==="
```

  Fianchetto:
```bash
#!/bin/bash

echo "=== Setup DHCP Relay Agent (Fianchetto) ==="

apt-get update -y
apt-get install -y isc-dhcp-relay

cat > /etc/default/isc-dhcp-relay << 'EOF'
SERVERS="10.105.41.129 10.105.41.130"
INTERFACES="eth0 eth1"
OPTIONS=""
EOF

echo "=== Verifikasi file /etc/default/isc-dhcp-relay ==="
cat /etc/default/isc-dhcp-relay

/etc/init.d/isc-dhcp-relay restart

echo "=== Cek process ==="
ps aux | grep dhcrelay | grep -v grep

echo "=== Cek port 67 (DHCP) ==="
netstat -tuln | grep 67

echo "=== SETUP SELESAI ==="
```

  Smith-Morra:
```bash
#!/bin/bash

echo "=== Setup DHCP Relay Agent (Smith-Morra) ==="

apt-get update -y
apt-get install -y isc-dhcp-relay

cat > /etc/default/isc-dhcp-relay << 'EOF'
SERVERS="10.105.41.129 10.105.41.130"
INTERFACES="eth0 eth1 eth3"
OPTIONS=""
EOF

echo "=== Verifikasi file /etc/default/isc-dhcp-relay ==="
cat /etc/default/isc-dhcp-relay

/etc/init.d/isc-dhcp-relay restart

echo "=== Cek process ==="
ps aux | grep dhcrelay | grep -v grep

echo "=== Cek port 67 (DHCP) ==="
netstat -tuln | grep 67

echo "=== SETUP SELESAI ==="
```

  Jalanin `udhcpc -i eth0 -q -v` di dhcp client untuk dapetin ip nya jika masih belum dapet secara otomatis.


<br>

## Soal 4

> Berikan web server **Slav** dan **Sicilian** IP address yang tetap/fixed dari DHCP. 

> _Assign **Slav** and **Sicilian** web servers fixed IP addresses via DHCP._

**Answer:**

- Screenshot

  ![](/img/4a.jpg)

  Sicilian mendapat fix address dari DHCP

  ![](/img/4b.jpg)

  Slav mendapat fix address dari DHCP

- Explanation

  Sudah dijalankan di soal nomor 3. Pertama, di konfigurasi node Slav dan Sicilian berikan MAC address tetap agar tidak berubah-ubah setiap kali dijalankan ulang. 

  Slav:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
    hostname Slav
    post-up ip link set eth0 address 02:42:a0:3d:04:00
```

  Sicilian:
```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
    hostname Sicilian
    post-up ip link set eth0 address 02:42:17:5f:81:00
```

  Lalu, bikin subnet untuk Slav dan Sicilian di `/etc/dhcp/dhcpd.conf` sebagai berikut:
```bash
# Subnet untuk Slav (10.105.40.0/24)
subnet 10.105.40.0 netmask 255.255.255.0 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.40.10 10.105.40.50;
        option routers 10.105.40.0;
        option domain-name-servers 10.105.41.129, 10.105.41.130;
    }
}

# Subnet untuk Sicilian (10.105.41.0/25)
subnet 10.105.41.0 netmask 255.255.255.128 {
    pool {
        failover peer "dhcp-failover";
        range 10.105.41.10 10.105.41.50;
        option routers 10.105.41.0;
        option domain-name-servers 10.105.41.129, 10. 105.41.130;
    }
}
```

  Untuk dapat IP fix, tambahin blok berikut juga:
```bash
host Slav {
    hardware ethernet 02:42:a0:3d:04:00;
    fixed-address 10.105.40.15;
}

host Sicilian {
    hardware ethernet 02:42:17:5f:81:00;
    fixed-address 10.105.41.15;
}
```

  Restart node, harusnya sudah otomatis dapat ip fix nya.

<br>

## Soal 5

> Buatlah konfigurasi untuk domain:  
**parkov.com** → IP Node **Slav**  
**paskarov.com** → IP Node **Sicilian** 
Pada **DNS Master Caro-Kann.** Tambahkan juga subdomain www untuk kedua domain tersebut.

> _Configure the domains:  
**parkov.com** → **Slav** Node IP  
**paskarov.com** → **Sicilian** Node IP  
On the **Caro-Kann DNS Master,** then add the www subdomain for both domains._

**Answer:**

- Screenshot

  ![](/img/5a.jpg)

  Berhasil ping ke parkov.com dan paskarov.com

- Explanation

  Pertama, set up DNS Master dan DNS Slave, untuk itu saya udah membuat script untuk dijalankan.

Caro-Kann (DNS Master):
```bash
#!/bin/bash

echo "=== Setup DNS Master (Caro-Kann) ==="

echo "1. Update repository & install BIND9"
apt-get update -y
apt-get install -y bind9 bind9utils bind9-doc

echo "2. Konfigurasi /etc/bind/named.conf. local"
cat > /etc/bind/named.conf.local << 'EOF'
zone "parkov.com" {
    type master;
    file "/etc/bind/zones/db.parkov.com";
    allow-transfer { 10.105.41.194; };
};

zone "paskarov.com" {
    type master;
    file "/etc/bind/zones/db.paskarov.com";
    allow-transfer { 10.105.41.194; };
};
EOF

echo "3. Buat direktori zones"
mkdir -p /etc/bind/zones

echo "4. Buat zone file untuk parkov.com"
cat > /etc/bind/zones/db.parkov.com << 'EOF'
$TTL    604800
@       IN      SOA     caro-kann.parkov.com. admin.parkov.com.   (
                        2025120501      ; Serial
                        604800          ; Refresh
                        86400           ; Retry
                        2419200         ; Expire
                        604800 )        ; Minimum
        IN      NS      caro-kann.parkov.com.
        IN      NS      alekhine.parkov.com. 

caro-kann       IN      A       10.105.41.193
alekhine        IN      A       10.105.41.194

; A records untuk parkov.com
@               IN      A       10.105.40.15
www             IN      A       10.105.40.15
EOF

echo "5. Buat zone file untuk paskarov.com"
cat > /etc/bind/zones/db.paskarov.com << 'EOF'
$TTL    604800
@       IN      SOA     caro-kann.paskarov.com. admin.paskarov.com.  (
                        2025120501      ; Serial
                        604800          ; Refresh
                        86400           ; Retry
                        2419200         ; Expire
                        604800 )        ; Minimum
        IN      NS      caro-kann.paskarov.com.
        IN      NS      alekhine.paskarov.com.

caro-kann       IN      A       10.105.41.193
alekhine        IN      A       10.105.41.194

; A records untuk paskarov.com
@               IN      A       10.105.41.15
www             IN      A       10.105.41.15
EOF

echo "6. Set permission untuk zone files"
chown bind:bind /etc/bind/zones/db.parkov.com
chown bind:bind /etc/bind/zones/db.paskarov.com
chmod 644 /etc/bind/zones/db.parkov.com
chmod 644 /etc/bind/zones/db.paskarov.com

echo "7. Verifikasi syntax BIND9"
named-checkconf

echo "8. Verifikasi zone files"
named-checkzone parkov.com /etc/bind/zones/db.parkov.com
named-checkzone paskarov.com /etc/bind/zones/db.paskarov.com

echo "9. Menghentikan BIND9 yang running..."
pkill named 2>/dev/null
sleep 2

echo "10. Menjalankan BIND9 dengan named..."
named -u bind -c /etc/bind/named.conf >/tmp/named.log 2>&1 &
sleep 3

if netstat -tulpn | grep ":53" >/dev/null; then
    echo "✅ BIND9 aktif dan listening di port 53!"
else
    echo "❌ BIND9 gagal dijalankan!"
    echo "Log error:"
    tail -n 20 /tmp/named.log
    exit 1
fi

echo "11. Cek port 53 listening"
netstat -tuln | grep 53

echo "Test dengan command:"
echo "nslookup parkov.com 10.105.41.193"
echo "nslookup www.parkov.com 10.105.41.193"
echo "nslookup paskarov.com 10.105.41.193"
echo "nslookup www.paskarov.com 10.105.41.193"
```

  Alekhine (DNS Slave):
```bash
#!/bin/bash

echo "=== Setup DNS Slave (Alekhine) ==="

echo "1. Update repository & install BIND9"
apt-get update -y
apt-get install -y bind9 bind9utils bind9-doc

echo "2.  Konfigurasi /etc/bind/named.conf.local"
cat > /etc/bind/named.conf.local << 'EOF'
zone "parkov.com" {
    type slave;
    file "/etc/bind/zones/db.parkov.com";
    masters { 10.105.41.193; };
};

zone "paskarov.com" {
    type slave;
    file "/etc/bind/zones/db.paskarov.com";
    masters { 10.105.41.193; };
};
EOF

echo "3. Buat direktori zones"
mkdir -p /etc/bind/zones

echo "4.  Set permission untuk direktori zones"
chown bind:bind /etc/bind/zones
chmod 755 /etc/bind/zones

echo "5.  Verifikasi syntax BIND9"
named-checkconf

echo "6. Menghentikan BIND9 yang running..."
pkill named 2>/dev/null
sleep 2

echo "7. Menjalankan BIND9 dengan named..."
named -u bind -c /etc/bind/named.conf >/tmp/named.log 2>&1 &
sleep 3

if netstat -tulpn | grep ":53" >/dev/null; then
    echo "✅ BIND9 aktif dan listening di port 53!"
else
    echo "❌ BIND9 gagal dijalankan!"
    echo "Log error:"
    tail -n 20 /tmp/named.log
    exit 1
fi

echo "8. Tunggu transfer zone dari master..."
sleep 5

echo "9. Verifikasi zone files sudah transfer"
if ls -la /etc/bind/zones/db.* 2>/dev/null; then
    echo "✅ Zone files ditemukan"
else
    echo "❌ Zone files belum transfer, cek log:"
    tail -n 20 /tmp/named.log
fi

echo "10. Verifikasi zone files"
if [ -f /etc/bind/zones/db.parkov.com ]; then
    named-checkzone parkov.com /etc/bind/zones/db.parkov.com
else
    echo "❌ Zone file db.parkov.com belum transfer"
fi

if [ -f /etc/bind/zones/db.paskarov.com ]; then
    named-checkzone paskarov.com /etc/bind/zones/db.paskarov.com
else
    echo "❌ Zone file db.paskarov.com belum transfer"
fi

echo "11. Cek port 53 listening"
netstat -tuln | grep 53

echo "12. Cek logs untuk verify transfer"
echo "Log BIND9:"
tail -n 20 /tmp/named.log

echo "Test dengan command:"
echo "nslookup parkov.com 10.105.41.194"
echo "nslookup www.parkov.com 10.105.41.194"
echo "nslookup paskarov.com 10.105. 41.194"
echo "nslookup www.paskarov.com 10.105.41.194"
echo ""
echo "Jika zone belum transfer, cek:"
echo "tail -f /tmp/named.log"
```

<br>

## Soal 6

> Konfigurasikan juga **Alekhine** sebagai **DNS Slave** yang bekerja untuk membantu **Caro-Kann.** Lakukan pengujian dengan **mematikan Caro-Kann** lalu coba ping ke domain dan subdomain tersebut (pilih salah satu saja).

> _Configure **Alekhine** as a **DNS Slave** to assist **Caro-Kann**. Perform testing by **disabling Caro-Kann** and then pinging the domain and subdomain (choose only one)._

**Answer:**

- Screenshot

  ![](/img/6a.jpg)

  Berhasil ping ke domain dan subdomain parkov dan paskarov saat Caro-Kann dimatikan.

- Explanation

  Sudah dilakukan pada soal nomor 5. Untuk setup DNS Slave, saya membuat script untuk Alekhine:
```bash
#!/bin/bash

echo "=== Setup DNS Slave (Alekhine) ==="

echo "1. Update repository & install BIND9"
apt-get update -y
apt-get install -y bind9 bind9utils bind9-doc

echo "2.  Konfigurasi /etc/bind/named.conf.local"
cat > /etc/bind/named.conf.local << 'EOF'
zone "parkov.com" {
    type slave;
    file "/etc/bind/zones/db.parkov.com";
    masters { 10.105.41.193; };
};

zone "paskarov.com" {
    type slave;
    file "/etc/bind/zones/db.paskarov.com";
    masters { 10.105.41.193; };
};
EOF

echo "3. Buat direktori zones"
mkdir -p /etc/bind/zones

echo "4.  Set permission untuk direktori zones"
chown bind:bind /etc/bind/zones
chmod 755 /etc/bind/zones

echo "5.  Verifikasi syntax BIND9"
named-checkconf

echo "6. Menghentikan BIND9 yang running..."
pkill named 2>/dev/null
sleep 2

echo "7. Menjalankan BIND9 dengan named..."
named -u bind -c /etc/bind/named.conf >/tmp/named.log 2>&1 &
sleep 3

if netstat -tulpn | grep ":53" >/dev/null; then
    echo "✅ BIND9 aktif dan listening di port 53!"
else
    echo "❌ BIND9 gagal dijalankan!"
    echo "Log error:"
    tail -n 20 /tmp/named.log
    exit 1
fi

echo "8. Tunggu transfer zone dari master..."
sleep 5

echo "9. Verifikasi zone files sudah transfer"
if ls -la /etc/bind/zones/db.* 2>/dev/null; then
    echo "✅ Zone files ditemukan"
else
    echo "❌ Zone files belum transfer, cek log:"
    tail -n 20 /tmp/named.log
fi

echo "10. Verifikasi zone files"
if [ -f /etc/bind/zones/db.parkov.com ]; then
    named-checkzone parkov.com /etc/bind/zones/db.parkov.com
else
    echo "❌ Zone file db.parkov.com belum transfer"
fi

if [ -f /etc/bind/zones/db.paskarov.com ]; then
    named-checkzone paskarov.com /etc/bind/zones/db.paskarov.com
else
    echo "❌ Zone file db.paskarov.com belum transfer"
fi

echo "11. Cek port 53 listening"
netstat -tuln | grep 53

echo "12. Cek logs untuk verify transfer"
echo "Log BIND9:"
tail -n 20 /tmp/named.log

echo "Test dengan command:"
echo "nslookup parkov.com 10.105.41.194"
echo "nslookup www.parkov.com 10.105.41.194"
echo "nslookup paskarov.com 10.105. 41.194"
echo "nslookup www.paskarov.com 10.105.41.194"
echo ""
echo "Jika zone belum transfer, cek:"
echo "tail -f /tmp/named.log"
```

<br>

## Soal 7

> Konfigurasikan **Sicilian** agar berfungsi sebagai **web server nginx** yang akan menyajikan [halaman berikut](https://drive.google.com/file/d/1eX0ZjRKprx8T34XFAssrpc7ZE1j6Jv0j/view). Konfigurasikan juga agar **Sicilian** bisa menyimpan custom access log ke file **/tmp/access.log** dan error log ke file **/tmp/error.log.**

> _Configure **Sicilian** to function as an **nginx web server**that will serve [this page](https://drive.google.com/file/d/1eX0ZjRKprx8T34XFAssrpc7ZE1j6Jv0j/view). Also, configure **Sicilian** to save custom access logs to **/tmp/access.log** and error logs to **/tmp/error.log.**_

**Answer:**

- Screenshot

  ![](/img/7a.jpg)

  Curl dari http://10.105.41.15 (Sicilian)

  ![](/img/7b.jpg)

  Access log dan error log dari Sicilian

- Explanation

  Buat script berikut untuk konfigurasi nginx dan page html di node Sicilian:
```bash
#!/bin/bash
echo "[+] Installing Nginx..."
apt update -y
apt install nginx -y

echo "[+] Setting up web directory..."
mkdir -p /html
cat > /html/sicilian.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Sicilian Defense Guide (Offline)</title>
    <style>
      /* General Reset and Base Styles */
      body {
        font-family: Arial, Helvetica, sans-serif;
        margin: 0;
        padding: 40px 20px;
        background-color: #f3f4f6; /* Light gray background */
        min-height: 100vh;
        display: flex;
        flex-direction: column;
        align-items: center;
      }
      .container {
        max-width: 900px;
        width: 100%;
      }

      /* Color Variables (Simplified Palette) */
      :root {
        --primary-blue: #1e40af;
        --primary-dark: #0f172a;
        --card-bg: #ffffff;
        --text-color: #374151;
        --heading-color: #111827;
      }

      /* Header Styling */
      header {
        text-align: center;
        margin-bottom: 40px;
      }
      header h1 {
        font-size: 32px;
        font-weight: 800;
        color: var(--primary-dark);
        letter-spacing: -1px;
        margin-bottom: 8px;
      }
      header p {
        font-size: 18px;
        color: #6b7280;
      }

      /* Card Styling */
      .card {
        background-color: var(--card-bg);
        padding: 30px;
        border-radius: 12px;
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1),
          0 4px 6px -2px rgba(0, 0, 0, 0.05);
        border-top: 4px solid var(--primary-blue);
      }

      .card-header {
        display: flex;
        align-items: center;
        margin-bottom: 16px;
      }
      .card-header span {
        font-size: 28px;
        margin-right: 12px;
      }
      .card-header h2 {
        font-size: 24px;
        font-weight: 700;
        color: var(--primary-blue);
      }
      .card h3 {
        font-size: 20px;
        font-weight: 600;
        color: var(--heading-color);
        margin-bottom: 20px;
      }

      /* Content Styles */
      .content p {
        color: var(--text-color);
        line-height: 1.6;
        margin-bottom: 20px;
      }

      /* Code Block/Key Lines */
      .key-sequence {
        background-color: #e5e7eb;
        padding: 15px;
        border-radius: 8px;
        margin-bottom: 20px;
      }
      .key-sequence h4 {
        font-size: 16px;
        font-weight: 700;
        margin-bottom: 8px;
        color: var(--primary-dark);
      }
      .key-sequence code {
        display: block;
        background-color: #d1d5db;
        font-family: monospace;
        padding: 10px;
        border-radius: 4px;
        font-size: 14px;
        color: var(--primary-dark);
        white-space: pre-wrap; /* Ensure wrapping on smaller screens */
      }

      /* List Styles */
      .variations-list {
        list-style: disc;
        margin-left: 20px;
        padding-left: 0;
        color: var(--text-color);
        line-height: 1.5;
      }
      .variations-list li {
        margin-bottom: 8px;
      }
      .variations-list strong {
        font-weight: 600;
      }

      /* Footer */
      footer {
        margin-top: 40px;
        padding-top: 20px;
        text-align: center;
        color: #6b7280;
        font-size: 14px;
        border-top: 1px solid #e5e7eb;
      }

      /* Responsive adjustments */
      @media (min-width: 768px) {
        header h1 {
          font-size: 44px;
        }
        .card {
          padding: 40px;
        }
      }
    </style>
  </head>
  <body>
    <div class="container">
      <header>
        <h1>The Sicilian Defense</h1>
        <p>
          Black's most popular, aggressive, and counter-attacking response to 1.
          e4.
        </p>
      </header>

      <main>
        <!-- SICILIAN DEFENSE CARD -->
        <div class="card">
          <div class="card-header">
            <span role="img" aria-label="Knight icon">♞</span>
            <h2>Key Strategies</h2>
          </div>
          <h3 class="opening-move">Start: 1. e4 c5</h3>

          <div class="content">
            <p>
              The Sicilian is a commitment to imbalance. Black immediately
              fights for the d4 square without directly occupying the center,
              inviting White to expand. This often leads to sharp battles,
              especially in the Open Sicilian variations where White plays d4.
              Black aims to undermine White's central control and use the
              half-open c-file. Favored by champions like Kasparov and Fischer,
              this opening requires high skill to play but can be deadly in the
              right hands.
            </p>

            <!-- Key Lines -->
            <div class="key-sequence">
              <h4>Key Move Sequence (Open Sicilian)</h4>
              <code title="1. e4 c5 2. Nf3 Nc6 3. d4 cxd4 4. Nxd4">
                1. e4 c5 2. Nf3 Nc6 3. d4 cxd4 4. Nxd4
              </code>
            </div>

            <!-- Sub-Variations -->
            <div class="variations">
              <h3>Major Sub-Variations:</h3>
              <ul class="variations-list">
                <li>
                  <strong class="font-medium">Najdorf:</strong> 4... a6.
                  Extremely flexible and deep. Black often prepares to challenge
                  the center with ...e5 or initiate queenside play with ...b5.
                </li>
                <li>
                  <strong class="font-medium">Dragon:</strong> 6... g6. Black
                  fianchettoes the dark-squared bishop, leading to sharp,
                  opposite-side castling positions, often involving an attack
                  down the h-file.
                </li>
                <li>
                  <strong class="font-medium">Scheveningen:</strong> Black
                  places pawns on e6 and d6, forming a solid central fortress,
                  but risking a Keres Attack if White is aggressive.
                </li>
                <li>
                  <strong class="font-medium">Taimanov/Kan:</strong> Solid and
                  positional setups, often involving ...e6 and ...a6,
                  prioritizing development and flexible pawn structures over
                  immediate conflict.
                </li>
              </ul>
            </div>
          </div>
        </div>
      </main>

      <footer>
        <p>
          This document is made for Computer Networks 2025.<br />
          -adieos
        </p>
      </footer>
    </div>
  </body>
</html>
EOF

echo "[+] Setting permissions..."
chown -R www-data:www-data /html
chmod -R 755 /html

echo "[+] Writing Nginx configuration..."
cat > /etc/nginx/sites-available/default <<'EOF'
server {
    listen 80;
    server_name paskarov.com www.paskarov.com;

    root /html;
    index sicilian.html;

    access_log /tmp/access.log;
    error_log /tmp/error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

echo "[+] Testing Nginx configuration..."
nginx -t

echo "[+] Creating symlink for sites-enabled..."
mkdir -p /etc/nginx/sites-enabled
ln -sf /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
rm -f /etc/nginx/sites-enabled/sicilian

echo "[+] Restarting Nginx..."
service nginx restart

echo "[✅] Sicilian web server configured successfully!"

ps aux | grep nginx | grep -v grep
```

  Lalu, jalankan curl ke IP Sicilian.

<br>

## Soal 8

> Buatlah custom access log ke file **/tmp/access.log.** Untuk keperluan logging, gunakan format log seperti di bawah:
> - Tanggal dan waktu akses dalam format standar log.
> - Nama node yang sedang diakses.
> - Alamat IP klien yang mengakses website.
> - Metode HTTP dan URI yang diakses oleh klien.
> - Status respons HTTP yang diberikan oleh server.
> - Jumlah byte yang dikirimkan dalam respons.
> - Waktu yang dihabiskan oleh server untuk menangani permintaan.> 
> - Contoh format log yang sesuai:  
[01/Oct/2024:11:30:45 +0000] Jarkom Node Sicilian Access from 192.168.1.15 using method "GET /resep/bayam HTTP/1.1" returned status 200 with 2567 bytes sent in 0.038 seconds

> _Webserver: Create a custom access log to the file **/tmp/access.log.** For logging purposes, use the log format shown below:_  
> - _The date and time of access in standard log format._  
> - _The name of the node being accessed._  
> - _The IP address of the client accessing the website._  
> - _The HTTP method and URI accessed by the client._  
> - _The HTTP response status returned by the server._  
> - _The number of bytes sent in the response._  
> - _The time spent by the server processing the request._  
> - _Example of appropriate log format:  
[01/Oct/2024:11:30:45 +0000] Jarkom Node Sicilian Access from 192.168.1.15 using method "GET /resep/bayam HTTP/1.1" returned status 200 with 2567 bytes sent in 0.038 seconds_

**Answer:**

- Screenshot

  ![](/img/8a.jpg)

  Custom access log berhasil dibuat

- Explanation

  Di node Sicilian, lakukan update di `/etc/nginx/nginx.conf` sebagai berikut:
```bash
cat > /etc/nginx/nginx.conf <<'EOF'
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;

events {
    worker_connections 768;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Custom Log Format untuk Sicilian
    log_format custom '[$time_local] Jarkom Node Sicilian Access from $remote_addr '
                      'using method "$request" returned status $status '
                      'with $body_bytes_sent bytes sent in $request_time seconds';

    access_log /tmp/access.log custom;
    error_log /tmp/error.log;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;

    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript application/json application/javascript application/xml+rss application/rss+xml font/truetype font/opentype application/vnd.ms-fontobject image/svg+xml;

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
EOF
```

  Lalu hapus baris berikut pada `/etc/nginx/sites-available/default`
```bash
access_log /tmp/access.log;
error_log /tmp/error.log;
```

  Atau bisa jalanin dengan command ini:
```bash
cat > /etc/nginx/sites-available/default <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name paskarov.com www.paskarov.com;

    root /html;
    index sicilian.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

  Lalu, jalankan command berikut untuk load perubahan:
```bash
mkdir -p /etc/nginx/sites-enabled
ln -sf /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
nginx -t
servive nginx restart
```

  Setelah itu, bisa coba `curl http://10.105.41.15` dan untuk liat log bisa cek dengan `cat /tmp/access.log`.

<br>

## Soal 9

> Konfigurasikan juga **Slav** agar berfungsi sebagai **web server nginx** yang menyajikan [halaman berikut](https://drive.google.com/file/d/1h8ik1Zcubntp0dvHt9NHYqSZLSTG6FuZ/view) dan **hanya** bisa diakses melalui port **8000** dan **8888.**

> _Configure **Slav** to function as an **nginx web server** that serves [this page](https://drive.google.com/file/d/1h8ik1Zcubntp0dvHt9NHYqSZLSTG6FuZ/view?usp=drive_link) and is **only** accessible via ports **8000** and **8888.**_

**Answer:**

- Screenshot

  ![](/img/9a.jpg)

  Berhasil akses dari port 8000

  ![](/img/9b.jpg)

  Berhasil akses dari port 8888

  ![](/img/9c.jpg)

  Tidak bisa akses dari port lain selain 8000 dan 8888


- Explanation

  Untuk setup web server Slav, saya menyiapkan script sebagai berikut:
```bash
#!/bin/bash

echo "[+] Installing Nginx"
apt update -y >/dev/null
apt install nginx -y >/dev/null

echo "[+] Setting up web directory"
mkdir -p /html
cat > /html/slav.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Slav Defense Guide (Offline)</title>
    <style>
      /* General Reset and Base Styles */
      body {
        font-family: Arial, Helvetica, sans-serif;
        margin: 0;
        padding: 40px 20px;
        background-color: #f3f4f6;
        min-height: 100vh;
        display: flex;
        flex-direction: column;
        align-items: center;
      }
      . container {
        max-width: 900px;
        width: 100%;
      }

      /* Color Variables (Simplified Palette) */
      :root {
        --primary-gray: #374151;
        --primary-dark: #0f172a;
        --card-bg: #ffffff;
        --text-color: #374151;
        --heading-color: #111827;
      }

      /* Header Styling */
      header {
        text-align: center;
        margin-bottom: 40px;
      }
      header h1 {
        font-size: 32px;
        font-weight: 800;
        color: var(--primary-dark);
        letter-spacing: -1px;
        margin-bottom: 8px;
      }
      header p {
        font-size: 18px;
        color: #6b7280;
      }

      /* Card Styling */
      .card {
        background-color: var(--card-bg);
        padding: 30px;
        border-radius: 12px;
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1),
          0 4px 6px -2px rgba(0, 0, 0, 0.05);
        border-top: 4px solid var(--primary-gray);
      }

      . card-header {
        display: flex;
        align-items: center;
        margin-bottom: 16px;
      }
      .  card-header span {
        font-size: 28px;
        margin-right: 12px;
      }
      . card-header h2 {
        font-size: 24px;
        font-weight: 700;
        color: var(--primary-gray);
      }
      .card h3 {
        font-size: 20px;
        font-weight: 600;
        color: var(--heading-color);
        margin-bottom: 20px;
      }

      /* Content Styles */
      .content p {
        color: var(--text-color);
        line-height: 1.6;
        margin-bottom: 20px;
      }

      /* Code Block/Key Lines */
      .key-sequence {
        background-color: #e5e7eb;
        padding: 15px;
        border-radius: 8px;
        margin-bottom: 20px;
      }
      .key-sequence h4 {
        font-size: 16px;
        font-weight: 700;
        margin-bottom: 8px;
        color: var(--primary-dark);
      }
      .key-sequence code {
        display: block;
        background-color: #d1d5db;
        font-family: monospace;
        padding: 10px;
        border-radius: 4px;
        font-size: 14px;
        color: var(--primary-dark);
        white-space: pre-wrap;
      }

      /* List Styles */
      . variations-list {
        list-style: disc;
        margin-left: 20px;
        padding-left: 0;
        color: var(--text-color);
        line-height: 1.5;
      }
      .variations-list li {
        margin-bottom: 8px;
      }
      .variations-list strong {
        font-weight: 600;
      }

      /* Footer */
      footer {
        margin-top: 40px;
        padding-top: 20px;
        text-align: center;
        color: #6b7280;
        font-size: 14px;
        border-top: 1px solid #e5e7eb;
      }

      /* Responsive adjustments */
      @media (min-width: 768px) {
        header h1 {
          font-size: 44px;
        }
        .  card {
          padding: 40px;
        }
      }
    </style>
  </head>
  <body>
    <div class="container">
      <header>
        <h1>The Slav Defense</h1>
        <p>A solid, classical, and structurally sound response to 1.  d4. </p>
      </header>

      <main>
        <!-- SLAV DEFENSE CARD -->
        <div class="card">
          <div class="card-header">
            <span role="img" aria-label="Rook icon">♜</span>
            <h2>Key Strategies</h2>
          </div>
          <h3 class="opening-move">Start: 1.  d4 d5 2. c4 c6</h3>

          <div class="content">
            <p>
              The Slav is a reliable way for Black to meet 1. d4.  The key idea
              of 2...  c6 is to reinforce the d5 pawn while keeping the
              light-squared bishop free to develop outside the pawn chain (on f5
              or g4).  It often leads to positional maneuvering rather than the
              sharp tactical lines found in the Sicilian, offering excellent
              control over the center. 
            </p>

            <!-- Key Lines -->
            <div class="key-sequence">
              <h4>Key Move Sequence (Slav Accepted)</h4>
              <code title="1. d4 d5 2. c4 c6 3.  Nf3 Nf6 4. Nc3 dxc4">
                1. d4 d5 2. c4 c6 3. Nf3 Nf6 4. Nc3 dxc4
              </code>
            </div>

            <!-- Sub-Variations -->
            <div class="variations">
              <h3>Major Sub-Variations:</h3>
              <ul class="variations-list">
                <li>
                  <strong class="font-medium">Semi-Slav:</strong> Black plays
                  ... e6 in addition to ... c6. This leads to complex Queen's
                  Gambit Declined structures where Black accepts a blocked c8
                  bishop for a strong central defense.
                </li>
                <li>
                  <strong class="font-medium">Anti-Slav Variations:</strong>
                  White avoids 3.  Nc3, often playing 3.  Nf3 followed by 4.  e3 or
                  4.  Qb3, attempting to gain space and challenge Black's
                  development early.
                </li>
                <li>
                  <strong class="font-medium">Chebanenko Slav:</strong> Black
                  plays 3...  a6, securing the b5 square for their light-squared
                  bishop or knight, leading to more original and dynamic lines.
                </li>
              </ul>
            </div>
          </div>
        </div>
      </main>

      <footer>
        <p>This document is made for Computer Networks 2025.  <br />-adieos</p>
      </footer>
    </div>
  </body>
</html>
EOF

echo "[+] Setting permissions"
chown -R www-data:www-data /html
chmod -R 755 /html

echo "[+] Writing Nginx configuration for Slav"
cat > /etc/nginx/sites-available/slav <<'EOF'
server {
    listen 8000;
    listen 8888;
    server_name parkov.com www.parkov.com;

    root /html;
    index slav.html;

    access_log /tmp/access.log;
    error_log /tmp/error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

echo "[+] Testing Nginx configuration"
nginx -t

echo "[+] Creating symlink for sites-enabled"
mkdir -p /etc/nginx/sites-enabled
ln -sf /etc/nginx/sites-available/slav /etc/nginx/sites-enabled/slav

echo "[+] Restarting Nginx"
service nginx restart

echo "[✅] Slav web server configured successfully!"

ps aux | grep nginx | grep -v grep
```

<br>

## Soal 10

> Untuk memudahkan akses, buatlah satu domain lagi dengan nama **openings.com** yang mengarah ke **Petrov.** Lalu, konfigurasikan juga **Petrov** sebagai **Reverse Proxy** yang akan melakukan forward request ke server yang sesuai berdasarkan URL profile yang diminta oleh klien dengan ketentuan sebagai berikut:
> - Request untuk “openings.com/**sicilian**” harus dialihkan ke web server **Sicilian.**
> - Request untuk “openings.com/**slav**” harus dialihkan ke web server **Slav.**

> _To facilitate access, create another domain with the name **openings.com** that points to **Petrov.** Then, configure **Petrov** as a **Reverse Proxy** that will forward requests to the appropriate server based on the profile URL requested by the client with the following conditions:_  
> - _Requests for “openings.com/**sicilian**” must be forwarded to web server **Sicilian.**_  
> - _Request for “openings.com/**slav**” must be forwarded to web server **Slav.**_

**Answer:**

- Screenshot

  ![](/img/10a.jpg)

  Ping ke openings.com mengarah ke IP Petrov

  ![](/img/10b.jpg)

  Curl ke openings.com/slav

  ![](/img/10c.jpg)

  Curl ke openings.com/sicilian

- Explanation

  Pertama, di DNS Master (Caro-Kann), `nano /etc/bind/named.conf.local` dan tambahkan blok berikut:
```bash
zone "openings.com" {
    type master;
    file "/etc/bind/zones/db.openings.com";
};
```

  Lalu, buat database untuk openings dengan `nano /etc/bind/zones/db.openings.com` dan tambahkan blok berikut:
```bash
$TTL    604800
@       IN      SOA     caro-kann.openings.com. admin.openings.com.   (
                        2025120501      ; Serial
                        604800          ; Refresh
                        86400           ; Retry
                        2419200         ; Expire
                        604800 )        ; Minimum
        IN      NS      caro-kann.openings.com.
        IN      NS      alekhine.openings.com.

caro-kann       IN      A       10.105.41.193
alekhine        IN      A       10.105.41.194

; A records untuk openings.com
@               IN      A       10.105.41.218
www             IN      A       10.105.41.218
```

  Lalu, jalankan command ini:
```bash
named-checkconf
named-checkzone openings.com /etc/bind/zones/db.openings.com
pkill named 2>/dev/null
named -u bind -c /etc/bind/named.conf >/tmp/named.log 2>&1 &
```

  Untuk di DNS Slave (Alekhine), `nano /etc/bind/named.conf.local` dan tambahin blok berikut:
```bash
zone "openings.com" {
    type slave;
    file "/etc/bind/zones/db.openings.com";
    masters { 10.105.41.193; };
};
```

  Lalu, jalankan command ini:
```bash
named-checkconf
pkill named 2>/dev/null
named -u bind -c /etc/bind/named.conf >/tmp/named.log 2>&1 &
```

  Lalu, di node Petrov (Reverse Proxy), `nano /etc/nginx/nginx.conf`, dan tulis blok ini:
```bash
user www-data;
worker_processes auto;
pid /tmp/nginx.pid;

events {
    worker_connections 768;
}

http {
    log_format custom '[${time_local}] Jarkom Node Petrov Access from $remote_addr '
                     'using method "$request" returned status $status '
                     'with $body_bytes_sent bytes sent in $request_time seconds';

    access_log /tmp/access.log custom;
    error_log /tmp/error.log;

    server {
        listen 80;
        server_name openings.com www.openings.com;

        location /sicilian {
            proxy_pass http://10.105.41.15/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /slav {
            proxy_pass http://10.105.40.15:8000/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location / {
            return 404;
        }
    }
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout 65;
}
```

  Setelah itu, jalankan command ini:
```bash
nginx -t
service nginx restart
```

  Lalu, coba curl dengan `curl http://openings.com/slav` dan `curl http://openings.com/sicilian`.

<br>

## Soal 11

> Tambahkan juga konfigurasi agar request untuk “openings.com/**random**” akan mengalihkan request ke webserver **Sicilian** dan **Slav** dengan algoritma _round-robin_.

> _Additionally, configure requests for "openings.com/**random**" to be redirected to the **Sicilian** and **Slav** web servers using a round-robin algorithm._

**Answer:**

- Screenshot

  ![](/img/11a.jpg)

  Menampilkan page Sicilian

  ![](/img/11b.jpg)

  Menampilkan page Slav

  ![](/img/11c.jpg)

  Bukti round-robin

- Explanation

  Di node Petrov, `nano /etc/nginx/nginx.conf` dan tambahin blok ini:
```bash
upstream openings_roundrobin {
        server 10.105.41.15;
        server 10.105.40.15:8000;
    }
```
  Kemudian, tambahkan ini juga:
```bash
location /random {
            proxy_pass http://openings_roundrobin/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
```

  Sehingga, konfigurasi lengkapnya seperti ini:
```bash
user www-data;
worker_processes auto;
pid /tmp/nginx.pid;

events {
    worker_connections 768;
}

http {
    log_format custom '[$time_local] Jarkom Node Petrov Access from $remote_addr '
                     'using method "$request" returned status $status '
                     'with $body_bytes_sent bytes sent in $request_time seconds';

    access_log /tmp/access.log custom;
    error_log /tmp/error.log;

    upstream openings_roundrobin {
        server 10.105.41.15;
        server 10.105.40.15:8000;
    }

    server {
        listen 80;
        server_name openings.com www.openings.com;

        location /sicilian {
            proxy_pass http://10.105.41.15/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /slav {
            proxy_pass http://10.105.40.15:8000/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /random {
            proxy_pass http://openings_roundrobin/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            add_header X-Backend-Server $upstream_addr;
        }

        location / {
            return 404;
        }
    }

    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout 65;
}
```

  Setelah itu jalankan command ini:
```bash
nginx -t
service nginx restart
```

  Untuk pengujian, bisa jalankan ini:
`for i in {1..6}; do curl -I -s http://openings.com/random | grep X-Backend; done`

<br>

## Soal 12

> Anatoly Parkov berencana untuk melakukan ekspansi secara besar-besaran. Maka dari itu, hapus seluruh konfigurasi Static Routing dan ubah agar seluruh router menggunakan Dynamic Routing. Gunakan protokol RIP!

> _Anatoly Parkov plans to perform a great expansion. Therefore, remove all Static Routing configurations and configure all routers to use Dynamic Routing. Use the RIP protocol!_

**Answer:**

- Screenshot

  ![](/img/12a.jpg)

  Konfigurasi RIP Smith-Morra

  ![](/img/12b.jpg)

  Konfigurasi RIP Fianchetto

  ![](/img/12c.jpg)

  Konfigurasi RIP Lucena

  ![](/img/12d.jpg)

  Konfigurasi RIP Zwsichenzug

  ![](/img/12e.jpg)

  Konfigurasi RIP Zugzwang

  <br>

- Explanation

   Hapus seluruh konfigurasi static routing dan ganti dengan dynamic routing. Di soal ini, saya menggunakan protokol RIP untuk dynamic routing. Konfigurasikan protokol RIP di setiap router. Langkah-langkahnya seperti berikut:
  1. cd /usr/lib/frr
  2. jalankan service berikut
```bash
./zebra -d
./ripd -d
./mgmtd -d
```
  3. masuk ke vtysh
  4. jalankan:
```bash
conf t
router rip
```
  5. Untuk tiap router, jalankan `network <NID>/<NETMASK>`:

Lucena:
```bash
network 10.105.41.128/26
network 10.105.41.208/29
```

Zwsichenzug:
```bash
network 10.105.41.208/29
network 10.105.41.216/29
```

Zugzwang:
```bash
network 10.105.41.216/29
network 10.105.41.0/25
network 10.105.41.192/28
network 10.105.40.0/24
```

Fianchetto:
```bash
network 10.105.41.208/29
network 10.105.41.224/30
```

Smith-Morra:
```bash
network 10.105.41.224/30
network 10.105.0.0/19
network 10.105.32.0/21
default-information originate
```

  Lalu, untuk kembali ke privileged EXEC, jalankan:
```bash
exit
exit
```

  Lalu, untuk cek apakah rip dan route sudah benar dengan:
```bash
show ip rip
show ip route
```

<br>

## Soal 13

> Untuk meningkatkan keamanan, konfigurasikan firewall **Smith-Morra** untuk melakukan pembatasan koneksi SSH ke server DNS. Drop semua packet SSH yang berasal dari seluruh client yang memiliki tujuan ke **Caro-Kann** atau **Alekhine.**

> _To increase security, configure the **Smith-Morra** firewall to restrict SSH connections to the **DNS server.** Drop all SSH packets from all clients destined for **Caro-Kann** or **Alekhine.**_

**Answer:**

- Screenshot

  ![](/img/13a.jpg)

  Gagal connect ssh dari Budapest karena diblock oleh firewall Smith-Morra

  ![](/img/13b.jpg)

  Berhasil connect ssh dari Petrov karena tidak melewati firewall Smith-Morra

- Explanation

  Di router Smith-Morra jalankan iptables ini:
```
iptables -A FORWARD -d 10.105.41.193 -p tcp --dport 22 -j DROP
iptables -A FORWARD -d 10.105.41.194 -p tcp --dport 22 -j DROP
```

  Lalu, jalankan `iptables -L FORWARD -n -v` untuk melihat rule baru yang ditambahkan. Jalankan `netfilter-persistent save` untuk save rules.

  Kemudian, saya menginstall server ssh di Caro-Kann dan Alekhine, langkah-langkahnya seperti berikut:
```bash
apt update
apt install openssh-server -y
/etc/init.d/ssh start
```

  Untuk tes koneksi ssh, bisa gunakan ini:
```bash
ssh -v root@10.105.41.193
ssh -v root@10.105.41.194
```

<br>

## Soal 14

> Nampaknya, web server juga manusia sehingga hanya ingin bekerja di hari kerja. Maka dari itu, semua client hanya bisa mengakses **Sicilian** dan **Slav** pada hari Senin-Jumat pada pukul 09:00-17:00.

> _Apparently, web servers are humans too, so they only want to work on weekdays. Therefore, all clients can only access **Sicilian** and **Slav** on Monday through Friday, 9:00 AM to 5:00 PM._

**Answer:**

- Screenshot

  ![](/img/14a.jpg)

  Curl di luar jam akses menyebabkan timeout

  ![](/img/14b.jpg)

  Bisa curl di dalam jam akses

- Explanation

  Di router Zugzwang, jalankan iptables ini:
```bash
# Akses ke Slav
iptables -A FORWARD -p tcp -d 10.105.40.15 -m multiport --dports 8000,8888 \
  -m time --timestart 09:00 --timestop 17:00 --weekdays Mon,Tue,Wed,Thu,Fri \
  --kerneltz -j ACCEPT
# Akses ke Sicilian
iptables -A FORWARD -p tcp -d 10.105.41.15 --dport 80 \
  -m time --timestart 09:00 --timestop 17:00 --weekdays Mon,Tue,Wed,Thu,Fri \
  --kerneltz -j ACCEPT
#Blokir sisanya di luar jam akses
iptables -A FORWARD -p tcp -d 10.105.40.15 -m multiport --dports 8000,8888 -j DROP
iptables -A FORWARD -p tcp -d 10.105.41.15 --dport 80 -j DROP
```

  Lalu, jalankan `iptables -L FORWARD -n -v` untuk melihat rule baru yang ditambahkan. Jalankan `netfilter-persistent save` untuk save rules.

  Untuk akses di dalam jam kerja saya menggunakan `date -s "2025-12-08 11:30:00"`, jalankan di router Zugzwang. 

  Untuk uji coba, jalankan curl ke slav dan sicilian, bandingkan jika curl di jam akses dan di luar jam akses.

<br>

## Soal 15

> Terakhir, Gerry Paskarov berpesan untuk selalu melakukan logging, sehingga konfigurasikan fitur logging untuk melakukan log terhadap seluruh paket yang di-DROP pada firewall **Smith-Morra.**
> _Finally, Gerry Paskarov advises to always perform logging, so configure a logging feature to log all packets dropped on the **Smith-Morra** firewall._

**Answer:**

- Screenshot

  ![](/img/15a.jpg)

  Log dari paket yang didrop Smith-Morra

- Explanation

  Jalankan script ini di router Smith-Morra:
```bash
#!/bin/bash
echo "1. Install ulogd2"
apt update && apt install ulogd2 -y

echo "2. Configure ulogd untuk log ke /var/log/iptables.log"
sed -i 's|file="/var/log/ulog/syslogemu.log"|file="/var/log/iptables.log"|' /etc/ulogd.conf
sed -i 's|^group=.*|group=0|' /etc/ulogd.conf

echo "3. Kill ulogd lama dan start yang baru"
pkill ulogd 2>/dev/null
sleep 1
ulogd -d -c /etc/ulogd.conf
sleep 2

echo "4. Verify proses"
ps aux | grep ulogd | grep -v grep

echo "5. Clear dan set iptables default policies"
iptables -F
iptables -X
iptables -Z
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT

echo "6. Create LOG_AND_DROP"
iptables -N LOG_AND_DROP
iptables -A LOG_AND_DROP -m limit --limit 100/min -j NFLOG --nflog-group 0 --nflog-prefix "Dropped: "
iptables -A LOG_AND_DROP -j DROP

echo "7. Hapus rules lama dan buat rules baru"
iptables -D FORWARD -d 10.105.41.193 -p tcp --dport 22 -j DROP
iptables -D FORWARD -d 10.105.41.194 -p tcp --dport 22 -j DROP
iptables -A FORWARD -d 10.105.41.193 -p tcp --dport 22 -j LOG_AND_DROP
iptables -A FORWARD -d 10.105.41.194 -p tcp --dport 22 -j LOG_AND_DROP
iptables -A FORWARD -j ACCEPT
iptables -L FORWARD -n -v
netfilter-persistent save
netfilter-persistent reload

echo "Log file: /var/log/iptables.log"
echo "Monitor logs: tail -f /var/log/iptables.log"
```

  Untuk liat file lognya, bisa cek dengan `cat /var/log/iptables.log`

<br>
  
## Problems

## Revisions (if any)
