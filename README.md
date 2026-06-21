# NetworkRoster-1.0.0

Minecraft Paper 플러그인 - Velocity 네트워크 전체 플레이어(위장닉 포함) 탭 자동완성 라이브러리.

## API 사용법

다른 플러그인에서 `NetworkRosterAPI` 를 통해 호출합니다.

```java
import com.example.networkroster.api.NetworkRosterAPI;

// 사용 가능 여부 확인
if (NetworkRosterAPI.isAvailable()) {
    // prefix 로 시작하는 표시명 목록 반환 (위장닉 우선, 없으면 실제닉)
    // excludeUUID: 결과에서 제외할 플레이어 UUID (보통 명령어 실행자 자신)
    List<String> suggestions = NetworkRosterAPI.complete(prefix, senderUUID);
}
```

## RosterEntry 구조

```java
public record RosterEntry(UUID uuid, String real, String fake, String server) {
    public boolean hasFake();     // 위장닉 보유 여부
    public String displayName();  // fake != null ? fake : real
}
```

## API 메서드 시그니처

```java
package com.example.networkroster.api;

public final class NetworkRosterAPI {
    // NetworkRoster 플러그인 활성화 여부
    public static boolean isAvailable();

    // 탭 자동완성용 표시명 목록 반환
    // - prefix: 입력 중인 문자열
    // - excludeUUID: 결과에서 제외할 UUID (자기 자신)
    // - 위장닉이 있는 플레이어는 위장닉으로 반환
    public static List<String> complete(String prefix, UUID excludeUUID);
}
```

## plugin.yml

```yaml
name: NetworkRoster
version: 1.0.0
main: com.example.networkroster.NetworkRoster
api-version: '26.1.2'
softdepend: [NicknamePlugin]
```

## Maven 의존성 추가 (로컬 system scope)

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>NetworkRoster</artifactId>
    <version>1.0.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/libs/NetworkRoster-1.0.0.jar</systemPath>
</dependency>
```

`libs/NetworkRoster-1.0.0.jar` 경로에 이 jar 를 배치하세요.

## 주의사항

- 이 플러그인은 Velocity 프록시와 Redis 를 통해 네트워크 전체 플레이어 정보를 동기화합니다.
- `NetworkRosterAPI.complete()` 는 현재 서버뿐 아니라 네트워크 전체 온라인 플레이어를 대상으로 합니다.
- 거래 플러그인에서 사용 시 10블록 이내 플레이어 UUID Set 으로 추가 필터링이 필요합니다.
