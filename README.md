### 데이터가 어디서 틀리는지 찾는 일을 합니다

데이터를 표준 형식으로 바꾸고, 품질과 개인정보 문제를 점검하는 도구를 만듭니다.

Python · SQL (PostgreSQL, DuckDB) · pandas · R · GitHub Actions

**[omop-cdm-etl](https://github.com/xdso0/omop-cdm-etl)**
공개 보건의료 데이터 네 가지(Synthea, MIMIC-IV Demo, eICU Demo, 국민건강영양조사)를 OMOP CDM v5.5.0으로 바꾸는 ETL입니다.
원본마다 읽는 부분만 다르고 코드 매핑, 적재, 품질 검사는 같은 코드로 처리합니다. 품질 검사 95개로 결과를 확인했고,
남은 실패는 원인을 README에 정리했습니다. 최신 Athena 용어 기준 진단 코드 매핑률은 Synthea 98.5~99.6%, MIMIC 99.1%입니다.

**[health-export-check](https://github.com/xdso0/health-export-check)**
연구 결과파일을 반출하기 전에 개인을 알아볼 수 있는 정보가 남아 있는지 찾는 도구입니다. 표, 문서, 이미지, 영상, DICOM을 확인합니다.
공개 데이터에 가짜 식별자를 넣어 시험했고, Synthea 식별자 열 26/26, 그림 속 주민번호·전화번호 96%를 잡았습니다.
깨끗한 결과표에서는 200번 중 한 번도 잘못 경고하지 않았습니다.
