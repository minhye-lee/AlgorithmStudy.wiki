* Reference : Question [10808](https://www.acmicpc.net/problem/10808) 

## 문제
* 알파벳 소문자로만 이루어진 단어 S가 주어진다. 각 알파벳이 단어에 몇 개가 포함되어 있는지 구하는 프로그램을 작성하시오.

## 입력
* 첫째 줄에 단어 S가 주어진다. 단어의 길이는 100을 넘지 않으며, 알파벳 소문자로만 이루어져 있다.

## 출력
* 단어에 포함되어 있는 a의 개수, b의 개수, …, z의 개수를 공백으로 구분해서 출력한다.

| 예제 입력 1           	| 예제 출력 1 	|
|-----------------------|-------------	|
| baekjoon            	|   1 1 0 0 1 0 0 0 0 1 1 0 0 1 2 0 0 0 0 0 0 0 0 0 0 0          	|


## 제출 코드 & 풀이
* 풀이
    * C++
        * 길이가 26(알파벳 갯수)인 배열을 선언하고 0으로 초기화 시킨다.
        * 단어 길이 만큼 반복문을 수행한다.
        * **해당 알파벳 - 'a'**(아스키코드로 변환됨) 만큼을 구해 해당 인덱스 자리에 +1 한다.
* 제출 코드
    * [C++](https://github.com/minhye-lee/AlgorithmStudy/blob/master/algorithm_basic/data_structure/number_of_alphabet/number_of_alphabet.cpp)