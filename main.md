## 보편 언어(Ubiquitous Language)
- 신용 한도 : 후불 결제를 할 수 있는 최대 금액으로 거래 내역의 총합과 미수금의 합이 넘을 수 없습니다.
- 양장     : 거래 내역과 결제 내역을 저장하는 데이터로 결제가 모두 정상적이라면 그 합은 0이 되어야합니다.
- 거래     : 결제 예정일과 결제 금액을 가지고 있습니다. 매일 배치가 돌아서 미결제 분에 대해서 결제를 시도합니다.
- 결제     : 카드 정보를 바탕으로 결제를 일으킵니다 (toss development api로 대체될 수 있습니다)
- 대표 결제 : 기업 회원의 결제 처리 방식으로 기업의 대표 카드로 구성원 모두 결제가 가능합니다.
- 직접 결제 : 일반 회원의 결제 처리 방식으로 계정의 소유자와 카드의 소유자가 같아야합니다.

## 구현될 API 목록
- [기업(corporate) API](https://github.com/bekurin/deferred_payment_platform/wiki/%EA%B8%B0%EC%97%85(corporate)-API)
- [기업 회원 (corporate user) API]()
- [일반 회원 (user) API]()
- [거래 내역 (transaction) API]()
- [결제 내역 (payment) API]()
- [양장 내역 (ledger) API]()

## 관련 문서
- 양장 서비스는 어떻게 구현할 것인가?

## 참고 자료
- 5 payment ledger benefits for SaaS & subscription businesses: https://www.paddle.com/resources/payment-ledger
- What Is a Payment Ledger?: https://baremetrics.com/blog/what-is-a-payment-ledger
- Solving the five most common pitfalls from building a payments ledger: https://medium.com/slope-stories/solving-the-five-most-common-pitfalls-from-building-a-payments-ledger-0afe1a6eceae