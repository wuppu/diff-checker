# diff-checker

[English](#english) | [한국어](#한국어)

## English

A side-by-side text diff viewer in a single HTML file. No install, no server, no external libraries. It works offline.

### Usage

1. Open `index.html` in a browser.
2. Paste text into **Original** and **Modified**, or drop a file onto each box (or use **Open file**).
3. Click **Compare** or press `Ctrl` + `Enter`.

### Features

- Line-by-line comparison with changed words highlighted
- Change map beside the results: click to jump to a change
- **Changes only**: hide unchanged lines, keeping 3 lines around each change
- **Ignore whitespace**: treat lines that differ only in spaces/tabs as equal
- **Download Excel**: `.xlsx` with summary counts and colored lines; follows "Changes only"
- Handles large files: when there are too many differences, some sections are shown as whole blocks
- Reads UTF-8 and EUC-KR files
- System / Light / Dark theme; works on phones

### License

[MIT](LICENSE)

## 한국어

HTML 파일 하나로 된 텍스트 비교 도구다. 설치나 서버, 외부 라이브러리 없이 오프라인에서도 동작한다.

### 사용법

1. 브라우저로 `index.html` 을 연다.
2. **Original** 과 **Modified** 칸에 글을 붙여 넣거나, 각 칸에 파일을 끌어다 놓는다(**Open file** 버튼도 가능).
3. **Compare** 를 누르거나 `Ctrl` + `Enter` 를 누른다.

### 기능

- 줄 단위 비교, 줄 안에서 바뀐 단어 강조
- 결과 오른쪽 변경 지도: 누르면 해당 변경 위치로 이동
- **Changes only**: 바뀐 줄과 앞뒤 3줄만 보이고 나머지는 접음
- **Ignore whitespace**: 공백·탭만 다른 줄은 같은 줄로 봄
- **Download Excel**: 수정·삭제·추가 줄 수 요약과 색 표시가 들어간 `.xlsx` 저장, "Changes only" 상태를 따름
- 큰 파일 대응: 다른 곳이 너무 많으면 일부 구간을 통째로 표시
- UTF-8, EUC-KR 파일 읽기
- 시스템 / 라이트 / 다크 화면 모드, 휴대폰 화면 지원

### 라이선스

[MIT](LICENSE)
