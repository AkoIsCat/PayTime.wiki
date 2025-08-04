### 상황
PayTime의 Splash 화면은 메인 콘텐츠와 레이아웃은 같지만 배경 색이 다르게 디자인 되어있습니다.

큰 틀은 거의 같기때문에 조건부로 렌더링을 하지않고 className만 동적으로 할당해주려고 했었습니다.
처음에 템플릿 리터럴을 사용해서 props로 받은 값을 이용해 동적으로 클래스 이름을 넣어주었었는데 처음에 적용할때는 잘 되더니 tailwind config 파일을 수정하니 갑자기 안되는 것이었습니다.

### 해결 과정
개발자 도구를 열어 Element 탭에서 해당 요소에 동적으로 적용된 className이 제대로 들어간 것을 확인했습니다.

Style 탭에도 해당 클래스가 존재했지만, 실제 화면에는 스타일이 적용되지 않았습니다.


- 원인) 
  - 원인을 찾아보니 tailwind는 동적으로 생성된 클래스를 인식하지 않는다는 것을 발견 했습니다.
  - Tailwind CSS는 빌드 시, HTML에서 정적인 class 문자열만을 파싱해 사용하는 유틸리티 클래스를 추출합니다.
  - 즉, 동적으로 생성된 class 이름은 빌드 시점에서 존재하지 않기 때문에 purge 대상이 되어 삭제된다는 사실을 확인했습니다.
  
- 해결)
  - Tailwind 문서에서는 이 문제를 해결하기 위한 방법으로 safelist 설정이나 조건 분기/객체 매핑을 통한 클래스 지정을 안내하고 있습니다.
  - safelist는 Tailwind 설정 파일에서 purge 대상에서 제외할 클래스를 수동으로 지정하는 방식이지만, Tailwind 공식 문서에서도 과도한 safelist 사용은 권장하지 않고, 유지보수에 불리하다는 의견이 많습니다.

  - 그래서 아래와 같이 객체를 활용한 동적 클래스 할당 방식으로 문제를 해결했습니다.
  ```
    // 동적 클래스를 할당하기 위한 객체
  const backgroundGradient = {
    1: 'bg-gradient-to-t from-splashStart to-splashEnd',
    0: 'bg-mainBgColor',
  };
  
    <div
      className={`${backgroundGradient[splash]} w-contentsWidth min-h-screen flex items-center justify-center flex-col`}
    >
      {children}
    </div>
  ```

### 결과
- 상황에 따른 동적 스타일링을 성공적으로 적용하여 문제를 해결할 수 있었습니다.
- 이후 추가 조사를 통해 clsx 라이브러리를 사용하면 객체 없이도 동적 클래스 관리를 보다 효율적으로 할 수 있다는 점을 알게 되었습니다.
- 향후에 clsx를 활용하여 코드의 가독성과 유지보수성을 더욱 높이는 방향으로 리팩토링할 예정입니다.
