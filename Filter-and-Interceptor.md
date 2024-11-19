## Servlet Filter

A filter is an object used to intercept the HTTP requests and responses of your application. 

Uses
* Authentication
* recording all incoming requests
* logs the IP addresses of the computers from which the requests originate
* conversion
* data compression
* encryption and decryption
* input validation etc.

Write a filter

```java
@Slf4j
@Component
public class LoggingFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws ServletException, IOException {
        HttpServletRequest req = (HttpServletRequest) request;
        HttpServletResponse res = (HttpServletResponse) response;
        log.info("Logging Request  {} : {}", req.getMethod(), req.getRequestURI());
        chain.doFilter(request, response);
        log.info("Logging Response :{}, {}", res.getContentType(), res.getClass());
    }
}
```
## Interceptors

intercept HTTP requests at various points in the controller handling process

Interceptors are executed after filters, within the DispatcherServlet

Uses

* Authorization
* session management
* custom request processing
* Interceptor is the usage of AOP (Handling cross-cutting concerns)

Implement the Interceptor

```java
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@Component
public class MyInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        System.out.println("PreHandle method: Before the controller method is invoked.");
        // Return true to proceed to the next step in the processing chain, false to stop it.
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) {
        System.out.println("PostHandle method: After the controller method is invoked but before view is rendered.");
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
        System.out.println("AfterCompletion method: After the complete request is finished.");
    }
}
```
* Register the Interceptor

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Autowired
    private MyInterceptor myInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // Register the interceptor and specify URL patterns if needed
        registry.addInterceptor(myInterceptor).addPathPatterns("/**");
    }
}
```
### Comparison
Both can intercept requests/response

![img.png](img.png)

Servlet Filters don't have access to Spring Beans

Servlet Filters are executed before Spring Interceptors


