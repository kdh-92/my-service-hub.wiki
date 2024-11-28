# 기능
- [OCR & 블로그 정리 내용](https://velog.io/@donghyunele/OCR-%EC%82%AC%EC%9A%A9%EA%B8%B0)
  - tesseract API
  - GCP Cloud Vision API
    - API 1,000회 무료에 맞게 매일 사용 횟수 db에 누적 후 초과 시 tesseract API or 다른 API 사용하도록 적용
    - count(db) + redis or 비관적 락으로 동시성 문제 해결 (추후 블로그에 내용 정리)
