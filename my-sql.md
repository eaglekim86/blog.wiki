# 데이터 타입
컬럼의 데이터 타입과 길이를 선정할 때 가장 주의해야 할 사항은 다음과 같다.
- 저장되는 값의 성격에 맞는 최적의 타입을 선정
- 가변 길이 칼럼은 최적의 길이를 지정
- 조인 조건으로 사용되는 칼럼은 똑같은 데이터 타입을 선정

무분별하게 칼럼의 길이가 크게 선정되면 디스크의 공간은 물론 메모리나 CPU자원도 함께 낭비된다.
또한 그로 인해 SQL의 선응이 저하된다.

칼럼의 타입이 잘못 선정되거나 실이가 너무 부족하다면 서비스 도중에 스키마 변경이 필요할 수도 있다.
그런데 스키마 변경 작업은 서비스 중지나 읽기 전용 모드로의 전환 작업이 필요해질 수도 있다.
데이터 타입의 길이는 너무 넉넉하게 선택해도 문제가 되고, 부족하게 선택해도 문제가 된다.
항상 실제로 저장되는 값의 성격을 정확히 분석하고 최적의 타입과 길이를 선정하는 것이 중요하다.


## 15.1 문자열(CHAR와 VARCHAR)
### 15.1.1 저장 공간
CHAR와 VARCHAR의 가장 큰 공통점은 문자열을 저장할 수 있는 데이터 타입이라는 점이고, 가장 큰 차이는 고정 길이인지
가변 길이인지 여부다. 

- 고정 길이는 실제 입력되는 컬럼의 길이에 따라 사용하는 저장 공간의 크기가 변하지 않는다. CHAR타입은 이미 저장 공간의
크기가 고정적이다. 실제 저장된 값의 유효 크기가 얼마인지 별도로 저장할 필요가 없으므로 추가 공간이 필요하지 않다.
- 가변 길이는 최대로 저장할 수 있는 값의 길이는 제한돼 있지만, 그 이하 크기의 값이 저장되면 그 만큼 저장공간이 줄어든다.
하지만 VARCHAR 타입은 저장된 값의 유효 크기가 얼마인지 별도로 저장해 둬야 하므로 1~2바이트의 저장 공간이 추가로 더 필요하다.

하나의 글자를 저장하기 위해 CHAR(1)과 VARCHAR(1)타입을 사용할 때 실제 사용되는 저장 공간의 크기는 사용하는 문자집합에 따라 실제 저장 공간은 1-3바이트까지 사용하게 된다. VARCHAR타입에 저장될 때는 문자열의 길이를 관리하기 위한 1-2바이트의 공간을 추가적으로 더 사용하게 된다.
VARCHAR 타입은 길이가 255바이트 이하이면 1바이트만 사용하고 타입의 길이가 255바이트 이상으로 설정되면 2바이트를 길이를 저장하는데 사용한다. VARCHAR 타입의 길이는 2바이트로 표현할 수 있는 최대길이 65,536 이상으로 설정할 수 없다.

#### 주의
> MySQL에서는 하나의 레코드에서 TEXT와 BLOB를 제외한 컼ㄹ럼의 전체 크기가 65KB를 초과할 수 없다. 만약 테이블에 VARCHAR 타입의 컬럼 하나만 있다면 이 VARCHAR 타입은 최대 64KB 크기의 데이터를 저장할 수 있지만 이미 다른 컬럼에서 40KB를 사용하고 있다면 VARCHAR 타입은 24KB만 사용할 수 있다. 이때 24KB를 초과하는 크기의 VARCHAR 타입을 생성하려고 하면 에러가 발생하거나 자동으로 VARCHAR 타입이 TEXT로 대체된다.

CHAR 타입과 VARCHAR 타입을 결정할 때 가장 중요한 판단 기준은 다음과 같다.
- 저장되는 문자열의 길이가 대개 비슷한가?
-  컬럼의 값이 자주 변경되는가?

문자열의 값의 길이가 항상 일정하다면 CHAR를 사용하고 가변적이라면 VARCHAR를 사용하는 것이 일반적이다. 

MySQL에서 CHAR나 VARCHAR 뒤에 지정하는 숫자는 그 컬럼의 바이트 크기가 아니라 문자의 수를 의미한다. 즉 CHAR(10 또는 VARCHAR(10)으로 컬럼을 생성하면 10바이트의 저장공간이 아니라 10글자(문자)를 저장할 수 있는 공간을 의미한다.

- 일반적으로 영어를 포함한 서구권 언어는 각 문자가 1바이트를 사용하므로 10바이트를 사용한다.
- 한국어나 일본어와 같은 아시아권 언어는 각 문자가 최대 2바이트를 사용하므로 20바이트를 사용한다.
- UTF8과 같은 유니코드는 최대 3바이트까지 사용하므로 30바이트까지 사용할 수 있다.

#### 주의
> 사실 UTF-8은 저장하는 문자에 따라 최소 1바이트부터 최대 4바이트까지 사용할 수 있다.
주로 4바이트를 사용하는 문자는 확장 문자로 구분하기도 한다. 하지만 MySQL 5.1버전까지는 UTF-8의 모든 문자를 저장할 수 있는 것이 아니라 3바이트를 사용하는 UTF-8 문자까지만 저장할 수 있었다. 그 밖의 4바이트까지 사용하는 UTF-8 문자를 MySQL 5.1이하의 버전에서 저장하려고 하면 "알 수 없는 문자"라는 에러가 출력된다. 대표적으로 애플의 스마트폰의 운영체제인 iOS 5.x의 그림문자나 최신의 안드로이드에서 사용되는 문자 중에는 4바이트까지 사용하는 UTF-8 문자가 있어서 자주 이런 문제의 원인이 되기도 한다. 4바이트를 사용하는 UTF-8 문자는 MySQL 5.5이상의 버전에서부터 사용할 수 있으므로 필요하다면 MySQL 5.1보다는 MySQL 5.5를 사용하자.

#### 문자타입
![문자타입](https://oss.navercorp.com/vss/real-mysql/blob/master/images/ch_15_01.png)

### 15.1.2 비교 방식
MySQL에서 문자열 컬럼을 비교한ㄴ 방식은 CHAR와 VARCHAR가 거의 같다. CHAR타입의 컬럼을 SELEECT를 실행했을 때 다른 DBMS처러 사용되지 않는
공간에 공백 문자가 채워져 나오지 않는다. 그리고 MySQL에서는 CHAR 타입이나 VARCHAR 타입을 비교할 때 컬럼 값의 뒷쪽에 붙은 공백 문자는 모두 제거하고
비교를 수행한다.

```sql
MySQL> SELECT 'ABC' = 'ABC   ' AS is_equal;
--------------
|         1  |  TRUE
--------------

MySQL> SELECT 'ABC' = ' ABC' AS is_equal;
--------------
|         0  |  FALSE
--------------
```

문자열 비교방식에서 예외적으로 LIKE를 사용한 문자열 패턴 비교에서는 공백 문자가 유효 문자로 취급된다.

```sql
MySQL> SELECT 'ABC   ' like 'ABC' AS is_same_pattern;
--------------
|         0  |  FALSE
--------------

MySQL> SELECT '   ABC' like ' ABC' AS is_same_pattern;
--------------
|         0  |  FALSE
--------------

MySQL> SELECT 'ABC   ' like 'ABC%' AS is_same_pattern;
--------------
|         1  |  TRUE
--------------
```

### 15.1.3 문자 집합(캐릭터 셋)

MySQL 서버에서 각 테이블의 컬럼은 모두 서로 다른 문자집합을 사용해 문자열 값을 저장할 수 있다.
문자 집합은 문자열을 저장하는 CHAR, VARCHAR, 그리고 TEXT 타입의 컬럼에만 설정할 수 있다.
MySQL 에서는 최종적으로 컬럼 단위로 문자집합을 관리하지만 관리의 편의를 위해 MySQL서버와 DB, 그리고 테이블 단위로 기본 문자집합을 설정할 수 있게 기능을 제공한다. 즉 테이블의 문자집합을 UTF-8로 설정하면 컬럼의 문자집합을 별도로 지정하지 않아도 해당 테이블에 속한 컬럼은 UTF-8문자 집합을 사용한다. 물론 테이블의 기본 문자집합이 UTF-8이라 하더라도 각 칼럼에 대해 문자집합을 EUC-KR이나 ASCII등을 별도 지정할 수도 있다.

```sql
SHOW CHARACTER SET;
```
![문자집합](http://www.mysqltutorial.org/wp-content/uploads/2013/05/mysql-character-sets.png)

MySQL에서 설정 가능한 Character set 관련 변수들은 아래와 같은 것들이 있다.
- #### character_set_system (설정 불가능 변수) 
  - MySQL 서버가 Identifier를 저장할 때 사용하는 Character set이며, 이 값은 섧정 불가능하고 항상 utf8로 설정되어 있다
- #### character-set-server
  - MySQL 서버의 기본 Character set
- #### character_set_client
  - MySQL 클라이언트의 기본 Character set
- #### character_set_connection
  - 쿼리 문장에서 인트로듀서가 없는 리터럴 또는 Number를 String으로 변환할 때 사용하는 Character set
- #### character_set_database
  - MySQL 데이터베이스의 Default Character set
- #### character_set_filesystem 
  - LOAD DATA INFILE ... 또는 SELECT ... INTO OUTFILE 문장이 실행될 때, 파일의 읽고 쓰기에 사용되는 Character set
- #### character_set_results
  - MySQL 서버가 쿼리의 처리 결과를 클라이언트로 보낼 때 사용하는 Character set

#### 클라이언트로부터 쿼리를 요청했을 때의 문자집합 변환
쿼리 실행 요청시 사용자가 요청한 쿼리 문장은 현재 character_set_client인데,
MySQL 서버는 이 쿼리 문장의 문자 셋을 character_set_connection 으로 변환 후 실행한다.
만약, character_set_client와 character_set_connection이 동일할 경우 변환 없다.

SQL문장에서 별도로 문자집합을 설정하는 지정자 "인트로듀서"를 아래와같이 사용할 수 있다.

```sql
SELECT first_name FROM employees WHERE first_name = 'Smith';
SELECT first_name FROM employees WHERE first_name = _latin1'Smith';
```

#### 처리 결과를 클라이언트로 전송할 때의 문자집합 변환
쿼리 결과 전송시 컬럼의 문자셋이 Latin2인데, character_set_results가 Latin1이라면
MySQL 서버는 컬럼의 값을 Latin2에서 Latin1으로 변환해서 리턴하며,
만약, 컬럼과 Character_set_results가 동일한 문자셋이면 변환 없다.

아래처럼 시스템 설정 변수를 변경할 수도 있다.

```sql
SET character_set_client = 'utf8';
SET character_set_results = 'utf8';
SET character_set_connection = 'utf8';
SET names 'utf8';
CHARSET utf8;
```

#### 문자집합의 적용 범위 및 클라이언틑와 서버 간의 문자집합 변환
![문자집합의 적용 범위 및 클라이언틑와 서버 간의 문자집합 변환](https://oss.navercorp.com/vss/real-mysql/blob/master/images/ch_15_01.png)

### 15.1.4 콜레이션(Collation)
Collation 은 텍스트 데이터를 정렬(ORDER BY)할 때 사용한다. 즉 text 계열 자료형에서만 사용할 수 있는 속성이다.

int 형 : 1500 < 1700  으로 명확하다.
date 형 : 2013-10-20 < 2015-12-20 으로 명확하다.
text 형 :
a 와  b  중 어느 것이 더 큰가?
a 와 A 중 어느 것이 더 큰가?
a 와 á 중 어느 것이 더 큰가?

#### 주로 많이 사용하는 collation 3가지 비교.
```sql
ORDER BY `text` ASC
```

- ##### utf8_bin (or utf8mb4_bin)
  - 바이너리 저장 값 그대로 정렬한다.
  - hex 코드(16진수)로 A 는 41, B 는 42, a 는 61, b 는 62 이기 때문에 다음 순서로 출력된다.

- ##### utf8_general_ci (or utf8mb4_general_ci)
  - 텍스트 정렬할 때 a 다음에 b 가 나타나야 한다는 생각으로 나온 정렬방식. 일반적으로 널리 사용된다.
  - 라틴계열 문자를 사람의 인식에 맞게 정렬한다.
  - 바이너리를 한번 가공한 것이다.

- ##### utf8_unicode_ci (or utf8mb4_unicode_ci)
  - general_ci 보다 조금 더 사람에 맞게 정렬한다.
  - 한국어, 영어, 중국어, 일본어 사용환경에서는 general_ci 와 unicode_ci 의 결과가 동일하다.
  - 뭔가 더 특수한 문자의 정렬 순서가 변경된다.  

```sql
SHOW COLLATION;
SHOW COLLATION LIKE 'latin1%';
```
![COLLATION](http://www.mysqltutorial.org/wp-content/uploads/2013/05/mysql-collation.png)

테이블을 생성할 때 문자집합이나 콜레이션을 적용하는 방법은 아래와 같다.
```sql
CREATE TABLE table_name(
   ...
)
CHARACTER SET character_set_name
COLLATE collation_name

또는

ALTER TABLE table_name(
  ...
)
CHARACTER SET character_set_name
COLLATE collation_name
```

### 15.1.5 문자열 이스케이프 처리
- \0 : 아스키(ASCII) NULL 문자(0x00)
- \' : 홑따옴표(')
- \" : 쌍따옴표(")
- \b : 백스페이스 문자
- \n : 개행 문자
- \r : 캐리지 리턴 문자
- \t : 탭 문자
- \\ : 백 슬래시 문자
- \% : 퍼센트 문자
- \_ : 언더 스코어 문자

## 15.2 숫자
숫자를 저장하는 타입은 크게 정확도에 따라 참값(Exact value data type)과 근사값 타입으로 나눌 수 있다.

- 참값은 소수점 이하 값의 유무에 관계없이 정확히 그 값을 유지하는 것을 의미하며 INTEGER를 포함해 INT로 끝나는
타입과 DECIMAL이 있다.
- 근사값은 흔히 부동소수점이라고 불리는 값을 의미하며, 처음 컬럼에 저장한 값과 조회된 값이 정확하게 일치하지
않고 최대한 비슷한 값을 관리하는 것을 의미하며 FLOAT과 DOUBLE이 있다.

값이 저장되는 포맷에 따라 십진표기법(DECIMAL)과 이진 표기법으로 나눌 수 있다.

- INTEGER나 BIGINT등 대부분의 숫자 타입은 모두 이진 표기법을 사용한다. 
- 십진 표기법을 사용하는 타입은 DECIMAL 뿐이며, DECIMAL 타입은 금액(돈)처럼 정확하게 소수점까지 관리돼야 하는 값을
 저장할 때 사용한다.

### 15.2.1-3 정수, 부동 소수점, DECIMAL
![숫자](http://www.mysqltutorial.org/wp-content/uploads/2013/05/mysql-collation.png)

### 15.2.4 정수 타입의 칼럼을 생성할 때의 주의사항
부동소수점이나 DECIMAL타입을 이요해 칼럼을 정의할 때는 타입의 이름 뒤에 괄호로 정밀도를 표시하는 것이 일반적이다. 
무동 소스점(FLOAT, DOUBLE)이나 고정소수점이 아닌 정수타입을 생성할 때도 똑같이 BIGINT(10)과 같이 괄호로 값의 크기를 명시할 수 있는 문접도 지원된다.
하지만 정수타입 뒤의 길이 지정은 ZEROFILL 옵션이 없으면 아무런 의미가 없다. 이 옵션이 사용되면 자동으로 그 칼럼의 타입은 양의 숫자만 저장할 수 있는 UNSIGNED 타입이 되어 버리기 때문에 주의해야한다.

### 15.2.5 자동 증가(AUTO_INCREMENT) 옵션 사용
테이블의 프라이머리 키를 구성하는 컬럼의 크기가 너무 크거나 프라이머리 키로 사용할 만한 컬럼이 없을 때는 숫자 타입의 컬럼
에 자동 증가 옵션을 사용해 인조 키를 생성할 수 있다. MySQL 서버의 auto_increment_increment와 auto_increment_offset 시스템
설정을 이용해 auto_increment 컬럼의 자동 증가 값을 변경할 수 있다.

- MyISAM 스토리지 엔진을 사용하는 테이블에서는 자동 증가 옵션의 사용된 컬럼이 프라이머리 키나 유니크 키의 아무 위치에나 사용될 수 있다.
- InnoDB 스토리지 엔진을 사용하는 테이블에서는 반드시 auto_increment 컬럼이 프라이머리 키나 유니크 키 중 적어도 하나의 인덱스에서는
제일 앞에 위치해야 한다.

## 15.3 날짜와 시간
![날짜](http://www.mysqltutorial.org/wp-content/uploads/2013/05/mysql-collation.png)

### 15.3.1 TIMESTAMP 타입의 옵션
MySQL 서버에는 여러 가지 타임 존 설정 방법이 있다.

- 시스템 타임 존
  - 서버가 시작될 때에, 서버는 호스트 머신의 타임 존을 알아 내려고 시도하며 그것을 사용해서 system_time_zone 시스템 변수를 설정한다. 이 값은 설정 후에는 변경되지 않게 된다.
- 서버의 현재 타임 존
  - 글로벌 time_zone 시스템 변수는 서버가 현재 동작하면서 사용하고 있는 타임 존을 나타낸다. time_zone의 초기 값은 'SYSTEM'이며, 이것은 서버의 타임 존이 시스템 타임 존과 동일하다는 것을 나타낸다. 
초기 값은 --default-time-zone=timezone 옵션을 사용해서 확정적으로 지정할 수가 있다. 여러분이 SUPER 권한을 가지고 있다면, 런타임 시에 아래의 명령문을 사용해서 글로벌 값을 설정할 수가 있다:
```sql
mysql> SET GLOBAL time_zone = timezone;
```
- 접속 별 타임 존. 접속하는 각 클라이언트는 자신만의 타임 존을 가지고 있는데, 이것은 세션 time_zone 변수에 의해 지정된다. 초기에는, 세션 변수는 그 값을 글로벌 time_zone 변수에서 가져 오지만, 클라이언트는 아래의 명령문을 사용해서 자신만의 고유 타임 존으로 변경할 수가 있다.
```sql
mysql> SET time_zone = timezone; 
```

글로벌 및 클라이언트-특성 타임 존의 현재 값은 아래와 같이 얻을 수가 있다.
```sql
mysql> SELECT @@global.time_zone, @@session.time_zone;
```
timezone 값은 스트링으로 주어지며 '+10:00' 또는 '-6:00'와 같이 UTC오프셋을 가리키게 된다. 만약에 mysql 데이터 베이스에 타임 존 정보 테이블이 이미 존재한다면, 'Europe/Helsinki', 'US/Eastern', 또는 'MET'와 같은 네임드 타임 존 형태로도 값을 줄 수가 있다. 'SYSTEM'은 사용하는 타임 존이 시스템 타임 존과 동일한 것임을 가리킬 때 사용한다. 타임 존 이름은 대소 문자를 구분하지 않는다.

### 15.3.2 타입존 등록 및 사용

리눅스나 솔라리스 같은 유닉스 계열의 운영체제나 맥 OS X 운영체제는 자체적인 타임존 정보를 가지고 있는데, 이러한 타임존 정보를 mysql_tzinfo_to_sql이라는 MySQL 유틸리티를 이용해 타임존으로 등록할 수 있다.

```sql
shell> mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root mysql
mysql> SELECt name FROM time_zone_name; 
+----------------------+
| name                 |
+----------------------+
| America/Los Angeles  |
| Asia/Seoul           |
| UTC                  |
+----------------------+
```

한국의 서울 시간을 미국의 로스엔젤레스 시간으로 변환하는 예제
```sql
mysql> SELECT CONVERT_TZ('2011-06-30 11:00:00', 'Asia/Seoul', 'America/Los Angeles') AS losangeles_time;
+----------------------+
| losangeles_time      |
+----------------------+
| 2011-06-29 19:00:00  |
+----------------------+
```

타임존 이름과 정보가 없다면 다음과 같이 변경도 가능하다.
```sql
mysql> SET time_zone='-08:00';
```

## 15.4 ENUM과 SET
### 15.4.1 ENUM
ENUM 타입은 반드시 하나의 값만 저장할 수 있다.
가장 큰 용도는 코드화된 값을 관리하는 것이다.

테이블 생성
```sql
mysql> create table enum_test ( numbers ENUM('0' , '1' , '2' ));
mysql> desc enum_test;
+---------+-------------------+------+-----+---------+-------+
| Field   | Type              | Null | Key | Default | Extra |
+---------+-------------------+------+-----+---------+-------+
| numbers | enum('0','1','2') | YES  |     | NULL    |       |
+---------+-------------------+------+-----+---------+-------+
1 row in set (0.01 sec)
```

테이블에 enum 값 넣기
```sql
mysql> insert into enum_test(numbers) values (2), ('2') , ('3') ,('4') ,   (NULL);
mysql> select * from enum_test;
+---------+
| numbers |
+---------+
| 1       |
| 2       |
| 2       |
|         |
| NULL    |
+---------+
5 rows in set (0.00 sec)
```

- ENUM 에 무효한 값을 삽입하면 빈 문자열 "" 이 삽입된다. 
  - 위의 insert into enum_test(numbers) values ('4') 의 경우 '4' 값은 1. 번의 테이블작성시 지정한 허용 값에 포함되어 있지 않음. 따라서 '4' 를 삽입하려 하면 3. 번의 결과의 4번째 행처럼 빈문자열 "" 이 삽입.
- insert into enum_test(numbers) values (2) 처럼 숫자를 삽입하면 ENUM 의 허용 리스트의 인덱스값으로 인식된다.

### 15.4.2 SET
SET타입도 문자열 값을 정수 값으로 맵핑해서 저장하는 방식은 똑같다. SET과 ENUM의 차이는 SET은 하나의 컬럼에 1개 이상의 값을 저장할 수 있다는 점이다.

```sql
mysql> CREATE TABLE set_test( 
            season SET('SPRING' ,'SUMMER' , 'FALL' ,'WINTER' )
                            );
Query OK, 0 rows affected (0.05 sec)

+----------+----------+---------+
| 요소      | 10진값   | 2진값    |
+----------+----------+---------+
| SPRING   |        1 |   0001  |
| SUMMER   |        2 |   0010  |
| FALL     |        4 |   0100  |
| WINTER   |        8 |   1000  |
+----------+----------+---------+

인서트
mysql> INSERT INTO set_test VALUES 
                ('SPRING,SUMMER,FALL,WINTER') , 
                ('SPRING,SUMMER') ,
                ('SPRING') ,
                ('SUMMER') ,
                ('FALL') ,
                ('WINTER');
Query OK, 6 rows affected (0.00 sec)
Records: 6  Duplicates: 0  Warnings: 0

mysql> select * from set_test;
+---------------------------+
| season                    |
+---------------------------+
| SPRING,SUMMER,FALL,WINTER |
| SPRING,SUMMER             |
| SPRING                    |
| SUMMER                    |
| FALL                      |
| WINTER                    |
+---------------------------+
6 rows in set (0.00 sec)


mysql> select * , season+0 as decimals from set_test;
+---------------------------+----------+
| season                    | decimals |
+---------------------------+----------+
| SPRING,SUMMER,FALL,WINTER |       15 |
| SPRING,SUMMER             |        3 |
| SPRING                    |        1 |
| SUMMER                    |        2 |
| FALL                      |        4 |
| WINTER                    |        8 |
+---------------------------+----------+
6 rows in set (0.00 sec)


mysql> select * from set_test where season& 9;
+---------------------------+
| season                    |
+---------------------------+
| SPRING,SUMMER,FALL,WINTER |
| SPRING,SUMMER             |
| SPRING                    |
| WINTER                    |
+---------------------------+
4 rows in set (0.02 sec)

위에서 9 값은 1 + 8 이 된다. 즉  SPRING 과 WINTER 의 값을 더한 값이다.
따라서 테이블에서 SPRING 과 WINTER 값이 포함된 행들을 뽑아내면 된다.

함수 find_in_set()을 사용하는 방법.

mysql> select * from set_test where find_in_set('SPRING',season)>0;
+---------------------------+
| season                    |
+---------------------------+
| SPRING,SUMMER,FALL,WINTER |
| SPRING,SUMMER             |
| SPRING                    |
+---------------------------+
3 rows in set (0.02 sec)

LIKE 를 사용하는 방법.
mysql> select * from set_test where season LIKE '%SPRING%';
+---------------------------+
| season                    |
+---------------------------+
| SPRING,SUMMER,FALL,WINTER |
| SPRING,SUMMER             |
| SPRING                    |
+---------------------------+
3 rows in set (0.00 sec)


mysql> select * from set_test where season = 'SPRING,SUMMER';
+---------------+
| season        |
+---------------+
| SPRING,SUMMER |
+---------------+
1 row in set (0.00 sec
```

set 타입을 사용하면 여러가지 장점을 살릴수 있다.

100 과 같은 비트단위는 문자형 타입으로 결정하려면 CHAR(50) 또는 VARCHAR(50) 으로 지정해야 하는데 크기가 50 Bytes라서
부적절한 반면 숫자형 타입으로 결정하려면 BIGINT(50) UNSIGNED ZEROFILL 으로 해야하는데 이때는 크기가 8 Bytes다.

숫자형 타입으로 또한 DOUBLE 형도 가능하는데 이들 숫자형 타입은 모두 좀 알아보기가 힘들다는 단점이 있다.
따라서 제일 적절한 타입은 SET 타입으로 64개의 리스트 즉, 최대 2^64 이라는 경우의 수를 만들 수 있다.
크기는 숫자형타입과 마찬가지로 리스트 개수(L) 이 32 < L < 64 이면 8 Bytes다.

SET 타입의 장점으로는 그 리스트를 bit 형 숫자 또는 문자열 모두 또는 이들 두개의 조합으로도 가능하기 때문에 잘 구성하면 테이블에서 직접 눈으로 쉽게 판별할수도 있다.

예를들어, 위의 경우라면 colanme SET('1','2','3','4','5',...) DEFAULT ...
또는
colanme SET('1','2','4','8','16',...) DEFAULT ...       <---- bit
또는
colanme SET('1st','2st','3st','4st','5st',...) DEFAULT ...
또는
colanme SET('a','b','c','d','e',...) DEFAULT ...
...
등등 여러가지 형태로 가능하고 실제로 이들은 내부적으로 모두 두번째 예인 비트단위로 DB 에 저장된다.
4번째의 경우라면
a => 1 
b => 2
c => 4
d => 8
e => 16

이와같이 내부는 실제의 문자나 문자열로 연산하지 않고 오른쪽의 비트단위인 숫자로 증가하면서 저장되고 숫자형으로 비교하기 때문에 상당히 빠른다는 장점이 있다.

ENUM 은 1씩 증가하고 택일이지만, SET 타입은 비트 단위로 증가하고 다중선택이 가능하다. 크기는 ENUM 이 더 작음.

SET 타입의 자료입력은 아래와 같이 가능하다.
INSET INTO SET ... colname = 'a';
INSET INTO SET ... colname = 'a,b';
INSET INTO SET ... colname = 'b,a'; // 순서가 바뀌면 a,b 순서로 자동으로 저장
INSET INTO SET ... colname = 'd,e';
INSET INTO SET ... colname = 'b,c,d';

이들을 각각
'a'     => 1
'a,b'   => 1 + 2 = 3
'd,e'   => 8 + 16 = 24
'b,c,d' => 2 + 4 + 8 = 14

이렇게 내부적인 비트단위로 저장되고 연산되며, 출력은 비트단위의 숫자가 아닌 원래의 저정한 형태의 자료형으로 출력된다.
검색부분에 대해서도 숫자형 BIGINT 와 같이 숫자형 연산도 가능할 뿐더러 문자열 비교도 가능.

BININT 같은 경우도 LIKE 와 같은 문자열 비교 연산도 가능하지만 잘못된 결과가 나올 수 있는 반면 SET 타입은 문자열로도 취급가능하므로 LIKE 에 대한 잘못된 결과가 나오는 경우가 없다.

### 15.5 TEXT, BLOB
BLOB는 다양한 데이터 크기를 가질 수 있는 대형 바이너리 오브젝트이다. BLOB 타입으로는 TINYBLOB, BLOB, MEDIUMBLOB, 그리고 LONGBLOB가 있다. 각각의 타입들은 저장할 수 있는 최대 크기에서만 차이점을 가진다. 
TEXT 타입에는 TINYTEXT, TEXT, MEDIUMTEXT, 그리고 LONGTEXT가 있다. 이것들은 BLOB 타입들과 대응되며 동일한 최대 길이 및 스토리지 
요구 사항을 갖는다. 데이터가 저장되거나 추출되는 도중에는 TEXT 또는 BLOB 컬럼에 대해서 어떠한 문자 크기 변환도 일어나지 않는다.
 
BLOB 컬럼은 바이너리 스트링(바이트 스트링) 형태로 취급된다. TEXT 컬럼은 비-바이너리 스트링(문자 스트링) 형태로 취급된다. BLOB 컬럼은 문자 셋을 가지고 있지 않으며, 정렬 및 비교 연산은 컬럼 값에 있는 바이트의 숫자 값을 근거로 처리한다. TEXT 컬럼은 문자 셋을 
가지며, 문자 셋의 콜레션을 기반으로 값을 저장 및 비교하게 된다.
 
만일 TEXT 컬럼에 인덱스가 되어 있다면, 인덱스 엔트리 비교 연산은 마지막 부분에 스페이스가 패드 된다. 이것이 의미하는 것은, 만일 인덱스가 유니크 값을 요구한다면, 트레일링 스페이스의 숫자와 다른 값에 대해서는 중복-키 에러가 발생한다는 것을 말하는 것이다. 
예를 들면, 만일 테이블이 'a'를 가지고 있다면, 'a '를 저장하고자 하는 시도는 중복-키 에러를 발생시키게 된다. 이것은 BLOB 컬럼에 대해서는 적용되지 않는다.
 
서버가 스트릭트 모드를 구동하고 있지 않을 때, 만일 여러분이 데이터 타입의 최대 길이를 초과하는 BLOB 또는 TEXT 컬럼에 어떤 값을 할당하고자 한다면, 그 값은 지정된 길이에 맞게 잘려 진다(truncated). 만일 잘리게 되는 문자가 스페이스가 아니라면, 경고문이 나오게 
된다. 여러분은 경고가 아닌 에러가 발생하게끔 해서 그 값을 거부하도록 만들 수가 있다. 

대부분의 경우, 여러분은 BLOB 컬럼을 원하는 크기 만큼을 처리할 수 있는 VARBINARY 컬럼으로 생각을 할 수가 있다. 비슷하게, TEXT 컬럼에 대해서도 VARCHAR 컬럼 형태로 생각할 수가 있다. BLOB 및 TEXT는 아래와 같은 방식에서는 VARBINARY 및 VARCHAR과 차이가 나타난다.
데이터를 저장 또는 추출할 때에는 BLOB 및 TEXT 컬럼에 대해서는 트레일링-스페이스 삭제를 할 수가 없다. MySQL 5.0.3 이전 버전의 경우, 
이것은 VARBINARY 및 VARCHAR과 차이가 있는데, 그 이유는 트레일링 스페이스가 데이터를 저장할 때 삭제되기 때문이다.
TEXT는 비교 연산을 할 때 비교되는 오브젝트에 맞도록 스페이스가 확장되는데, 이것은 CHAR 및 VARCHAR과 동일하다는 것을 주의한다.

BLOB 및 TEXT 컬럼에 있는 인덱스의 경우, 반드시 인덱스 프리픽스(prefix) 길이를 지정해 주어야 한다. CHAR 및 VARCHAR의 경우, 프리픽스 길이는 옵션 사항이다. 

BLOB 및 TEXT 컬럼은 DEFAULT 값을 가질 수가 없다. LONG 및 LONG VARCHAR은 MEDIUMTEXT 데이터 타입에 매핑된다. 이것은 호환성을 위한 기능이다. 만일 여러분이 BINARY 속성을 TEXT 데이터 타입과 함께 사용한다면, 그 컬럼은 컬럼 문자 셋에 대한 바이너리 콜레션을 할당 받게 된다.
 
MySQL Connector/ODBC은 BLOB 값을 LONGVARBINARY 형태로 정의하고 그리고 TEXT 값에 대해서는LONGVARCHAR 형태로 정의한다.
 
BLOB 및 TEXT 값을 매우 크게 할 수가 있기 때문에, 이것을 사용하는 데에는 몇 가지 제약 사항이 있게 된다.
컬럼의 맨 처음 max_sort_length 바이트만이 정렬 될 때 사용된다. max_sort_length의 디폴트 값은 1024 이다. 이 값은 mysqld 서버를 시작할 때 --max_sort_length=N 옵션을 사용해서 변경 시킬 수가 있다.

서버의 런 타임시에 max_sort_length의 값을 증가 시킴으로써 정렬 또는 그룹 연산 중에 보다 많은 바이트가 의미를 가질 수 있도록 만들 수가 있다. 모든 클라이언트는 자신의 세션 max_sort_length 변수의 값을 변경 시킬 수가 있다.

```sql
mysql> SET max_sort_length = 2000;
mysql> SELECT id, comment FROM t ORDER BY comment;
```
max_sort_length 바이트 보다 큰 바이트를 의미 있게 하고자 할 때 큰(long) 값을 가지고 있는 BLOB 또는 TEXT 컬럼 상에서 GROUP BY 또는 ORDER BY를 사용할 수 있는 또 다른 방법은 컬럼의 값을 고정-길이 오브젝트로 변환하는 것이다. 
이렇게 하는 표준 방식은 SUBSTRING() 함수를 사용하는 것이다. 
예를 들면, 아래의 명령문은 정렬을 하기 위해서 comment 컬럼에서 2000 바이트를 가져 오도록 만든다.

```sql
mysql> SELECT id, SUBSTRING(comment,1,2000) FROM t ORDER BY SUBSTRING(comment,1,2000);
```
BLOB 또는 TEXT 오브젝트의 최대 크기는 자신들의 타입에 의해 결정되지만, 클라이언트와 서버간에 전달할 수 있는 실제 최대 크기는 사용 가능한 메모리의 크기와 통신 버퍼의 크기에 달려 있다. max_allowed_packet 변수의 값을 변경해서 메시지 버퍼의 크기를 변경 시킬 수는 있으나, 이러한 변수 값 조정은 클라이언트 및 서버 양쪽 모두에서 해야 한다. 예를 들면, mysql 및 mysqldump는 모두 클라이언트 
쪽의 max_allowed_packet 값을 변경 시킨다. 

각각의 BLOB 또는 TEXT 값은 별도로 할당된 오브젝트에 의해 표현 된다. 
이것은 다른 모든 데이터 타입과는 반대인데, 그 이유는 테이블이 오픈될 때 스토리지가 컬럼 별로 한번씩 할당되기 때문이다.
어떤 경우에는, 미디어 파일과 같은 바이너리 데이터를 BLOB 또는 TEXT 컬럼에 저장하는 것이 바람직할 때가 있다. 여러분은 이러한 데이터를 처리하는데 있어서 MySQL의 스트링 처리 함수를 사용하는 것이 유용하다는 점을 알게 될 것이다. 

### 15.6 공간(Spatial) 데이터 타입
MySQL에서는 공간데이터 관리를 위해 OpenGIS의 일부 기능을 지우너한다. 공간 데이터라는 것은 요즘 흔히 사용되는 GPS를 이요한 위치 정보를 포함해 모든 좌표 형식의 데이터를 관리할 수 있는 개념이다.
예를 들어 장기 게임에서 각 말들은 장기판 위에서 각 위치를 가지게 되는데 이 정보들까지 모두 MySQL의 공간 데이터 타입으로 저장할 수 있다. 

![공간데이터](http://www.gurubee.net/imgs/expert/axiom/53.2.jpg)

![공간데이터](http://www.gurubee.net/imgs/expert/axiom/53.3.jpg)

#### 15.6.1 POINT 타입
가장 기본적인 데이터 타입이로 x와 y의 좌표만으로 구성된 하나의 점정보를 저장할 수 있는 데이터 타입 
POINT(x,y), GeomFromText(‘Point(x,y)’)로 데이터 생성가능

#### 15.6.2 LINESTRING 타입
하나의 직선 뿐 아니라 여러개의 꺽임이 있는 연결된 선도 모두 저장 가능 LINESTRUNG(), LintStringFromText() 로 데이터 생성가능

#### 15.6.3 POLYGON 타입
다각형(시작과 끝지점이 일치하는 닫히 도형)을 저장할 수 있는 데이터 타입

#### 15.6.4 GEOMETRY 타입
위의 모든 데이터 타입을 모두 포함하는 슈퍼타입. GIS 처럼 다양한 공간 정보를 저장하는 칼럼이 필요할때는 점이나 라인뿐 아니라 복잡하고 다양한 다각형 데이터가 담기는데 이때 이용하면 된다.
