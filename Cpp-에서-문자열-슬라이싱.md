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

3. 그 다음 while 문으로 반복한다.
   1. `string::npos`는 찾는 문자열이 없는 경우 `True`를 반환한다.
   2. 즉 이후 공백이 없을 때 까지 계속 반복한다는 뜻이다.

4. 반복의 내용은 다음과 같다.
   1. `substr()` 함수로 첫 번째 `previous = 0`에서 공백위치인 `current`까지 문자열을 잘라서 `substring`에 넣는다. 이때 반환형이 `string`이기 때문에 C에서는 다른 방법을 써야한다.
   2. 반환된 `substring`을 `resultSliceString`에 넣는다.
   3. `previous`를 `current` 보다 한 칸 뒤쪽에 위치하도록 `current + 1` 값을 넣어준다.
   4. update된 `previous` 기준에서 다음 공백 위치를 찾아 `current`에 저장한다.
   5. 이를 계속 반복한다.

5. while문이 끝나면 마지막 공백에서 끝 문자는 아직 `resultSliceString`에 넣지 않았으므로, 슬라이싱 하여 vector 에 넣는다.

# 문자열 내용이 숫자로 되어있는 배열이라면
만약 슬라이싱 할 데이터가 숫자이지만 문자열로 되어 있다면 위의 함수에서 추가 과정을 해야 한다.
```cpp
#include <iostream>
#include <string>
#include <vector>

using namespace std;

vector<int> sliceInt(string sLine) {
	int previous = 0;
	int current = 0;
	vector<int> resultSliceInt;
    int subInt;

	current = sLine.find(" ");
	while (current != string::npos) {
		string substring = sLine.substr(previous, current - previous);
        subInt = stoi(substring);
		resultSliceInt.push_back(subInt);
		previous = current + 1;
		current = sLine.find(" ", previous);
	}
	resultSliceInt.push_back(sLine.substr(previous, current - previous));
	// slice end

	return resultSliceInt;
}
```
data 가 int라면 저장할 vector 도 int형으로 바꾸고 `int subInt`를 선언한다. 그 다음 중간에 `substring` 변수가 문자열을 슬라이싱하면, `stoi()` 함수를 통해(string to int) string 변수를 int 형으로 casting 한다. 이 값을 `subInt`에 저장한 다음 vector에 넣는다. 나머지 과정은 string 과 똑같다.