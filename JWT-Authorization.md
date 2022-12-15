# Konfiguracja maven

Spring security
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Biblioteka do odczytywania tokenu JWT \
Lista dostępnych na https://jwt.io/libraries \
Przykładowo jjwt:

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.11.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
```

# Implementacja

## Wymagane klasy do utworzenia:
1. Model tokenu 
2. Implementacja interfejsu `UserDetails`
3. Implementacja interfejsu `UserDetailsService`
4. Komponent zawierający funkcje przetwarzające token
5. Implementacja filtru
6. Konfiguracja rozszerzająca `WebSecurityConfigurerAdapter`

## 1. Model tokenu
Implementacja modelu tokenu zawierającego wszystkie pola które mają znaleźć się w tokenie JWT

```java
public class JwtToken {
    private UUID userId;

    public UUID getUserId() {
        return userId;
    }

    public void setUserId(UUID userId) {
        this.userId = userId;
    }

    public void setUserId(String userId) {
        this.userId = UUID.fromString(userId);
    }
}
```
W tym przypadku zawiera jedynie id użytkownika do którego jest przypisany.

## 2. Implementacja interfejsu `UserDetails`
Jest to reprezentacja zalogowanego użytkownika w Spring. 

```java
public class AppUserDetails implements UserDetails {

    private UserEntity userEntity;

    public AppUserDetails(UserEntity userEntity) {
        this.userEntity = userEntity;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        List<SimpleGrantedAuthority> authorities = new ArrayList<>();
        authorities.add(new SimpleGrantedAuthority("ADMIN"));
        return authorities;
    }

    @Override
    public String getPassword() {
        return userEntity.getPassword();
    }

    @Override
    public String getUsername() {
        return userEntity.getUsername();
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }

    public UserEntity getUserEntity() {
        return userEntity;
    }
}
```
Klasa zawiera dodatkowe pole `UserEntity` reprezentujące wartość w bazie danych. \
Posiada również na stałe przypisane uprawnienie `ADMIN` w metodzie `getAuthorities()`.

## 3. Implementacja interfejsu `UserDetailsService`
Serwis odpowiadający za dostarczenie `UserDetails`.

```java
@Service
public class AppUserDetailsService implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        Optional<UserEntity> userOp = userRepository.findByUsername(username);
        UserEntity user = userOp.orElseThrow(() -> new UsernameNotFoundException("Could not find user"));
        return new AppUserDetails(user);
    }

    public UserDetails loadUserById(UUID userId) throws UsernameNotFoundException {
        Optional<UserEntity> userOp = userRepository.findById(userId);
        UserEntity user = userOp.orElseThrow(() -> new UsernameNotFoundException("Could not find user"));
        return new AppUserDetails(user);
    }
}
```
Metoda `loadUserByUsername(String username)` jest wykorzystywana przez Spring do standardowego uwierzytelniania. Powinna ona utworzyć `UserDetails` na podstawie informacji zapisanych przykładowo w bazie danych. \
Metoda `loadUserById(UUID userId)` jest dodatkową metodą, która zostanie wykorzystana przy uwierzytelnianiu przy pomocy tokenu JWT w filtrze.

## 4. Komponent zawierający funkcje przetwarzające token
W celu zwiększenia czytelności kodu można utworzyć komponent zawierający funkcje pomocnicze do przetwarzania tokenu JWT. 

```java
@Component
public class JwtTokenManager {
    
    public JwtTokenManager() {}

    ...
}
```

Komponent zawiera następujące pola:

```java
// Czas żywotności tokenu
private final Integer JWT_EXPIRATION_MS = 900000;
// Klucz do szyfrowania i deszyfrowania tokeny JWT. 
// W tym przykładzie klucz jest generowany przy załadowaniu komponentu w Spring
private final Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);
// Parser tokenu z biblioteki `jjwt`
private final JwtParser jwtParser = Jwts.parserBuilder().setSigningKey(key).build();
```

Metoda do wyłuskiwania tokenu z Requesta:

```java
public String getJwtFromRequest(HttpServletRequest request){
    final String authorizationToken = request.getHeader(HttpHeaders.AUTHORIZATION);

    if (StringUtils.isEmpty(authorizationToken)
     || !authorizationToken.startsWith("Bearer ")) {
        return null;
    }
    return authorizationToken.split(" ")[1].trim();
}
```

Metoda dekodująca token. W przypadku błędów są wyszczególnione poszczególne wyjątki.

```java
private Claims parseClaimsJws(String token){
    try {
        return jwtParser.parseClaimsJws(token).getBody();
    } catch (SignatureException ex) {
        log.info("Invalid JWT signature");
    } catch (MalformedJwtException ex) {
        log.info("Invalid JWT token");
    } catch (ExpiredJwtException ex) {
        log.info("Token expired");
    } catch (UnsupportedJwtException ex) {
        log.info("UnsupportedJwtException");
    } catch (IllegalArgumentException ex) {
        log.info(ex.getMessage());
    }
    return null;
}
```

Metoda mapująca zdekodowany token do klasy reprezentującej token `JwtToken`.

```java
public JwtToken decodeJwt(String token){
    Claims body = parseClaimsJws(token);
    if(null == body){
        return null;
    }

    JwtToken jwtToken = new JwtToken();
    jwtToken.setUserId(body.getSubject());
    return jwtToken;
}
```

Metoda tworząca token JWT:

```java
public String encodeTokenJwt(JwtToken jwtToken){
    Date now = new Date();
    Date expiryDate = new Date(now.getTime() + JWT_EXPIRATION_MS);

    return Jwts.builder()
        .setSubject(jwtToken.getUserId().toString())
        .setIssuedAt(now)
        .setExpiration(expiryDate)
        .signWith(key)
        .compact();
}
```

## 5. Implementacja filtru
Filtr służy do weryfikacji i autentykacji użytkownika na podstawie tokenu. W przypadku kiedy token nie jest dostarczony lub nieprawidłowy, użytkownik nie jest weryfikowany i SpringSecurity odrzuca dostęp, jeżeli dana ścieżka nie znajduje się na liście dostępnych bez uwierzytelnienia.

```java
@Component
public class JwtTokenFilter extends OncePerRequestFilter {

    @Autowired
    private JwtTokenManager jwtTokenManager;

    @Autowired
    private AppUserDetailsService appUserDetailsService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {
        String tokenStr = jwtTokenManager.getJwtFromRequest(request);
        if(null == tokenStr){
            filterChain.doFilter(request, response);
            return;
        }
        JwtToken token = jwtTokenManager.decodeJwt(tokenStr);
        if(null == token){
            filterChain.doFilter(request, response);
            return;
        }
        UserDetails userDetails = appUserDetailsService.loadUserById(token.getUserId());

        UsernamePasswordAuthenticationToken authentication = new UsernamePasswordAuthenticationToken(
                userDetails,
                null,
                userDetails.getAuthorities()
        );

        authentication.setDetails(
                new WebAuthenticationDetailsSource().buildDetails(request)
        );
        SecurityContextHolder.getContext().setAuthentication(authentication);

        filterChain.doFilter(request, response);
    }
}
```

## 6. Konfiguracja rozszerzająca `WebSecurityConfigurerAdapter`

Konfiguracja uaktywnia SpringSecurity przy pomocy adnotacji `@EnableWebSecurity`.

```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    private AppUserDetailsService appUserDetailsService;

    @Autowired
    private JwtTokenFilter jwtTokenFilter;

    ...
}
```

Należy również nadpisać metodę `AuthenticationManager` w celu utworzenia `Bean`. Spring domyślnie nie tworzy danego beana i należy to zrobić ręcznie.

```java
@Bean
@Override
public AuthenticationManager authenticationManagerBean() throws Exception {
    return super.authenticationManagerBean();
}
```

Należy również utworzyć koder do szyfrowania hasła użytkownika. W tym przypadku wykorzystywany jest `BCrypt`.

```java
@Bean
public BCryptPasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

Następnie należy uzupełnić metodę `configure(AuthenticationManagerBuilder auth)`, która ustawia w Springu naszą implementacje `UserDetailsService` oraz koder haseł. Dzięki temu będzie można wykorzystać metody w Spring do autoryzacji użytkownika na podstawie loginu i hasła.

```java
@Override
protected void configure(AuthenticationManagerBuilder auth) throws Exception {
    auth.userDetailsService(appUserDetailsService)
            .passwordEncoder(passwordEncoder());
}
```

Kolejnym krokiem jest uzupełnienie metody `configure(HttpSecurity http)`, która pozwala na ustawienie uprawnień dostępu do aplikacji oraz podłączenie filtra sprawdzającego poprawność tokenu.

```java
@Override
protected void configure(HttpSecurity http) throws Exception {
    http.cors().and().csrf().disable();

    http.sessionManagement()
        .sessionCreationPolicy(SessionCreationPolicy.STATELESS);

    http.authorizeRequests()
        .antMatchers(
            "/swagger-ui/**",
            "/swagger-ui**",
            "/v3/api-docs/**",
            "/api/v1/authorization/signin"
        ).permitAll()
        .anyRequest().authenticated();

    http.addFilterBefore(
        jwtTokenFilter,
        UsernamePasswordAuthenticationFilter.class
    );
}
```

W celu do konfigurowania ustawień `cors` należy utworzyć bean `CorsFilter`, który będzie wykorzystywany przez Spring.

```java
@Bean
public CorsFilter corsFilter() {
    UrlBasedCorsConfigurationSource source =
            new UrlBasedCorsConfigurationSource();
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowCredentials(true);
    config.addAllowedOrigin("*");
    config.addAllowedHeader("*");
    config.addAllowedMethod("*");
    source.registerCorsConfiguration("/**", config);
    return new CorsFilter(source);
}
```

# Implementacja metody logowania

## Delegate

Jako odpowiedź poprawnego logowania w header zwracany jest nowo utworzony token na podstawie logującego się użytkownika, a w body dane o użytkowniku.

```java
@Service
public class AuthorizationDelegate implements AuthorizationApiDelegate {

    @Autowired
    private AuthorizationService authorizationService;


    @Override
    public ResponseEntity<UserEntry> signin(SigninAction body) {
        UserEntry userEntry = authorizationService.signin(body);
        String token = authorizationService.generateToken(userEntry);

        return ResponseEntity.ok()
                .header(
                    HttpHeaders.AUTHORIZATION,
                    token
                )
                .body(userEntry);
    }
}
```

## Service

Metoda logująca wykorzystuje logowanie przy pomocy loginu i hasła.

```java
@Service
public class AuthorizationService {

    @Autowired
    private AuthenticationManager authenticationManager;

    @Autowired
    private JwtTokenManager jwtTokenManager;

    @Autowired
    private Dozer dozer;

    public UserEntry signin(SigninAction body) {
        Authentication authenticate = authenticationManager
                .authenticate(new UsernamePasswordAuthenticationToken(
                        body.getLogin(),
                        body.getPassword()
                ));
        AppUserDetails principal = (AppUserDetails)authenticate.getPrincipal();
        return dozer.map(principal.getUserEntity(), UserEntry.class);
    }

    public String generateToken(UserEntry userEntry) {
        JwtToken token = new JwtToken();
        token.setUserId(userEntry.getId());
        return "Bearer " +  jwtTokenManager.encodeTokenJwt(token);
    }
}
```
