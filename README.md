# 한자 노트

JLPT N5부터 N1까지 일본어 한자를 Apple Pencil로 직접 쓰며 익히는 iPad용 웹앱이에요. 빌드 없이 파일 그대로 동작해요.

## 화면

- **읽고 쓰기**: 짧은 글을 읽고 줄 아래에 읽는 법을 써요.
- **장문**: 한자가 많은 긴 글에서 한자마다 아래 칸에 요미가나를 써요.
- **단어 테스트**: 한 장에 백 문제 넘게 풀고 직접 채점해요.
- **한자장 / 한자 연습**: 급수별 한자를 모아 보고, 획순을 보며 여러 번 써요.

두 손가락으로 벌리면 종이가 커져서 작은 칸에도 쓰기 편해요.

## 파일

- `index.html`: 앱 전체
- `data.json`: 글, 장문, 단어
- `k1.json` ~ `k5.json`: 급수별 한자의 훈음, 읽기, 획순
- `fonts/`: 앱에 나오는 글자만 추린 글꼴

## 필기 저장

쓴 글씨는 브라우저 안(IndexedDB)에만 저장되고 이 저장소에는 올라오지 않아요. 앱 설정(⋯)의 '백업 만들기'로 파일로 남길 수 있어요.

## 자료 출처

- 획순: [KanjiVG](https://kanjivg.tagaini.net/), CC BY-SA 3.0
- 한자 읽기: [KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project) (EDRDG), CC BY-SA 4.0
- 글꼴: [Pretendard JP](https://github.com/orioncactus/pretendard) (SIL OFL 1.1)에서 필요한 글자만 추려 이름을 바꾼 것
- 훈음 참고: [libhangul](https://github.com/libhangul/libhangul)
- JLPT 급수는 공식 목록이 없어 널리 쓰이는 비공식 목록을 참고했어요.
