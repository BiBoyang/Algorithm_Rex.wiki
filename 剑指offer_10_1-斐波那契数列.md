用递归的方式去解决
```
class Solution {
public:
    int Fibonacci(int n) {
        if(n == 0){
           return 0;
        }
        if(n == 1){
            return 1;
        }
        int fibFirst = 0;
        int fibSecond = 1;
        int fibN = 0;
        for(int i = 2; i<= n;i++ )
        {
            fibN = fibFirst + fibSecond;
            fibFirst = fibSecond;
            fibSecond = fibN;
        }
        return fibN;
    }
    
};

```

