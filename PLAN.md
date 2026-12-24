# 블로그 콘텐츠 이전 계획
- 작성 2026-11-04 · 결정 확정 2026-11-05 · 실행 전 점검 반영 2026-11-06 · 상태: **완료(2026-12-25)** — 0·1단계(2026-11-06), 2단계(2026-12-20), 3·4·5단계(2026-12-22, 배포 `master` `bc2994c`), 6단계(2026-12-23 강제 push, 2026-12-25 GitHub Support 요청은 보내지 않기로 결정·백업 삭제), 7단계 문서(2026-12-25). 결과는 `PROGRESS.md` 5-27
- 실행 브랜치: `feature/private-content`(`feature/content-migration-plan`에서 분기, 2026-11-06)

## 1. 왜 옮기는가
- 걱정 세 가지: **빌드·배포 시간**, **저장소 용량(사진)**, **글·사진 원본을 사이트 밖에서 못 보게 하기**
- 사실 확인
  - 이 사이트는 SSG라 방문자가 받는 HTML은 빌드 때 완성된다. 글이 늘어도 페이지 하나의 로딩 속도는 거의 그대로다. 늘어나는 것은 빌드 시간·검색 색인·저장소 용량이다
  - 저장소가 공개라(5-20) github.com에서 `src/content/**`의 Markdown·MDX·사진을 누구나 열고 받을 수 있다. 세 번째 걱정의 원인은 Markdown 형식이 아니라 **원본이 공개 저장소에 있다는 것**이다
  - git 히스토리에도 남아 있다: `668a487`(워터마크 전 Let'Swift 사진), 지운 예시 글(`0a5a3de`·`c750368` 이전). 파일을 옮겨도 히스토리는 그대로 공개된다
- 현재 규모(2026-11-04): 글 5개(프로젝트 1·세미나 4·스터디 0), `src/content` 3.7MB, 검색 색인 35KB, 빌드 결과 7.7MB, 포크 0개

## 2. 목표와 한계
- 목표
  - Markdown·MDX·사진 원본은 **비공개 저장소**에만 둔다. 공개되는 것은 Pages가 내보내는 빌드 결과뿐이다
  - 공개 저장소(사이트 코드)에는 사진이 쌓이지 않는다
  - 글이 늘어도 CI 빌드 시간이 사진 수에 비례해 늘지 않게 한다
  - 주소(`https://yuminc03.github.io/my-homepage/`)·`base`·Astro 코드는 바꾸지 않는다
- 한계(막을 수 없는 것)
  - 사이트에 그려진 글·사진은 브라우저가 받는 순간 저장할 수 있다. 사이트 안에서는 **워터마크(2-9)** 가 유일한 수단이고, 이번 계획은 "사이트 밖 경로(github.com·히스토리)"를 닫는 것이다
  - `search-index.json`에는 본문 텍스트가 담긴다. 사이트 주소로만 받을 수 있고 사이트에 보이는 글과 같은 내용이라 목표에 어긋나지 않는다
  - Pages 사이트 자체에 로그인을 걸 수는 없다(접근 제어는 Enterprise Cloud 기능). 목표는 "사이트는 공개, 원본은 비공개"다

## 3. 후보 비교
| 안 | 원본 비공개 | 공개 저장소 용량 | 빌드 시간 | 비용 | 작업량 | 사이트 코드 공개 |
|---|---|---|---|---|---|---|
| **A. 공개 코드 + 비공개 콘텐츠 저장소(서브모듈)** | ✅ | ✅ 사진 0 | 캐시로 보완 | 무료 | 중 | ✅ 유지 |
| B. 저장소 전체 비공개 + GitHub Pro | ✅ | ✗ 그대로 | 변화 없음 | 유료(월 구독) | 최소 | ✗ |
| C. 비공개 소스 + 빌드 결과만 공개 저장소에 push | △ 결과물이 github.com에도 보임 | ✅ | 변화 없음 | 무료 | 중 | ✗ |
| D. Notion을 빌드 때 불러오기(Content Layer loader) | ✅ | ✅ | ✗ 늘어남(API·이미지 다운로드) | 무료 | 대 | ✅ |
| E. 사진만 외부 저장소(R2·Cloudinary) | ✗ 사진 주소 공개 | ✅ | ✅ 빨라짐 | 무료 한도 | 중 | ✅ |
| F. DB/API에서 실시간 로드(Supabase 등) | ✗ 키가 브라우저에 노출되거나 서버 필요 | ✅ | — | 유료 가능 | 대 | ✅ |
- D는 MDX 사진 컴포넌트(`Photo`·`PhotoPair`·`PhotoSide`)·세션 추출(`sessions.ts`)·워터마크 흐름을 Notion 블록 기준으로 다시 만들어야 하고, Notion 이미지 주소가 1시간이면 만료되어 빌드 때 모두 내려받아야 한다
- E·F는 "사진을 사이트 밖에서 못 보게"와 정면으로 충돌한다. F는 SSG·GitHub Pages 결정(5-11·5-20)도 뒤집는다

## 4. 추천: A. 공개 코드 저장소 + 비공개 콘텐츠 저장소
- 세 걱정을 **무료로** 모두 다루면서 README·배포 배지가 있는 사이트 코드는 계속 공개해 포트폴리오로 쓸 수 있다
- 콘텐츠 저장소를 **`src/content` 자리에 서브모듈로** 붙이므로 `content.config.ts`의 glob 경로·`content.ts` 헬퍼·페이지 코드는 그대로다. 사진도 글 폴더 옆에 그대로 두어 `image()` 검사·`astro:assets` 최적화가 유지된다
- 구조
  - `yuminc03/my-homepage`(공개): 코드·디자인·문서·`docs/content-templates/`(틀에는 개인 내용이 없다)
  - `yuminc03/my-homepage-content`(비공개, 2026-11-05 확정): `projects/`·`study/`·`seminars/`·`link-previews.json`
  - 공개 저장소에는 `src/content`가 **커밋 SHA 하나(gitlink)** 로만 보인다. 눌러도 비공개라 열리지 않는다
- 서브모듈을 고른 이유(대안: CI가 매번 콘텐츠 저장소의 최신 `main`을 받기)
  - 사이트 커밋 하나가 "어떤 글 상태로 빌드했는지"를 고정한다 → 같은 커밋은 언제 빌드해도 같은 사이트(재현성)
  - Git Flow와 맞는다: 글을 쓰면 `feature/*`에서 포인터를 올리고 `develop` → `master`로 배포한다(지금과 같은 흐름)
  - 로컬은 `git clone --recurse-submodules` 한 번이면 지금처럼 `npm run dev`가 된다
  - 대가: 글 하나에 커밋이 두 곳(콘텐츠 저장소 커밋 + 사이트 저장소 포인터 커밋). 포인터를 올리는 규칙은 9장
- CI 인증: 콘텐츠 저장소에 **읽기 전용 deploy key**를 등록하고 개인 키를 사이트 저장소 secret(`CONTENT_DEPLOY_KEY`)에 둔다
  - 저장소 하나에만, 읽기만 허용되고 만료가 없다(PAT는 사람 계정에 묶여 권한 범위를 실수로 넓히기 쉽고 만료가 있다)
  - `actions/checkout`의 `ssh-key`는 본 저장소 체크아웃에도 쓰여 다른 저장소의 deploy key로는 실패한다. 그래서 **본 저장소는 지금처럼 받고, 두 번째 `checkout` 단계**에서 `repository`·`ssh-key`·`path: src/content`·`ref: <서브모듈 SHA>`로 콘텐츠만 받는다(SHA는 `git ls-tree HEAD src/content`)
- 콘텐츠 권한이 없는 사람이 공개 저장소를 받아도 빌드는 된다(빈 컬렉션 경고만). 실행 단계에서 확인한다

## 5. 빌드·배포 시간
- 먼저 잰다: 로컬 `time npm run build`, CI는 `gh run list --workflow deploy.yml`의 실행 시간. 이 숫자를 기준선으로 PROGRESS에 남긴다
- 빌드 시간 대부분은 사진 최적화(sharp)다. Astro는 최적화한 이미지를 `node_modules/.astro/assets`에 캐시하지만 CI는 매번 새 러너라 캐시가 없다
  - `actions/cache`로 **`node_modules/.astro/assets`만** 저장·복원한다. 키는 `astro-assets-${{ hashFiles('package-lock.json') }}-${{ github.sha }}`, `restore-keys`는 앞부분까지 → 바뀐 사진만 다시 만든다
  - `node_modules/.astro/data-store.json`은 **캐시하지 않는다**. 지운 글의 이미지를 계속 찾아 `ImageNotFound`로 실패한 적이 있다(2026-09-23, CLAUDE.md)
- 이미 하고 있는 것은 유지한다: 넣기 전에 긴 변 1600px로 줄이기(2-8), 링크 카드 캐시 커밋(5-22 — 파일만 콘텐츠 저장소로 옮긴다)

## 6. 저장소 용량
- 공개 저장소: 사진이 더 쌓이지 않는다. 히스토리 정리(7장 6단계)로 지금까지의 사진도 빠진다
- 콘텐츠 저장소: 1600px 규칙이면 글 하나에 대략 0.5~1MB다. 글 100개여도 100MB 안팎으로 GitHub 권장 크기(1GB) 안이다
- Git LFS는 지금 쓰지 않는다. CI가 빌드할 때마다 LFS 대역폭 한도를 쓰고 설정이 하나 더 는다. 콘텐츠 저장소가 1GB에 가까워지면 다시 본다

## 7. 실행 단계(각 단계 = 빌드되는 최소 커밋 단위)
0. **기준 측정** — 빌드 시간·`src/content` 크기·색인 크기를 PROGRESS에 기록 — **완료(2026-11-06, `PROGRESS.md` 5-27)**
1. **콘텐츠 저장소 만들기(히스토리 보존)** — **완료(2026-11-06, 커밋 17개, `master` = `develop` = `b35b4d3`)**. 새 clone에서 콘텐츠의 커밋 기록만 뽑아 비공개 저장소 `my-homepage-content`로 push한다. 콘텐츠 저장소에도 `master`·`develop`을 만든다(9장)
   - `--subdirectory-filter src/content`만 쓰면 `src/data/link-previews.json`의 기록이 빠진다. 경로 두 개를 함께 골라 한 번에 옮긴다(2026-11-06 점검)
     ```sh
     git filter-repo \
       --path src/content/ --path src/data/link-previews.json \
       --path-rename src/content/: \
       --path-rename src/data/link-previews.json:link-previews.json
     ```
2. **사이트 저장소를 서브모듈로 전환**(`feature/private-content`) — **완료(2026-12-20, 포인터 `b35b4d3`, 전환 전후 `dist/` 파일 257개 해시 동일)**
   - `git rm -r src/content` → `git submodule add https://github.com/yuminc03/my-homepage-content.git src/content`
     - `git rm`은 무시된 파일(`.DS_Store`)을 남겨 폴더가 비지 않으므로 폴더째 지운 뒤 추가한다. `-b master`는 쓰지 않는다(`.gitmodules`에 `branch`가 들어가면 `submodule update --remote`가 포인터를 콘텐츠 `master` 최신으로 끌어올려 9장 규칙과 어긋난다)
   - 주소는 **HTTPS**다(2026-11-06 점검): 이 Mac의 SSH 키는 GitHub에 등록되어 있지 않고(`ssh -T git@github.com` → `Permission denied`), git은 `gh`의 HTTPS 인증을 쓴다. CI는 `.gitmodules` 주소가 아니라 deploy key로 따로 받으므로(3단계) 영향이 없다
   - `src/lib/linkPreview.ts`의 `CACHE_PATH`를 `src/content/link-previews.json`으로(컬렉션 glob은 `.md(x)`만 잡아 JSON과 겹치지 않는다). 공개 저장소의 `src/data/link-previews.json`은 지운다(콘텐츠 저장소 것과 같은 블롭)
   - `npm run build` 결과가 전환 전과 같은지(페이지 수·`search-index.json`) 비교
3. **CI** — deploy key 등록·secret 추가, `deploy.yml`에 두 번째 checkout과 `node_modules/.astro/assets` 캐시 — **완료(2026-12-22, 기능 브랜치에서 수동 실행 4회로 확인, 결과는 `PROGRESS.md` 5-27)**
   - deploy key·secret은 `gh`(`repo` 권한)로 등록했다: `ssh-keygen -t ed25519 -N ""` → `gh repo deploy-key add <공개 키> -R yuminc03/my-homepage-content`(기본이 읽기 전용) → `gh secret set CONTENT_DEPLOY_KEY -R yuminc03/my-homepage < <개인 키>` → 개인 키 삭제. 키를 바꿀 때도 같은 순서
   - **추가한 것**: `deploy` 작업에 `if: github.ref == 'refs/heads/master'`. 기능 브랜치에서 `gh workflow run deploy.yml --ref <브랜치>`로 돌리면 빌드까지만 하고 배포는 건너뛴다 → 병합 전에 CI를 실제 러너에서 시험할 수 있다(`github-pages` 환경도 `master`만 허용한다)
   - **포인터 검사 단계**: 콘텐츠를 받은 뒤 `git -C src/content merge-base --is-ancestor <포인터 SHA> origin/master`가 실패하면 배포를 멈춘다. 콘텐츠 저장소 `master`에 병합되지 않은 글이 사이트에 나가는 것을 막는다
     - 멈추는 것은 `master`에서만이고 다른 브랜치에서는 경고만 남긴다(9장대로 기능 브랜치의 포인터는 콘텐츠 `feature` 커밋을 가리킬 수 있다). 검사에 `origin/master`가 필요해 콘텐츠는 `fetch-depth: 0`으로 받는다
4. **권한 없는 clone 확인** — 서브모듈 없이 받은 상태에서 `npm run build`가 실패하지 않는지. 실패하면 빈 컬렉션 처리를 넣는다 — **완료(2026-12-22): 빌드 성공(4페이지, 빈 목록 안내 문구), 코드 변경 필요 없음.** 결과는 `PROGRESS.md` 5-27
5. **배포** — `develop` → `master`, 실제 주소에서 목록·상세·사진·검색·북마크 카드 확인. github.com에서 `src/content`가 열리지 않는지 확인 — **완료(2026-12-22): `develop` 병합 `d72a575` → `master` 병합 `bc2994c`, run 51084440652 성공. 실제 사이트 파일 257개가 sha256까지 기준과 같다.** 결과는 `PROGRESS.md` 5-27
   - 서브모듈이 있는 브랜치에서 `src/content`가 일반 폴더인 브랜치(전환 전 `develop`·`master`·옛 커밋)로 `git checkout`하면 서브모듈 파일을 덮어쓴다며 멈춘다 → 병합은 `git worktree add <scratch> develop`으로 따로 만든 작업 폴더에서 했다. **6단계 복사본 작업도 옛 커밋을 다룰 때 이 점을 염두에 둔다**
6. **공개 히스토리에서 콘텐츠 지우기**(2026-11-05 하기로 결정) — **2026-12-23 강제 push 완료**(새 `master` `bc2994c` · `develop` `fd683d0`, 정리 전 해시는 문서에 적지 않는다). 복사본 검증·실제 사이트 257개 동일·로컬 정리까지 끝났다. **2026-12-25 사용자 결정으로 Support 요청은 보내지 않고 6단계를 끝냈다** — 목표가 "앞으로 콘텐츠를 함부로 복사할 수 없게"이고 이것은 2단계로 이루어졌으므로, 정리 전 옛 커밋이 해시 주소(Activity 링크)로 계속 열리는 것은 받아들였다. 백업도 지웠다. 결과·근거는 `PROGRESS.md` 5-27
   - 실행에서 달라진 점: ① 이 filter-repo 버전은 First Changed Commit을 화면이 아니라 `.git/filter-repo/first-changed-commits` 파일로 남겼다(값은 첫 커밋 — 서명 때문) ② 빈 커밋 메시지 둘째 줄을 "모두 블로그 콘텐츠(src/content, src/data/link-previews.json)라"로 고쳤다(link-previews.json을 함께 바꾼 커밋이 있다) ③ 커밋 메시지 속 이 저장소의 옛 해시는 filter-repo가 새 해시로 바꿔 준다(콘텐츠 저장소 SHA·Actions 번호 등은 그대로 — `suboptimal-issues`) ④ 미공개 수치·문장이 콘텐츠 폴더 밖(문서·메시지)에도 없는지 미리 찾아봤다(0건)
   - 보관: 백업 미러 `~/my-homepage-backup-2026-12-23.git`, 실행 로그·`commit-map`·`first-changed-commits`·콜백 `~/my-homepage-backup-2026-12-23-filter-repo/`(둘 다 iCloud 밖) — Support를 보내지 않기로 해 **2026-12-25 둘 다 지웠다**(사용자 선택)
   - 지우는 이유: 공개 히스토리에 **발표자 미공개 분석 수치**(`668a487`에 있었고 `45a07d3`에서 본문에서만 뺐다), 워터마크 전 Let'Swift 사진(`668a487`), 지운 예시 글이 남아 있다
   - 실행 전에 백업: `git clone --mirror`로 로컬 백업을 만든다. 결과가 이상하면 이것을 다시 강제 push해 되돌린다
     - 백업은 **iCloud 동기화 밖**(`~/Documents` 아래가 아닌 곳, 예: `~/my-homepage-backup-<날짜>.git`)에 둔다. scratchpad는 재부팅·정리 때 사라지고, `~/Documents`는 ` 2` 사본이 생긴다. Support 처리가 끝나고 문제가 없음을 확인하면 지운다(옛 원본이 들어 있다)
   - **실행 전 점검(2026-12-22 확인)**: 원격 참조는 `refs/heads/master`·`develop`뿐이고 **PR 0개**(`refs/pull/*`가 있으면 사용자가 지울 수 없어 옛 커밋이 붙잡힌다), 포크 0개, 브랜치 보호·룰셋 없음(강제 push가 막히지 않는다). 실행하는 날 다시 본다: `git ls-remote origin` · `gh pr list --state all` · `gh api repos/yuminc03/my-homepage/branches/master/protection`
   - 명령: `git filter-repo --prune-empty never --prune-degenerate never --commit-callback <아래 두 규칙>`
   - **서브모듈 포인터는 남긴다**(2026-11-06 점검에서 찾은 문제): `--invert-paths --path src/content`를 쓰면 2단계 뒤 커밋의 **포인터(gitlink, 모드 `160000`)도 같은 경로라 함께 지워진다.** 그러면 정리된 `master`에는 콘텐츠도 포인터도 없고, `master` 강제 push가 배포를 돌려 **빈 사이트가 배포된다.** 그래서 경로 필터 대신 `commit-callback`에서 직접 고른다
     ```python
     # src/content 아래 변경과 link-previews.json 변경을 지우되, gitlink(모드 160000)는 남긴다
     def is_content(c):
         return c.filename == b'src/content' or c.filename.startswith(b'src/content/') \
             or c.filename == b'src/data/link-previews.json'
     commit.file_changes = [c for c in commit.file_changes
                            if not is_content(c) or c.mode == b'160000']
     ```
     - `.gitmodules`는 지우지 않는다(서브모듈 주소만 있고 콘텐츠는 없다)
   - **잔디(기여 그래프)를 지킨다**: 잔디는 해시가 아니라 작성자 이메일·작성 날짜로 세고, filter-repo는 둘을 그대로 둔다. 다만 기본값은 콘텐츠만 바꾼 커밋을 빈 커밋으로 지워 버리므로(`master`에 10개, 2026-09-22~24), `--prune-empty never`·`--prune-degenerate never`로 **빈 커밋을 남긴다**
   - **빈 커밋의 메시지를 고친다**(사용자 요청): 바뀐 파일이 없어진 커밋만 골라(`commit-callback`에서 `file_changes`가 비고 부모가 하나 이하인 커밋) 메시지를 아래 형식으로 바꾼다. 원래 메시지는 맨 아래에 그대로 두어 `Co-Authored-By` 트레일러가 마지막 문단에 남게 한다. 옛 해시는 적지 않는다(옛 커밋을 찾아가는 단서가 되므로)
     ```text
     chore: 콘텐츠를 비공개 저장소로 옮겨 비운 커밋 (원래: <원래 제목에서 타입을 뺀 부분>)

     이 커밋이 바꾼 파일은 모두 src/content 아래에 있어, 2026-11-xx 히스토리 정리 때
     비공개 저장소 my-homepage-content로 옮기고 공개 저장소에서는 지웠다.
     기여 기록과 날짜를 지키려고 빈 커밋으로 남긴다. 내용은 my-homepage-content의
     같은 제목 커밋에 있다.

     원래 메시지:
     <원래 메시지 전체>
     ```
   - **먼저 복사본에서 돌려 본다**(스크래치 폴더의 clone). 아래 셋이 모두 맞을 때만 실제 저장소에 적용한다
     - 날짜별 커밋 수가 전후로 같다: `git log --format=%ad --date=short master | sort | uniq -c`
     - 메시지가 바뀐 커밋이 정확히 빈 커밋 수와 같다: `git log --format=%s master | grep -c '^chore: 콘텐츠를 비공개 저장소로 옮겨 비운 커밋'`(지금 기준 `master` 10개)
     - 어떤 커밋에도 콘텐츠 파일이 없다: `git rev-list --all --objects | grep ' src/content/'`와 `git log --all --format=%h -- src/data/link-previews.json`이 빈 출력(`src/content` 자체는 포인터 커밋에 나오므로 `git log -- src/content`로는 보지 않는다)
     - **포인터가 살아 있다**: `git ls-tree master src/content`가 `160000 commit <SHA>` 한 줄이고, 정리 전과 SHA가 같다. 복사본에서 `npm run build`가 정리 전과 같은 페이지 수로 끝난다
     - 빈 커밋 판정은 위 규칙으로 `file_changes`를 거른 **뒤** 같은 callback 안에서 한다(거른 결과가 비고 부모가 하나 이하). 메시지 정리를 따로 돌릴 필요가 없다
   - **실제로 push할 clone에서 돌린 `git filter-repo`의 화면 출력을 파일로 남긴다**(`… 2>&1 | tee filter-repo.log`). Support 요청에 출력의 `NOTE: First Changed Commit(s)` 줄이 필요하다. 그 바로 뒤에 `NOTE: There were LFS Objects Orphaned` 줄이 나오면 그것도 함께 낸다(이 저장소는 LFS를 쓰지 않아 나오지 않을 것이다). `.git/filter-repo/`(`commit-map`·`ref-map`·`changed-refs`)도 함께 보관한다
   - 되돌리기 어려운 작업이라, 결정은 받았어도 **강제 push 직전에 복사본 검증 결과를 보여 주고 한 번 더 확인받는다**
   - 그 뒤 `master`·`develop`을 강제 push한다. 잔디 반영은 최대 하루쯤 걸릴 수 있다
   - **해시는 모든 커밋이 바뀐다**(2026-12-22 확인 — 처음 예상한 "209개 중 152개"가 아니다). 저장소를 만들 때 GitHub가 만든 첫 커밋 `Initial commit`(정리 전 `d9363c7`, 지금 `28dc2bc`)만 GitHub 서명이 있는데, filter-repo는 바꿀 것이 없는 커밋도 서명을 지워 다시 쓴다(복사본에서 아무것도 하지 않는 `--commit-callback 'pass'`로 돌려도 정리 전 `d9363c7` → `28dc2bc`, 서명 0개). 첫 커밋 해시가 바뀌면 그 뒤 모든 커밋의 해시가 연쇄로 바뀐다(11장). 잃는 것은 첫 커밋의 Verified 표시뿐이고, 작성자·날짜·내용·잔디는 그대로다
     - PROGRESS·CLAUDE.md·PLAN의 해시 표기는 `.git/filter-repo/commit-map`의 대응표로 스크립트를 돌려 한 번에 바꾼다(전부 바뀌므로 대응표에 없는 해시가 남으면 오타다)
   - **강제 push로 사라지지 않는 것**(2026-12-22 확인)
     - **저장소 Activity(push 기록)**: 2026-09-10부터 push·브랜치 생성/삭제 57건이 있고 각 기록에 옛 커밋 해시가 적혀 있다. 사용자가 지울 수 없고, 강제 push는 기록이 하나 더 생길 뿐이다. 옛 해시를 누르면 옛 커밋으로 갈 수 있으므로 **Support 처리 전까지는 옛 내용으로 가는 길**이 된다(GitHub 문서는 Activity를 언급하지 않는다 → 처리 뒤 직접 확인한다)
     - **옛 커밋 자체**: GitHub 문서 "Removing sensitive data from a repository" — 강제 push 뒤에도 해시를 아는 사람은 GitHub의 캐시된 화면으로 옛 커밋을 볼 수 있다. 지우는 것은 **GitHub Support 요청**뿐이다
     - Actions 실행 기록(옛 해시·커밋 제목만, 원본 없음)과 Pages 배포 기록은 남는다. 그대로 둔다(지우려면 `gh run delete`). 빌드 결과물(아티팩트)은 공개 사이트와 같은 내용이고 짧게 보관된 뒤 만료된다
   - **GitHub Support 요청**(강제 push 직후 — **2026-12-25 보내지 않기로 결정**, 나중에 보내려면 `PROGRESS.md` 5-27의 초안을 쓴다): https://support.github.com 에서 민감 정보 삭제(cached views·dereferenced commits)를 요청한다. 문서가 요구하는 정보
     - 저장소: `yuminc03/my-homepage`
     - 영향받는 PR 수: `grep -c '^refs/pull/.*/head$' .git/filter-repo/changed-refs`(지금 0)
     - filter-repo 출력의 First Changed Commit(s)(위에서 남긴 로그)
     - 지우는 이유와 데이터의 **종류만**: 공개하지 않기로 한 발표 분석 수치와 워터마크 전 사진 등 블로그 원본. **수치·문장 같은 실제 값과 커밋 내용은 적지 않는다**(문서 지시)
   - **강제 push 뒤 이 Mac의 작업 저장소를 맞춘다**: 옛 히스토리가 남은 저장소에서 `git pull`(병합) 뒤 push하면 옛 커밋이 다시 올라간다(문서 경고) → 병합하지 않고 `git fetch origin` → `git checkout develop` → `git reset --hard origin/develop` → `git branch -f master origin/master`. 옛 브랜치가 생기면 병합이 아니라 rebase한다. 로컬 `master`가 `248c983`에 머물러 있으니 특히 그대로 push하지 않는다
   - **Support 처리 뒤 확인**(비로그인, 요청을 보낼 경우): 정리 전 옛 커밋의 raw 주소(예: 정리 전 마지막 배포 커밋의 세미나 글)와 Activity 기록의 옛 해시 링크가 404인지, 정리 전 첫 세미나 기록 커밋 화면이 열리지 않는지. **옛 해시는 문서에 적지 않는다** — 대응표 `commit-map`은 2026-12-25 지웠으므로 옛 해시는 저장소 Activity 화면에서 찾는다
   - **gc 뒤 `ORIG_HEAD`를 지운다**(2026-12-25 겪음): `reset --hard`가 남긴 `.git/ORIG_HEAD`와 iCloud 사본 `.git/refs/heads/develop 2`가 gc로 지운 옛 커밋을 가리켜 Git GUI Fork가 열리지 않았다. gc는 `ORIG_HEAD`를 살려 둘 참조로 보지 않는다. Git 도구가 옛 해시를 못 찾는다고 하면 `git fsck`로 깨진 ref를 찾는다
7. **문서** — CLAUDE.md(콘텐츠 경로·clone 방법·글 쓰는 흐름), `docs/content-templates/README.md`(새 글은 서브모듈 안에), PROGRESS 5장에 결정 기록 — **완료(2026-12-25, `feature/content-workflow-docs`)**
   - 계획보다 넓혔다: 공개 `README.md`(시작하기·글 쓰기·배포·구조)와 `docs/tech-stack.md`의 콘텐츠 줄도 서브모듈 기준으로 고쳤다. `README.md`의 받는 명령은 기본 clone으로 두고 권한이 있을 때만 `git submodule update --init`을 안내한다 — `--recurse-submodules`를 앞세우면 권한 없는 방문자에게 HTTPS 비밀번호 창이 뜬다
   - `docs/content-templates/README.md`의 Pointer Quest 예시 링크는 서브모듈 안을 가리켜 github.com에서 열리지 않으므로 실제 사이트 주소로 바꿨다
   - **9장 흐름을 문서에 적기 전에 scratchpad의 가짜 저장소 두 개(콘텐츠·사이트, 각자 `master`·`develop`)로 끝까지 돌려 확인했다**(아래 9장 "확인한 것")

## 8. 확정한 결정(2026-11-05)
- 콘텐츠 저장소 이름: **`my-homepage-content`**
- 공개 히스토리 정리(7장 6단계): **한다.** 빈 커밋은 남기고(잔디 유지) 메시지에 콘텐츠를 옮겼다는 설명을 붙인다
- (2026-12-25 추가) GitHub Support 삭제 요청: **보내지 않는다.** 앞으로의 콘텐츠를 비공개로 두는 것이 목표이고, 정리 전 옛 커밋이 해시 주소로 열리는 것은 받아들인다. 저장소 삭제 후 재생성도 하지 않는다
- 서브모듈 포인터를 올리는 시점: **최소 커밋 단위로, Git Flow를 지켜서**(자세한 규칙은 9장). 9장의 해석(콘텐츠 저장소도 `feature → develop → master`, 콘텐츠 커밋 하나마다 사이트 포인터 커밋 하나)이 맞다고 **2026-11-06 확인받았다**

## 9. 글 쓰는 흐름(전환 뒤)
- 콘텐츠 저장소도 같은 Git Flow를 따른다: `feature/<글>` → `develop` → `master`
- 글 하나를 쓸 때
  - 콘텐츠 저장소 `feature/<글>`에서 빌드되는 최소 단위로 커밋한다(예: 글 본문 → 사진 → 고친 문장)
  - 콘텐츠 커밋 하나마다 사이트 저장소의 같은 이름 `feature/<글>`에서 `git add src/content`로 포인터 커밋을 하나 만든다. 커밋 직전에 `npm run build`
  - 포인터 커밋 메시지는 콘텐츠 커밋 제목을 그대로 따라 쓴다(예: `content: <글 제목> 세미나 기록 추가`)
- 병합할 때
  - 콘텐츠 저장소를 먼저 `develop`에 병합하고, 사이트 저장소의 병합 커밋에서 포인터를 콘텐츠 `develop`의 병합 커밋으로 맞춘다
  - 배포할 때도 콘텐츠 `develop` → `master`를 먼저 하고, 사이트 `develop` → `master` 병합 커밋에서 포인터를 콘텐츠 `master`로 맞춘다
  - CI의 포인터 검사(7장 3단계)가 콘텐츠 `master`에 없는 포인터의 배포를 막는다
- 재료 폴더 `seminar_*/`는 지금처럼 저장소 루트에 두고 커밋하지 않는다(2-8)
- 명령으로 옮긴 것은 `docs/content-templates/README.md` "쓰는 순서"가 기준이다
- **확인한 것**(2026-12-25, 가짜 저장소로 처음부터 배포까지)
  - `clone --recurse-submodules` 직후 서브모듈은 detached HEAD다 → 글을 쓰기 전에 `git -C src/content switch develop`
  - 콘텐츠를 커밋하면 사이트 `git status`에 ` M src/content` → `git add src/content`로 포인터 커밋
  - 사이트 `git merge --no-ff --no-commit feature/<글>`은 포인터가 한쪽에서만 바뀌어 충돌 없이 기능 브랜치의 포인터를 가져온다. 그 상태에서 서브모듈을 콘텐츠 `develop` 병합 커밋에 둔 채 `git add src/content` → 병합 커밋의 포인터가 콘텐츠 병합 커밋과 같다. `master` 배포도 같은 방법이고 CI 포인터 검사(`merge-base --is-ancestor … origin/master`)를 통과한다
  - **함정**: 사이트 브랜치를 바꾸거나 다른 clone에서 `git pull`해도 서브모듈은 따라오지 않아 ` M src/content`가 남는다. 이때 `git add .`·`commit -a`를 하면 포인터가 서브모듈이 머문 커밋으로 되돌아간다. `git submodule update`로 맞추면 깨끗해진다(다시 detached HEAD)

## 10. 택하지 않은 안과 다시 볼 조건
- B. GitHub Pro: 사이트 코드도 공개할 필요가 없어지면 가장 간단하다(저장소만 비공개로 바꾸면 끝)
- D. Notion loader: 글 쓰는 번거로움이 가장 큰 문제가 되면 다시 본다. 그때도 사진은 빌드 때 내려받아 워터마크를 굽는 단계가 필요하다
- 방문자 속도 대책(지금은 걱정 아님): 목록 한 화면이 글 30개를 넘으면 페이지 나눔, `search-index.json`이 300KB를 넘으면 본문을 앞부분만 담기(5-18의 약점 항목)

## 11. 알아 둘 원리
- 서브모듈은 파일을 담지 않고 **다른 저장소의 커밋 SHA 하나(gitlink, 모드 160000)** 만 트리에 기록한다. 그래서 공개 저장소에 콘텐츠 내용이 한 글자도 들어가지 않는다
- 히스토리를 지우면 해시가 모두 바뀌는 이유: 커밋 해시는 트리·부모 커밋 해시를 포함해 계산되는 Merkle 구조라, 과거 트리 하나가 바뀌면 그 뒤 모든 커밋의 해시가 연쇄로 바뀐다
- deploy key vs PAT: 최소 권한 원칙 — 필요한 저장소 하나에 읽기만 주는 자격 증명이 새어도 피해가 가장 작다
- 강제 push가 지우지 못하는 이유: push는 브랜치라는 **이름표(참조)를 다른 커밋으로 옮길 뿐**이고, 원래 커밋 객체는 서버에 그대로 남는다. 어느 참조에서도 닿지 않는 객체는 서버가 나중에 청소(GC)할 때 사라지는데, GitHub는 그 시점을 사용자가 정할 수 없어 Support 요청이 필요하다. push 기록(Activity)은 객체가 아니라 "언제 어떤 참조가 무엇에서 무엇으로 바뀌었나"의 기록이라 히스토리를 다시 써도 남는다
- 잔디가 해시와 무관한 이유: 기여 그래프는 기본 브랜치에 있는 커밋을 **작성자 이메일과 작성 날짜**로 센다. 해시는 커밋을 가리키는 이름일 뿐이라, 이름이 바뀌어도 커밋 수와 날짜가 같으면 그래프는 같다
