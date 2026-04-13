
# Backup Script

일정 기간이 지난 파일을 찾아 압축 후 백업 디렉터리로 이동하고 원본을 삭제하는 Bash 스크립트입니다.

## 사용법

./backup [디렉터리] [날짜]

- 디렉터리 생략 시 현재 디렉터리
- 날짜 생략 시 30일

## 예시

./backup
./backup ~/testdir
./backup ~/testdir 60
