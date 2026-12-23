# 이랜드이츠 고객생소리 추적관리 (전 브랜드)

저장소 하나에 6개 브랜드 대시보드가 들어 있어요. 데이터는 `data.js` 한 파일에 전 브랜드가 함께 들어가요.

| 브랜드 | 주소 |
|---|---|
| 애슐리 | https://elandeatscx.github.io/VOC_Dashboard/ |
| 로운 | https://elandeatscx.github.io/VOC_Dashboard/loun/ |
| 자연별곡 | https://elandeatscx.github.io/VOC_Dashboard/jayeon/ |
| 피자몰 뷔페 | https://elandeatscx.github.io/VOC_Dashboard/pizzamall/ |
| 피자몰V2 | https://elandeatscx.github.io/VOC_Dashboard/pizzamallv2/ |
| 리미니 | https://elandeatscx.github.io/VOC_Dashboard/rimini/ |

## 처음 한 번: 파일 올리기

1. VOC_Dashboard 저장소에서 **Add file → Upload files**
2. 압축을 푼 폴더 안의 내용(`index.html`, `data.js`, `README.md`와 폴더 5개 `loun`, `jayeon`, `pizzamall`, `pizzamallv2`, `rimini`)을 통째로 끌어다 놓고 **Commit changes**
3. 1~2분 뒤 위 주소들이 열리는지 확인 (Ctrl+F5)

## 매주 업데이트 (한 번만 올리면 전 브랜드 반영)

1. 아무 브랜드 주소 끝에 `?edit`를 붙여 열어요. 예: https://elandeatscx.github.io/VOC_Dashboard/?edit
2. **엑셀 올리기** → 전 브랜드가 섞인 클레임 취합·리뷰 엑셀을 그대로 골라요. 매장코드(AL·RU·JB·PM·PT·RI)로 브랜드를 알아서 나눠요.
3. 미리보기에서 브랜드별 월·클레임·평점을 확인하고 **적용**
4. **data.js 복사** → 열린 GitHub 편집 화면에서 Ctrl+A → Ctrl+V → **Commit changes**
5. 1~2분 뒤 각 브랜드 주소에서 **Ctrl+F5**로 확인

## 꼭 알아두기

- **GitHub Pages 주소는 인터넷에 공개돼요.** 주소를 아는 사람은 회사 밖에서도 볼 수 있어요. 검색엔진에는 안 뜨게 해 두었어요.
- **클레임·리뷰 원본 엑셀은 저장소에 올리지 마세요.** 고객이 쓴 내용과 이메일이 들어 있어요. `data.js`에는 매장별 건수와 평점, 불만 건수만 들어가요.
- 공개 화면이라 점장 이름은 넣지 않았어요.
- `?edit` 화면은 누구나 열 수 있지만, 실제 사이트는 저장소에 올릴 권한이 있는 사람만 바꿀 수 있어요.
- 같은 주차나 같은 달을 다시 올리면 새 내용으로 덮어써요.
- 매장코드가 비었거나 '가맹'·'확인불가'인 행은 어느 브랜드에도 들어가지 않아요.
- 처음 보는 매장코드는 그 파일의 셀·매장명으로 자동 추가돼요.
