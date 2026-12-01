PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker --version
Docker version 29.7.2, build a7dcaa6
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker info
Client:
 Version:    29.7.2
 Context:    desktop-linux
 Debug Mode: false
 Plugins:
  agent: Docker AI Agent Runner (Docker Inc.)
    Version:  v1.127.0
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-agent.exe
  ai: Docker AI Agent - Ask Gordon (Docker Inc.)
    Version:  v1.30.0
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-ai.exe
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.36.1-desktop.1
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-buildx.exe
  compose: Docker Compose (Docker Inc.)
    Version:  v5.5.0
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-compose.exe
  debug: Get a shell into any image or container (Docker Inc.)
    Version:  0.0.47
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-debug.exe
  desktop: Docker Desktop commands (Docker Inc.)
    Version:  v0.4.3
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-desktop.exe
  dhi: CLI for managing Docker Hardened Images (Docker Inc.)
    Version:  v0.0.7
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-dhi.exe
  extension: Manages Docker extensions (Docker Inc.)
    Version:  v0.2.31
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-extension.exe
  init: Creates Docker-related starter files for your project (Docker Inc.)
    Version:  v1.4.0
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-init.exe
  mcp: Docker MCP Plugin (Docker Inc.)
    Version:  v0.43.3
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-mcp.exe
  model: Docker Model Runner (Docker Inc.)
    Version:  v1.2.6
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-model.exe
  offload: Docker Offload (Docker Inc.)
    Version:  v0.6.13
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-offload.exe
  pass: Docker Pass Secrets Manager Plugin (beta) (Docker Inc.)
    Version:  v0.2.2
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-pass.exe
  sandbox: "docker sandbox" is deprecated, use Docker Sandboxes instead (Docker Inc.)
    Version:  v0.13.0
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-sandbox.exe
  scout: Docker Scout (Docker Inc.)
    Version:  v1.24.0
    Path:     C:\Users\kseni\.docker\cli-plugins\docker-scout.exe

Server:
 Containers: 1
  Running: 0
  Paused: 0
  Stopped: 1
 Images: 3
 Server Version: 29.7.2
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Discovered Devices:
  cdi: docker.com/gpu=webgpu
 Swarm: inactive
 Runtimes: io.containerd.runc.v2 nvidia runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: aad11006b869517fcd3009450b6f82da282e1a9b
 runc version: v1.4.3-0-gbb14dabe
 init version: de40ad0
 Security Options:
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.18.58.1-microsoft-standard-WSL2
 Operating System: Docker Desktop (containerized)
 OSType: linux
 Architecture: x86_64
 CPUs: 4
 Total Memory: 1.765GiB
 Name: docker-desktop
 ID: 7c0a6d21-3cd3-4eda-b93d-a4697b1ba443
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 HTTP Proxy: http.docker.internal:3128
 HTTPS Proxy: http.docker.internal:3128
 No Proxy: hubproxy.docker.internal
 Labels:
  com.docker.desktop.address=npipe://\\.\pipe\docker_cli
 Experimental: false
 Insecure Registries:
  hubproxy.docker.internal:5555
  ::1/128
  127.0.0.0/8
 Live Restore Enabled: false
 Firewall Backend: iptables

PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ipconfig

Настройка протокола IP для Windows


Неизвестный адаптер naruzhu-tunnel:

   DNS-суффикс подключения . . . . . : 
   Локальный IPv6-адрес канала . . . : fe80::f882:2130:cac8:29bb%46
   IPv4-адрес. . . . . . . . . . . . : 172.21.5.24
   Маска подсети . . . . . . . . . . : 255.255.255.255
   Основной шлюз. . . . . . . . . : 0.0.0.0

Адаптер Ethernet vEthernet (WSL (Hyper-V firewall)):

   DNS-суффикс подключения . . . . . : 
   Локальный IPv6-адрес канала . . . : fe80::cc8e:36e9:92ea:e6c7%42
   IPv4-адрес. . . . . . . . . . . . : 172.22.144.1
   Маска подсети . . . . . . . . . . : 255.255.240.0
   Основной шлюз. . . . . . . . . : 

Адаптер беспроводной локальной сети Подключение по локальной сети* 1:

   Состояние среды. . . . . . . . : Среда передачи недоступна.
   DNS-суффикс подключения . . . . . : 

Адаптер беспроводной локальной сети Подключение по локальной сети* 2:

   Состояние среды. . . . . . . . : Среда передачи недоступна.
   DNS-суффикс подключения . . . . . : 

Адаптер беспроводной локальной сети Беспроводная сеть:

   DNS-суффикс подключения . . . . . : 
   Локальный IPv6-адрес канала . . . : fe80::42d6:2adb:2bd5:cfae%9
   IPv4-адрес. . . . . . . . . . . . : 172.28.85.47
   Маска подсети . . . . . . . . . . : 255.255.192.0
   Основной шлюз. . . . . . . . . : 172.28.64.1
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ipconfig

Настройка протокола IP для Windows


Неизвестный адаптер naruzhu-tunnel:

   DNS-суффикс подключения . . . . . : 
   Локальный IPv6-адрес канала . . . : fe80::f882:2130:cac8:29bb%46
   IPv4-адрес. . . . . . . . . . . . : 172.21.5.24
   Маска подсети . . . . . . . . . . : 255.255.255.255
   Основной шлюз. . . . . . . . . : 0.0.0.0

Адаптер Ethernet vEthernet (WSL (Hyper-V firewall)):

   DNS-суффикс подключения . . . . . : 
   Локальный IPv6-адрес канала . . . : fe80::cc8e:36e9:92ea:e6c7%42
   IPv4-адрес. . . . . . . . . . . . : 172.22.144.1
   Маска подсети . . . . . . . . . . : 255.255.240.0
   Основной шлюз. . . . . . . . . : 

Адаптер беспроводной локальной сети Подключение по локальной сети* 1:

   Состояние среды. . . . . . . . : Среда передачи недоступна.
   DNS-суффикс подключения . . . . . : 

Адаптер беспроводной локальной сети Подключение по локальной сети* 2:

   Состояние среды. . . . . . . . : Среда передачи недоступна.
   DNS-суффикс подключения . . . . . : 

Адаптер беспроводной локальной сети Беспроводная сеть:

   DNS-суффикс подключения . . . . . : 
   Локальный IPv6-адрес канала . . . : fe80::42d6:2adb:2bd5:cfae%9
   IPv4-адрес. . . . . . . . . . . . : 172.28.85.47
   Маска подсети . . . . . . . . . . : 255.255.192.0
   Основной шлюз. . . . . . . . . : 172.28.64.1
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ping 172.28.85.15

Обмен пакетами с 172.28.85.15 по с 32 байтами данных:
Превышен интервал ожидания для запроса.
Превышен интервал ожидания для запроса.
Превышен интервал ожидания для запроса.
Превышен интервал ожидания для запроса.

Статистика Ping для 172.28.85.15:
    Пакетов: отправлено = 4, получено = 0, потеряно = 4
    (100% потерь)
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ping 172.28.85.15

Обмен пакетами с 172.28.85.15 по с 32 байтами данных:
Превышен интервал ожидания для запроса.
Превышен интервал ожидания для запроса.
Превышен интервал ожидания для запроса.
Превышен интервал ожидания для запроса.

Статистика Ping для 172.28.85.15:
    Пакетов: отправлено = 4, получено = 0, потеряно = 4
    (100% потерь)
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ping 172.28.64.1

Обмен пакетами с 172.28.64.1 по с 32 байтами данных:
Ответ от 172.28.64.1: число байт=32 время=1мс TTL=64
Ответ от 172.28.64.1: число байт=32 время=2мс TTL=64
Ответ от 172.28.64.1: число байт=32 время=2мс TTL=64
Ответ от 172.28.64.1: число байт=32 время=4мс TTL=64

Статистика Ping для 172.28.64.1:
    Пакетов: отправлено = 4, получено = 4, потеряно = 0
    (0% потерь)
Приблизительное время приема-передачи в мс:
    Минимальное = 1мсек, Максимальное = 4 мсек, Среднее = 2 мсек
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> arp -a

Интерфейс: 172.28.85.47 --- 0x9
  адрес в Интернете      Физический адрес      Тип
  172.28.64.1           c4-ad-34-22-f3-7e     динамический
  172.28.84.154         14-13-33-38-8c-2f     динамический
  172.28.85.15          e8-65-38-36-63-79     динамический
  172.28.85.62          9c-67-d6-bd-08-8f     динамический
  172.28.85.111         f4-6a-dd-8a-b3-19     динамический
  172.28.127.255        ff-ff-ff-ff-ff-ff     статический
  224.0.0.2             01-00-5e-00-00-02     статический
  224.0.0.22            01-00-5e-00-00-16     статический
  224.0.0.251           01-00-5e-00-00-fb     статический
  224.0.0.252           01-00-5e-00-00-fc     статический
  239.255.255.250       01-00-5e-7f-ff-fa     статический
  255.255.255.255       ff-ff-ff-ff-ff-ff     статический

Интерфейс: 172.22.144.1 --- 0x2a
  адрес в Интернете      Физический адрес      Тип
  172.22.157.18         00-15-5d-c8-8b-75     динамический
  172.22.159.255        ff-ff-ff-ff-ff-ff     статический
  224.0.0.2             01-00-5e-00-00-02     статический
  224.0.0.22            01-00-5e-00-00-16     статический
  224.0.0.251           01-00-5e-00-00-fb     статический
  224.0.0.253           01-00-5e-00-00-fd     статический
  239.255.255.250       01-00-5e-7f-ff-fa     статический

Интерфейс: 172.26.29.137 --- 0x2e
  адрес в Интернете      Физический адрес      Тип
  0.0.0.0                                     статический
  2.21.33.128                                 динамический
  2.21.33.160                                 динамический
  2.23.90.38                                  динамический
  4.150.223.110                               динамический
  4.207.247.138                               динамический
  4.207.247.139                               динамический
  13.107.137.11                               динамический
  13.107.139.11                               динамический
  20.184.175.21                               динамический
  20.190.177.147                              динамический
  23.214.96.66                                динамический
  23.214.96.92                                динамический
  32.201.95.99                                динамический
  34.235.79.118                               динамический
  40.79.150.125                               динамический
  40.98.16.2                                  динамический
  40.98.16.14                                 динамический
  40.98.16.42                                 динамический
  40.98.16.70                                 динамический
  40.98.16.75                                 динамический
  40.98.16.102                                динамический
  40.101.27.134                               динамический
  40.104.62.226                               динамический
  52.105.176.39                               динамический
  64.233.161.194                              динамический
  64.233.162.100                              динамический
  64.233.162.101                              динамический
  64.233.162.102                              динамический
  64.233.162.113                              динамический
  64.233.162.138                              динамический
  64.233.162.139                              динамический
  72.56.224.63                                динамический
  72.56.226.128                               динамический
  72.145.35.97                                динамический
  74.125.224.83                               динамический
  74.144.159.203                              динамический
  74.242.255.116                              динамический
  77.234.216.2                                динамический
  104.18.41.121                               динамический
  104.208.16.94                               динамический
  142.251.150.7                               динамический
  142.251.150.120                             динамический
  142.251.151.7                               динамический
  142.251.151.120                             динамический
  142.251.152.7                               динамический
  142.251.152.120                             динамический
  142.251.153.7                               динамический
  142.251.153.120                             динамический
  142.251.154.7                               динамический
  142.251.154.120                             динамический
  142.251.155.7                               динамический
  142.251.155.120                             динамический
  142.251.156.7                               динамический
  142.251.156.120                             динамический
  142.251.157.7                               динамический
  142.251.157.120                             динамический
  149.154.167.99                              динамический
  150.171.109.197                             динамический
  170.247.170.2                               динамический
  172.64.146.135                              динамический
  184.196.61.15                               динамический
  224.0.0.22                                  статический
  224.0.0.251                                 статический
  224.0.0.252                                 статический
  239.255.255.250                             статический
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> Интерфейс: 172.28.85.47 --- 0x9
>>   адрес в Интернете      Физический адрес      Тип
>>   172.28.64.1           c4-ad-34-22-f3-7e     динамический
>>   172.28.84.154         14-13-33-38-8c-2f     динамический
>>   172.28.85.15          e8-65-38-36-63-79     динамический
>>   172.28.85.62          9c-67-d6-bd-08-8f     динамический
>>   172.28.85.111         f4-6a-dd-8a-b3-19     динамический
>>   172.28.127.255        ff-ff-ff-ff-ff-ff     статический
>>   224.0.0.2             01-00-5e-00-00-02     статический
>>   224.0.0.22            01-00-5e-00-00-16     статический
>>   224.0.0.251           01-00-5e-00-00-fb     статический
>>   224.0.0.252           01-00-5e-00-00-fc     статический
>>   239.255.255.250       01-00-5e-7f-ff-fa     статический
>>   255.255.255.255       ff-ff-ff-ff-ff-ff     статический
>> 
>> Интерфейс: 172.22.144.1 --- 0x2a
>>   адрес в Интернете      Физический адрес      Тип
>>   172.22.157.18         00-15-5d-c8-8b-75     динамический
>>   172.22.159.255        ff-ff-ff-ff-ff-ff     статический
>>   224.0.0.2             01-00-5e-00-00-02     статический
>>   224.0.0.22            01-00-5e-00-00-16     статический
>>   224.0.0.251           01-00-5e-00-00-fb     статический
>>   224.0.0.253           01-00-5e-00-00-fd     статический
>>   239.255.255.250       01-00-5e-7f-ff-fa     статический
>> 
>> Интерфейс: 172.26.29.137 --- 0x2e
>>   адрес в Интернете      Физический адрес      Тип
>>   0.0.0.0                                     статический
>>   2.21.33.128                                 динамический
>>   2.21.33.160                                 динамический
>>   2.23.90.38                                  динамический
>>   4.150.223.110                               динамический
>>   4.207.247.138                               динамический
>>   4.207.247.139                               динамический
>>   13.107.137.11                               динамический
>>   13.107.139.11                               динамический
>>   20.184.175.21                               динамический
>>   20.190.177.147                              динамический
>>   23.214.96.66                                динамический
>>   23.214.96.92                                динамический
>>   32.201.95.99                                динамический
>>   34.235.79.118                               динамический
>>   40.79.150.125                               динамический
>>   40.98.16.2                                  динамический
>>   40.98.16.14                                 динамический
>>   40.98.16.42                                 динамический
>>   40.98.16.70                                 динамический
>>   40.98.16.75                                 динамический
>>   40.98.16.102                                динамический
>>   40.101.27.134                               динамический
>>   40.104.62.226                               динамический
>>   52.105.176.39                               динамический
>>   64.233.161.194                              динамический
>>   64.233.162.100                              динамический
>>   64.233.162.101                              динамический
>>   64.233.162.102                              динамический
>>   64.233.162.113                              динамический
>>   64.233.162.138                              динамический
>>   64.233.162.139                              динамический
>>   72.56.224.63                                динамический
>>   72.56.226.128                               динамический
>>   72.145.35.97                                динамический
>>   74.125.224.83                               динамический
>>   74.144.159.203                              динамический
>>   74.242.255.116                              динамический
>>   77.234.216.2                                динамический
>>   104.18.41.121                               динамический
>>   104.208.16.94                               динамический
>>   142.251.150.7                               динамический
>>   142.251.150.120                             динамический
>>   142.251.151.7                               динамический
>>   142.251.151.120                             динамический
>>   142.251.152.7                               динамический
>>   142.251.152.120                             динамический
>>   142.251.153.7                               динамический
>>   142.251.153.120                             динамический
>>   142.251.154.7                               динамический
>>   142.251.154.120                             динамический
>>   142.251.155.7                               динамический
>>   142.251.155.120                             динамический
>>   142.251.156.7                               динамический
>>   142.251.156.120                             динамический
>>   142.251.157.7                               динамический
>>   142.251.157.120                             динамический
>>   149.154.167.99                              динамический
>>   150.171.109.197                             динамический
>>   170.247.170.2                               динамический
>>   172.64.146.135                              динамический
>>   184.196.61.15                               динамический
>>   224.0.0.22                                  статический
>>   224.0.0.251                                 статический
>>   224.0.0.252                                 статический
>>   239.255.255.250                             статический
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker build -t lab2-b ./node_b
[+] Building 482.9s (14/14) FINISHED                                                                 docker-container:desktop-linux
 => [internal] load build definition from Dockerfile                                                                           0.1s
 => => transferring dockerfile: 613B                                                                                           0.1s
 => [internal] load metadata for docker.io/library/python:3.12-slim                                                            9.1s
 => [auth] library/python:pull token for registry-1.docker.io                                                                  0.0s
 => [internal] load .dockerignore                                                                                              0.1s
 => => transferring context: 77B                                                                                               0.0s
 => [internal] load build context                                                                                              1.0s
 => => transferring context: 1.17kB                                                                                            0.7s
 => [1/8] FROM docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016     54.3s
 => => resolve docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016      0.1s
 => => sha256:30cf67d7101c07c55eef20970bc403fbde5f8600c2c4c38b4881a2da4fffb0b6 1.29MB / 1.29MB                                 7.8s
 => => sha256:e3e428093f5e80791498526d73a46eabf0e69575dc10897cf47aa99120e41712 12.12MB / 12.12MB                              29.2s
 => => sha256:286d8c291daa64125703b22c3d009462bcae0b630eaa16ad5b934502c4917233 248B / 248B                                     0.9s
 => => sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861 29.84MB / 29.84MB                              48.3s
 => => extracting sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861                                      3.0s
 => => extracting sha256:30cf67d7101c07c55eef20970bc403fbde5f8600c2c4c38b4881a2da4fffb0b6                                      0.2s
 => => extracting sha256:e3e428093f5e80791498526d73a46eabf0e69575dc10897cf47aa99120e41712                                      1.3s
 => => extracting sha256:286d8c291daa64125703b22c3d009462bcae0b630eaa16ad5b934502c4917233                                      0.1s
 => [2/8] RUN apt-get update     && apt-get install -y --no-install-recommends openssh-server curl     && rm -rf /var/lib/ap  93.2s
 => [3/8] WORKDIR /app                                                                                                         0.7s 
 => [4/8] COPY requirements.txt /tmp/requirements.txt                                                                          0.1s 
 => [5/8] RUN pip install --no-cache-dir -r /tmp/requirements.txt                                                            261.2s 
 => [6/8] COPY sshd_config /etc/ssh/sshd_config                                                                                0.3s 
 => [7/8] COPY start-sshd.sh /usr/local/bin/start-sshd                                                                         0.1s 
 => [8/8] RUN chmod 755 /usr/local/bin/start-sshd                                                                              1.8s 
 => exporting to image                                                                                                        59.4s 
 => => exporting layers                                                                                                       29.4s 
 => => exporting manifest sha256:ef9075300483f48d5be2461bb0171f43da72c464884329ef8061c45dd0ac66e1                              0.4s 
 => => exporting config sha256:ec2c9a9111ef4fde763592254cfe372930182cd710d2b9f8e496954ce6b8aada                                0.5s
 => => exporting attestation manifest sha256:50a7e9f3570fcc218252b68916b03f642d56f0310dfd88c8031a21b8574f2146                  0.1s
 => => exporting manifest list sha256:f59c41add4b6753ace1071a05ffbe3f71831bb9aebe999300ef83ee5663b14f6                         0.1s
 => => naming to docker.io/library/lab2-b:latest                                                                               1.0s
 => => unpacking to docker.io/library/lab2-b:latest                                                                           26.7s
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker images
                                                                                                                i Info →   U  In Use
IMAGE                                         ID             DISK USAGE   CONTENT SIZE   EXTRA
alpine:3.16.3                                 b95359c25051       9.01MB         2.81MB        
lab2-b:latest                                 f59c41add4b6        633MB          149MB        
mcr.microsoft.com/devcontainers/base:trixie   71b6fe7c4e07       1.41GB          388MB    U   
vsc-volume-bootstrap:latest                   522a6722002b        1.5GB          400MB        
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker run --help
Usage:  docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

Create and run a new container from an image

Aliases:
  docker container run, docker run

Options:
      --add-host list                    Add a custom host-to-IP mapping
                                         (host:ip)
      --annotation map                   Add an annotation to the
                                         container (passed through to the
                                         OCI runtime) (default map[])
  -a, --attach list                      Attach to STDIN, STDOUT or STDERR
      --blkio-weight uint16              Block IO (relative weight),
                                         between 10 and 1000, or 0 to
                                         disable (default 0)
      --blkio-weight-device list         Block IO weight (relative device
                                         weight) (default [])
      --cap-add list                     Add Linux capabilities
      --cap-drop list                    Drop Linux capabilities
      --cgroup-parent string             Optional parent cgroup for the
                                         container
      --cgroupns string                  Cgroup namespace to use
                                         (host|private)
                                         'host':    Run the container in
                                         the Docker host's cgroup
                                         namespace
                                         'private': Run the container in
                                         its own private cgroup namespace
                                         '':        Use the cgroup
                                         namespace as configured by the
                                                    default-cgroupns-mode
                                         option on the daemon (default)
      --cidfile string                   Write the container ID to the file
      --cpu-period int                   Limit CPU CFS (Completely Fair
                                         Scheduler) period
      --cpu-quota int                    Limit CPU CFS (Completely Fair
                                         Scheduler) quota
      --cpu-rt-period int                Limit CPU real-time period in
                                         microseconds
      --cpu-rt-runtime int               Limit CPU real-time runtime in
                                         microseconds
  -c, --cpu-shares int                   CPU shares (relative weight)
      --cpus decimal                     Number of CPUs
      --cpuset-cpus string               CPUs in which to allow execution
                                         (0-3, 0,1)
      --cpuset-mems string               MEMs in which to allow execution
                                         (0-3, 0,1)
  -d, --detach                           Run container in background and
                                         print container ID
      --detach-keys string               Override the key sequence for
                                         detaching a container
      --device list                      Add a host device to the container
      --device-cgroup-rule list          Add a rule to the cgroup allowed
                                         devices list
      --device-read-bps list             Limit read rate (bytes per
                                         second) from a device (default [])
      --device-read-iops list            Limit read rate (IO per second)
                                         from a device (default [])
      --device-write-bps list            Limit write rate (bytes per
                                         second) to a device (default [])
      --device-write-iops list           Limit write rate (IO per second)
                                         to a device (default [])
      --dns list                         Set custom DNS servers
      --dns-option list                  Set DNS options
      --dns-search list                  Set custom DNS search domains
      --domainname string                Container NIS domain name
      --entrypoint string                Overwrite the default ENTRYPOINT
                                         of the image
  -e, --env list                         Set environment variables
      --env-file list                    Read in a file of environment
                                         variables
      --expose list                      Expose a port or a range of ports
      --gpus gpu-request                 GPU devices to add to the
                                         container ('all' to pass all GPUs)
      --group-add list                   Add additional groups to join
      --health-cmd string                Command to run to check health
      --health-interval duration         Time between running the check
                                         (ms|s|m|h) (default 0s)
      --health-retries int               Consecutive failures needed to
                                         report unhealthy
      --health-start-interval duration   Time between running the check
                                         during the start period
                                         (ms|s|m|h) (default 0s)
      --health-start-period duration     Start period for the container
                                         to initialize before starting
                                         health-retries countdown
                                         (ms|s|m|h) (default 0s)
      --health-timeout duration          Maximum time to allow one check
                                         to run (ms|s|m|h) (default 0s)
      --help                             Print usage
  -h, --hostname string                  Container host name
      --init                             Run an init inside the container
                                         that forwards signals and reaps
                                         processes
  -i, --interactive                      Keep STDIN open even if not attached
      --ip ip                            IPv4 address (e.g., 172.30.100.104)
      --ip6 ip                           IPv6 address (e.g., 2001:db8::33)
      --ipc string                       IPC mode to use
      --isolation string                 Container isolation technology
  -l, --label list                       Set meta data on a container
      --label-file list                  Read in a line delimited file of
                                         labels
      --link list                        Add link to another container
      --link-local-ip list               Container IPv4/IPv6 link-local
                                         addresses
      --log-driver string                Logging driver for the container
      --log-opt list                     Log driver options
      --mac-address string               Container MAC address (e.g.,
                                         92:d0:c6:0a:29:33)
  -m, --memory bytes                     Memory limit
      --memory-reservation bytes         Memory soft limit
      --memory-swap bytes                Swap limit equal to memory plus
                                         swap: '-1' to enable unlimited swap
      --memory-swappiness int            Tune container memory swappiness
                                         (0 to 100) (default -1)
      --mount mount                      Attach a filesystem mount to the
                                         container
      --name string                      Assign a name to the container
      --network network                  Connect a container to a network
      --network-alias list               Add network-scoped alias for the
                                         container
      --no-healthcheck                   Disable any container-specified
                                         HEALTHCHECK
      --oom-kill-disable                 Disable OOM Killer
      --oom-score-adj int                Tune host's OOM preferences
                                         (-1000 to 1000)
      --pid string                       PID namespace to use
      --pids-limit int                   Tune container pids limit (set
                                         -1 for unlimited)
      --platform string                  Set platform if server is
                                         multi-platform capable
      --privileged                       Give extended privileges to this
                                         container
  -p, --publish list                     Publish a container's port(s) to
                                         the host
  -P, --publish-all                      Publish all exposed ports to
                                         random ports
      --pull string                      Pull image before running
                                         ("always", "missing", "never")
                                         (default "missing")
  -q, --quiet                            Suppress the pull output
      --read-only                        Mount the container's root
                                         filesystem as read only                                                                    
      --restart string                   Restart policy to apply when a                                                             
                                         container exits (default "no")                                                             
      --rm                               Automatically remove the                                                                   
                                         container and its associated                                                               
                                         anonymous volumes when it exits                                                            
      --runtime string                   Runtime to use for this container                                                          
      --security-opt list                Security Options                                                                           
      --shm-size bytes                   Size of /dev/shm                                                                           
      --sig-proxy                        Proxy received signals to the                                                              
                                         process (default true)                                                                     
      --stop-signal string               Signal to stop the container                                                               
      --stop-timeout int                 Timeout (in seconds) to stop a                                                             
                                         container                                                                                  
      --storage-opt list                 Storage driver options for the                                                             
                                         container                                                                                  
      --sysctl map                       Sysctl options (default map[])                                                             
      --tmpfs list                       Mount a tmpfs directory
  -t, --tty                              Allocate a pseudo-TTY
      --ulimit ulimit                    Ulimit options (default [])
      --use-api-socket                   Bind mount Docker API socket and
                                         required auth
  -u, --user string                      Username or UID (format:
                                         <name|uid>[:<group|gid>])
      --userns string                    User namespace to use
      --uts string                       UTS namespace to use
  -v, --volume list                      Bind mount a volume
      --volume-driver string             Optional volume driver for the
                                         container
      --volumes-from list                Mount volumes from the specified
                                         container(s)
  -w, --workdir string                   Working directory inside the
                                         container
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker volume create b_app
b_app
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker volume create b_ssh
b_ssh
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker volume ls
DRIVER    VOLUME NAME
local     b_app
local     b_ssh
local     debian
local     vscode
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker run -d `
>> --name node-b `
>> -p 2222:22 `
>> -p 5051:5051 `
>> -v b_app:/app `
>> -v b_ssh:/var/lib/ssh `
>> lab2-b
3a496f57741ab808bc8a8959c8abf202ec4fcb631e5113f288926b9d2b6bca11
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS              PORTS                                                                                  NAMES
3a496f57741a   lab2-b    "/usr/local/bin/star…"   About a minute ago   Up About a minute   0.0.0.0:5051->5051/tcp, [::]:5051->5051/tcp, 0.0.0.0:2222->22/tcp, [::]:2222->22/tcp   node-b
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> Test-NetConnection 172.28.85.15 -Port 2222


ComputerName     : 172.28.85.15
RemoteAddress    : 172.28.85.15
RemotePort       : 2222
InterfaceAlias   : Беспроводная сеть
SourceAddress    : 172.28.85.47
TcpTestSucceeded : True



PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ssh-keygen -t ed25519 -f "$HOME/.ssh/lab2_ed25519"
Generating public/private ed25519 key pair.
Created directory 'C:\\Users\\kseni/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in C:\Users\kseni/.ssh/lab2_ed25519
Your public key has been saved in C:\Users\kseni/.ssh/lab2_ed25519.pub
The key fingerprint is:
SHA256:TgdtVGaILXL1wX2HgdlRHDuvostOw7761swmUI3i3ic kseni@Terminator
The key's randomart image is:
+--[ED25519 256]--+
|         +o+==oBo|
|      . +oo++.+ =|
|       o..oo.  +.|
|        .oo .   o|
|       .So.     .|
|       ooo     . |
|       ..o++. .  |
|        .+Eo*.   |
|        .=OB     |
+----[SHA256]-----+
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ls "$HOME/.ssh"


    Каталог: C:\Users\kseni\.ssh


Mode                 LastWriteTime         Length Name                                                                             
----                 -------------         ------ ----                                                                             
-a----        30.11.2026     17:03            411 lab2_ed25519                                                                     
-a----        30.11.2026     17:03             99 lab2_ed25519.pub                                                                 


PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> Get-Content "$HOME/.ssh/lab2_ed25519.pub"
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHsNYmi0Cmg7jcz6sqToTX3YRH/7RJ0mBKlwpQ/Jw9Cp kseni@Terminator
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2>  explorer "$HOME/.ssh"
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> explorer "$HOME/.ssh"
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ls


    Каталог: C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2


Mode                 LastWriteTime         Length Name                                                                             
----                 -------------         ------ ----                                                                             
dar--l        30.11.2026     16:03                node_a                                                                           
dar--l        30.11.2026     16:03                node_b                                                                           
-a---l        30.11.2026     16:03             18 .gitattributes                                                                   
-a---l        30.11.2026     16:03            161 .gitignore                                                                       
-a---l        30.11.2026     17:20            104 a.pub                                                                            
-a---l        30.11.2026     16:03          30383 README.md                                                                        


PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> Get-Content a.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGXIrAGPUGyouekZpyAl3zdgg+zc8lqsZlUdF9tp9PD4 admin@DESKTOP-MAHVHFA
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker exec node-b mkdir -p /home/lab/.ssh
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker exec node-b ls -la /home/lab
total 28
drwx------ 1 lab  lab  4096 Nov 30 14:25 .
drwxr-xr-x 1 root root 4096 Nov 30 13:56 ..
-rw-r--r-- 1 lab  lab   220 Jul 12 16:58 .bash_logout
-rw-r--r-- 1 lab  lab  3526 Jul 12 16:58 .bashrc
-rw-r--r-- 1 lab  lab   807 Jul 12 16:58 .profile
drwxr-xr-x 2 root root 4096 Nov 30 14:25 .ssh
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker cp a.pub node-b:/home/lab/.ssh/authorized_keys        
Successfully copied 104B (transferred 2.05kB) to node-b:/home/lab/.ssh/authorized_keys
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker exec node-b ls -la /home/lab/.ssh
total 12
drwxr-xr-x 2 root root 4096 Nov 30 14:27 .
drwx------ 1 lab  lab  4096 Nov 30 14:25 ..
-rwxr-xr-x 1 root root  104 Nov 30 14:20 authorized_keys
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker exec node-b chown -R lab:lab /home/lab/.ssh
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker exec node-b chmod 700 /home/lab/.ssh
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker exec node-b chmod 600 /home/lab/.ssh/authorized_keys
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker exec node-b ls -la /home/lab/.ssh
total 12
drwx------ 2 lab lab 4096 Nov 30 14:27 .
drwx------ 1 lab lab 4096 Nov 30 14:25 ..
-rw------- 1 lab lab  104 Nov 30 14:20 authorized_keys
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ssh -i "$HOME/.ssh/lab2_ed25519" -p 2222 lab@172.28.85.15        
The authenticity of host '[172.28.85.15]:2222 ([172.28.85.15]:2222)' can't be established.
ED25519 key fingerprint is SHA256:teqa/UCkIc6VBBrH2H7Il/z7vNakAt2fgJVsxU14bOk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? 
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> yes
yes : Имя "yes" не распознано как имя командлета, функции, файла сценария или выполняемой программы. Проверьте правильность написан
ия имени, а также наличие и правильность пути, после чего повторите попытку.
строка:1 знак:1
+ yes
+ ~~~
    + CategoryInfo          : ObjectNotFound: (yes:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
 
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ssh -i "$HOME/.ssh/lab2_ed25519" -p 2222 lab@172.28.85.15        
The authenticity of host '[172.28.85.15]:2222 ([172.28.85.15]:2222)' can't be established.
ED25519 key fingerprint is SHA256:teqa/UCkIc6VBBrH2H7Il/z7vNakAt2fgJVsxU14bOk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[172.28.85.15]:2222' (ED25519) to the list of known hosts.

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
lab@c9526f039146:~$ whoami
lab
lab@c9526f039146:~$ hostname
c9526f039146
lab@c9526f039146:~$ pwd
/home/lab
lab@c9526f039146:~$ exit
logout
Connection to 172.28.85.15 closed.
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> scp -i "$HOME/.ssh/lab2_ed25519" -P 2222 ./node_a/client.py lab@172.28.85.15:/app/
client.py                                                                                         100% 2915   355.8KB/s   00:00    
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> scp -i "$HOME/.ssh/lab2_ed25519" -P 2222 ./node_a/data/digits.npz lab@172.28.85.15:/home/DATA/        
digits.npz                                                                                                100%  139KB   1.5MB/s   00:00    
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ssh -i "$HOME/.ssh/lab2_ed25519" -p 2222 lab@172.28.85.15
Last login: Mon Nov 30 14:42:54 2026 from 172.17.0.1

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
lab@c9526f039146:~$ ls -l /app
total 4
-rw-r--r-- 1 lab lab 2915 Nov 30 14:48 client.py
lab@c9526f039146:~$ ls -l /home/DATA
total 140
-rw-r--r-- 1 lab lab 142154 Nov 30 14:51 digits.npz
lab@c9526f039146:~$ ls -l /app
total 4
-rw-r--r-- 1 lab lab 2915 Nov 30 14:48 client.py
lab@c9526f039146:~$ curl -i --connect-timeout 5 http://172.28.85.47:5051/health        
curl: (52) Empty reply from server
k"}lab@c9526f039146:~$ curl -i --connect-timeout 5 http://172.28.85.47:5051/health        
HTTP/1.1 200 OK
Server: Werkzeug/3.1.9 Python/3.12.16
Date: Mon, 30 Nov 2026 15:04:10 GMT
Content-Type: application/json
Content-Length: 32
Connection: close

{"role":"worker","status":"o
lab@c9526f039146:~$ cd /app
lab@c9526f039146:/app$ python client.py --help
usage: client.py [-h] [--data DATA] [--worker-url WORKER_URL] [--output OUTPUT] [--timeout TIMEOUT]

options:
  -h, --help            show this help message and exit
  --data DATA
  --worker-url WORKER_URL
  --output OUTPUT
  --timeout TIMEOUT
lab@c9526f039146:/app$ python client.py --worker-url http://172.28.85.47:5051        
Sending /home/DATA/digits.npz to http://172.28.85.47:5051
{
  "accuracy": 0.8564,
  "features": 64,
  "status": "success",
  "test_rows": 1797,
  "train_rows": 3823
}
Received 1797 predictions. Saved to /home/RESULTS/result.json
lab@c9526f039146:/app$ ls -lh /home/RESULTS
total 140K
-rw-r--r-- 1 lab lab 138K Nov 30 15:06 result.json
lab@c9526f039146:/app$ curl -i http://172.28.85.47:5051/abc        
HTTP/1.1 404 NOT FOUND
Server: Werkzeug/3.1.9 Python/3.12.16
Date: Mon, 30 Nov 2026 15:10:28 GMT
Content-Type: application/json
Content-Length: 152
Connection: close

{"message":"The requested URL was not found on the server. If you entered the URL manually please check your spelling and try again.","status":"error"}
lab@c9526f039146:/app$ ^C
lab@c9526f039146:/app$ curl -i http://172.28.85.47:5051/process
HTTP/1.1 405 METHOD NOT ALLOWED
Server: Werkzeug/3.1.9 Python/3.12.16
Date: Mon, 30 Nov 2026 15:11:31 GMT
Content-Type: application/json
Content-Length: 80
Connection: close

{"message":"The method is not allowed for the requested URL.","status":"error"}
lab@c9526f039146:/app$ curl -i -X POST -H "Content-Type: text/plain" -d "hello" http://172.28.85.47:5051/process
HTTP/1.1 415 UNSUPPORTED MEDIA TYPE
Server: Werkzeug/3.1.9 Python/3.12.16
Date: Mon, 30 Nov 2026 15:13:18 GMT
Content-Type: application/json
Content-Length: 78
Connection: close

{"message":"Send the NPZ file as application/octet-stream.","status":"error"}
lab@c9526f039146:/app$ curl -i --connect-timeout 5 http://172.28.85.47:5051/health        
curl: (52) Empty reply from server
lab@c9526f039146:/app$ whoami
lab
lab@c9526f039146:/app$ hostname
c9526f039146
lab@c9526f039146:/app$ curl -i --connect-timeout 5 http://172.28.85.47:5051/health        
HTTP/1.1 200 OK
Server: Werkzeug/3.1.9 Python/3.12.16
Date: Mon, 30 Nov 2026 15:22:11 GMT
Content-Type: application/json
Content-Length: 32
Connection: close

{"role":"worker","status":"ok"}
lab@c9526f039146:/app$ cd /app
lab@c9526f039146:/app$ python client.py --worker-url http://172.28.85.47:5051        
Sending /home/DATA/digits.npz to http://172.28.85.47:5051
{
  "accuracy": 0.8564,
  "features": 64,
  "status": "success",
  "test_rows": 1797,
  "train_rows": 3823
}
Received 1797 predictions. Saved to /home/RESULTS/result.json
lab@c9526f039146:/app$ exit
logout
Connection to 172.28.85.15 closed.
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> scp -i "$HOME/.ssh/lab2_ed25519" -P 2222 lab@172.28.85.15:/home/RESULTS/result.json .
result.json                                                                                               100%  138KB   1.4MB/s   00:00    
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> ls


    Каталог: C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2


Mode                 LastWriteTime         Length Name                                                                                     
----                 -------------         ------ ----                                                                                     
dar--l        30.11.2026     16:03                node_a                                                                                   
dar--l        30.11.2026     16:03                node_b                                                                                   
-a---l        30.11.2026     16:03             18 .gitattributes                                                                           
-a---l        30.11.2026     16:03            161 .gitignore                                                                               
-a---l        30.11.2026     17:20            104 a.pub                                                                                    
-a---l        30.11.2026     16:03          30383 README.md                                                                                
-a---l        30.11.2026     18:25         140985 result.json                                                                              


PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker stop node-b
node-b
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker ps -a
CONTAINER ID   IMAGE                                         COMMAND                  CREATED       STATUS                      PORTS     NAMES
3a496f57741a   lab2-b                                        "/usr/local/bin/star…"   2 hours ago   Exited (0) 14 seconds ago             node-b
e5d06bc72b4a   mcr.microsoft.com/devcontainers/base:trixie   "/bin/sh -c 'echo Co…"   2 weeks ago   Exited (0) 5 days ago                 fervent_dubinsky
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker rm node-b
node-b
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker ps -a
CONTAINER ID   IMAGE                                         COMMAND                  CREATED       STATUS                  PORTS     NAMES
e5d06bc72b4a   mcr.microsoft.com/devcontainers/base:trixie   "/bin/sh -c 'echo Co…"   2 weeks ago   Exited (0) 5 days ago             fervent_dubinsky
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> docker volume ls
DRIVER    VOLUME NAME
local     b_app
local     b_ssh
local     debian
local     vscode
PS C:\Users\kseni\OneDrive\Desktop\АВС\avs_lab2> 