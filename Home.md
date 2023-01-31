- [김성훈](https://github.com/haemiii/2022-winter_study/wiki/%EA%B9%80%EC%84%B1%ED%9B%88)
- [강혜미](https://github.com/haemiii/2022-winter_study/wiki/%F0%9F%91%91%EA%B0%95%ED%98%9C%EB%AF%B8-%EC%A1%B0%EC%9E%A5%EB%8B%98%F0%9F%91%91)
- [김민지](https://github.com/haemiii/2022-winter_study/wiki/%EA%B9%80%EB%AF%BC%EC%A7%80)
- [이상혁](https://github.com/haemiii/2022-winter_study/wiki/%EC%9D%B4%EC%83%81%ED%98%81)
- [신창석](https://github.com/haemiii/2022-winter_study/wiki/%EC%8B%A0%EC%B0%BD%EC%84%9D)



# 2022-12-27 회의 내용
    1월 5일 까지 

    1. Java강의 1시간씩 듣기             |##############------| 70%
        + language Java 2챕터씩 읽어보기
    2. 자료구조 공부(Python)             |############--------| 60%
    3. 코드업 기초 문제 100제 풀기       |####################| 100%
    4. 파이썬 문법 공부(필요시)       

-> 공부량 부족....



# 2023-01-03 회의 내용
    1월 12일 까지 (연장)
    
    1. Java강의 1시간씩 듣기          |####################| 100%     (공부한 내용 정리)
    2. language Java 2챕터씩 읽어보기 |###############-----| 75%  (조장만 안함ㅎㅎ..)
         -> 요약하기!  
    3. 자료구조 공부(Python)          |################----| 80%
    4. 파이썬 문법 공부(필요시)        |####################| 100%

    - 민지
    1. ReactJs Master Class 6강까지 듣기!!!!!!!!   |################----| 80%

-> 조장의 나태함 문제...

# 2023-01-12 회의 내용
    1월 19일 까지 

    1. Spring 입문강의                      |############--------| 60%
    2. 자료구조 복습 
    3. 하루에 그리디 알고리즘 1문제 풀기      |########------------| 20%
     -> 백준 11047, 2875, 10610, 1783, 1931, 11399, 2873, 1744
    4. language Java 공부하기(조장만....)    |####################| 100%

    - 민지
    1. ReactJs Master Class 8강까지 듣기!!  |####----------------| 20%


    ** 목요일 발표준비해오기!

## key point!

```
Spring Container & bean
    -> 자동
        -> 어노테이션을 사용! ( @Container , @ Service @Repository, @Autowired)
    -> 코드 작성
        -> SpringConfig 파일 생성후 직접 bean 작성 (@Configuration)

algorithm

- 그리디 알고리즘 : 선택의 순간마다 당장 눈앞에 보이는 최적의 상황만을 쫓아 최종적인 해답에 도달하는 방법
    -> 가장 큰 순서대로, 가장 작은 순서대로 ...
    -> 정렬에 대해서 잘 알고 있어야한다
    -> 해가 올바른해인지 검증 가능해야한다!

- 문제를 해결하는 방법
    1. 선택 절차 : 현재 상태에서의 최적의 해답을 선택
    2. 적절성 검사 : 선택된 해가 문제의 조건을 만족하는지 검사
    3. 해답 검사 : 원래의 문제가 해결되었는지 검사하고, 해결되지 않았다면 선택 절차로 돌아가 위의 과정을 반복

- 적용을 위한 조건
    1. 탐욕적 선택 속성
    2. 최적 부분 구조

- 활동 선택 문제
   - 백준 7983번 : 내일 할거야

   - 소스코드
       num = int(input())
       arr = [list(map(int, input().split())) for _ in range(num)]

       arr.sort(reverse=True, key=lambda x:x[1])
       max = arr[0][1]

       for i in range(num):
           max = min(arr[i][1], max) - arr[i][0]
       print(max)
   
```

# 2023-01-19 회의 내용
    1월 26일 까지

    1. Spring 기본강의 끝내기!!                 |############--------| 60%

    - 민지
    1. ReactJs Master Class 8강까지 듣기!!     |################----| 80%


# 2023-01-26 회의내용
    2월 2일 까지

    1. Spring MVC 1편 3강 까지 듣기!!
    2. 발표 준비 하기

    - 민지
    1. ReactJs Master Class 완강하기!


# 2023-01-31
    2월 9일 까지

    1. Spring MVC 1편 완강하기!!
    