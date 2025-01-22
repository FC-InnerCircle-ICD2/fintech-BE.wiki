## Github 브랜치 관리 전략

- 기본 리파지토리 구성은 feature → release → master (hotfix) 로 정한다.
1. ***feature*** : 티켓 단위로 구분된 작업단위의 브랜치
2. ***release*** : 본질적으로는 master 브랜치에 반영 전, 버저닝을 관리하는 브랜치로 사용하고 싶지만 MVP 단계에서, 또 현재 프로젝트 상황에서는 본 브랜치의 역할은 pull request 를 통한 코드 검증으로 제한함.
3. ***hotfix*** : 서비스 오픈 이후 버그 및 에러발생 시 hotfix 로 처리하는 브랜치. 해당 브랜치는 hotfix → master 로 바로 병합이 진행되며 hotfix 상황 처리 이후 하위 브랜치로 병합한다.
4. ***master*** : 실제 상용서버에 반영되는 브랜치.
- pull request 작성 시 백엔드 모든 인원을 viewer 로 설정한다.
- feature → release pull request 단계에서 1개의 reject 나 코멘트 없이 3개 이상의 approval 을 가질 시 release 로 merge 가 가능하다.
- release → master pull request 단계에서는, 이미 release pull request 에서 승인이 충분히 이루어졌다는 가정 하에  1개의 approval 을 가질 시 merge 가 가능하다.

---

## 코딩 컨벤션

- 패키지명 무조건 소문자
- 클래스명 파스칼 케이스
    - ex) AccountController 같은 네이밍 보다는 AccountRegisterController 같은 구체적으로 클래스명 네이밍 지향
- 객체 생성 시 에는 Factory Method 로 객체를 단순 생성
    
    ```kotlin
    class Person(val name: String) {
    	companion object {
    		fun from(name: String) {
    			return Presonse(name = name)
    		}
    	}
    }
    ```
- 포트, 유스케이스 - 행위를 담고 있어야 함 (동사) 추가
- Exception은 Common 모듈의 것을 사용
- 잔존 structure 패키지 제거
- 와일드 카드 import 지양
- 함수명 카멜 케이스
    - 최대한 함수의 행동을 명확히 표현할 수 있는 네이밍 지향
- LocalDateTime 소스 내에서는 kotlinx.datetime 만을 사용하는 것을 권장
    - 다만 kotlinx.datetime 에서 지원하지 않는 기능 필요 시 javaDateTime 으로 변경하여 사용
- LocalDateTime / LocalDate 변수명
    - Response DateTime 포맷은 통일이 좋을 것 같음 ‘yyyy-MM-dd’T’hh:mm:ss’
    - API 상 Response LocalDateTime 은 LocalDateTime .. ?! String 이 좋을 지 .. ?!
    - expiredDate (Date 타입일 때 )/ expiredDateTime (DateTime 데이터 타입일 때)
    - 타임존과 같이 내려주는 게 좋을 지 ? UTC 로만 다루는 게 좋을 지 논의가 필요할 것 같음
    - [[java.time.Instant](https://docs.oracle.com/javase/8/docs/api/?java/time/Instant.html)](https://docs.oracle.com/javase/8/docs/api/?java/time/Instant.html)
    - kotlinx.datetime.instant
    - https://kotlinlang.org/api/kotlinx-datetime/kotlinx-datetime/kotlinx.datetime/-instant/ ‘1709898983.123456789’
- 다양한 HttpStatusCode 사용 하기
    - ex) 409 Conflict, 204 No Content 등 다양한 Http 스펙에 맞는 다양한 코드 활용
- 함수에 파라미터 존재 시 named parameter 붙여주기
- ex)
    
    ```kotlin
    fun testMethod(name: String): String {
    	return "Test"
    }
    
    ...
    
    testMethod(
    	name = "Pay200", // parameter named parameter 붙여주기
    )
    ```
    
- Lint 는 git commit 시 pre-commit 으로 jmailen.kotlinte 린트 사용으로 통일
- 뒤에 세미콜론은 제거
- 첨부 파일
    - 코틀린 공식 코딩 컨벤션

https://kotlinlang.org/docs/coding-conventions.html

---

## DB 컨벤션

- db 이름도 스네이크 케이스
- 테이블 네이밍은 스네이크 케이스
- 컬럼 네이밍은 스네이크 케이스
- 테이블 생성 시 컬럼 comment 은 필수로
    - created_at, updated_at 같은 컬럼도 description 이 필요할까 ?
- default timezone - KST
    - 데이터 저장도 무조건 KST기준으로만 저장
- 컬럼 date time 저장 시 utc 타임존은 제거
    - ex) 시간 날짜 저장 시 ~at 으로 통일 하는 건 어떨까 ? (ex) created_at, expired_at)
    - (다른 타임존 저장 필요 시 created_datetime_kst 같은 것을 사용하면 어떨까 ? 사용은 지양)
    - date type 은 TimeStamp 만 존재 .. ?!
    - JPA audit
- db 명 / 테이블 명은 단수
- collate / collation 도 통일
    - ko_KR.UTF-8
- 인덱스 네이밍
    - jpa 에서 자동으로 생성 되는 네이밍 룰 가져감
    - `idx_[Column_Name]-[Column-Name]-[Column-Name]`

---

## 프로젝트 아키텍쳐 및 디렉토리 구조 설정

- Layerd Architecture (Prototye MVP)
    -

---

## 이름 컨벤션