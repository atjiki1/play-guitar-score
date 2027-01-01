# play-guitar-score

악보 사진, MusicXML, 타브를 읽어 연주하는 웹 기타입니다. 설치할 것 없이 브라우저에서 돌아갑니다.

*A web guitar that plays your sheet music. The interface is in Korean.*

## 할 수 있는 것

- **코드로 치기**: 지판을 눌러 코드를 잡고 줄을 쓸어 칩니다. 코드 버튼, 리듬 반복, 카포, 메트로놈이 있습니다.
- **악보로 치기**: MusicXML(`.musicxml`, `.mxl`), 여섯 줄 타브, 글로 쓴 악보를 오선보와 타브로 그리고 연주합니다.
- **주법**: 해머링, 풀링, 슬라이드, 벤딩, 비브라토, 뮤트
- **소리**: 통기타, 클래식, 일렉 기타의 실제 녹음
- **사진·PDF 악보 읽기**: Claude가 악보를 읽어 글 악보로 옮깁니다. claude.ai 아티팩트로 열었을 때만 작동하고, 다른 곳에서는 버튼이 숨겨집니다.

## 실행

```
git clone https://github.com/atjiki1/play-guitar-score.git
cd play-guitar-score
python3 -m http.server 8000
```

브라우저에서 <http://localhost:8000> 을 엽니다. `index.html`을 바로 더블클릭하면 녹음 파일을 불러오지 못해 합성음으로 소리가 납니다.

## 글 악보 쓰는 법

```
제목: 반짝반짝 작은 별
박자: 4/4
빠르기: 100
[C]C4 C4 G4 G4 | [F]A4 A4 [C]G4:2 |
```

| 쓰는 법 | 뜻 |
|---|---|
| `C4`, `F#4:.5`, `E4:1/3` | 음과 길이(박). 길이를 안 쓰면 1박 |
| `7@3` | 3번 줄 7프렛 |
| `C4+E4+G4`, `r:1`, `_:2` | 화음, 쉼표, 앞 음 이어 끌기 |
| `[Am7]` | 코드 |
| `h7@3`, `p5@3`, `s9@3` | 해머링, 풀링, 슬라이드 |
| `7@3b2`, `7@3b2r`, `7@3v`, `x@5` | 벤딩(반음 수), 벤딩 후 되돌리기, 비브라토, 뮤트 |

## 아직 안 되는 것

- MusicXML의 도돌이표는 펼치지 않고 한 번만 연주합니다.
- 사진 인식은 틀릴 수 있으니 원본과 비교해 주세요.

## 라이선스

- 코드: [MIT](LICENSE)
- `snd/`의 기타 녹음: [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments)의 샘플을 [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)에 따라 사용합니다. 길이, 음량, 압축 형식을 손질했습니다. MIT가 적용되지 않습니다.
