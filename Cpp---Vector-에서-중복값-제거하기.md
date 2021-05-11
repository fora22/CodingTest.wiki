```cpp
#include <vector>
#include <algorithm>

sort(testArr.begin(), testArr.end());
testArr.erase(unique(testArr.begin(), testArr.end()), testArr.end());
```
1. 정렬을 한다. : sort()
2. 연속된 중복 원소를 vector의 제일 뒷부분(쓰레기 값)으로 보내버린다. : unique()
3. 중복된 원소들이 모여있는 뒷부분을 삭제한다. : erase()

unique 함수는 return 값이 vector 쓰레기 값의 첫번째 위치가 되므로 바로 erase 함수 안에 중첩해서 사용할 수 있다.
