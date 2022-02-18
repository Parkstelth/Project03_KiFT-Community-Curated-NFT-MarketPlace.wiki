## 프로젝트 요구사항

## Requirements
- 메타마스크와 카이카스를 통해 유저의 로그인 기능
  - 암호화폐 지갑만 사용하여 탈중앙화 가능하게끔, 회원가입 X
- DB스키마 구성
  - user / NFT / KlaytnNFT
  - API활용 DB에 저장
  - 거래에 따른 기여도 DB에 축적
- Baobab, Rinkeby 네트워크 NFT를 발행하는 기능
- 소유하고있는 NFT를 마이페이지에 불러오기
- NFT를 다른 사람에게 전송 기능
- DB에서 기여도를 확인하고 마켓의 Token을 할당하고 기여도 초기화


## Advanced
- 로그인에 선택한 지갑에 따라 다른 네트워크에서 NFT를 사고 파는 기능 (Solidity)
- API 통해 NFT의 history 내역 추가 (민팅, 취소, 가격변경, 구매, 판매, 전송)
- KiFT Token을 Staking 하는 기능
- KiFT 자체 발행 KIP-17 컨트랙트에서 민팅한 NFT를 포함한 모든 KIP-17 NFT를 로드하고 거래하기
- 클라이언트와 서버 Https 환경으로 배포

## Nightmare
- KiFT Token 중심의 DAO 생태계 구현