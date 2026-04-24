# 🔐 DFIR-IRIS болон MISP Docker-аар суулгах заавар

> ** SOC Lab - SOC backend суурилуулалт**
> Албан ёсны баримт бичигт үндэслэсэн (DFIR-IRIS docs + MISP/misp-docker GitHub)
> Гарсан огноо: 2026.04.24 | Хувилбарууд: IRIS v2.4.27, MISP v2.5 (latest)

---

## 📋 Агуулга

1. [Ерөнхий танилцуулга](#1-ерөнхий-танилцуулга)
2. [Архитектурын диаграмм](#2-архитектурын-диаграмм)
3. [Шаардлагатай нөөц](#3-шаардлагатай-нөөц)
4. [1-р шат: Серверийг бэлдэх](#4-1-р-шат-серверийг-бэлдэх)
5. [2-р шат: Docker болон Docker Compose суулгах](#5-2-р-шат-docker-болон-docker-compose-суулгах)
6. [3-р шат: DFIR-IRIS суулгах](#6-3-р-шат-dfir-iris-суулгах)
7. [4-р шат: MISP суулгах](#7-4-р-шат-misp-суулгах)
8. [5-р шат: Post-install тохиргоо](#8-5-р-шат-post-install-тохиргоо)
9. [6-р шат: Сурагчдад зориулсан account үүсгэх](#9-6-р-шат-сурагчдад-зориулсан-account-үүсгэх)
10. [Troubleshooting — Алдааг шийдэх](#10-troubleshooting--алдааг-шийдэх)
11. [Нэмэлт: Ашигтай командууд](#11-нэмэлт-ашигтай-командууд)

---

## 1. Ерөнхий танилцуулга

### 🎯 Энэ зааврын зорилго

Маргааш Өдөр 6-ийн лаб хичээлд сурагчдад **төвлөрсөн SOC backend** бэлэн байлгах. Сурагчдын Wazuh VM-ууд танай энэ сервер рүү API дуудлага хийж:
- **IRIS** — alert/case удирдлага
- **MISP** — threat intelligence платформ

### 📚 Албан ёсны эх сурвалжууд

| Tool | Албан ёсны GitHub | Баримт бичиг |
|------|-------------------|--------------|
| DFIR-IRIS | [github.com/dfir-iris/iris-web](https://github.com/dfir-iris/iris-web) | [docs.dfir-iris.org](https://docs.dfir-iris.org) |
| MISP Docker | [github.com/MISP/misp-docker](https://github.com/MISP/misp-docker) | [misp-project.org](https://www.misp-project.org) |

> ⚠️ **АНХААРУУЛГА:** Энэ заавар нь хичээлийн орчинд зориулагдсан. Production орчинд ашиглахаасаа өмнө SSL сертификат, firewall, backup стратеги зэргийг заавал нэмж тохируулах шаардлагатай.

---

## 2. Архитектурын диаграмм

```
┌─────────────────────────────────────────────────────────────┐
│          ТӨВ SOC BACKEND (SSH сервер)                   │
│          IP: 192.168.X.X  |  Ubuntu 24.04 LTS               │
│                                                              │
│   ┌──────────────────┐          ┌─────────────────────┐    │
│   │  IRIS Stack      │          │  MISP Stack         │    │
│   │  Network:        │          │  Network:           │    │
│   │  iris_backend    │          │  default (misp)     │    │
│   │                  │          │                     │    │
│   │  ┌─────────┐     │          │  ┌─────────────┐   │    │
│   │  │ nginx   │◄── port 443    │  │ misp-core   │◄── │    │
│   │  └────┬────┘     │          │  └──────┬──────┘  port │    │
│   │       │          │          │         │        8443│    │
│   │  ┌────▼────┐     │          │  ┌──────▼──────┐   │    │
│   │  │  app    │     │          │  │ misp-modules│   │    │
│   │  └────┬────┘     │          │  └─────────────┘   │    │
│   │  ┌────▼────┐     │          │  ┌─────────────┐   │    │
│   │  │ worker  │     │          │  │   mariadb   │   │    │
│   │  └────┬────┘     │          │  └─────────────┘   │    │
│   │  ┌────▼────┐     │          │  ┌─────────────┐   │    │
│   │  │rabbitmq │     │          │  │    redis    │   │    │
│   │  └────┬────┘     │          │  └─────────────┘   │    │
│   │  ┌────▼────┐     │          │                     │    │
│   │  │postgres │     │          │                     │    │
│   │  └─────────┘     │          │                     │    │
│   └──────────────────┘          └─────────────────────┘    │
│                                                              │
└──────────┬────────────────────────────┬──────────────────────┘
           │                            │
           │ HTTPS:443 (IRIS)           │ HTTPS:8443 (MISP)
           │                            │
    ┌──────▼─────────┐           ┌──────▼────────┐
    │  Сурагчдын     │           │  Сурагчдын    │
    │  Wazuh VMs     │  ←───►    │  Wazuh VMs    │
    │  (API дуудна)  │           │  (API дуудна) │
    └────────────────┘           └───────────────┘
```

### 🔌 Порт хуваарилалт

| Service | Порт | Протокол | Тайлбар |
|-----------|------|----------|---------|
| IRIS Web UI | 443 | HTTPS | Сурагчдад хандана |
| MISP Web UI | 8443 | HTTPS | Сурагчдад хандана |
| IRIS DB (postgres) | Дотоод | - | Docker network  |
| MISP DB (mariadb) | Дотоод | - | Docker network  |


---

## 3. Шаардлагатай нөөц

### 💻 Техник хангамж (нэг сервер дээр хоёр систем)

| Нөөц | Хамгийн багадаа | Санал болгох |
|------|-----------------|--------------|
| CPU | 4 core | 8 core |
| RAM | 8 GB | **16 GB** |
| Диск | 60 GB SSD | 100 GB SSD |
| Сүлжээ | 100 Mbps | 1 Gbps |

> ⚠️ **MISP-д 4GB RAM заавал хэрэгтэй** — албан ёсны баримтаас. IRIS-д 3-4GB хэрэгтэй. Тиймээс нийт 8GB RAM нь **хамгийн доод**. 

### 🛠 Програм хангамж

- **OS:** Ubuntu 24.04 LTS (MISP-ийн албан ёсны зөвлөмж)
- **Docker Engine:** 24.0+ (Compose v2.17+ дэмжих)
- **Docker Compose:** v2 (plugin хэлбэрээр)
- **Git:** 2.34+
- **Root эрх:** `sudo` хэрэгтэй

### 🌐 Сүлжээний шаардлага

- **Интернет холболт** — Docker image татах шаардлагатай (~8GB file татна)
- **GitHub container registry (ghcr.io)** хандах боломжтой байх
- **Static IP** —  тогтвортой хандах боломжтой байх ёстой

---

## 4. 1-р шат: Серверийг бэлдэх

### 🔧 Алхам 1.1 — Системийг шинэчлэх

```bash

# Хэрэгтэй tool суулгах
sudo apt install -y \
    curl \
    wget \
    git \
    vim \
    htop \
    net-tools \
    ca-certificates \
    gnupg \
    lsb-release \
    software-properties-common
```

### 🔧 Алхам 1.2 — Timezone тохируулах

```bash
# Улаанбаатарын цагаар тохируулах
sudo timedatectl set-timezone Asia/Ulaanbaatar

# Шалгах
timedatectl
```

### 🔧 Алхам 1.3 — Firewall тохируулах (UFW) (Тохируулахгүй ч байсан болно.)

```bash
# UFW идэвхжүүлэх
sudo ufw enable

# Шаардлагатай портуудыг нээх
sudo ufw allow 22/tcp      # SSH
sudo ufw allow 443/tcp     # IRIS HTTPS
sudo ufw allow 8443/tcp    # MISP HTTPS

# Төлөвийг шалгах
sudo ufw status verbose
```

> 💡 **Хэрэв дотоод сүлжээнд ажиллаж байгаа бол:** `sudo ufw allow from 192.168.0.0/16` гэсэн мөр нэмээд зөвхөн дотоод сүлжээнээс хандах боломжтой болгож болно.

---

## 5. 2-р шат: Docker болон Docker Compose суулгах

> 📖 Энэ хэсэг нь [Docker-ийн албан ёсны заавар](https://docs.docker.com/engine/install/ubuntu/)-г монгол хэлээр хуулсан болно.

### 🐳 Алхам 2.1 — Хуучин Docker-ийг арилгах

```bash
# Хэрвээ ямар нэг хуучин хувилбар байвал устгах
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
    sudo apt-get remove -y $pkg 2>/dev/null
done
```

### 🐳 Алхам 2.2 — Docker албан ёсны GPG түлхүүр нэмэх

```bash
# GPG түлхүүр хадгалах директори үүсгэх
sudo install -m 0755 -d /etc/apt/keyrings

# Docker GPG түлхүүр татах
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### 🐳 Алхам 2.3 — Docker apt repository нэмэх

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Пакет жагсаалтыг шинэчлэх
sudo apt update
```

### 🐳 Алхам 2.4 — Docker суулгах

```bash
# Docker Engine, CLI, Compose plugin-тэй хамт суулгах
sudo apt install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

### 🐳 Алхам 2.5 — Суулгалтыг баталгаажуулах

```bash
# Docker хувилбар шалгах
docker --version
# Expected: Docker version 24.x.x or higher

# Docker Compose хувилбар шалгах (v2 байх ёстой)
docker compose version
# Expected: Docker Compose version v2.17.x or higher

# Docker демон ажиллаж байгаа эсэхийг шалгах
sudo systemctl status docker

# Hello world туршилт
sudo docker run hello-world
```

✅ **Амжилттай болсон шалгах шалгуур:**
- Docker version 24+ гарч ирсэн
- Compose version v2.17+ гарч ирсэн
- `hello-world` контейнер амжилттай ажилласан

### 🐳 Алхам 2.6 — Docker-г sudo-гүй ажиллуулах (Сонголт)

```bash
# Одоогийн хэрэглэгчийг docker group-д нэмэх
sudo usermod -aG docker $USER

# Хэрэглэгч дахин нэвтрэх эсвэл:
newgrp docker

# Шалгах
docker ps
```

---

## 6. 3-р шат: DFIR-IRIS суулгах

> 📖 Албан ёсны эх сурвалж: [github.com/dfir-iris/iris-web](https://github.com/dfir-iris/iris-web)

### 🌸 Алхам 3.1 — IRIS директори үүсгэх ба клон хийх

```bash
# Ажлын директори үүсгэх
sudo mkdir -p /opt/soc-stack
cd /opt/soc-stack

# IRIS-ийн албан ёсны репог клон хийх
sudo git clone https://github.com/dfir-iris/iris-web.git
cd iris-web

# Эзэмшигчийг өөрчлөх
sudo chown -R $USER:$USER /opt/soc-stack/iris-web
```

### 🌸 Алхам 3.2 — Хамгийн сүүлийн stable хувилбарт checkout хийх

```bash
# Одоогийн боломжит tag-уудыг харах
git tag | tail -10

# Хамгийн сүүлийн production хувилбарт шилжих
git checkout v2.4.27
```

> ⚠️ **АНХААРУУЛГА:** `master` branch-ийг production-д **ОГТ** ашиглаж болохгүй. Заавал тагтай хувилбар ашиглана уу.

### 🌸 Алхам 3.3 — Environment файл бэлдэх

```bash
# Template-ийг хуулах
cp .env.model .env

# .env файлыг засварлах
nano .env
```

**Доорх утгуудыг заавал өөрчил** (санамсаргүй нууц үгүүд ашигла):

```bash
# ================ IRIS Configuration ================

# PostgreSQL нууц үгүүд (өөрчлөх ЗААВАЛ!)
POSTGRES_USER=postgres
POSTGRES_PASSWORD=SuperStrongDBPass_Change_Me_2026!
POSTGRES_ADMIN_USER=raptor
POSTGRES_ADMIN_PASSWORD=AnotherStrongPass_Change_Me_2026!
POSTGRES_SERVER=db
POSTGRES_PORT=5432

# IRIS нууц түлхүүр (32+ тэмдэгт, санамсаргүй)
IRIS_SECRET_KEY=please-change-this-to-random-32-chars-key-abcd1234
IRIS_SECURITY_PASSWORD_SALT=another-random-salt-for-passwords-5678efgh

# Админы эхний нууц үг (ХЭРВЭЭ ХООСОН БОЛ автоматаар үүсгэнэ)
IRIS_ADM_PASSWORD=MyFirstAdminPass_Change_Me!

# IRIS Worker тоо
INTERFACE_HTTPS_PORT=443

# Container image tag-ууд (v2.4.27 ашиглах)
APP_IMAGE_TAG=v2.4.27
DB_IMAGE_TAG=v2.4.27
NGINX_IMAGE_TAG=v2.4.27
```

> 💡 **ЗӨВЛӨГӨӨ:** Санамсаргүй нууц үг үүсгэхдээ:
> ```bash
> openssl rand -base64 32
> ```

### 🌸 Алхам 3.4 — Docker image татах

```bash
# /opt/soc-stack/iris-web директорит байгаа эсэхээ шалгах
pwd

# Albaн ёсны image-уудыг татах
docker compose pull
```

> ⏰ Энэ 5-15 минут үргэлжилж магадгүй (интернет хурднаас шалтгаална). 4 image татна.

### 🌸 Алхам 3.5 — IRIS-г эхлүүлэх

```bash
# Detached mode-д ажиллуулах
docker compose up -d

# Контейнерүүдийн төлөвийг харах
docker compose ps
```

✅ **Амжилттай бол** 5 контейнер ажиллаж байх ёстой:
- `iris-web_app_1` (IRIS core)
- `iris-web_db_1` (PostgreSQL)
- `iris-web_nginx_1` (Reverse proxy)
- `iris-web_worker_1` (Background jobs)
- `iris-web_rabbitmq_1` (Message queue)

### 🌸 Алхам 3.6 — Админы нууц үг олох

Хэрэв `.env`-д `IRIS_ADM_PASSWORD` тохируулаагүй бол **анх удаа ажиллах үед автоматаар нууц үг үүсгэнэ**. Үүнийг лог-оос олоорой:

```bash
docker compose logs app | grep "WARNING :: post_init :: create_safe_admin"
```

**Жишээ гаралт:**
```
WARNING :: post_init :: create_safe_admin :: >>> Administrator password set to: xYz123aBc456!@#
```

> ⚠️ **ЗААВАЛ ХАДГАЛ!** Энэ нууц үг дахин гарахгүй. Хэрэв алдвал `docker compose down -v` хийгээд дахин эхлүүлэх хэрэгтэй болно (бүх өгөгдөл устана).

### 🌸 Алхам 3.7 — IRIS-д нэвтрэх

1. Browser нээгээд хандана: `https://<СЕРВЕРИЙН_IP>`
2. Self-signed SSL warning гарвал **"Advanced" → "Proceed"** дар
3. Нэвтрэх:
   - **Username:** `administrator`
   - **Password:** (алхам 3.6-д олсон эсвэл `.env`-т тохируулсан нууц үг)

✅ **Шалгах шалгуур:** IRIS-ийн Dashboard харагдаж, зүүн талд "Cases", "Alerts", "Advanced" цэснүүд харагдаж байх ёстой.

---

## 7. 4-р шат: MISP суулгах

> 📖 Албан ёсны эх сурвалж: [github.com/MISP/misp-docker](https://github.com/MISP/misp-docker)

### 🍄 Алхам 4.1 — MISP директори үүсгэх ба клон хийх

```bash
# Үндсэн директорт буцаж очих
cd /opt/soc-stack

# MISP-ийн албан ёсны репог клон хийх
sudo git clone https://github.com/MISP/misp-docker.git
cd misp-docker

# Эзэмшигчийг өөрчлөх
sudo chown -R $USER:$USER /opt/soc-stack/misp-docker
```

### 🍄 Алхам 4.2 — Environment файл бэлдэх

```bash
# Template-ийг хуулах
cp template.env .env

# .env файлыг засварлах
nano .env
```

**Доорх утгуудыг өөрчил:**

```bash
# ================ MISP Configuration ================

# IRIS 443 порт ашиглаж байгаа тул MISP-д 8443 ашиглана
CORE_HTTPS_PORT=8443
CORE_HTTP_PORT=8080

# Үндсэн URL (заавал IP эсвэл domain!)
# ⚠️ Порт заавал орсон байх ёстой!
BASE_URL=https://<СЕРВЕРИЙН_IP>:8443

# Админы эхний тохиргоо
ADMIN_EMAIL=admin@fincorp-soc.mn
ADMIN_PASSWORD=MISP_Admin_Change_Me_2026!
ADMIN_KEY=
ADMIN_ORG=FinCorp-SOC
GPG_PASSPHRASE=gpg-fincorp-soc-passphrase-2026

# MySQL нууц үгүүд (өөрчлөх ЗААВАЛ!)
MYSQL_HOST=db
MYSQL_DATABASE=misp
MYSQL_USER=misp
MYSQL_PASSWORD=MySQL_Strong_Pass_Change_Me_2026
MYSQL_ROOT_PASSWORD=MySQL_Root_Pass_Change_Me_2026

# Redis нууц үг (заавал өөрчлөх!)
REDIS_PASSWORD=Redis_Pass_Change_Me_2026

# Encryption key (32 тэмдэгт)
ENCRYPTION_KEY=please-change-32-char-encryption-key

# Нууц үгийг log-д хэвлэхгүй болгох (production санал болгоно)
DISABLE_PRINTING_PLAINTEXT_CREDENTIALS=false

# Timezone
TIMEZONE=Asia/Ulaanbaatar

# ===== Hotspot config for workshop =====
# Сурагчдад API key автомат үүсгэх
AUTOGEN_ADMIN_KEY=true
```

> ⚠️ **`<СЕРВЕРИЙН_IP>`-г өөрийн серверийн бодит IP хаягаар солино уу!** Жишээ: `https://192.168.1.50:8443`

### 🍄 Алхам 4.3 — Docker image татах

```bash
# Image татах (ghcr.io-оос албан ёсны image ашиглана)
docker compose pull
```

> ⏰ Энэ 10-20 минут үргэлжилж магадгүй. MISP-ийн image-ууд том (~4GB).

### 🍄 Алхам 4.4 — MISP-г эхлүүлэх

```bash
# Detached mode-д ажиллуулах
docker compose up -d

# Контейнерүүдийн төлөвийг харах
docker compose ps
```

✅ **Амжилттай бол** 4 контейнер ажиллаж байх ёстой:
- `misp-docker-misp-core-1` (MISP үндсэн)
- `misp-docker-misp-modules-1` (Enrichment modules)
- `misp-docker-db-1` (MariaDB)
- `misp-docker-redis-1` (Redis cache)

### 🍄 Алхам 4.5 — Эхний эхлүүлэлтийг хянах

MISP нь эхний удаа эхлэхдээ **2-5 минут** шаардана (database schema үүсгэх, taxonomies татах):

```bash
# Log хянах (healthy болтол хүлээх)
docker compose logs -f misp-core

# "Apache reporting it is ready" гэсэн мөр гарах хүртэл хүлээх
# Ctrl+C дарж logs-оос гарах

# Healthy эсэхийг шалгах
docker compose ps
# STATUS хэсэг "healthy" гэж бичсэн байх ёстой
```

### 🍄 Алхам 4.6 — MISP-д нэвтрэх

1. Browser нээгээд хандана: `https://<СЕРВЕРИЙН_IP>:8443`
2. Self-signed SSL warning гарвал **"Advanced" → "Proceed"** дар
3. Нэвтрэх:
   - **Email:** `.env`-д тохируулсан `ADMIN_EMAIL` (ж: `admin@fincorp-soc.mn`)
   - **Password:** `.env`-д тохируулсан `ADMIN_PASSWORD`
4. **Эхний нэвтрэлтийн дараа нууц үгийг заавал солино!**
   - Administration → My Profile → Change Password

✅ **Шалгах шалгуур:** MISP-ийн Event Index харагдаж, зүүн талд "Event Actions", "Galaxies", "Administration" цэснүүд харагдах ёстой.

---

## 8. 5-р шат: Post-install тохиргоо

### 🔧 Алхам 5.1 — MISP-д эхний feed идэвхжүүлэх

MISP-д олон нийтийн threat intelligence feed-үүд бий. Сурагчдад бодитой IOC өгөхийн тулд эдгээрийг идэвхжүүлнэ:

1. MISP-д нэвтрэх
2. **Sync Actions → List Feeds**
3. "CIRCL OSINT Feed" болон "The Botvrij.eu Data" feed-үүдийг идэвхжүүлэх
4. **Fetch and store all feeds** дар
5. 5-10 минут хүлээх (background job-ууд ажиллана)

### 🔧 Алхам 5.2 — IRIS MISP module суулгах

> 📖 Эх сурвалж: [github.com/dfir-iris/iris-misp-module](https://github.com/dfir-iris/iris-misp-module)

IRIS нь MISP-тэй холбогдох module-тэй гэхдээ суурилуулаагүй. Доор суулгах заавар:

```bash
# IRIS container-д interactive shell авах
docker exec -it iris-web-app-1 /bin/sh

# Container дотор:
cd /iriswebapp/dependencies/

# MISP module татах
pip install iris-misp-module

# Container-ээс гарах
exit

# IRIS дахин эхлүүлэх
cd /opt/soc-stack/iris-web
docker compose restart app worker
```

### 🔧 Алхам 5.3 — IRIS VirusTotal module суулгах

> 📖 Эх сурвалж: [github.com/dfir-iris/iris-vt-module](https://github.com/dfir-iris/iris-vt-module)

```bash
# IRIS container-д interactive shell авах
docker exec -it iris-web-app-1 /bin/sh

# Container дотор:
pip install iris-vt-module

# Container-ээс гарах
exit

# IRIS дахин эхлүүлэх
cd /opt/soc-stack/iris-web
docker compose restart app worker
```

### 🔧 Алхам 5.4 — IRIS-д module идэвхжүүлэх

1. IRIS-д нэвтрэх (administrator эрхээр)
2. **Advanced → Modules** руу очих
3. **"Register a module"** дар
4. MISP module бичих: `iris_misp_module`
5. **Register** дар
6. Module-ийн тохиргоо нээгдэх:
   - **MISP URL:** `https://<СЕРВЕРИЙН_IP>:8443`
   - **MISP API Key:** (MISP-ээс аваад оруулна — доор харуулсан)
   - **SSL Verify:** `False` (self-signed cert учир)
7. VT module-д мөн үүнтэй адил `iris_vt_module` гэж бичиж нэмнэ

### 🔧 Алхам 5.5 — MISP API Key авах

1. MISP-д нэвтрэх
2. Дээд баруун талын avatar → **"My Profile"**
3. **"Authkey"** хэсгийг олох
4. API key-г хуулж авах
5. Үүнийг IRIS-ийн MISP module тохиргоо руу оруулах

✅ **Бүрэн холбогдсон эсэхийг шалгах:**
IRIS-д ямар нэг case нээгээд, IOC нэмнэ (жишээ нь `8.8.8.8` IP). Дараа нь IOC-ийн хажууд гарч ирсэн **MISP enrichment** товч дарж, үр дүн гарах ёстой.

---

## 9. 6-р шат: Сурагчдад зориулсан account үүсгэх

### 👥 IRIS багийн account үүсгэх (4 баг жишээ)

```bash
# Хэрэглэгч үүсгэх нь IRIS Web UI-аар хийнэ:
# Advanced → Users → Add user
```

Ба багийг (customer) үүсгэх:
1. **Advanced → Customers → Add customer**
2. Жишээ нь:
   - `Team-Alpha` (FinCorp — Салбар 1)
   - `Team-Bravo` (FinCorp — Салбар 2)
   - `Team-Charlie` (FinCorp — Салбар 3)
   - `Team-Delta` (FinCorp — Салбар 4)

### 👥 MISP байгууллага үүсгэх

1. **Administration → Organisations → Add Organisation**
2. Багтай адилхан 4 байгууллага үүсгэх:
   - `Team-Alpha-Org`
   - `Team-Bravo-Org`
   - `Team-Charlie-Org`
   - `Team-Delta-Org`

### 👥 Хэрэглэгч үүсгэх

MISP-д:
1. **Administration → Add User**
2. Баг тус бүрт 3-4 хэрэглэгч үүсгэж, тухайн организацид нь хуваарилах
3. Role: `User` (энгийн analyst)

### 📝 Credential жагсаалт бэлдэх

Сурагчдад түгээхэд зориулсан жишээ format:

```
╔═══════════════════════════════════════╗
║  Team-Alpha — Credentials             ║
╠═══════════════════════════════════════╣
║  IRIS URL:    https://192.168.1.50    ║
║  IRIS User:   alpha-analyst-1         ║
║  IRIS Pass:   [bcrypt hash-гүй өг]    ║
║                                        ║
║  MISP URL:    https://192.168.1.50:8443║
║  MISP Email:  alpha@fincorp-soc.mn    ║
║  MISP Pass:   [bcrypt hash-гүй өг]    ║
║  MISP Org:    Team-Alpha-Org          ║
╚═══════════════════════════════════════╝
```

---

## 10. Troubleshooting — Алдааг шийдэх

### ❌ Алдаа: IRIS контейнер эхлэхгүй байна

```bash
# Log харах
docker compose logs app

# Ихэвчлэн port conflict — 443 порт аль хэдийн ашиглагдаж байна
sudo netstat -tulpn | grep ':443'

# Хэрвээ nginx эсвэл apache байвал:
sudo systemctl stop nginx
sudo systemctl disable nginx
```

### ❌ Алдаа: MISP `db` контейнер "unhealthy"

```bash
# DB log харах
docker compose logs db

# MySQL нууц үгтэй холбоотой алдаа бол:
# 1. Бүгдийг зогсоох
docker compose down -v

# 2. .env дахь MYSQL_PASSWORD-оос тусгай тэмдэгт арилгах
# Зөвхөн A-Z, a-z, 0-9 ашиглана!

# 3. Дахин эхлүүлэх
docker compose up -d
```

### ❌ Алдаа: `start_interval does not match any of the regexes`

Docker Compose v2.17-с доош хувилбар гэсэн үг:

```bash
# Docker хувилбар шалгах
docker compose version

# Хэрэв <2.17 бол — Docker-г шинэчил
sudo apt update
sudo apt upgrade docker-compose-plugin -y
```

### ❌ Алдаа: IRIS админы нууц үг олохгүй байна

```bash
# Бүх log-оос хайх
docker compose logs app 2>&1 | grep -i "administrator"

# Хэрэв олдохгүй бол: instance аль хэдийн эхлүүлсэн байна
# Сэргээхэд:
docker compose down -v  # ⚠️ БҮХ ӨГӨГДӨЛ УСТГАНА!
docker compose up -d
```

### ❌ Алдаа: MISP "502 Bad Gateway"

```bash
# misp-core healthy эсэхийг шалгах
docker compose ps

# Хэрэв "starting" хэвээр байвал — дахин 2-3 минут хүлээ
# Ихэвчлэн анх эхлэх үед database таксономи татдаг

docker compose logs -f misp-core | grep -i "ready\|error"
```

### ❌ Алдаа: "Cannot connect to MISP from IRIS"

**Шалгах зүйлс:**

1. MISP URL зөв эсэх — `BASE_URL` дотор зөв IP + порт
2. Self-signed cert — IRIS module-д `SSL Verify: False` тавьсан эсэх
3. Firewall — `sudo ufw status` дотор 8443 нээлттэй эсэх
4. Docker network — IRIS, MISP ЯГ НЭГ сервер дээр байгаа учир IP хаягаар хандана (контейнер нэр биш)

### ❌ Алдаа: Диск дүүрсэн

```bash
# Docker-ийн ашиглаж буй зайг харах
docker system df

# Ашиглагдаагүй image, container, volume цэвэрлэх
docker system prune -a --volumes

# ⚠️ Энэ ашиглагдаж буй volume-г устгахгүй!
```

### ❌ Алдаа: Контейнер байнга эхэлж унаж байна

```bash
# Восстановить restart цикл
docker compose logs --tail=100 <container-name>

# RAM дутагдал байж магадгүй:
free -h

# Swap нэмэх (шат 1.4-ийг харна уу)
```

---

## 11. Нэмэлт: Ашигтай командууд

### 📊 Хяналт шинжилгээ

```bash
# Бүх контейнер харах
docker compose ps

# Resource хэрэглээ (CPU, RAM) харах
docker stats

# Лог амьдаар харах
docker compose logs -f <service-name>

# Container дотор shell нээх
docker exec -it <container-name> /bin/bash
```

### 🔄 Ашиглалт

```bash
# Хаалга (зогсоох)
cd /opt/soc-stack/iris-web && docker compose stop
cd /opt/soc-stack/misp-docker && docker compose stop

# Эхлүүлэх
cd /opt/soc-stack/iris-web && docker compose start
cd /opt/soc-stack/misp-docker && docker compose start

# Дахин эхлүүлэх (тодорхой service-ийг)
docker compose restart <service-name>

# Бүгдийг устгах (өгөгдөл үлдэнэ)
docker compose down

# ⚠️ БҮХ ӨГӨГДӨЛИЙГ УСТГАХ
docker compose down -v
```

### 💾 Backup хийх

```bash
# IRIS өгөгдлийн сангийн backup
docker exec iris-web-db-1 pg_dump -U postgres iris_db > iris_backup_$(date +%Y%m%d).sql

# MISP өгөгдлийн сангийн backup
docker exec misp-docker-db-1 mysqldump -u misp -p${MYSQL_PASSWORD} misp > misp_backup_$(date +%Y%m%d).sql
```

### 🔄 Шинэчлэх

```bash
# IRIS-г шинэ tag руу шинэчлэх
cd /opt/soc-stack/iris-web
git fetch --tags
git checkout v2.4.28  # шинэ хувилбар
# .env дахь IMAGE_TAG утгуудыг шинэчил
docker compose pull
docker compose up -d

# MISP-г шинэчлэх
cd /opt/soc-stack/misp-docker
git pull
docker compose pull
docker compose up -d
```

---

## ✅ Эцсийн checklist — Лаб хичээлийн өмнөх өдөр

- [ ] Ubuntu 24.04 LTS сервер бэлэн
- [ ] Docker & Compose v2.17+ суусан
- [ ] Firewall дээр порт 443, 8443 нээлттэй
- [ ] IRIS https://SERVER_IP дээр ажиллаж байна
- [ ] MISP https://SERVER_IP:8443 дээр ажиллаж байна
- [ ] IRIS admin нууц үг хадгалсан
- [ ] MISP admin нууц үг сольсон
- [ ] MISP feed 1-2 идэвхжүүлсэн ба IOC татсан
- [ ] IRIS MISP module суулгасан ба тест хийсэн
- [ ] IRIS VT module суулгасан
- [ ] IRIS customer үүсгэсэн
- [ ] MISP organisation үүсгэсэн
- [ ] Сурагчдын account үүсгэсэн
- [ ] Credential хуудас хэвлэсэн
- [ ] Сүлжээгээр сурагчдын Wazuh VM-с ping болон curl тестлэсэн

---

## 📞 Тусламж шаардлагатай бол

- **DFIR-IRIS Discord:** [dfir-iris.org/contact](https://www.dfir-iris.org/contact)
- **MISP Support:** [misp-project.org/support](https://www.misp-project.org/support)
- **Албан ёсны docs:**
  - IRIS: https://docs.dfir-iris.org/latest/
  - MISP: https://www.misp-project.org/documentation/

---

## 📖 Зөвшөөрөл

Энэ заавар нь албан ёсны баримт бичигт тулгуурлан бэлтгэгдсэн бөгөөд зөвхөн хичээлийн зорилгоор ашиглана.

- IRIS: LGPL3 license
- MISP: AGPL license

**Амжилт хүсье! 🚀**

