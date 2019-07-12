## GROUP FUNCTION : ROLLUP / CUBE / GROUPING SETS 
> 소계, 중계, 총합계 등 그룹을 기준으로 여러 레벨로 사용할 때
### 1. ROLLUP
- 그룹핑된 컬럼의 소계를 생성하기 위해 사용한다.
- ROLLUP구문은, GROUP BY절에 의해 지어진 그룹집합에 대한 정보를 반환하는 기능을 수행 한다.
- 인수는 계층구조이므로, 인수 순서가 바뀌면 수행 결과도 바뀌게 되므로 인수의 순서에 유의해야한다.
  - ```sql 
    -- ROLLUP 예제 쿼리
    SELECT A2.DEPT_NAME 
         , A1.EMP_NAME
         , SUM(A3.SALARY) AS SALARY
      FROM TA_EMP A1 INNER JOIN TA_DEPT A2 ON A1.DEPT_CODE = A2.DEPT_CODE
                     INNER JOIN TA_SALARY A3 ON A3.EMP_CODE = A1.EMP_CODE   
     WHERE A3.YYYYMM = '201803'
     GROUP BY ROLLUP(DEPT_NAME, EMP_NAME) -- DEPT_NAME, ROLLUP(EMP_NAME)
     ORDER BY A2.DEPT_NAME,
              A1.EMP_NAME;

    ```
  - ```sql
    -- ROLLUP 예제 실행결과
    DEPT_NAME       EMP_NAME         SALARY
    -------------   ---------------  -------------
    생산1팀          김생각           1402721       Level 1
    생산1팀          안창호           1488146
    생산1팀          윤봉길           1444802
                                     4335669       > Level 2
    생산2팀          안익태           1532791
    생산2팀          안중근           1578775
                                     3111566       > Level 2
    총무부           홍길동           1210000
    총무부           홍길순           1246300
                                     2456300       > Level 2
    회계팀           김구             1361864
    회계팀           유관순           1322199
    회계팀           홍길영           1283689
                                     3967752       > Level 2
                                     13871287      > Level 3

    Level 1 - Group by 수행 시 생성되는 표준 집계.
    Level 2 - DEPT_NAME별 모든 EMP_NAME의 소계.
    Level 3 - 총합계를 나타내는 마지막 1행.

    -- 
    Rollup(A,B)
    A별 B별 합계
    A별 합계
    총합계

    Group by A Rollup(B)
    A별 B별 합계
    A별 합계

    Group by Rollup(A), B = Group by B Rollup(A)
    B별 A별 합계
    B별 합계

    Rollup(A,(B,C))
    A별 (B,C)의 합계
    A별 합계
    총합계

    Group by Rollup(A), Rollup(B)
    A별 B별 합계
    B별 A별 합계
    총합계
    ```

- - - 

### 2. CUBE
- ROLLUP에 비해 CUBE는 한층 더 결합 가능한 모든 값에 대하여 다차원 집계를 생성한다.
- 인수 순서가 바뀌어도, 수행 결과는 같다.
- (연산이 많아 시스템에 부담을 줌으로 유의해서 사용한다.)
  - ```sql 
    -- CUBE 예제 쿼리
    SELECT A2.DEPT_NAME 
         , A1.EMP_NAME
         , SUM(A3.SALARY) AS SALARY
      FROM TA_EMP A1 INNER JOIN TA_DEPT A2 ON A1.DEPT_CODE = A2.DEPT_CODE
                     INNER JOIN TA_SALARY A3 ON A3.EMP_CODE = A1.EMP_CODE   
     WHERE A3.YYYYMM = '201803'
     GROUP BY CUBE(DEPT_NAME, EMP_NAME) -- CUBE(A1.EMP_NAME),A2.DEPT_NAME 
     ORDER BY A2.DEPT_NAME,
              A1.EMP_NAME;

    ```
  - ```sql
    -- CUBE 예제 실행결과
    DEPT_NAME          EMP_NAME          SALARY
    ----------------   ---------------   ------------
    생산1팀　　　　　　　김생각　　　　　　　1402721      > Level 1
    생산1팀　　　　　　　안창호　　　　　　　1488146
    생산1팀　　　　　　　윤봉길　　　　　　　1444802
    생산1팀　　　　　　　　　　　　　　　　　4335669       > Level 2
    생산2팀　　　　　　　안익태　　　　　　　1532791
    생산2팀　　　　　　　안중근　　　　　　　1578775
    생산2팀　　　　　　　　　　　　　　　　　3111566       > Level 2
    총무부 　　　　　　　홍길동　　　　　　　1210000
    총무부 　　　　　　　홍길순　　　　　　　1246300
    총무부 　　　　　　　　　　　　　　　　  2456300       > Level 2
    회계팀 　　　　　　　김구　　　　　　　  1361864
    회계팀 　　　　　　　유관순             1322199
    회계팀　　　　　　　 홍길영             1283689
    회계팀　　　　　　　　　　　　　　　　　 3967752       > Level 2
                       김구　　　　　　　  1361864      
                       김생각　　　　　　　1402721
                       안익태　　　　　　　1532791
                       안중근             1578775
                       안창호             1488146
                       유관순             1322199
                       윤봉길             1444802
                       홍길동             1210000
                       홍길순             1246300
                       홍길영             1283689       > Level 3
                                      　 13871287       > Level 4
    --
    CUBE(A,B)
    A별  B별 합계
    A별 합계
    B별 합계
    총합계

    ```

- - - 

### 3. GROUPING SETS
- 표시된 인수들에 대한 개별 집계를 구할 수 있으며, ROLLUP인수의 계층구조와 달리 평등한 관계라 순서에 상관없이 동일한결과가 나온다.
- 마찬가지로 인수 순서가 바뀌어도 출력 결과는 같다.
  - ```sql 
    -- GROUPING SETS 예제 쿼리
    SELECT A2.DEPT_NAME 
         , A1.EMP_NAME
         , SUM(A3.SALARY) AS SALARY
      FROM TA_EMP A1 INNER JOIN TA_DEPT A2 ON A1.DEPT_CODE = A2.DEPT_CODE
                     INNER JOIN TA_SALARY A3 ON A3.EMP_CODE = A1.EMP_CODE   
     WHERE A3.YYYYMM = '201803'
     GROUP BY GROUPING SETS(DEPT_NAME, EMP_NAME) -- GROUPING SETS( EMP_NAME,() ), DEPT_NAME
     ORDER BY A2.DEPT_NAME,
              A1.EMP_NAME;

    ```
  - ```sql
    -- GROUPING SETS 예제 결과화면
    DEPT_NAME            EMP_NAME          SALARY
    ----------------     -------------     -----------
    생산1팀                                 4335669
    생산2팀                                 3111566
    총무부                                  2456300
    회계팀                                  3967752
                          김구　            1361864
                          김생각            1402721
                          안익태            1532791
                          안중근            1578775
                          안창호            1488146
                          유관순            1322199
                          윤봉길            1444802
                          홍길동            1210000
                          홍길순            1246300
                          홍길영            1283689
    --
    GROUPING SETS(A,B)
    A별 합계
    B별 합계
    ```
- - - 
 
> 참고사이트

http://www.gurubee.net/lecture/2381 

https://androphil.tistory.com/166

https://jeong-pro.tistory.com/41

https://blog.naver.com/gmanf77/221509768329