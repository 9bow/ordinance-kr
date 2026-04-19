# Ordinance KR

대한민국 자치법규를 Git 저장소로 관리합니다. 각 자치법규는 Markdown 파일이고, 각 개정은 실제 공포일자를 가진 Git commit입니다.

[legalize-kr/legalize-kr](https://github.com/legalize-kr/legalize-kr) (대한민국 법령 Git 저장소)의 자매 프로젝트입니다.

> **공지**: 자치법규 수집/변환 파이프라인이 개선될 경우, 전체 히스토리를 재구성하기 위해 force-push가 실행될 수 있습니다. 이 경우 모든 commit hash가 변경됩니다. 이 저장소를 fork하거나 참조하는 경우, force-push 이후 `git fetch --all && git reset --hard origin/main`으로 동기화해 주세요.

> **저장소 주소**: Canonical URL은 `https://github.com/legalize-kr/ordinance-kr`입니다. 초기 호스팅은 `github.com/9bow/ordinance-kr`에서 시작하며, 이전 후에는 자동으로 redirect됩니다.

## 빠른 시작

```bash
git clone https://github.com/legalize-kr/ordinance-kr.git
cd ordinance-kr

# 특정 자치법규 보기 (자치법규ID로 조회)
cat by-id/12345678.md

# 전체 자치법규에서 특정 단어 검색
grep -rl "주민등록" by-id/

# 특정 공포일자 범위의 자치법규
git log --since="2024-01-01" --until="2024-12-31" --oneline
```

## 구조

```
by-id/{자치법규ID}.md    # canonical — 자치법규ID 기준 단일 파일
by-jurisdiction/         # 파생 뷰 (추후 제공 예정)
```

자치법규ID는 국가법령정보센터 OpenAPI가 부여하는 고유 식별자입니다.

## 자치법규 유형

| 유형 | 설명 |
|------|------|
| `조례` | 지방의회가 제정하는 자치법규 |
| `규칙` | 지방자치단체장이 제정하는 자치법규 |
| `훈령` | 상급기관이 하급기관에 내리는 명령 |
| `예규` | 반복적 행정사무 처리 기준 |

## 파일 형식

각 파일은 YAML frontmatter가 포함된 Markdown입니다:

```yaml
---
제목: 서울특별시 민원 처리에 관한 조례
자치법규ID: "12345678"
자치단체명: 서울특별시
자치법규유형: 조례
공포일자: 2024-03-15
공포번호: "8234"
시행일자: 2024-04-01
상태: 시행
출처: https://www.law.go.kr/자치법규/서울특별시민원처리에관한조례
---
```

## 커밋 메시지

자치법규 커밋은 공포일자를 Git author/committer date로 사용하며, 다음 형식을 따릅니다:

```
조례: 서울특별시 민원 처리에 관한 조례 (일부개정)

자치법규: https://www.law.go.kr/자치법규/서울특별시민원처리에관한조례
공포일자: 2024-03-15 | 공포번호: 8234
자치단체명: 서울특별시
자치법규유형: 조례
자치법규ID: 12345678
```

## 저장소 구조

| 저장소 | 설명 |
|--------|------|
| [legalize-kr/legalize-kr](https://github.com/legalize-kr/legalize-kr) | 법령 데이터 |
| [legalize-kr/precedent-kr](https://github.com/legalize-kr/precedent-kr) | 판례 데이터 |
| [legalize-kr/ordinance-kr](https://github.com/legalize-kr/ordinance-kr) | 자치법규 데이터 (현재 저장소) |
| [legalize-kr/legalize-pipeline](https://github.com/legalize-kr/legalize-pipeline) | 수집/변환/검증 파이프라인 |
| [legalize-kr/legalize-web](https://github.com/legalize-kr/legalize-web) | 웹사이트 ([legalize.kr](https://legalize.kr)) |

## 데이터 출처

모든 자치법규 데이터는 [국가법령정보센터 OpenAPI](https://open.law.go.kr)에서 가져옵니다.

## 라이선스

자치법규 원문은 [공공누리 제1유형(KOGL Type 1)](https://www.kogl.or.kr/info/license.do#01-tab) 조건으로 이용 가능합니다. 저장소 구조 및 메타데이터는 MIT 라이선스를 따릅니다.
