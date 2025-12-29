# Downstream API Client Starter

Reusable Spring Boot starter for ARR, CIS, PIS downstream APIs.


````text
I need a spring boot api-client where I will setup all my downstream apis call, so that my micro services can integrate the client as dependency and use it.
each micro service may not use all the endpoint, so if any microservice want to use only cis api, it should bind the property in its properties,
so that only cis call will be configured.

As all the apis like arr or css use actual downstream api call using oauth in rest template, so all the require configuration may be change based on the different micro-service based on different ClientID. 

We need a proper design structure for this, so that our code will be reuseable and later [oint of time we can integrate any new api in our api-client, so that any microservice can easily use it without any extra repeated effort like implementing cis in both microservice1 and microservice2. they will use the api-client as dependency and call the api directly.

Also suggest best design should we publish separate artifact for each downstream api like arr or css, or only one artifact so that we can use only the required api from all available? 



I will have implementation of below endpoints in my api-client.
- arr (account arrangement)
   requestBody: accountId, productCode
   response: lifecycleCode, status
- cis (customer information summary)
   request: accountId
   response: fname, lname, eci, email
- pis (product information summary)
   request: productId
   response: productName, price etc...
````

````text
create a spring boot project with all of this
````

---
# 1. What you want (restated)
- One reusable API-client library
- Multiple downstream APIs: ARR, CIS, PIS
  - Each microservice:
  - Uses the client as a dependency
  - Enables only required APIs via properties
- Easy to add new downstream APIs later
- Zero duplicate implementation across services

Uses its own OAuth clientId/secret


---
# 2. Recommended High-Level Design
## ✅ Single API-Client Artifact
Best choice → one artifact, modular internally

### Why ❌ not multiple artifacts?
- Version explosion
- Cross-API shared OAuth & HTTP logic duplication
- Harder onboarding for new microservices

### Why ✅ single artifact?
- Shared infra (OAuth, RestTemplate/WebClient)
- Enable/disable APIs via config
- Clean extensibility

#### 👉 Internally split by modules/packages, not Maven artifacts.

---
# 3️⃣ Project Structure (API-Client)
````
com.company.downstream
│
├── autoconfig
│   └── ApiClientAutoConfiguration
│
├── common
│   ├── BaseApiClient
│   ├── OAuthTokenProvider
│   ├── DefaultOAuthTokenProvider
│   └── RestTemplateConfig
│
├── config
│   ├── DownstreamProperties
│   ├── OAuthProperties
│
├── arr
│   ├── ArrClient
│   ├── ArrClientImpl
│   ├── ArrProperties
│   └── dto
│
├── cis
│   ├── CisClient
│   ├── CisClientImpl
│   ├── CisProperties
│   └── dto
│
├── pis
│   ├── PisClient
│   ├── PisClientImpl
│   ├── PisProperties
│   └── dto

````

## Enable Only Required APIs (Key Requirement)
````java
downstream:
  apis:
    cis:
      enabled: true
    arr:
      enabled: false
    pis:
      enabled: false
````

## Conditional bean creation
````java
@ConditionalOnProperty(
  prefix = "downstream.apis.cis",
  name = "enabled",
  havingValue = "true"
)
@Bean
public CisClient cisClient(...) {
   return new CisClientImpl(...);
}
````
#### 👉 If a microservice doesn’t enable CIS, no CIS beans load


## OAuth Handling (Different ClientId per Microservice)
Per-API OAuth config
````yaml
downstream:
  oauth:
    cis:
      token-url: https://auth/token
      client-id: cis-client-id
      client-secret: cis-secret
    arr:
      token-url: https://auth/token
      client-id: arr-client-id
      client-secret: arr-secret
````
### OAuthTokenProvider (Reusable)
````java
public interface OAuthTokenProvider {
    String getToken(String apiName);
}
`````
````java
public class DefaultOAuthTokenProvider implements OAuthTokenProvider {
   // cache token per apiName
}
````



# 4️⃣ Configuration Properties (Core)
DownstreamProperties.java
````java
@ConfigurationProperties(prefix = "downstream")
@Getter @Setter
public class DownstreamProperties {
    private Apis apis = new Apis();

    @Getter @Setter
    public static class Apis {
        private Api cis = new Api();
        private Api arr = new Api();
        private Api pis = new Api();
    }

    @Getter @Setter
    public static class Api {
        private boolean enabled;
    }
}
````
---
OAuthProperties.java
````java
@ConfigurationProperties(prefix = "downstream.oauth")
@Getter @Setter
public class OAuthProperties {
    private Map<String, OAuthConfig> configs = new HashMap<>();

    @Getter @Setter
    public static class OAuthConfig {
        private String tokenUrl;
        private String clientId;
        private String clientSecret;
    }
}
````

# 5️⃣ OAuth Token Provider (Reusable)
````java
public interface OAuthTokenProvider {
    String getToken(String apiName);
}
````
````java
public class DefaultOAuthTokenProvider implements OAuthTokenProvider {

    private final OAuthProperties properties;

    public DefaultOAuthTokenProvider(OAuthProperties properties) {
        this.properties = properties;
    }

    @Override
    public String getToken(String apiName) {
        // 🔹 Real impl: call tokenUrl, cache token, refresh on expiry
        return "mock-oauth-token-for-" + apiName;
    }
}
````

---

# 6️⃣ Base API Client (All APIs Extend This)
````java
public abstract class BaseApiClient {

    protected final RestTemplate restTemplate;
    protected final OAuthTokenProvider tokenProvider;

    protected BaseApiClient(
            RestTemplate restTemplate,
            OAuthTokenProvider tokenProvider
    ) {
        this.restTemplate = restTemplate;
        this.tokenProvider = tokenProvider;
    }

    protected <T> T post(
            String apiName,
            String url,
            Object request,
            Class<T> responseType
    ) {
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(tokenProvider.getToken(apiName));
        headers.setContentType(MediaType.APPLICATION_JSON);

        return restTemplate.exchange(
                url,
                HttpMethod.POST,
                new HttpEntity<>(request, headers),
                responseType
        ).getBody();
    }
}
````

# 7️⃣ CIS API Implementation (Example)
CisClient.java
````java
public class CisClientImpl extends BaseApiClient implements CisClient {

    private final CisProperties properties;

    public CisClientImpl(
            RestTemplate restTemplate,
            OAuthTokenProvider tokenProvider,
            CisProperties properties
    ) {
        super(restTemplate, tokenProvider);
        this.properties = properties;
    }

    @Override
    public CisResponse getCustomer(String accountId) {
        return post(
                "cis",
                properties.getBaseUrl() + "/customer",
                Map.of("accountId", accountId),
                CisResponse.class
        );
    }
}
````

CisProperties.java
````java
@ConfigurationProperties(prefix = "downstream.cis")
@Getter @Setter
public class CisProperties {
    private String baseUrl;
}
````

---

# 8️⃣ Auto-Configuration (Magic Part)
````java
@AutoConfiguration
@EnableConfigurationProperties({
        DownstreamProperties.class,
        OAuthProperties.class,
        CisProperties.class,
        ArrProperties.class,
        PisProperties.class
})
public class ApiClientAutoConfiguration {

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    @Bean
    public OAuthTokenProvider tokenProvider(OAuthProperties props) {
        return new DefaultOAuthTokenProvider(props);
    }

    @Bean
    @ConditionalOnProperty(prefix = "downstream.apis.cis", name = "enabled", havingValue = "true")
    public CisClient cisClient(
            RestTemplate rt,
            OAuthTokenProvider tp,
            CisProperties props
    ) {
        return new CisClientImpl(rt, tp, props);
    }

    // Same pattern for ARR & PIS
}
````

# 9️⃣ Spring Boot Auto-Load (IMPORTANT)
````
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
````

````
com.company.downstream.autoconfig.ApiClientAutoConfiguration
````

# 🔟 How a Microservice Uses This
application.yml
````yaml
downstream:
  apis:
    cis:
      enabled: true
    arr:
      enabled: false
    pis:
      enabled: false

  cis:
    base-url: https://api.bank.com/cis

  oauth:
    configs:
      cis:
        token-url: https://auth/token
        client-id: cis-client-id
        client-secret: cis-secret
````

## Usage:
````java
@Service
public class MyService {
    private final CisClient cisClient;

    public MyService(CisClient cisClient) {
        this.cisClient = cisClient;
    }
}
````
