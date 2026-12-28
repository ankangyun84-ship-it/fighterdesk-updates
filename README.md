# FighterDesk (파이터데스크) — 공식 업데이트 릴리즈 채널

**투안소프트 (TWOAN SOFT)** 의 주짓수 도장 관리 PC 프로그램 **FighterDesk(파이터데스크)** 공식 바이너리 배포 전용 저장소입니다.

> 이 저장소에는 **소스 코드가 포함되지 않습니다.**  
> 각 GitHub Release 에는 FighterDesk 클라이언트의 업데이트 확인에 쓰이는 배포 파일만 첨부됩니다.

## 업데이트 주소

```
https://github.com/ankangyun84-ship-it/fighterdesk-updates/releases/latest/download
```

- 버전 확인 매니페스트: `.../releases/latest/download/version.json`
- 설치 파일: `.../releases/latest/download/FighterDesk_Setup_v<버전>.exe`

앱은 `version.json` 의 `version` · `setup_file` · `setup_sha256` 을 확인합니다. HTTPS 주소만 허용하며, GitHub Releases 의 HTTPS 리다이렉트(`github.com` → `release-assets.githubusercontent.com`)를 따라 내려받습니다.

## 릴리즈 파일 구성

| 파일 | 설명 |
| --- | --- |
| `version.json` | 최신 버전 · 릴리즈 일시 · 변경 내역 · `setup_file` · `setup_sha256` 매니페스트 |
| `FighterDesk_Setup_v<버전>.exe` | Windows 설치 파일 (공식 RustDesk 1.5.5 동봉 포함 · 관리자 권한 불필요) |

## 고객 지원

- 제조사: 투안소프트 (TWOAN SOFT)
- 카카오톡 오픈채팅: https://open.kakao.com/o/sHGKAn3i
- 운영시간: 평일 10:00 ~ 16:00 (주말·공휴일 휴무)

## 라이선스

FighterDesk(파이터데스크)는 별도의 라이선스(`TWOAN-LIC-V2`)로 제공되는 소프트웨어입니다.  
이 저장소의 릴리즈 파일은 정품 라이선스를 보유한 고객의 설치·업데이트 용도로만 사용할 수 있습니다.

© TWOAN SOFT. All rights reserved.
