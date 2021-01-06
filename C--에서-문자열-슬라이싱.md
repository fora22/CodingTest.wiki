Python 의 경우 문자열에 `split()` 함수를 사용하면 공백 단위 쉽게 문자열이 슬라이싱 되어 `list`로 return 된다.

하지만 C++에서는 특별한 함수가 존재하지 않는다. 따라서 `find`함수로 공백을 일일히 찾고 첫 공백 위치에서 다음 공백 위치까지 문자열을 뽑아내는 방법을 사용하면 C++에서도 문자열 슬라이싱이 가능하게 된다.

# 코드 내용
```cpp
#include <iostream>
#include <string>
#include <vector>

using namespace std;

vector<string> sliceString(string sLine) {
	int previous = 0;
	int current = 0;
	vector<string> resultSliceString;

	current = sLine.find(" ");
	while (current != string::npos) {
		string substring = sLine.substr(previous, current - previous);
		resultSliceString.push_back(substring);
		previous = current + 1;
		current = sLine.find(" ", previous);
	}
	resultSliceString.push_back(sLine.substr(previous, current - previous));
	// slice end

	return resultSliceString;
}

```
1. 일단 `previous`, `current` 문자열에서 공백의 위치를 저장해 둘 변수를 선언한다. 그 다음 슬라이싱할 문자열을 저장할 `vector<string> resultSliceString`도 선언한다. -> 꼭 vector 할 필요는 없다.

2. 그 다음 `find` 함수로 슬라이싱 할 문자열 `sLine`에서 공백의 위치를 찾은 다음 `current` 변수에 넣는다.