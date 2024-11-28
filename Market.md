# 기능
- [OCR & 블로그 정리 내용](https://velog.io/@donghyunele/OCR-%EC%82%AC%EC%9A%A9%EA%B8%B0)
  - tesseract API
  - GCP Cloud Vision API
    - API 1,000회 무료에 맞게 매일 사용 횟수 db에 누적 후 초과 시 tesseract API or 다른 API 사용하도록 적용
    - count(db) + redis or 비관적 락으로 동시성 문제 해결 (추후 블로그에 내용 정리)
- 영수증 정보 처리
  - 영수증 사진 정보에서 등록된 상품명 or 상품번호 있으면 해당 정보를 가져오고, 없을 경우 새로 update 후 사용자에게 최종 정보 반환
    - 틀린 정보 체크 & 빠진 정보 수동 입력 요청
  - 수동 입력 정보나 틀린 정보 update는 별도 테이블로 관리해서 모든 사용자에게 공유되는 것은 일정 데이터가 쌓였을 때 적용되고, 개인 수정 내용은 해당 유저에게만 보여지도록 처리할 예정
