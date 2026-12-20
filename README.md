# 몬스터 헌터 포터블 3rd HD Ver. 한글 패치 (Yakumo용)

[Yakumo](https://github.com/TeamGDB/Yakumo)로 실행하는 **몬스터 헌터 포터블 3rd HD Ver.** 의 비공식 한글 번역입니다.
게임 파일을 수정하지 않고, 번역 파일 하나만 추가하면 적용됩니다.

- 현재 버전: **v0.83**
- 제작: Mr-HongGi

## 번역 범위

- 메뉴, 시스템 메시지
- 아이템, 장비, 스킬
- NPC 대사
- 퀘스트
- 책장 정보지, 훈련 안내

## 용어 안내

용어는 발매 당시의 추억을 살려 그 시절 공략집 표기를 따랐습니다. 최신 한글판과 이름이 다를 수 있습니다.

일부 무기 이름은 2011년 팬 번역을 참고했습니다. ([무기 트리 (3rd)](https://venustas.tistory.com/category/몬헌/무기%20트리%20%283rd%29))

## 필요한 것

- Yakumo v0.7.5 이상
- 본인이 소유한 PS3용 몬스터 헌터 포터블 3rd HD Ver. 게임
- 한글을 지원하는 폰트 (나눔고딕 권장)

이 저장소는 게임 파일과 폰트 파일을 제공하지 않습니다.

## 한글 폰트 설정

한글을 제대로 표시하려면 한글을 지원하는 폰트가 필요합니다.

1. [네이버 글꼴 모음](https://hangeul.naver.com/font)에서 **나눔고딕**을 내려받고 압축을 풉니다.
2. Yakumo 설정에서 **Video → Text and Fonts → Open the Fonts Folder**를 누릅니다.
3. 열린 폴더에 나눔고딕 폰트 파일(`NanumGothic.ttf`)을 넣습니다.
4. Yakumo를 다시 시작합니다.
5. **Video → Text and Fonts → Font**에서 **NanumGothic**을 선택합니다. 선택하면 바로 적용됩니다.

> **참고:** `fonts` 폴더는 처음부터 있는 폴더가 아니며, **Open the Fonts Folder를 한 번 눌러야 만들어집니다.**
> 그 뒤에는 탐색기 주소창에 `%APPDATA%\Yakumo\MHP3rd\fonts`를 입력해서 열 수도 있습니다. (Windows)

제작자는 나눔고딕 폰트로 개발을 진행했습니다. 다른 폰트를 사용하면 글자 모양이나 굵기가 다르게 보일 수 있습니다.

> 제작자 설정: Weight **Bold**, Sharp Text **On**

## 한글 패치 적용 방법

1. 이 저장소에서 `kor.lang`을 내려받습니다.
2. Yakumo 설정에서 **System → Text → Open the Translations Folder**를 누릅니다.
3. 열린 폴더에 `kor.lang`을 넣습니다.
4. Yakumo를 다시 시작합니다.
5. **System → Text → Game Text Language**를 **Korean**으로 바꿉니다.
6. **Korean**으로 바꿨는데도 일본어가 나오면 Yakumo를 한 번 더 다시 시작합니다.

> **참고:** `translations` 폴더는 처음부터 있는 폴더가 아니며, **Open the Translations Folder를 한 번 눌러야 만들어집니다.**
> 그 뒤에는 탐색기 주소창에 `%APPDATA%\Yakumo\MHP3rd\translations`를 입력해서 열 수도 있습니다. (Windows)

## 알려진 문제

- 집회소 이벤트 퀘스트의 제목, 목표, 설명은 일본어로 나옵니다. Yakumo가 아직 다운로드 퀘스트의 번역을 지원하지 않아서이며, Yakumo가 업데이트되면 다시 확인하겠습니다.
- 마을로 돌아온 직후 뜨는 알림(예: 푸기의 옷이 추가되었습니다!)이 잠깐 일본어로 나올 수 있습니다. Yakumo가 번역을 찾기 전에 글이 먼저 나온 경우이며, 번역 파일로는 고칠 수 없습니다.
- 글자가 창을 넘지 않도록 맞췄지만, 아직 게임에서 확인하지 못한 화면이 있습니다. 넘치는 글을 발견하면 Issues에 남겨 주세요.
- 장비를 착용하지 않은 칸의 "장비 없음" 등 일부 문구는 일본어로 나옵니다. Yakumo에서 아직 번역을 적용할 수 없는 항목이며, 정상입니다.

## 안내

- 개인이 만든 비공식 팬 번역이며, CAPCOM 및 Yakumo 개발팀과 관련이 없습니다.
- 번역에 AI를 활용했습니다. 어색한 문장이나 오역은 Issues에 남겨 주세요.
- 게임의 저작권은 CAPCOM에 있습니다.
