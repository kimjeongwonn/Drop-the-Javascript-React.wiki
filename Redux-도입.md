## 설계

상태관리를 Context의 중첩이 아니라 Redux를 통해 해결하는 것이 좋을 것 같다.

이유는, 먼저 모든 컴포넌트에서 사용하는 전역 상태가 너무 많으며 컴포넌트가 context의 state중에 하나라도 사용하게 되면, 해당 context의 다른 state가 변경되도 리렌더링이 함께 일어나는 것이 성능상 좋지 않다고 생각된다

또한 music상태가 중첩된 객체로 구성되어 있어서 불변성 관리가 어렵다. 매번 구조분해 해서 재할당 쳐야하는데 실제로 빼먹은 부분도 있고, 불변성 관리가 되지 않아서 예상하지 못한 오류가 많았다. 그래서 RTK가 내장하는 Immer를 통해서 불변성 관리를 해주려고 한다.

단 AudioContext를 관리하는 Context는 그대로 Context를 사용해서 전달해야 할 것 같다. 먼저 Context컴포넌트로서 라이프사이클을 통해 작동해야하는 기능(fetch를 통해 wav파일을 ArrayBuffer로 받아와서 AudioBuffer로 변환하는 과정)이 있고, 실제로 전달하는 AudioContext와 각종 노드들이 재할당 될 일은 없기 때문에 해당 Context로 리렌더링이 일어날 일은 없기 때문이다.

## musicSlice

기존의 musicContext의 내용을 가져온다.

마찬가지로 기존의 beat, bpm, playing, music에 대한 정보를 관리하며 action으로 상태변경을 추상화하여 payload를 통해 필요한 기능을 할 수 있도록 한다.

## viewSlice

기존의 pageContext의 내용을 가져온다. pageContext에서는 viewSize에 맞는 page정보를 만들어주고 또한 view에 대한 정보도 전달했기 때문에 좀 더 범용적인 view라는 이름을 사용하기로 했다.

viewSlice의 경우에는 setView와 setPage 두 개의 액션만 존재하며 setView에 `window.innerWidth`와 `window.innerHeight`를 payload로 받아서 설정해 주도록 한다. 가능하면 dispatch를 발생시킬 때 throttle을 중간에 설치하여 성능을 최적화 할 수 있도록한다.

setPage는 현재 페이지를 변경하도록 하며 범위를 지정하여 예외처리를 해준다.

## audioContext

redux로 변경하지 않고 Context 그대로 사용한다. 이유는 위에서 설명했듯, 컴포넌트로서 기능해야하는 부분이 있고 상태의 변경이 일어나지 않고 객체요소를 전달하는 말 그대로 context의 기능을 해주기 때문이다.

audioContext에서는 다음과 같은 변경사항을 구성했다.

- value에 Ref가 아닌 Ref의 current객체를 그대로 전달
    - 한번 생성 된 객체는 이 후에 보장되기 때문에 굳이 ref를 그대로 넣어서 받아올 때 마다 구조분해 할 필요 없도록 설정
- Context에 최종적으로 전달되는 것은 AudioBuffer 인스턴스들이기 때문에 instData라는 변수명을 instAudioBuffers로 변경
- instData의 instInfo를 instPromiseArray에 fetch함수를 통해 받은 프로미스 객체를 담아 전달 받도록 변경
- 해당 Promise들을 Promise.all을 통해 AudioBuffer로 변환하는 과정은 동일

## Panel 컴포넌트

- 기본적으로 context를 통해 state로 받은 값들을 redux store에 있는 state로 교체해준다. 또한 setState하는 함수들을 dispatch로 변경 해 준다.