# 알고리즘
## 탐색
### 순차 탐색
- 리스트 안에 있는 특정한 데이터를 찾기 위해 앞에서부터 데이터를 하나씩 차례대로 확인하는 방법
```JAVA
import java.util.*;
class Sequential_searching{
    public static void main(String[] args){
        Scanner scanner = new Scanner(System.in);
        System.out.println("생성할 원소 개수를 입력하세요");
        int N = scanner.nextInt();
        System.out.println("찾을 원소를 입력하세요");
        String target = scanner.next();

        System.out.println("앞서 적은 원소의 개수만큼 문자열을 입력하세요. 띄어쓰기로 구분합니다.");
        String[] array = new String[N];
        for(int i = 0; i < N; i++){
            array[i] = scanner.next();
        }
        Sequential_searching model = new Sequential_searching();
        int result = model.sequential_search(N,target,array);
        System.out.println(result);
        scanner.close();
    }

    public int sequential_search(int N, String target, String[] array){
        for(int j = 0; j < N; j++){
            if(array[j].equals(target)){    //   java에서는 문자열을 '=='를 사용해서 비교할 수 없음
                return j+1;
            }
        }
        return 0;
    }
}
```

## 정렬
### 선택 정렬
- 가장 원시적이고, 비효율적인 방법
- 가장 작은 데이터를 선택해 맨 앞에 있는 데이터와 바꾸고, 그다음 작은 데이터를 선택해 앞에서 두 번째 데이터와 바꾸는 과정을 반복함
```java
class selection_sort {
    public static void main(String[] args){
        int[] array = {7,5,9,0,3,1,6,2,4,8};
        int temp;
        for(int i = 0; i < array.length; i++){
            int min_index = i;
            for(int j = i+1; j < array.length; j++){
                if(array[min_index] > array[j]){
                    min_index = j;
                }
            }
        temp = array[i];
        array[i] = array[min_index];
        array[min_index] = temp;    
        }
        for(int k = 0; k < array.length; k++){
            System.out.print(array[k]);
        }
    }
}

```

### 삽입 정렬
- 데이터를 하나씩 확인하며, 각 데이터를 적절한 위치에 삽입함
- 선택 정렬보다는 효율적임
```java
class insertion_sort{
    public static void main(String[] args){
        int[] array = {7,5,9,0,3,1,6,2,4,8};
        int temp;
        for(int i = 1; i < array.length; i++){
            for(int j = i; j > 0; j--){
                if(array[j] < array[j-1]){
                    temp = array[j];
                    array[j] = array[j-1];
                    array[j-1] = temp;
                }
                else{
                    break;
                }
            }
        }
        for(int k = 0; k < array.length; k++){
            System.out.print(array[k]);
        }
    }
}
```

### 퀵 정렬
- 정렬 알고리즘 중 가장 많이 사용되는 알고리즘 중 하나임
- 기준을 설정한 다음 큰 수와 작은 수를 교환한 후 리스트를 반으로 나누는 방식
```java
class quick_sort {
    public static void main(String[] args){
        int[] array = {7,5,9,0,3,1,6,2,4,8};
        quick_sort QS = new quick_sort();
        QS.QuickSort(array, 0, (array.length)-1);
        for(int k = 0; k < array.length; k++){
            System.out.print(array[k]);
        }
    }
    public void QuickSort(int[] array, int start, int end){
        int temp;
        if(start >= end){
            return;
        }
        int pivot = start; // 피벗은 첫 번째 원소
        int left = start + 1;
        int right = end;
        while(left <= right){
            while(left <= end && array[left] <= array[pivot]){
                left += 1;
            }
            while(right > start && array[right] >= array[pivot]){
                right -= 1;
            }
            if(left > right){
                temp = array[right];
                array[right] = array[pivot];
                array[pivot] = temp;
            }
            else{
                temp = array[left];
                array[left] = array[right];
                array[right] = temp;
            }
            QuickSort(array, start, right-1);
            QuickSort(array, right+1, end);
        }
    }
}
```

### 계수 정렬
- 데이터가 정수로 표현될 수 있을 때만 사용 가능
- 데이터의 개수를 세는 방식
```java
class count_sort{
    public static void main(String[] args){
        int[] array = {7,5,9,0,3,1,6,2,9,1,4,8,0,5,2};
        int[] count = new int[array.length];
        for(int i = 0; i < array.length; i++){
            count[array[i]] += 1;
        }
        for(int j = 0; j < count.length; j++){
            for(int k = 0; k < count[j]; k++){
                System.out.print(j);
            }
        }
    }
}
```

