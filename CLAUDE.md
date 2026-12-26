# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

"자폐 연구의 역사: 빅데이터와 바이오뱅크의 시대": 한국어 과학 대중서 프로젝트.
저자: 안준용 (고려대학교 보건과학대학 바이오시스템의과학부)

HonKit(GitBook 후속) 기반 마크다운 책. 형식은 `../humanbrain/` 프로젝트와 동일.

## 빌드 및 로컬 확인

```bash
npm install          # 의존성 설치 (honkit)
npm run build        # _book/ 디렉토리에 HTML 빌드
npm run serve        # localhost:4000에서 라이브 프리뷰
```

## 프로젝트 구조

```
book.json            # 책 제목, 설정
SUMMARY.md           # 목차: 파트/챕터와 부록 구조 정의
README.md            # 들어가며 (책 소개와 목차, 라이선스)
getting-started.md   # 서문, 읽기 안내, 책의 구성
partN/chapterM.md    # 본문 챕터 (단일 H1 + ## 섹션)
glossary.md          # 부록: 용어 길잡이
LICENSE              # CC BY-NC-ND 4.0 라이선스
assets/figures/      # 배포용 정지 그림 (300 ppi PNG)
assets/animations/   # 개념 애니메이션 HTML + 정지 PNG
_book/               # 빌드 출력 (gitignore)
```

SUMMARY.md가 책의 구조를 결정한다. 새 챕터 추가 시 반드시 SUMMARY.md와 README.md 목차에도 항목을 추가한다.

## 글쓰기와 설계 규칙

이 파일에는 규칙을 적지 않는다. 글을 고치기 전에 아래를 읽는다.

- 설계 규칙의 정본: 원고 저장소 `joonan30/chaek`의 [autism/design-rules/](https://github.com/joonan30/chaek/tree/main/autism/design-rules). 용어, 말투와 문체, 전개, 조립과 점검, 공개 절차가 있다.
- 용어의 정본: 모든 에이전트가 함께 쓰는 공통 단어장 `~/lab-shared/an-humanizer/vocabulary/`(읽는 법은 `~/myagents/rules/terms/index.md`). 이 저장소에 용어표를 만들지 않는다.
- 들어가며, 서문, 본문은 원고 저장소의 조각에서 조립한다. 조각으로 나뉜 장은 이 저장소에서 직접 고치지 않는다. 어느 장이 나뉘었는지는 원고 저장소의 `autism/assemble.py`에 있다.

## 참고 자료

논문 PDF 파일: `~/Dropbox/연구-참고문헌/llm-wiki/papers/`
파일명 형식: `{저자}-{연도}-{제목 일부}.pdf`

## Git 규칙

- `.claude/` 디렉토리의 memory 파일은 커밋하지 않음
- `_book/`, `node_modules/`는 gitignore 대상
