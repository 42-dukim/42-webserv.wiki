# webserv 코드 스타일 가이드

본 문서는 본 프로젝트의 코드 스타일과 네임스페이스 운영 원칙을 정리합니다.
표준은 C98을 기준으로 하며, 라우터 모듈 정비 과정에서 합의한 내용을 포함합니다.

## 네이밍 규칙
- 함수/변수: lowerCamelCase
  - 예: selectServer, bestLocationPrefix, percentDecode, isDir, safeUnder
- 타입/클래스/열거형: PascalCase
  - 예: Router, RouteDecision, Config, EpollManager
- 상수/매크로: UPPER_SNAKE_CASE
  - 예: BUFFER_SIZE, DEFAULT_INDEX
  - 추가적으로 문자열 상수 같은 경우는 `inline const char* FUCNTION()` 와 같이 인라인 함수로 선언
- 클래스 멤버 변수: `_` 접두 사용
  - 예: `_listen`, `_autoIndex`, `_client_max_body_size`
  - 예외: nginx 지시어를 직접 매핑하는 멤버는 snake_case 허용 (예: `_client_max_body_size`, `_server_name`)
- 헤더 가드: 최상위 모듈 + (필요한 서브디렉터리 1단계) + 파일명 + `_HPP`
  - <U>서브디렉터리</U>를 꼭 넣을지 여부는 파일명이 충분히 의미를 주느냐에 따라 결정
  - 예 1: `http/model/Packet.hpp` → `HTTP_MODEL_PACKET_HPP`
  - 예 2: `src/http/parser/state/BodyState.hpp` -> `HTTP_PARSER_BODYSTATE.HPP`
  - 예 3: `src/server/epoll/manager/EpollManager.hpp` -> `SERVER_EPOLL_MANAGER_HPP`
    - (`EPOLL`과 같이 파일 단어와 서브디렉터리 단어가 반복되면 생략 가능)

## 네임스페이스 규칙
- 모듈 최상위 네임스페이스만 사용: `router`, `server`, `config`, `http`
- 헤더(.hpp)에서는 `using namespace` 금지
- 구현(.cpp)에서는 반복 완화를 위해 제한적 using/별칭 허용
  - 예: `using router::Router;` 또는 `namespace r = router;`
  - 함수 스코프 내부에서만 사용하는 것을 권장
- 내부 헬퍼/상수는 .cpp 파일의 unnamed namespace로 캡슐화
– namespace 내부에서는 `HttpPacket`→`Packet`처럼 모듈명을 재반복 X

## 클래스/함수 선언과 시그니처
- 클래스 선언부(.hpp)에서는 멤버 함수의 파라미터 이름을 생략
  - 예: `void route(const HttpPacket&, const std::vector<Config>&, int) const;`
- 비기본형(포인터/참조 제외한 사용자 타입 등)이고 해당 객체를 수정하지 않는 인자는 `const &`로 받음
  - 예: `void setConfig(const Config&);`
- 기본형(정수형/실수형/열거형 등)은 값 전달 기본

## 파일/의존성 관리
- 모듈은 디렉토리 단위로 구분하여 개발 (`router/`, `server/`, `config/`, `http/` 등)
- 선언부(.hpp)는 선언에 필요한 최소 헤더만 포함 (가능하면 전방 선언 사용)
- 구현부(.cpp)는 실제 사용되는 헤더 포함
- 오로지 데이터 보유 역할의 클래스는 각 모듈의 `model/` 디렉터리에만 둔다
  - 예: `router/model/RouteDecision.hpp`, `config/model/Config.hpp`

## 설정(Config) 모듈 가이드
- 내부 멤버는 nginx 지시어 매핑을 반영한 snake_case 허용 (예: `_client_max_body_size`)
- 외부 공개 API는 camelCase 유지 (예: `getClientMaxBodySize()`)
- 가능한 한 세부 구조(`ConfigLocation` 등)를 외부로 노출하지 않고 전용 getter 제공
  - 예: `getLocationRoot(path)`, `getLocationIndex(path)`, `getLocationAllowMethods(path)`
- Validator 사용은 `config::Validator` 형태로 노출 가능

## 문자열/상수 관리
- 자주 사용되는 문자열 리터럴은 코드에 직접 "하드코딩"하지 않는다
  - 공용 상수로 중앙화하고, 필요한 경우 `inline const char*` 액세서 함수로 반환
  - 예: `inline const char* headerServerName() { return "Server"; }`
- 상태코드 문구(reason phrase) 등은 전용 변환 함수/테이블을 통해 관리

## 탭/들여쓰기/기타
- 탭 폭: 4
- 행 너비 제한은 강제하지 않지만, 가독성을 해치지 않도록 유지
- 헤더에서 전방 선언을 우선하고, 구현부에서 실제 헤더 포함