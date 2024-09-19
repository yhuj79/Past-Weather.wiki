### 문제 상황

이 프로젝트는 차트 라이브러리로 Apex Chart를 사용한다.

Line Chart에서 width 값을 "100%", "100vw" 등으로 설정했을 때, 차트의 크기가 부모 요소의 크기와 무관하게 고정된 크기로 표시되는 문제가 발생했다.

<img alt="" src=https://raw.githubusercontent.com/yhuj79/blog-assets/main/240909/width-problem.gif width=1000>

다양한 디바이스에서 차트를 보여주려면 적절한 조치가 필요했다.

### 원인

라이브러리 자체적으로 이 문제를 해결하기에 제한이 있었다. 차트의 가로 길이를 명시적으로 설정해 주어야 하는 것 이외에는 방법이 없어 보이며, Apex Chart에서 반응형 디자인 구현을 위해서는 차트의 형태를 가로 버전으로 변형시키거나 하는 등의 방법을 적용할 수 있었다. 하지만 이 프로젝트에서 가로 형태의 차트는 적합하지 않아 보였기 때문에 차트의 width 길이를 관리하는 방법을 찾는 것이 좀 더 나아 보였다.

### 해결책

문제를 해결하기 위해 차트의 부모 요소의 크기를 감지하여, 차트의 가로 길이를 동적으로 업데이트하는 방식을 도입했다. ResizeObserver API를 사용해 부모 요소의 크기가 변경될 때마다 차트의 가로 길이를 자동으로 조정할 수 있도록 코드를 구성했다.

```javascript
  const paperRef = useRef(null);
  const [chartWidth, setChartWidth] = useState("");
  // 컴포넌트가 렌더링될 때와 화면 크기 변화가 감지될 때 차트의 가로 길이를 업데이트
  useEffect(() => {
    const updateChartWidth = () => {
      if (paperRef.current) {
        setChartWidth(paperRef.current.offsetWidth - 15);
      }
    };
    const observer = new ResizeObserver(() => {
      updateChartWidth();
    });
    const paperElement = paperRef.current;
    if (paperElement) {
      // 요소의 크기 변화를 감시
      observer.observe(paperElement);
    }
    updateChartWidth();
    return () => {
      if (paperElement) {
        // 컴포넌트가 언마운트될 때 감시 해제
        observer.unobserve(paperElement);
      }
    };
  }, []);
  ...
    return (
    <div ref={paperRef}>
        ...
        <Chart
          type="line"
          options={chartOptions}
          series={chartData}
          width={chartWidth}
          height={300}
        />
        ...
    </div>
  );
```

또한 추가적으로 개발을 하며 알게 된 해결 방법으로 차트 옵션 설정이 있었다.

```javascript
chart: {
    width: '100%'
}
```

```javascript
const chartOptions = {
    chart: {
      events: {
        mounted: (chart) => {
          chart.windowResizeHandler();
        }
      }
    }
  };
```

적용하려는 프로젝트의 구조나 사용 환경에 따라 문제 해결 여부가 다를 수 있고, 또 다른 해결 방법이 존재할 수 있을 것으로 보인다. 이 프로젝트에서는 맨 처음 적용했던 방법을 통해 문제를 해결했고, 추가적으로 발견된 사이드 이펙트가 없었기 때문에 이 구조를 유지하기로 했다.

참조

[https://yhuj79.github.io/React/240909](https://yhuj79.github.io/React/240909)