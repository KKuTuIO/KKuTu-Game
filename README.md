<p align="center">
  <a href="https://kkutu.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://cdn.kkutu.io/img/bi/bi_vertical_white.png">
      <img src="https://cdn.kkutu.io/img/bi/bi_vertical_main.png" alt="끄투리오" width="360">
    </picture>
  </a>
</p>

# KKuTuIO-Game

글자로 놀자, [끄투리오](https://kkutu.io)!

## 소개

끄투리오의 게임 서버 소스 코드 저장소입니다. [JJoriping](https://github.com/JJoriping)의 [KKuTu](https://github.com/JJoriping/KKuTu)를 기반으로 제작되었으며, 함께 연동하여 사용하는 [웹 서버](https://github.com/KKuTuIO/KKuTu-Web)는 비공개 저장소입니다.

끄투리오 실제 서비스 운영을 위한 비공개 저장소입니다. 비인가 프로그램 방지 시스템이 포함되어 있습니다.

**끄투**는 어휘력을 겨루는 단어 게임 모음입니다. 로봇과 혼자 플레이할 수도 있고, 서버에 접속한 다른 이용자들과 함께 즐길 수도 있습니다.

### 구성

| 항목        | 내용                                 |
| ----------- | ------------------------------------ |
| 언어        | TypeScript (Node.js)                 |
| 패키지 관리 | pnpm                                 |
| 데이터      | PostgreSQL, Redis                    |
| 구조        | 로비 서버 + 룸 워커 서버 (`server/`) |

## 시작하기

### 준비물

- Node.js, pnpm (테스트는 Node.js 24)
- PostgreSQL, Redis (랭킹 및 일부 세션 관리에 필요합니다)
- 웹 서버

### 설치

```sh
pnpm install
pnpm --dir server exec tsc     # TypeScript 컴파일
cd server && node game/cluster.js 0 1
```

- `server/config`의 `*.inc.json` 파일들은 설정 템플릿입니다. 파일명에서 `.inc`를 뺀 이름으로 복사해 필요한 값을 채워 넣으면 되며, 복사본은 git 추적 대상에서 제외(무시)됩니다.
- 데이터베이스 마이그레이션 파일은 `server/migrations` 디렉터리에 위치해 있습니다.
- 컴파일된 `.js` 파일은 git에서 무시되므로, `.ts` 코드를 수정한 뒤에는 반드시 `tsc`를 다시 실행해야 합니다.

### 브랜치와 배포

- 모든 채널은 `production` 브랜치 기반으로 동작합니다. 변경 사항을 되돌릴 때는 `production` 브랜치에 revert 커밋을 올려 반영합니다.
- 배포는 백오피스에서 소스 업데이트(`git pull --ff-only`, `tsc`)를 진행한 뒤 서비스를 재시작하는 방식으로 이루어집니다. 서버에서 직접 `pnpm install`을 실행하지 않습니다.
- `public` 브랜치는 공개 저장소(KKuTu-Game) 동기화 용도로만 사용합니다.

> [!CAUTION]
> `production`을 `public`에 병합하지 마세요. 비공개 코드가 공개 저장소로 나갑니다.

## 라이선스

- [JJoriping/KKuTu](https://github.com/JJoriping/KKuTu)에 포함되지 않은 모든 소스 코드는 [GNU 아페로 일반 공중 사용 라이선스](LICENSE)를 따릅니다.
- [JJoriping/KKuTu](https://github.com/JJoriping/KKuTu)에 포함된 소스 코드는 [GNU 일반 공중 사용 라이선스](https://github.com/JJoriping/KKuTu/blob/master/LICENSE)를 따릅니다.
- 본 저장소에는 [WordNet](https://wordnet.princeton.edu/) 자료가 포함되어 있습니다. 서버를 운영할 때는 사용자에게 WordNet 라이선스를 명시해야 합니다.

### 저작자 표시

[GNU 아페로 일반 공중 사용 라이선스](LICENSE)로 배포되는 코드의 일부 또는 전체를 사용하는 경우, 해당 애플리케이션 하단에 아래 문구를 반드시 명시해야 합니다.

```
글자로 놀자! 끄투 온라인. <프로젝트 이름>(은)는 JJoriping의 KKuTu를 기반으로 제작되었으며,
끄투리오(KKuTuIO)의 KKuTu-Game 프로젝트를 기반으로 하고 있습니다.
```

원문의 의미를 훼손하지 않는 선에서 문구를 다듬어 사용하는 것은 허용됩니다. 여러 메뉴나 페이지로 이루어진 서비스라면 모든 메뉴와 페이지에 표시해야 하며, 별도의 저작권 고지 페이지를 마련한 뒤 해당 페이지로 연결되는 링크를 제공하는 방식으로 대체할 수 있습니다.

## 감사의 말

- [JJoriping](http://blog.jjo.kr/): 끄투 원작자
- [샌드박스 :: SDBX](http://cafe.naver.com/sdbx), [SWMaestro](http://www.swmaestro.kr)
- [KKuTu Wiki](https://github.com/JJoriping/KKuTu/wiki)
- 이 저장소에 관심을 가져 주신 모든 분
