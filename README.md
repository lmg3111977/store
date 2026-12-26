# 테마 모음집

직접 만든 테마를 데스크탑과 Chrome 테마 한 쌍씩 소개하는 페이지입니다. 비공식 개인 프로젝트입니다.

페이지는 `index.html` 하나입니다. 설치 파일은 여기에 두지 않고, 각 작품의 다운로드 페이지나 Chrome 웹스토어로 연결합니다. 버전도 그쪽에서만 관리합니다.

## 작품 추가

1. `index.html`에서 `<section class="couple ...">` 하나를 복사해 이름, 설명, 링크를 바꿉니다. 왼쪽이 데스크탑, 오른쪽이 Chrome 테마입니다. `id`, `aria-labelledby`, 라디오 버튼의 `name`은 작품마다 다른 이름으로 바꿉니다. 라디오 버튼의 `data-*` 값(그림, 설명, 링크)도 모두 바꿉니다. 하나라도 남으면 앞 작품의 선택이 풀리거나 다른 작품으로 연결됩니다. 선택마다 받는 곳이 다르면 구름언덕을 복사하고 `data-href`와 `data-text`를 함께 적습니다. 받는 곳이 하나면 이륙하라 16기를 복사합니다.
2. 위쪽 메뉴에 링크를 더하고, `.takeoff`처럼 작품 색 네 가지를 정합니다.
3. 그림은 가로 1280px 정도의 webp로 `img`에 넣습니다. 화면에는 16:10으로 잘려 보입니다.
4. 제목 글꼴에는 지금 쓰는 글자만 들어 있습니다. 제목이 바뀌면 [Jua](https://github.com/google/fonts/tree/main/ofl/jua) 원본으로 다시 만듭니다. `--text`에는 `h1`, `h2`, `.site`의 글자를 모두 넣습니다.

```powershell
python -m fontTools.subset Jua-Regular.ttf --text="테마 모음집 ..." --flavor=woff --output-file=font/jua-title.woff
```

아직 배포하지 않은 제품은 버튼에 `soon`을 붙이고 소개 페이지로 연결합니다. 구름언덕 데스크탑이 공개되면 이 표시와 설명을 바꿉니다.

글꼴 Jua는 SIL Open Font License를 따릅니다(`font/OFL.txt`).
