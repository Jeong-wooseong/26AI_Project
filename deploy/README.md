# 운영 배포 (Oracle Cloud 무료 서버 + DuckDNS + HTTPS)

서버 한 대에 Docker 로 **MySQL + 백엔드 + 화면(Caddy)** 을 올린다. Caddy 가 HTTPS 인증서를 자동으로 받고, 바깥에는 80·443 포트만 연다.

```
사장님 브라우저 ──https──▶ Caddy(80·443) ──/api──▶ 백엔드(8080) ──▶ MySQL(3306)
                              └─ 그 밖 ─▶ 빌드한 화면(/srv)
```

계정 가입·결제 수단 등록·비밀번호와 키 입력은 직접 한다. 아래 순서대로 하면 된다.

## 1. Oracle Cloud 서버 만들기

1. [cloud.oracle.com](https://cloud.oracle.com) 가입. 홈 리전은 **South Korea Central (Seoul)** 또는 **North (Chuncheon)** 을 고른다. 홈 리전은 나중에 바꿀 수 없다.
2. Compute → Instances → **Create instance**
   - Image: **Canonical Ubuntu 24.04** (aarch64)
   - Shape: **Ampere A1 Flex** — OCPU 2, 메모리 12GB (Always Free 한도 안: 합계 4 OCPU·24GB)
   - "Out of capacity" 가 나오면 다른 Availability Domain 을 고르거나 잠시 뒤 다시 시도한다.
   - SSH 키: "Generate a key pair" 로 **비공개 키를 내려받아 보관**한다.
3. 만든 인스턴스의 **Public IP** 를 적어 둔다.
4. 방화벽(클라우드 쪽): 인스턴스 → Subnet → Security List → **Add Ingress Rules**
   - Source CIDR `0.0.0.0/0`, TCP, 포트 `80` / 같은 방식으로 `443` 추가

## 2. DuckDNS 주소 만들기

1. [duckdns.org](https://www.duckdns.org) 에 로그인 → 원하는 이름으로 서브도메인 추가 (예: `replyboss` → `replyboss.duckdns.org`)
2. **current ip** 칸에 1-3 의 Public IP 를 넣고 update ip
3. Oracle 의 공용 IP 는 인스턴스를 지우지 않는 한 그대로라, 따로 갱신할 필요는 없다.

## 3. 서버 준비 (SSH 접속 후)

```bash
ssh -i 내려받은키.key ubuntu@<Public IP>
```

```bash
# 서버 안쪽 방화벽: Oracle Ubuntu 이미지는 22번만 열려 있다
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo netfilter-persistent save

# Docker 설치
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
exit   # 다시 접속해야 docker 권한이 적용된다
```

## 4. 앱 올리기

```bash
git clone https://github.com/Jeong-wooseong/26AI_Project.git
cd 26AI_Project && git checkout week1-2
cd deploy
cp .env.example .env
nano .env        # 주소·비밀번호·키를 채운다 (비밀번호는 openssl rand -base64 24 로 만든다)
docker compose up -d --build     # 처음에는 빌드 때문에 5~10분 걸린다
docker compose logs -f backend   # "Started ReplyBossApplication" 이 나오면 준비 완료 (Ctrl+C 로 빠져나옴)
```

`https://<DOMAIN>` 으로 접속해 **가장 먼저 가입한 계정이 관리자**가 된다 (`ADMIN_EMAILS` 로 따로 정할 수도 있다).

## 5. 확인할 것

- 주소창에 자물쇠(HTTPS)가 보이는지. 안 보이면 `docker compose logs web` 에서 인증서 오류를 확인한다 (대부분 80 포트가 막혀 있거나 DuckDNS IP 가 틀린 경우).
- 회원가입 인증 메일이 오는지 (`MAIL_*`).
- 리뷰 하나를 넣어 답글 초안이 만들어지는지 (`OPENAI_API_KEY`).
- OpenAI 대시보드 → Limits 에서 **월 사용 한도**를 정해 둔다. 공개 서비스라 사용량이 예상보다 늘 수 있다.

## 6. 운영

```bash
cd ~/26AI_Project/deploy

# 새 코드 반영
git pull && docker compose up -d --build

# 상태·로그
docker compose ps
docker compose logs --tail 200 backend

# DB 백업 (매일 새벽 4시: crontab -e 에 아래 한 줄)
# 0 4 * * * cd ~/26AI_Project/deploy && docker compose exec -T mysql sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" replyboss' | gzip > ~/backup-$(date +\%F).sql.gz && find ~ -name 'backup-*.sql.gz' -mtime +14 -delete
```

- 데이터는 Docker 볼륨(`mysql-data`, `uploads`)에 남아 있어 `docker compose down` 해도 지워지지 않는다. `docker compose down -v` 는 **데이터까지 지우므로** 쓰지 않는다.
- 비밀 값은 `deploy/.env` 에만 둔다. 이 파일은 `.gitignore` 에 들어 있어 커밋되지 않는다.

## 설정 요약

| 값 | 어디서 | 설명 |
| --- | --- | --- |
| `DOMAIN` | `.env` | DuckDNS 주소. 메일 링크(`APP_URL`)와 HTTPS 인증서에 쓰인다 |
| `SECURE_COOKIES=true` | compose 고정 | 로그인 유지·세션·CSRF 쿠키에 Secure 속성 |
| `FORWARD_HEADERS_STRATEGY=framework` | compose 고정 | Caddy 뒤에서 https 주소로 인식 |
| `UPLOAD_DIR=/data/uploads` | compose 고정 | 문의 첨부 이미지 (볼륨 `uploads`) |
| `JAVA_OPTS` | `.env` | 백엔드 메모리 |
