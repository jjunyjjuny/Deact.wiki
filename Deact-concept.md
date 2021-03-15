# Deact concept 

## flow

![Deact](https://user-images.githubusercontent.com/41738385/111116528-798a3500-85a9-11eb-90e2-44857cd15d95.png)

### App 

- 최상위 상태 관리, 최상위 컴포넌트 mount, 렌더링 지시 등을 하는 관리 모듈

- mount를 진행하며 컴포넌트 트리를 구성하고, 이후 해당 트리를 탐색하여 props를 전달한다.

### Component

- 상태 값에 따라 변경되며 단일 기능을 수행하는 UI 단위.

- 전달 받은 props를 기반으로 기존값과 차이가 있다면 스스로를 render한다.

- 자식 컴포넌트를 생성해서 반환한다.