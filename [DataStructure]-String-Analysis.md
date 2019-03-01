* Reference : Question [10820](https://www.acmicpc.net/problem/10820) 

## 제출 코드 & 풀이
* 풀이
    * C++
        * 길이가 4인 배열을 선언하고 0으로 초기화한다. (소문자, 대문자, 숫자, 공백)
        * 한 sentence를 받아 반복문을 수행하면서 'A'~'Z', 'a'~'z', 0~9, ' '까지의 범위에 해당 글자가 존재하면 해당 배열 인덱스에 +1 한다.
* 제출 코드
    * [C++](https://github.com/minhye-lee/AlgorithmStudy/blob/master/algorithm_basic/data_structure/string_analysis/string_analysis.cpp)