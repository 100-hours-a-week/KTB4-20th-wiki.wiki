<h2>1. 변경 개요</h2>
<ul>
<li><strong>대상:</strong> Access Token JWT 서명 알고리즘 및 Spring–FastAPI 인증 구조</li>
<li><strong>목적:</strong> 인증 구현과 키 관리 구조 단순화</li>
<li><strong>작성일:</strong> 2026-09-17</li>
</ul>
<h2>2. 기존 설계와 수정된 설계 비교</h2>

항목 | 기존 설계 | 수정된 설계
-- | -- | --
JWT 알고리즘 | RS256 | HS256
키 | 개인키로 서명, 공개키로 검증 | 하나의 Secret으로 서명·검증
공개키 제공 | JWKS endpoint 필요 | 불필요
사용자 인증·인가 | 여러 서버의 JWT 검증을 고려 | Spring에서만 처리
코드 변경 | RS256·JWKS 구현 예정 | HS256 JwtEncoder, JwtDecoder, SecurityFilterChain 구현


<p>변경 후 흐름:</p>
<ol>
<li>Spring이 로그인 사용자에게 HS256 Access Token을 발급한다.</li>
<li>frontend가 Spring API에 Access Token을 전달한다.</li>
<li>Spring이 토큰과 사용자 권한을 검증한다.</li>
</ol>
<p>현재 백엔드에는 JWT 구현 코드가 없으므로 기존 코드를 교체하는 것이 아니라 HS256 기준으로 새로 구현한다.</p>
<h2>3. 수정한 이유</h2>
<ul>
<li>사용자 JWT를 검증하는 서버가 Spring 하나이므로 RS256의 공개키 배포 구조가 필요하지 않다.</li>
<li>RS256은 개인키·공개키와 JWKS 관리가 필요해 현재 규모에 비해 복잡하다.</li>
</ul>
<h2>4. 변경 시 장점</h2>
<ul>
<li>키와 인증 설정이 단순해진다.</li>
<li>JWKS endpoint와 공개키 배포·캐시 구현이 필요 없다.</li>
<li>사용자 인증·인가 책임이 Spring으로 통일된다.</li>
</ul>
<h2>5. 변경 시 단점</h2>
<ul>
<li>HS256 Secret 보유자는 토큰을 생성할 수 있다.
<ul>
<li><strong>대응:</strong> Secret은 Spring에서만 관리한다.</li>
</ul>
</li>
<li>Secret 변경 시 기존 Access Token이 무효화된다.
<ul>
<li><strong>대응:</strong> Access Token 유효기간을 15분으로 유지한다.</li>
</ul>
</li>
<li>인증 서버가 분리되면 Secret 공유 문제가 발생한다.
<ul>
<li><strong>대응:</strong> 서버가 분리되는 시점에 비대칭 서명 방식 재도입을 검토한다.</li>
</ul>
</li>
</ul>
<h2>6. 결론</h2>
<p>현재 구조에서는 사용자 인증을 Spring에서만 처리하므로 RS256보다 HS256이 적합하다고 판단했다. Access Token 서명 알고리즘은 <code>RS256</code>에서 <code>HS256</code>으로 변경하였다.
<blockquote>
<p><strong>최종 결정:</strong> 적용</p>
</blockquote>
<!-- notionvc: 4d6bc2c9-adda-4881-a5d3-cb9b8f7f962b -->