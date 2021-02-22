`algorithm` 헤더 파일에 있는 `min_element`, `max_element`, `minmax`함수를 사용하면 된다.

## Min Data
```cpp
#include <algorithm>

int getMin(vector<int> inputArray) {
	int minValue = *min_element(inputArray.begin(), inputArray.end());

	return minValue;
}
```
## Max Data
```cpp
#include <algorithm>

int getMax(vector<int> inputArray) {
	int maxValue = *max_element(inputArray.begin(), inputArray.end());

	return maxValue;
}
```

## Min, Max both of all
```cpp
#include <algorithm>

pair<int, int> getMinMax(vector<int> inputArray) {
	pair<int, int> minMaxData = minmax(inputArray.begin(), inputArray.end());

	return minMaxData ;
}

```
`minMaxData->first`는 최솟값이고 `minMaxData->second`는 최댓값이다.