# THE BLACK EDU 내신분석 리포트

학교별 시험 분석 리포트를 GitHub Pages로 공개하는 저장소입니다.

- 사이트: https://tjehdqja-blip.github.io/blackedu-reports/

## 리포트 목록

| 시험 | 주소 |
|---|---|
| 영파여고 1학년 2026학년도 2학기 기말고사 공통수학2 (12/16 시행) | https://tjehdqja-blip.github.io/blackedu-reports/youngpa-h1-2026-2-final-math2/ |
| 둔촌고 1학년 2026학년도 2학기 기말고사 공통수학2 (12/3 시행) | https://tjehdqja-blip.github.io/blackedu-reports/dunchon-h1-2026-2-final-math2/ |
| 한산중 2학년 2026학년도 2학기 기말고사 수학 (11/30 시행) | https://tjehdqja-blip.github.io/blackedu-reports/hansan-m2-2026-2-final-math/ |
| 한산중 1학년 2026학년도 2학기 기말고사 수학 | https://tjehdqja-blip.github.io/blackedu-reports/hansan-m1-2026-2-final-math/ |
| 동북중 2학년 2026학년도 2학기 중간고사 수학 | https://tjehdqja-blip.github.io/blackedu-reports/dongbuk-m2-2026-2-mid-math/ |
| 동북고 1학년 2026학년도 2학기 중간고사 공통수학2 | https://tjehdqja-blip.github.io/blackedu-reports/dongbuk-h1-2026-2-mid-math2/ |
| 둔촌고 1학년 2026학년도 2학기 중간고사 공통수학2 | https://tjehdqja-blip.github.io/blackedu-reports/dunchon-h1-2026-2-mid-math2/ |
| 매쓰클랜 2기 특별판 표지 제작 | https://tjehdqja-blip.github.io/blackedu-reports/recruit/mathclan2/ |
| 매쓰클랜 3기 모집 | https://tjehdqja-blip.github.io/blackedu-reports/recruit/mathclan3/ |
| 티칭 수업 구조 조사(강사용 설문, 목록 비노출) | https://tjehdqja-blip.github.io/blackedu-reports/teaching-survey-2026-11/ |
| 블랙 AI 워드첼린지(단어 유사도 게임, 원본은 brain/games/black-ai-word-challenge) | https://tjehdqja-blip.github.io/blackedu-reports/games/word-challenge/ |

## 구조

```
index.html                     리포트 목록 페이지
assets/logo.png                로고
tools/make_share_page.py       리포트 HTML → 배포용 index.html + 섬네일 생성
<리포트 폴더>/
  index.html                   리포트 본문 (링크 미리보기용 메타 태그 포함)
  og.png                       링크 섬네일 (1200x630)
  <리포트 폴더>.pdf             인쇄·공유용 PDF
```

## 새 리포트 추가

1. `exam-analysis-report` 스킬로 리포트 HTML·PDF 생성
2. `python tools/make_share_page.py <리포트.html> <리포트 폴더> --base-url https://tjehdqja-blip.github.io/blackedu-reports/<리포트 폴더>/` 로 `index.html`·`og.png` 생성 후 PDF를 같은 폴더에 복사
3. 루트 `index.html`의 카드와 이 문서의 목록에 한 줄 추가
4. 커밋 후 `main`에 푸시하면 자동 배포

시험 문제 원문과 시험지 사진은 올리지 않습니다(저작권은 출제 학교에 있음). 등급컷·정답률은 예상치입니다.
