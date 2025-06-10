## 1. Docker MySQL 컨테이너 설정(Docker가 설치되었다는 가정)

- Til

```bash
# mysql 컨테이너 실행
docker run -d \
  --name til-mysql \
  --restart=always \
  -e MYSQL_ROOT_PASSWORD=youtil1234! \
  -e MYSQL_DATABASE=til_db \
  -e MYSQL_USER=til_user \
  -e MYSQL_PASSWORD=youtil1234! \
  -v /home/mmm060400/mysql_data:/var/lib/mysql \
  -p 3306:3306 \
  mysql:latest
```

- Interview

```bash
# mysql 컨테이너 실행
docker run -d \
  --name interview-mysql \
  --restart=always \
  -e MYSQL_ROOT_PASSWORD=youtil1234! \
  -e MYSQL_DATABASE=interview_db \
  -e MYSQL_USER=interview_user \
  -e MYSQL_PASSWORD=youtil1234! \
  -v /home/yuri011228/mysql-data:/var/lib/mysql \
  -p 3306:3306 \
  mysql:latest
```

## 2. DataGrip 연결 및  DDL 작성

```bash
CREATE TABLE IF NOT EXISTS til_evaluations
(
    id                          BIGINT AUTO_INCREMENT COMMENT '평가 ID'
        PRIMARY KEY,
    username                    VARCHAR(100) NOT NULL COMMENT '사용자 이름',
    commit_date                 DATE NOT NULL COMMENT '커밋 날짜',
    repo                        VARCHAR(255) NOT NULL COMMENT '레포지토리 이름',
		til_content                 TEXT COMMENT '생성된 TIL 본문 내용',
		
    total_score                 INT NOT NULL COMMENT '총점',
    overall_evaluation          TEXT COMMENT '전체 평가 요약',
    improvement_suggestions     TEXT COMMENT '개선 제안',

    topic_clarity_score             INT COMMENT '주제 명확성 점수',
    topic_clarity_explanation      TEXT COMMENT '주제 명확성 설명',

    motivation_score               INT COMMENT '학습 동기 서술 점수',
    motivation_explanation         TEXT COMMENT '학습 동기 서술 설명',

    core_concepts_score            INT COMMENT '핵심 개념 정확성 점수',
    core_concepts_explanation      TEXT COMMENT '핵심 개념 정확성 설명',

    clarity_score                  INT COMMENT '문장 명료도 점수',
    clarity_explanation            TEXT COMMENT '문장 명료도 설명',

    terminology_score              INT COMMENT '기술 용어 사용 정확성 점수',
    terminology_explanation        TEXT COMMENT '기술 용어 사용 정확성 설명',

    summarization_score            INT COMMENT '요점 정리 능력 점수',
    summarization_explanation      TEXT COMMENT '요점 정리 능력 설명',

    conceptual_linking_score       INT COMMENT '개념 간 연계 설명 점수',
    conceptual_linking_explanation TEXT COMMENT '개념 간 연계 설명 설명',

    problem_solving_score          INT COMMENT '문제 해결 서술력 점수',
    problem_solving_explanation    TEXT COMMENT '문제 해결 서술력 설명',

    structure_score                INT COMMENT '문서 구조 완성도 점수',
    structure_explanation          TEXT COMMENT '문서 구조 완성도 설명',

    markdown_consistency_score     INT COMMENT '마크다운 형식 일관성 점수',
    markdown_consistency_explanation TEXT COMMENT '마크다운 형식 일관성 설명',

    reusability_score              INT COMMENT '재사용 가능성 점수',
    reusability_explanation        TEXT COMMENT '재사용 가능성 설명',

    practical_value_score          INT COMMENT '실용적 학습 가치 점수',
    practical_value_explanation    TEXT COMMENT '실용적 학습 가치 설명',

    reader_friendliness_score      INT COMMENT '독자 친화성 점수',
    reader_friendliness_explanation TEXT COMMENT '독자 친화성 설명',

    created_at                 DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '평가 생성 시간'
);
```