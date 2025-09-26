# Enterprise-Linux-Monitoring-with-Prometheus-Grafana
## Project Overview
This project demonstrates setting up a RHEL server with system administration fundamentals, installing and configuring Prometheus + Node Exporter for metrics collection, and deploying Grafana for visualization.
## Phase 1: Core RHCSA Fundamentals 
### User & Group Management
#### Create groups: 
$sudo groupadd devteam \
$sudo groupadd ops

#### Create users and assign groups: 
$sudo useradd -m -G devteam alice\
$sudo useradd -m -G ops bob

#### Set passwords:
$echo "alice123" | sudo passwd --stdin alice\
$echo "bob123"   | sudo passwd --stdin bob
### Basic Storage (LVM partitions)
#### Create LVM:
$sudo pvcreate /dev/sdb\
$sudo vgcreate vg_data /dev/sdb\
$sudo lvcreate -n lv_projects -L 5G vg_data\

#### Format & mount:
$sudo mkfs.xfs /dev/vg_data/lv_projects\
$sudo mkdir /mnt/projects\
$echo "/dev/vg_data/lv_projects /mnt/projects xfs defaults 0 0" | sudo tee -a /etc/fstab\
$sudo mount -a\

#### Verify:
$df -hT /mnt/projects\

![WhatsApp Image 2025-09-26 at 11 49 27_c745db0c](https://github.com/user-attachments/assets/f84eb9b0-304f-4a27-9d0e-77a191022dff)

### Networking (firewalld, SSH hardening)
#### Enable firewall
$sudo systemctl enable --now firewalld

#### Allow SSH only
$sudo firewall-cmd --permanent --add-service=ssh
$sudo firewall-cmd --reload

#### Harden SSH
$sudo vim /etc/ssh/sshd_config
PermitRootLogin no

#### Restart SSH
$sudo systemctl restart sshd

![WhatsApp Image 2025-09-26 at 12 42 31_961b103e](https://github.com/user-attachments/assets/6862d640-02d8-4250-89f4-e6cdf20d0519)

### Service Management (systemd)
#### install 
$sudo dnf install -y httpd

#### Manage service
$sudo systemctl enable --now httpd
$sudo systemctl status httpd

#### Stop & disable
$sudo systemctl stop httpd
$sudo systemctl disable httpd

![WhatsApp Image 2025-09-26 at 13 55 41_f97fd5f2](https://github.com/user-attachments/assets/65166d54-699f-442a-bfb0-3155e2b2d085)

## Phase 2: Monitoring using prometheus and grafana

#### Create a dedicated user for Prometheus
$sudo useradd --no-create-home --shell /bin/false prometheus
#### Create directories for Prometheus
$sudo mkdir /etc/prometheus\
$sudo mkdir /var/lib/prometheus\
$sudo chown prometheus:prometheus /etc/prometheus /var/lib/prometheus
#### Download Prometheus
$cd /tmp\
$wget https://github.com/prometheus/prometheus/releases/download/v2.47.0/prometheus-2.47.0.linux-amd64.tar.gz\
#### Extract:
$tar xvf prometheus-2.47.0.linux-amd64.tar.gz\
$cd prometheus-2.47.0.linux-amd64
#### copy binaries and config
$sudo cp prometheus /usr/local/bin/\
$sudo cp promtool /usr/local/bin/\
$sudo cp -r consoles console_libraries /etc/prometheus/\
$sudo cp prometheus.yml /etc/prometheus/
#### set ownership
$sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool\
$sudo chown -R prometheus:prometheus /etc/prometheus/consoles /etc/prometheus/console_libraries /etc/prometheus/prometheus.yml
#### Create systemd service for Prometheus
$sudo vim /etc/systemd/system/prometheus.service
#### Start Prometheus
$sudo systemctl daemon-reload\
$sudo systemctl enable --now prometheus\
$sudo systemctl status prometheus\
![WhatsApp Image 2025-09-26 at 22 44 25_9aa4b998](https://github.com/user-attachments/assets/afeb3e53-23d7-44f1-ab46-26723500564b)
#### Test in browser: http://192.168.1.17:9090
![WhatsApp Image 2025-09-26 at 22 45 04_bc594e69](https://github.com/user-attachments/assets/8b4fa797-5555-4c0f-8529-52968e09b1f5)

### Install Node Exporter (to collect system metrics)

$sudo useradd --no-create-home --shell /bin/false node_exporter\
$cd /tmp\
$wget https://github.com/prometheus/node_exporter/releases/download/v1.6.0/node_exporter-1.6.0.linux-amd64.tar.gz \
$tar xvf node_exporter-1.6.0.linux-amd64.tar.gz\
$sudo cp node_exporter-1.6.0.linux-amd64/node_exporter /usr/local/bin/\
$sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter

#### Create systemd service
$sudo vim /etc/systemd/system/node_exporter.service
#### Start
$sudo systemctl daemon-reload\
$sudo systemctl enable --now node_exporter\
$sudo systemctl status node_exporter\

![WhatsApp Image 2025-09-26 at 22 44 10_271be573](https://github.com/user-attachments/assets/ad307d4e-28ff-4202-9d3f-04dd69fdd586)

#### Test in browser:  http://192.168.1.17:9100
<img width="1919" height="958" alt="image" src="https://github.com/user-attachments/assets/36e99044-4d4b-409c-a968-5218a6bbb864" />


#### Configure Prometheus to scrape Node Exporter

$sudo vim /etc/prometheus/prometheus.yml\
scrape_configs:
  - job_name: 'node_exporter'\
    static_configs:
      - targets: ['localhost:9100']

$sudo systemctl restart prometheus
### Install Grafana
#### Add Grafana repo:
$sudo tee /etc/yum.repos.d/grafana.repo <<'EOF'\
[grafana]\
name=grafana \
baseurl=https://packages.grafana.com/oss/rpm\
repo_gpgcheck=1 \
enabled=1\
gpgcheck=1 \
gpgkey=https://packages.grafana.com/gpg.key\
EOF \
$sudo dnf install -y grafana
#### Start and enable
$sudo systemctl enable --now grafana-server\
$sudo systemctl status grafana-server
![WhatsApp Image 2025-09-26 at 22 43 48_85fbaf70](https://github.com/user-attachments/assets/8db28352-1a6c-45c7-83f1-11defd08bc02)

#### Test in browser:  http://192.168.1.17:3000
![WhatsApp Image 2025-09-26 at 22 45 37_4c3675ce](https://github.com/user-attachments/assets/3d479602-7d06-49a8-ae33-6bb0cdc0a2d0)
#### Add prometheus as data source
![WhatsApp Image 2025-09-26 at 22 46 07_2f269370](https://github.com/user-attachments/assets/9110d76b-660e-42a8-a3fe-6e07c24b7b6f)

## Grafana dashboard

#### CPU usage panel
promql: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
![WhatsApp Image 2025-09-26 at 22 46 37_b038bf5c](https://github.com/user-attachments/assets/8656fadb-9178-48b6-853e-0e9c8fb2f52f)

#### memory Usage
promql:(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

<img width="1916" height="905" alt="image" src="https://github.com/user-attachments/assets/90f44125-0ca1-477e-90de-f973c0b8a710" />


#### disk usage
promql:(node_filesystem_size_bytes{fstype!="tmpfs"} - node_filesystem_free_bytes{fstype!="tmpfs"}) / node_filesystem_size_bytes{fstype!="tmpfs"} * 100

<img width="1911" height="910" alt="image" src="https://github.com/user-attachments/assets/77303b2f-7016-42fc-88ce-885056e31f22" />




