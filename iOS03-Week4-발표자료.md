## SniffMEET 서비스 소개

![image](https://github.com/user-attachments/assets/208f952a-6ea4-4aba-b271-b7eac71d7c4e)


## 팀 문화

### STS

![image](https://github.com/user-attachments/assets/37b60182-f845-45c2-bf4a-4cd4ae3c8b51)

- 팀 내부 기술 세미나
- **프로젝트 관련 기술** 혹은 **공부를 미뤄왔던 주제**에 대해 공부하고 발표하고 피드백을 받을 수 있는 시간

### 리뷰 타임

![image](https://github.com/user-attachments/assets/fc62a5cb-e42b-4ad0-9f2d-60fb4944eba4)

- 오후 4시 팀원들과 함께 코드를 리뷰하는 시간
- 실시간으로 함께 리뷰하고 머지하기

### 스크럼

- 하루 최소 2회, 많으면 3회 이상도 스크럼을 진행합니다.
- PR에서 놓칠수 있는 부분이나 현재 마주한 기술적 문제에 대해 실시간으로 피드백을 주고 받습니다.

## MVP

<aside>
💡

1. 반려견 정보와 프로필을 등록하고
2. 같이 산책을 하고 싶은 사람과 직접 폰을 맞대는 방식으로 산책 메이트를 맺고
3. 나중에 산책 신청을 보낼 수 있다.
</aside>

## 기술 스택

- **VIPER**
    ![image](https://github.com/user-attachments/assets/c220c529-31f6-4bb6-90a0-ac70679aafa1)

    - 확실한 역할 구분을 위해서 도입
    
- **MPC, NBI**
    - MPC (Multipeer Connectivity) - 애플 디바이스끼리 Peer to Peer 통신을 하도록 지원해주는 기술
    - NBI (Nearby Interaction) - 두 기기간의 거리와 방향을 알 수 있게 만들어 주는 기술
    ![image](https://github.com/user-attachments/assets/f55f828d-62f6-4d7c-9c93-416cdfe59e4a)

    
- **Supabase & Network Layer**
    
![image](https://github.com/user-attachments/assets/38847dd5-3723-4552-922e-7994e126e058)
    
![image](https://github.com/user-attachments/assets/eb441814-40b1-4a9c-a746-53736993dcba)


## 진행 현황

### 완료 ✅

- 반려견과 프로필 정보를 입력받고 로컬 저장소에 저장하기
- MPC와 NBI로 P2P 통신하기
- UI 작업의 약 80% 정도

### 진행중 👟

- 팀 자체 네트워크 레이어 + Supabase 레이어를 사용하여 리모트 서버와 연결하기
- 기타 UI 작업

## SniffMEET 시연

### 1. 애플리케이션 실행 - 프로필 등록

https://github.com/user-attachments/assets/f24e077f-7d02-4083-a519-4ffa0de0a011


### 2. Mate 찾기

https://github.com/user-attachments/assets/f338ec39-d8f9-4c53-ad8e-ae2290bf3ac6


### 3. 메이트 리스트 → 산책 요청 보내기

https://github.com/user-attachments/assets/3030689f-09cb-45dc-8afc-58978b094a24


## 논의사항

- **NameDrop과 유사하게 구현했더니 NameDrop하고 간섭이 생겼습니다**

    ![image](https://github.com/user-attachments/assets/b8f83a8c-cea3-46aa-83ee-9e5d91c3675e)

    ![image](https://github.com/user-attachments/assets/293f30c1-2b39-4cc6-b87a-c1f4380bce35)

    
- **VIPER 아키텍처 관련**
    - 확실한 역할 분리는 매우 좋습니다.
    - 하지만 애플리케이션 코드 구조가 복잡해지는 단점도 있습니다.

![image](https://github.com/user-attachments/assets/d737dc1e-f896-405f-9b09-ddac1ca7eb43)

![image](https://github.com/user-attachments/assets/53caa675-5328-44ae-832e-9f0c105d4308)