### 상황
shadcn/ui 라이브러리의 Tooltip 컴포넌트를 활용해 툴팁 기능을 구현했을 때,

 데스크탑 환경에서는 마우스 hover시 툴팁이 정상적으로 표시되었지만 **모바일 환경에서는 터치를 하더라도 툴팁이 표시되지 않는 현상**이 발생했습니다.

각 환경에서의 사용자 경험을 다르게 할 수 없었기에 해결이 필요했습니다.


### 해결 과정

- 원인) 
  - 해당 Tooltip 컴포넌트는 기본적으로 hover 이벤트에 반응하는 컴포넌트였습니다. 
  - 하지만 모바일 환경에서는 hover 이벤트가 적용되지 않기 때문에 모바일 환경에서 툴팁이 표시되지 않는게 원인이었습니다.

- 해결) 
  - shadcn/ui의 Tooltip 컴포넌트 대신 ``react-tooltip``을 사용하여 모바일 환경에서도 툴팁이 정상적으로 표시되도록 해결했습니다.
  - 기존 Tooltip에 비해 전체적인 디자인 통일성은 다소 떨어질 수 있지만, 코드가 간결해지고 가독성이 높아진다는 장점이 있었습니다.
  - 특히 간단한 툴팁 용도에서는 스타일 일관성보다 접근성과 구현 효율성을 우선해도 무방하다고 판단하여 적용했습니다.

```
기존 코드

export default function TooltipInfo({ children }: Children) {
  return (
    <TooltipProvider>Add commentMore actions
      <Tooltip>
        <TooltipTrigger type="button" className="cursor-default">
          <RiErrorWarningLine className="ml-1" />
        </TooltipTrigger>
        <TooltipContent side="right" sideOffset={5} className="bg-white">
          {children}
        </TooltipContent>
      </Tooltip>
    </TooltipProvider>
  );
}
```

```
수정 코드

export default function TooltipInfo({ children }: Children) {
  return (
    <div>
      <a data-tooltip-id="taxTooltip">
        <RiErrorWarningLine />
      </a>
      <Tooltip id="taxTooltip" style={{ maxWidth: '350px' }}>
        {children}
      </Tooltip>
    </div>
  );
}

```
### 결과
- 모바일 환경에서도 사용자가 툴팁 내용을 확인할 수 있게 되어 UX가 개선되었습니다.
- 작성해야 하는 코드가 줄어들고 구조가 간단해져 코드의 가독성도 향상되었습니다.