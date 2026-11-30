### 데이터가 어디서 틀리는지 찾는 일을 한다

데이터 표준화, 품질 점검, 개인정보 점검을 코드로 만든다.

Python · SQL (PostgreSQL, DuckDB) · pandas · R · GitHub Actions

**[omop-cdm-etl](https://github.com/xdso0/omop-cdm-etl)**
공개 보건의료 데이터 네 가지(Synthea, MIMIC-IV Demo, eICU Demo, 국민건강영양조사)를 OMOP CDM v5.5.0 으로 바꾸는 ETL.
원본마다 어댑터만 다르고 매핑, 적재, QC 는 같은 코드가 한다. QC 판정 95개로 결과를 점검하고, 남은 실패는 원인을 README 에 적었다.
Athena 최신 용어로 진단 코드 매핑률 98.5~99.6% (Synthea), 99.1% (MIMIC).

**[health-export-check](https://github.com/xdso0/health-export-check)**
연구 결과파일을 반출하기 전에 개인을 알아볼 수 있는 정보가 남았는지 찾는 도구. 표, 문서, 이미지, 영상, DICOM 을 본다.
공개 데이터에 가짜 식별자를 심어 쟀다. Synthea 식별자 열 26/26, 이미지 속 주민번호·전화번호 96%, 깨끗한 결과표 오탐 0/200.
