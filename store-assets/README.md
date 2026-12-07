# store-assets

스토어에 올리는 이미지입니다. 웹사이트는 이 파일들을 쓰지 않습니다.

## Google Play 개발자 페이지 헤더 (4096×2304)

| 파일 | 형식 | 용량 |
| --- | --- | --- |
| `developer-header-dark-4096x2304.jpg` | JPEG q95 | 0.59 MB |
| `developer-header-dark-4096x2304.png` | 24비트 PNG, 알파 없음 | 4.52 MB |
| `developer-header-light-4096x2304.jpg` | JPEG q95 | 0.61 MB |
| `developer-header-light-4096x2304.png` | 24비트 PNG, 알파 없음 | 4.16 MB |

**JPEG 쪽을 올리십시오.** 100% 배율에서 PNG와 구분되지 않는데 용량은 1/7입니다.

헤더는 화면에 따라 잘립니다. 로고를 1250px 폭으로 중앙에 두어 **4:1 까지 잘려도 전부 보입니다.**
가장자리의 리본과 신호 호는 잘려도 무방한 위치에 있습니다. Play 가 금지하는 기기 목업,
스토어 배지, 가격·순위 문구는 넣지 않았습니다.

> 4096×2304 라는 수치는 Play Console 화면 기준입니다. 고객센터 문서
> (9866151, 1078870, 13393723)에는 개발자 페이지 헤더 항목이 없고 피처 그래픽
> (1024×500) 규격만 있습니다. 포맷은 피처 그래픽 규칙(JPEG 또는 24비트 PNG, 알파 없음)에
> 맞췄습니다.

## `sonawave-logo-transparent-882x578.png`

`images/sonawave_logo.png` 의 흰 배경을 알파로 되돌리고 여백을 잘라낸 판본입니다.
원본은 흰 바탕 위에 올려진 이미지라 어두운 배경에 그대로 얹으면 흰 사각형이 보입니다.

`A = 1 - min(r,g,b)/255` 를 알파로 잡고 흰색을 unpremultiply 했습니다. 임계값으로 자르지
않으므로 안티앨리어싱 가장자리가 남고 글자 안쪽 구멍(o, a, e)도 함께 투명해집니다.
흰 배경에 다시 합성하면 원본과 최대 오차가 2/255 입니다.

> **밝은 배경용입니다.** 흰색을 기준으로 역산한 값이라 어두운 배경 위에서는 색이 흐려집니다.
> 다크 헤더가 워드마크를 `filter:brightness(0) invert(1)` 로 흰색 반전해 쓰는 이유입니다.

## 다시 만들기

`src/` 의 HTML 이 원본입니다. 헤드리스 Chrome 으로 정확한 크기로 렌더링합니다.

```bash
cd store-assets/src
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=1 \
  --virtual-time-budget=4000 --window-size=4096,2304 \
  --screenshot=out.png "file://$PWD/header-dark.html"
sips -s format jpeg -s formatOptions 95 out.png --out out.jpg
```

`pngtool.py` 는 투명 로고를 만들 때 쓴 PNG 인코더/디코더입니다 (의존성 없음).
