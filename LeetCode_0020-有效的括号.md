
给定一个只包括 '('，')'，'{'，'}'，'['，']' 的字符串，判断字符串是否有效。

有效字符串需满足：

    左括号必须用相同类型的右括号闭合。
    左括号必须以正确的顺序闭合。

注意空字符串可被认为是有效字符串。

示例 1:

输入: "()"
输出: true

示例 2:

输入: "()[]{}"
输出: true

示例 3:

输入: "(]"
输出: false

示例 4:

输入: "([)]"
输出: false

示例 5:

输入: "{[]}"
输出: true

## 解答
使用栈，利用先进先出的特点
```
static const auto __ = [](){
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    return nullptr;
}();
class Solution {
public:
    bool isValid(string s) {
        stack<char> stringStack;
        for (int i = 0; i < s.length(); i++) {
            if (!stringStack.empty()) {
                if (s[i] == '(' || s[i] == '[' || s[i] == '{') {
                    stringStack.push(s[i]);
                } else if (s[i] == ')') {
				    if (stringStack.top() == '(') {
					    stringStack.pop();
				    } else {
					    return false;
                    }
			    } else if (s[i] == ']') {
				    if (stringStack.top() == '[') {
					    stringStack.pop();
				    } else {
					    return false;
                    }
			    } else if (s[i] == '}') {
				    if (stringStack.top() == '{') {
					    stringStack.pop();
				    } else {
					    return false;
                    }
			    }
		    } else {
			    stringStack.push(s[i]);
		    }	
	    }
	    return stringStack.empty();
    }
};
```