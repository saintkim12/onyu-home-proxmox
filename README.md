# onyu-home

홈 서버 구성의 시작점입니다. 각 VM의 역할과 배포 방법은 VM 저장소의 README를 봅니다.

## VM 개요

| 대상 | 역할 | 저장소 / 브랜치 |
|---|---|---|
| Proxmox 호스트 | 가상화 호스트, nginx-lxc (Nginx Proxy Manager LXC) | `proxmox` / main |
| service-vm (192.168.1.13) | 홈 서비스 묶음 (Docker) | `onyu-home-service-vm` / deploy |
| album-vm (192.168.1.17) | Immich 사진 서버 (Docker) | `onyu-home-album-vm` / deploy |
| dev-vm | 개발·테스트 (백업 대상 아님) | `onyu-home-dev-vm` / deploy |
| storage (raspberrypi) | MinIO, restic 백업, S3 동기화 | `onyu-home-storage` / main |

## 저장소

- [onyu-home-proxmox](https://github.com/saintkim12/onyu-home-proxmox): 이 저장소. Proxmox 호스트와 nginx-lxc 설치 스크립트 (main)
- [onyu-home-service-vm](https://github.com/saintkim12/onyu-home-service-vm): service-vm (deploy)
- [onyu-home-album-vm](https://github.com/saintkim12/onyu-home-album-vm): album-vm (deploy)
- [onyu-home-dev-vm](https://github.com/saintkim12/onyu-home-dev-vm): dev-vm (deploy)
- [onyu-home-storage](https://github.com/saintkim12/onyu-home-storage): storage (main)

## 운영 원칙

1. 변경은 먼저 승인을 받은 뒤 진행합니다.
2. compose 변경은 VM 저장소의 `deploy` 브랜치에 반영한 뒤, Portainer에서 해당 스택을 git 재배포(Pull and redeploy)합니다. proxmox와 storage는 main 브랜치입니다.
3. 환경변수 값은 Portainer 스택 Env에서만 관리합니다. 각 스택 폴더의 `.env`는 git 밖의 비공개 도구가 Portainer에서 받아 둔 백업 사본입니다. 이 사본은 로컬 작업 복사본(git 무시 파일)에만 있고 서버에는 없습니다. 서버에서 쓰이는 값의 원본은 Portainer Env입니다.
4. 아래는 git 밖에서 직접 관리합니다.
   - Portainer 자체와 portainer-agent: 실행 중인 인스턴스는 VM의 `/opt/setup` 아래에 있고 수동으로 동기화합니다. 저장소의 compose는 참고용 사본입니다: [service-vm](https://github.com/saintkim12/onyu-home-service-vm/blob/deploy/portainer/docker-compose.yaml), [album-vm](https://github.com/saintkim12/onyu-home-album-vm/blob/deploy/portainer-agent/docker-compose.yaml), [dev-vm](https://github.com/saintkim12/onyu-home-dev-vm/blob/deploy/portainer-agent/docker-compose.yaml)
   - `/etc/local.d/rclone.start` (service-vm, album-vm)
   - crontab (storage 호스트)

## 백업과 복구

- 백업 구성과 실행 시각: [BACKUP.md](https://github.com/saintkim12/onyu-home-storage/blob/deploy/BACKUP.md)
- 복구 절차: [RESTORE.md](https://github.com/saintkim12/onyu-home-storage/blob/deploy/RESTORE.md)
- dev-vm은 백업 대상이 아닙니다.

## 문제가 생기면

1. 백업 실패: ntfy 알림을 받고 storage의 `~/.log/*-summary.log`를 봅니다.
2. 서비스 장애: Portainer에서 해당 스택의 상태와 컨테이너 로그를 봅니다.
3. VM별 세부 확인은 각 VM 저장소의 README를 봅니다.
