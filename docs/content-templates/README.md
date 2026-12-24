# 새 글 틀
프로젝트·스터디·세미나 글을 새로 쓸 때 복사하는 틀입니다. 사이트 빌드에는 쓰이지 않습니다(`src/content/` 밖이라 콘텐츠 컬렉션이 읽지 않습니다).

| 틀 | 복사할 곳 | 형식 |
|---|---|---|
| [project/index.md](project/index.md) | `src/content/projects/<이름>/index.md` | 폴더형(아이콘·스크린샷을 옆에 둠) |
| [study.md](study.md) | `src/content/study/<이름>.md` | 파일 하나. 사진이 필요하면 `study/<이름>/index.md` 폴더형 |
| [seminar/index.mdx](seminar/index.mdx) | `src/content/seminars/<이름>/index.mdx` | 폴더형 MDX(사진 컴포넌트를 씀) |

**`src/content/`는 비공개 콘텐츠 저장소 `my-homepage-content`의 서브모듈입니다**(2026-12-20부터). 그 안은 사이트 저장소와 다른 git 저장소라, 글은 **콘텐츠 저장소에 커밋**하고 사이트 저장소에는 **포인터(콘텐츠 커밋 SHA)를 올리는 커밋**을 합니다. 아래 "쓰는 순서"를 따릅니다.

글을 직접 쓰지 않고 **재료만 넘겨 대신 쓰게 할 때**는 아래 재료 양식을 채워서 줍니다.

| 재료 양식 | 사진 |
|---|---|
| [seminar-input.md](seminar-input.md) — 세미나·행사 | **2~3장, 많아야 4장**(표지 1 + 본문 1~2) |
| [study-input.md](study-input.md) — 스터디 글 | **없어도 됩니다.** 있으면 1~2장 |

둘 다 **다 채우지 않아도 됩니다.** 꼭 필요한 칸은 **"공개하면 안 되는 것"** 하나입니다 — 필기만 봐서는 공개해도 되는 내용인지 판단할 수 없기 때문입니다.

## 쓰는 순서
두 저장소 모두 Git Flow(`feature/<글>` → `develop` → `master`)를 따르고, 브랜치 이름을 같게 맞춥니다. 명령은 사이트 저장소 루트에서 실행합니다(`git -C src/content`는 콘텐츠 저장소에서 실행한다는 뜻).

1. **브랜치를 만듭니다.** 처음 받은 서브모듈은 브랜치가 아닌 커밋(detached HEAD)에 있으므로 먼저 `develop`으로 옮깁니다
   ```bash
   git -C src/content switch develop && git -C src/content pull
   git -C src/content switch -c feature/<글>
   git switch develop && git switch -c feature/<글>
   ```
2. 틀을 복사해 폴더(파일) 이름을 정합니다. 이 이름이 곧 주소입니다(예: `projects/pointer-quest` → `/projects/pointer-quest/`)
3. 대괄호 `[ ]` 칸을 채우고, 틀에 적힌 이미지 파일 이름을 실제 파일로 바꿔 글 폴더 안에 둡니다
4. 공개할 준비가 되면 `draft: true`를 `false`로 바꿉니다. `true`인 글은 목록·상세·검색·홈 최근 기록에서 모두 빠집니다
5. `npm run build`로 확인합니다. 필드가 빠지거나 형식이 틀리면 어떤 필드가 왜 틀렸는지 알려 주며 빌드가 실패합니다. 필드 정의는 [src/content.config.ts](../../src/content.config.ts)
6. **콘텐츠 저장소에 먼저 커밋하고, 같은 제목으로 포인터를 커밋합니다.** 빌드되는 가장 작은 단위로 나누고(예: 글 본문 → 사진 → 고친 문장), 콘텐츠 커밋 하나마다 포인터 커밋 하나를 만듭니다
   ```bash
   git -C src/content add <글 폴더> link-previews.json
   git -C src/content commit -m "content: <글 제목> 세미나 기록 추가"
   git add src/content          # 사이트 저장소의 git status에 " M src/content"로 보이던 것
   git commit -m "content: <글 제목> 세미나 기록 추가"
   ```
7. **병합은 콘텐츠 저장소부터** 합니다. 사이트 병합 커밋의 포인터는 콘텐츠 `develop`의 병합 커밋으로 맞춥니다
   ```bash
   git -C src/content switch develop
   git -C src/content merge --no-ff feature/<글>
   git -C src/content push origin develop feature/<글>
   git switch develop
   git merge --no-ff --no-commit feature/<글>
   git add src/content          # 서브모듈이 지금 콘텐츠 develop 병합 커밋에 있다
   git commit
   ```
8. **배포도 콘텐츠 저장소부터** 합니다. 콘텐츠 `develop` → `master`를 병합해 push한 뒤, 사이트 `develop` → `master` 병합 커밋의 포인터를 콘텐츠 `master` 병합 커밋으로 맞춰 push합니다(7번과 같은 방법). 포인터가 콘텐츠 `master`에 없으면 CI가 배포를 멈춥니다

### 주의
- **사이트 저장소에서 브랜치를 바꾸거나 `git pull`한 뒤에는 서브모듈이 따라오지 않습니다.** `git status`에 ` M src/content`가 남는데, 이때 `git add .`·`git commit -a`를 하면 포인터가 엉뚱한 커밋으로 바뀝니다. 글을 쓰는 중이 아니면 `git submodule update`로 서브모듈을 그 브랜치의 포인터에 맞춥니다(다시 detached HEAD가 되므로 글을 쓸 때는 1번부터)
- 커밋할 때는 `git add .` 대신 경로를 지정합니다. 저장소 루트의 재료 폴더 `seminar_*/`도 섞이지 않습니다
- 서브모듈 포인터가 무엇에서 무엇으로 바뀌는지는 `git diff --submodule`로 봅니다

## 본문에서 쓸 수 있는 것
- **코드 블록**: 울타리에 파일 이름을 붙이면 머리줄·줄 번호·복사 버튼이 생깁니다
  ````markdown
  ```swift title="Example.swift"
  ````
- **북마크 카드**: 주소만 한 문단으로 쓰면 빌드할 때 제목·설명·썸네일을 가져와 카드로 바꿉니다. `[글자](주소)`로 쓰면 평범한 링크로 남습니다. 가져온 정보는 `src/content/link-previews.json`(콘텐츠 저장소의 루트)에 저장되니 콘텐츠 저장소에서 글과 함께 커밋합니다
- **목차**(스터디): `##` 소제목이 목차가 됩니다
- **사진**(세미나): `<Photo>`(한 장) · `<PhotoPair>`(두 장 나란히) · `<PhotoSide>`(사진 옆 글). 쓰는 법은 [seminar/index.mdx](seminar/index.mdx)
- **프로젝트 본문**: `## 소개` / `## 기술적으로 고민한 점` / `## 배운 점`. `###`는 카드로 묶이고, 주요 기능(프런트매터 `features`)은 첫 섹션 뒤에 자동으로 들어갑니다. 주요 기능 `description`은 Markdown이 아니라 일반 텍스트로 나옵니다(백틱이 그대로 보임)

## 참고
- 실제로 쓴 예: 콘텐츠 저장소의 `projects/pointer-quest/`. 완성된 모습은 사이트의 [Pointer Quest](https://yuminc03.github.io/my-homepage/projects/pointer-quest/)
- 스터디·세미나에 글이 하나도 없는 동안은 빌드할 때 "컬렉션이 비었다"는 경고가 나옵니다. 빌드·배포에는 문제가 없고, 첫 글을 넣으면 사라집니다
- 콘텐츠 저장소 권한 없이 받은 사이트 저장소는 `src/content`가 비어 있어도 빌드됩니다(목록에 빈 안내 문구). 서브모듈을 쓰기로 한 이유와 단계는 [PLAN.md](../../PLAN.md)
