### 문제 상황

이 프로젝트는 기상청_지상(종관, ASOS) 일자료 조회서비스 API를 통해 과거 날씨 데이터를 불러온다. API를 사용해 보면 일단 정상적으로 응답이 수행되는 것처럼 보이지만, 몇 번의 요청이 진행되다 보면 불규칙적으로 응답이 실패해버리는 현상이 빈번하게 발생하였다.

<img alt="" src=https://github.com/user-attachments/assets/8d1aa30f-0135-492b-9723-d2b2de12dc3b width=1000>

### 원인

기상청_지상(종관, ASOS) 일자료 조회서비스 API는 지금까지 경험해본 API 중에서 가장 최악의 안정성을 보이는 API이다.

처음에는 API를 사용하는 방식에 문제가 있는 줄 알고 여러 가지 조치를 취하고 많은 테스트를 진행해본 결과, 결국 원인은 API 자체에 있다는 것을 알게 되었다. 심지어 이 API는 데이터를 불러오는 시간마저 굉장히 길다. 물론 많은 양의 데이터(연도별로 보게 되면 365일의 데이터가 필요)를 불러오기 때문에 이것이 원인이라고 생각할 수 있겠지만, 열흘, 보름 단위로도 테스트를 해봐도 똑같이 로딩이 길어지거나, 불규칙적인 응답 실패를 경험하였다.

### 해결책

이를 해결하기 위해서 다중 시도 및 여러 API 키를 활용하는 전략을 채택했다.

```javascript
export const fetchChartData = async (
  startDate: string,
  endDate: string,
  region: string,
  attempt = 0 // 시도 횟수
): Promise<VanillaData[] | null> => {
  // 현재 시도에서 사용할 API KEY 선택
  const index = attempt % apiKeyList.length;
  const apiKey = apiKeyList[index];

  try {
    const res = await axios.get(
      `https://apis.data.go.kr/1360000/AsosDalyInfoService/getWthrDataList?serviceKey=${apiKey}&pageNo=1&numOfRows=999&dataType=JSON&dataCd=ASOS&dateCd=DAY&startDt=${startDate}&endDt=${endDate}&stnIds=${region}`,
      { timeout: 2000 } // 요청 타임아웃: 2초
    );
    const items: VanillaData[] = res.data.response.body.items?.item;
    return items;

  } catch (err) {
    // API KEY CYCLE 4회 시도
    if (attempt < 11) {
      return fetchChartData(startDate, endDate, region, attempt + 1); // 재시도
    } else {
      // 12회 시도 후 실패 시 에러 로그 출력 및 null 반환
      let message;
      if (err instanceof Error) message = err.message;
      else message = String(err);
      console.log(message);
      return null;
    }
  }
};
```

이 코드는 API의 불안정성을 해결하기 위해 재귀적으로 요청을 반복하는 방식으로 설계되었다. API 요청이 실패할 경우, 같은 함수인 fetchChartData를 재귀적으로 호출하여 최대 11번까지 재시도한다. 또한, 여러 개의 API 키를 순환하면서 사용하는데, 이는 각 시도마다 attempt 값을 기반으로 다른 API 키를 선택해 불규칙적인 응답 실패를 방지한다. 요청 시간이 길어질 경우는 응답 실패 가능성이 높기 때문에 요청 타임아웃을 2초로 지정하고 다음 루프로 넘기도록 했다. 이렇게 재귀적인 재시도 로직을 통해 API의 불안정성 문제를 완화하고 데이터 요청 성공률을 높였다.