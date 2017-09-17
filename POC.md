1. POC
  1. 컨셉 - 오프라인 소셜 네트워크
  2. 배경 - 서양 판타지
  3. 퀘스트 위주 진행
   
2. 개발환경
  1. Client
    - Mobile
      - GPS Location Tracking: 
      - Full AR: (TBD)
        - IOS (ARKit)
        - Android (ARCore)
  2. Server
      - Java - Netty (NIO)
      - AWS
      - 서버 역할
        - 유저 정보 저장: 레벨/경험치 관리, 공격력, 방어력, 체력, 마력, 스킬, 돈
        - 몬스터 재생, 위치선정, 몬스터 타입 선정
        - 유저위치 트래킹
          - 일정 간격으로 클라이언트 -> 서버로 푸시
          - Geographical Calculation
        - 유저, 그룹, 몬스터 스탯 트래킹
          - 유저스탯, 체력관리, 경험치, 
        - 충돌결정 및 계산은 클라이언트
         
3. 개발일정
  - POC
