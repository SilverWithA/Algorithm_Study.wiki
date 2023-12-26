#### ✏️ Date: 23.12.26
---
### ❓ 재귀 함수의 공간 복잡도
#### <예시 코드> 
```
int sum(int n){
   if(n <= 0){
       return 0;}
   return n + sum(n-1);
}
```

다음 예시 코드에서 입력값이 n = 4로 주어졌을때
sum(4) -> sum(3) -> sum(2) -> sum(1) -> sum(0) 으로 호출되어 호출될때마다 스택이 깊어진다


✏️ 재귀함수를 통해 함수가 N번 호출되면 **이전 호출의 상태에 변수 정보 등을 저장**하게 된다  
-> 따라서 호출 스택에 상태 정보가 N개 저장되게 되고 **O(N)의 공간 복잡도**를 가지게 된다.


(+) ❓다음의 경우의 공간 복잡도는 O(N)인가?
  
```int pairSumSequence(int n){  
    int sum = 0;  
    for(int i=0; i<n;i++){
        sum += pairSum(i, i+1);
    }
    return sum;
}

int pairSum(int a, int b){
    return a+b;
}
```

정답은 **'아니오'** 이다
이유는 다음의 코드의 경우 재귀 방식으로 pairSum이 호출되어 깊이가 깊어지는 것이 아니라  
반복문을 돌며 pairSum을 호출하는 것이기 때문에 pairSum 호출에 대한 복잡도는 O(1)가 된다.  
(물론 반복문 호출로 인해 pairSumSequence의 공간 복잡도는 O(N)이 맞다)