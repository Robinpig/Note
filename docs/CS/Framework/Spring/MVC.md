## Introduction

[Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html) 是构建在 Servlet API 之上的原始 Web 框架，从 Spring Framework 诞生起就在其中。它的正式名称 "Spring Web MVC" 来自源码模块名（spring-webmvc），但更常被叫做 "Spring MVC"。

> [!NOTE]
> **版本基线：Spring Framework 7.1.1（`spring-webmvc` 7.1.1）/ Boot 4.2.1**（2026-12-24 核对）。本页按 7.x 现行 API 与默认值整理。


与 Spring Web MVC 并行，Spring Framework 5.0 引入了响应式技术栈的 Web 框架 [Spring WebFlux](/docs/CS/Framework/Spring/webflux.md)，其名称同样源自源码模块（spring-webflux）。

### DispatcherServlet

Spring MVC, as many other web frameworks, is designed around the front controller pattern where a central `Servlet`, the `DispatcherServlet`,
provides a shared algorithm for request processing, while actual work is performed by configurable delegate components.
This model is flexible and supports diverse workflows.

The DispatcherServlet, as any Servlet, needs to be declared and mapped according to the Servlet specification by using Java configuration or in web.xml.
In turn, the DispatcherServlet uses Spring configuration to discover the delegate components it needs for request mapping, view resolution, exception handling, and more.

比如 Spring MVC 中的 DispatcherServlet，就是在 init 方法里创建了自己的 Spring 容器

<!-- tabs:start -->

##### **Java configuration**

The following example of the Java configuration registers and initializes the DispatcherServlet, which is auto-detected by the Servlet container (see Servlet Config):

```java
public class MyWebApplicationInitializer implements WebApplicationInitializer {

	@Override
	public void onStartup(ServletContext servletContext) {

		// Load Spring web application configuration
		AnnotationConfigWebApplicationContext context = new AnnotationConfigWebApplicationContext();
		context.register(AppConfig.class);

		// Create and register the DispatcherServlet
		DispatcherServlet servlet = new DispatcherServlet(context);
		ServletRegistration.Dynamic registration = servletContext.addServlet("app", servlet);
		registration.setLoadOnStartup(1);
		registration.addMapping("/app/*");
	}
}
```

##### **web.xml**

The following example of web.xml configuration registers and initializes the DispatcherServlet:

```xml
<web-app>

	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>

	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/app-context.xml</param-value>
	</context-param>

	<servlet>
		<servlet-name>app</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value></param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>

	<servlet-mapping>
		<servlet-name>app</servlet-name>
		<url-pattern>/app/*</url-pattern>
	</servlet-mapping>

</web-app>
```

<!-- tabs:end -->

## Context Hierarchy

DispatcherServlet expects a WebApplicationContext (an extension of a plain ApplicationContext) for its own configuration.
WebApplicationContext has a link to the ServletContext and the Servlet with which it is associated.
It is also bound to the ServletContext such that applications can use static methods on RequestContextUtils to look up the WebApplicationContext if they need access to it.

The root WebApplicationContext typically contains infrastructure beans, such as data repositories and business services that need to be shared across multiple Servlet instances.
Those beans are effectively inherited and can be overridden (that is, re-declared) in the Servlet-specific child WebApplicationContext, which typically contains beans local to the given Servlet.

The following image shows this relationship:

<div style="text-align: center;">

![MVC Context Hierarchy](img/mvc-context-hierarchy.svg)

</div>

<p style="text-align: center;">
Fig.1. Context Hierarchy.
</p>

## Init

### ContextLoaderListener

Bootstrap listener to start up and shut down Spring's **root WebApplicationContext**.
Simply delegates to ContextLoader as well as to ContextCleanupListener.
As of Spring 3.1, ContextLoaderListener supports injecting the root web application context via the ContextLoaderListener(WebApplicationContext) constructor, allowing for programmatic configuration in Servlet 3.0+ environments.
See org.springframework.web.WebApplicationInitializer for usage examples.

> [!TIP]
>
> Spring Boot 默认只有一个上下文


```java
public class ContextLoaderListener extends ContextLoader implements ServletContextListener {

   // Initialize the root web application context.
   @Override
   public void contextInitialized(ServletContextEvent event) {
      initWebApplicationContext(event.getServletContext());
   }


   // Close the root web application context.
   @Override
   public void contextDestroyed(ServletContextEvent event) {
      closeWebApplicationContext(event.getServletContext());
      ContextCleanupListener.cleanupAttributes(event.getServletContext());
   }
}
```

Initialize Spring's web application context for the given servlet context, using the application context provided at construction time,
or creating a new one according to the "*contextClass*" and "*contextConfigLocation*" context-params.

```java
public class ContextLoaderListener extends ContextLoader implements ServletContextListener {
    public WebApplicationContext initWebApplicationContext(ServletContext servletContext) {
        servletContext.log("Initializing Spring root WebApplicationContext");
        try {
            // Store context in local instance variable, to guarantee that it is available on ServletContext shutdown.
            if (this.context == null) {
                this.context = createWebApplicationContext(servletContext);
            }
            if (this.context instanceof ConfigurableWebApplicationContext) {
                ConfigurableWebApplicationContext cwac = (ConfigurableWebApplicationContext) this.context;
                if (!cwac.isActive()) {
                    // The context has not yet been refreshed -> provide services such as setting the parent context, setting the application context id, etc
                    if (cwac.getParent() == null) {
                        // The context instance was injected without an explicit parent ->
                        // determine parent for root web application context, if any.
                        ApplicationContext parent = loadParentContext(servletContext);
                        cwac.setParent(parent);
                    }
                    configureAndRefreshWebApplicationContext(cwac, servletContext);
                }
            }
            servletContext.setAttribute(WebApplicationContext.ROOT_WEB_APPLICATION_CONTEXT_ATTRIBUTE, this.context);

            ClassLoader ccl = Thread.currentThread().getContextClassLoader();
            if (ccl == ContextLoader.class.getClassLoader()) {
                currentContext = this.context;
            } else if (ccl != null) {
                currentContextPerThread.put(ccl, this.context);
            }
            return this.context;
        } catch (RuntimeException | Error ex) {
            servletContext.setAttribute(WebApplicationContext.ROOT_WEB_APPLICATION_CONTEXT_ATTRIBUTE, ex);
            throw ex;
        }
    }
}
```

#### createWebApplicationContext

```
protected WebApplicationContext createWebApplicationContext(ServletContext sc) {
    // Return the WebApplicationContext implementation class to use, either the default XmlWebApplicationContext or a custom context class if specified.
   Class<?> contextClass = determineContextClass(sc);
   if (!ConfigurableWebApplicationContext.class.isAssignableFrom(contextClass)) {
      throw new ApplicationContextException("");
   }
   return (ConfigurableWebApplicationContext) BeanUtils.instantiateClass(contextClass);
}
```

#### configureAndRefreshWebApplicationContext

```java
public class ContextLoaderListener extends ContextLoader implements ServletContextListener {
    protected void configureAndRefreshWebApplicationContext(ConfigurableWebApplicationContext wac, ServletContext sc) {
        wac.setServletContext(sc);
        String configLocationParam = sc.getInitParameter(CONFIG_LOCATION_PARAM);

        // The wac environment's #initPropertySources will be called in any case when the context
        // is refreshed; do it eagerly here to ensure servlet property sources are in place for
        // use in any post-processing or initialization that occurs below prior to #refresh
        ConfigurableEnvironment env = wac.getEnvironment();
        if (env instanceof ConfigurableWebEnvironment) {
            ((ConfigurableWebEnvironment) env).initPropertySources(sc, null);
        }

        customizeContext(sc, wac);
        wac.refresh();
    }
}
```

### ServletContainerInitializer

A Spring-provided ServletContainerInitializer designed to support code-based configuration of the servlet container using Spring's WebApplicationInitializer SPI as
opposed to (or possibly in combination with) the traditional web.xml-based approach.

This class will be loaded and instantiated and have its onStartup method invoked by any Servlet-compliant container during container startup assuming that the spring-web module JAR is present on the classpath.
This occurs through the JAR Services API ServiceLoader.load(Class) method detecting the spring-web module's META-INF/services/jakarta.servlet.ServletContainerInitializer service provider configuration file.

```java
public interface ServletContainerInitializer {
    void onStartup(Set<Class<?>> c, ServletContext ctx) throws ServletException;
}
```

#### SpringBootServletInitializer

```java
public abstract class SpringBootServletInitializer implements WebApplicationInitializer {

    @Override
    public void onStartup(ServletContext servletContext) throws ServletException {
        // Logger initialization is deferred in case an ordered
        // LogServletContextInitializer is being used
        this.logger = LogFactory.getLog(getClass());
        WebApplicationContext rootApplicationContext = createRootApplicationContext(servletContext);
        if (rootApplicationContext != null) {
            servletContext.addListener(new SpringBootContextLoaderListener(rootApplicationContext, servletContext));
        } else {
            this.logger.debug("No ContextLoaderListener registered, as createRootApplicationContext() did not "
                    + "return an application context");
        }
    }

    protected WebApplicationContext createRootApplicationContext(ServletContext servletContext) {
        SpringApplicationBuilder builder = createSpringApplicationBuilder();
        builder.main(getClass());
        ApplicationContext parent = getExistingRootWebApplicationContext(servletContext);
        if (parent != null) {
            this.logger.info("Root context already created (using as parent).");
            servletContext.setAttribute(WebApplicationContext.ROOT_WEB_APPLICATION_CONTEXT_ATTRIBUTE, null);
            builder.initializers(new ParentContextApplicationContextInitializer(parent));
        }
        builder.initializers(new ServletContextApplicationContextInitializer(servletContext));
        builder.contextClass(AnnotationConfigServletWebServerApplicationContext.class);
        builder = configure(builder);
        builder.listeners(new WebEnvironmentPropertySourceInitializer(servletContext));
        SpringApplication application = builder.build();
        if (application.getAllSources().isEmpty()
                && MergedAnnotations.from(getClass(), SearchStrategy.TYPE_HIERARCHY).isPresent(Configuration.class)) {
            application.addPrimarySources(Collections.singleton(getClass()));
        }
        Assert.state(!application.getAllSources().isEmpty(),
                "No SpringApplication sources have been defined. Either override the "
                        + "configure method or add an @Configuration annotation");
        // Ensure error pages are registered
        if (this.registerErrorPageFilter) {
            application.addPrimarySources(Collections.singleton(ErrorPageFilterConfiguration.class));
        }
        application.setRegisterShutdownHook(false);
        return run(application);
    }
}
```

Apps externds SpringBootServletInitializer and start

```java
public class IngredientServiceServletInitializer extends SpringBootServletInitializer {
  @Override
  protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
    return builder.sources(IngredientServiceApplication.class);
  }
}
```

### Init Servlet

![DispatcherServlet 的继承链](img/mvc-dispatcherservlet-hierarchy.svg)

HttpServletBean.init -> initServletBean -> initWebApplicationContext -> onRefresh -> DispatcherServlet.initStrategies

#### initWebApplicationContext

```java
public abstract class FrameworkServlet extends HttpServletBean implements ApplicationContextAware {
    protected WebApplicationContext initWebApplicationContext() {
        // get rootContext which created at ContextLoaderListener
        WebApplicationContext rootContext =
                WebApplicationContextUtils.getWebApplicationContext(getServletContext());
        WebApplicationContext wac = null;

        if (this.webApplicationContext != null) {
            // A context instance was injected at construction time -> use it
            wac = this.webApplicationContext;
            if (wac instanceof ConfigurableWebApplicationContext) {
                ConfigurableWebApplicationContext cwac = (ConfigurableWebApplicationContext) wac;
                if (!cwac.isActive()) {
                    // The context has not yet been refreshed -> provide services such as
                    // setting the parent context, setting the application context id, etc
                    if (cwac.getParent() == null) {
                        // The context instance was injected without an explicit parent -> set
                        // the root application context (if any; may be null) as the parent
                        cwac.setParent(rootContext);
                    }
                    configureAndRefreshWebApplicationContext(cwac);
                }
            }
        }
        if (wac == null) {
            // No context instance was injected at construction time -> see if one
            // has been registered in the servlet context. If one exists, it is assumed
            // that the parent context (if any) has already been set and that the
            // user has performed any initialization such as setting the context id
            wac = findWebApplicationContext();
        }
        if (wac == null) {
            // No context instance is defined for this servlet -> create a local one
            wac = createWebApplicationContext(rootContext);
        }

        if (!this.refreshEventReceived) {
            // Either the context is not a ConfigurableApplicationContext with refresh
            // support or the context injected at construction time had already been
            // refreshed -> trigger initial onRefresh manually here.
            synchronized (this.onRefreshMonitor) {
                onRefresh(wac);
            }
        }

        if (this.publishContext) {
            // Publish the context as a servlet context attribute.
            String attrName = getServletContextAttributeName();
            getServletContext().setAttribute(attrName, wac);
        }

        return wac;
    }
}
```


Default load beans for current ApplicationContext.
```java
public abstract class AbstractHandlerMethodMapping<T> extends AbstractHandlerMapping implements InitializingBean {
    @Override
    public void afterPropertiesSet() {
        initHandlerMethods();
    }
    protected void initHandlerMethods() {
        for (String beanName : getCandidateBeanNames()) {
            if (!beanName.startsWith(SCOPED_TARGET_NAME_PREFIX)) {
                processCandidateBean(beanName);
            }
        }
        handlerMethodsInitialized(getHandlerMethods());
    }

    protected String[] getCandidateBeanNames() {
        return (this.detectHandlerMethodsInAncestorContexts ?
                BeanFactoryUtils.beanNamesForTypeIncludingAncestors(obtainApplicationContext(), Object.class) :
                obtainApplicationContext().getBeanNamesForType(Object.class));
    }
}
```


#### initStrategies

```java
public class DispatcherServlet extends FrameworkServlet {

    @Override
    protected void onRefresh(ApplicationContext context) {
        initStrategies(context);
    }

    protected void initStrategies(ApplicationContext context) {
        initMultipartResolver(context);
        initLocaleResolver(context);
        initThemeResolver(context);
        initHandlerMappings(context);
        initHandlerAdapters(context);
        initHandlerExceptionResolvers(context);
        initRequestToViewNameTranslator(context);
        initViewResolvers(context);
        initFlashMapManager(context);
    }
}
```

## dispatch

All HTTP requests  call `processRequest` -> doService -> doDispatch

```java
public abstract class FrameworkServlet extends HttpServletBean implements ApplicationContextAware {
    @Override
    protected final void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        processRequest(request, response);
    }
}
```

### doDispatch

Process the actual dispatching to the handler.
The handler will be obtained by applying the servlet's HandlerMappings in order. The HandlerAdapter will be obtained by querying the servlet's installed HandlerAdapters to find the first that supports the handler class.
All HTTP methods are handled by this method.
It's up to HandlerAdapters or handlers themselves to decide which methods are acceptable.

```java
public class DispatcherServlet extends FrameworkServlet {
    protected void doDispatch(HttpServletRequest request, HttpServletResponse response) throws Exception {
        HttpServletRequest processedRequest = request;
        HandlerExecutionChain mappedHandler = null;
        boolean multipartRequestParsed = false;

        WebAsyncManager asyncManager = WebAsyncUtils.getAsyncManager(request);

        try {
            ModelAndView mv = null;
            Exception dispatchException = null;

            try {
                processedRequest = checkMultipart(request);
                multipartRequestParsed = (processedRequest != request);

                // Determine handler for the current request.
                mappedHandler = getHandler(processedRequest);
                if (mappedHandler == null) {
                    noHandlerFound(processedRequest, response);
                    return;
                }

                // Determine handler adapter for the current request.
                HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());

                // Process last-modified header, if supported by the handler.
                String method = request.getMethod();
                boolean isGet = "GET".equals(method);
                if (isGet || "HEAD".equals(method)) {
                    long lastModified = ha.getLastModified(request, mappedHandler.getHandler());
                    if (new ServletWebRequest(request, response).checkNotModified(lastModified) && isGet) {
                        return;
                    }
                }

                if (!mappedHandler.applyPreHandle(processedRequest, response)) {
                    return;
                }

                // Actually invoke the handler.
                mv = ha.handle(processedRequest, response, mappedHandler.getHandler());

                if (asyncManager.isConcurrentHandlingStarted()) {
                    return;
                }

                applyDefaultViewName(processedRequest, mv);
                mappedHandler.applyPostHandle(processedRequest, response, mv);
            } catch (Exception ex) {
                dispatchException = ex;
            } catch (Throwable err) {
                // As of 4.3, we're processing Errors thrown from handler methods as well,
                // making them available for @ExceptionHandler methods and other scenarios.
                dispatchException = new NestedServletException("Handler dispatch failed", err);
            }
            processDispatchResult(processedRequest, response, mappedHandler, mv, dispatchException);
        } catch (Exception ex) {
            triggerAfterCompletion(processedRequest, response, mappedHandler, ex);
        } catch (Throwable err) {
            triggerAfterCompletion(processedRequest, response, mappedHandler,
                    new NestedServletException("Handler processing failed", err));
        } finally {
            if (asyncManager.isConcurrentHandlingStarted()) {
                // Instead of postHandle and afterCompletion
                if (mappedHandler != null) {
                    mappedHandler.applyAfterConcurrentHandlingStarted(processedRequest, response);
                }
            } else {
                // Clean up any resources used by a multipart request.
                if (multipartRequestParsed) {
                    cleanupMultipart(processedRequest);
                }
            }
        }
    }
}
```

1. RequestMappingHandlerMapping.mapping
2. interceptor preHandler
3. HandlerMethodArgumentResolver resolve params
4. call method in Controller
5. HandlerMethodReturnValueHandler resolve returnValue
6. modelAndView wrap returnValue
7. interceptor postHandler
8. HandlerExceptionResolver handle Exception
9. View
10. interceptor afterCompletion
11. writeWithMessageConverter


## Advice

ControllerAdvice 只能拦截控制器中抛出的异常；对 404 这类**未进入控制器**（无匹配处理器）的异常不起作用。

Spring Boot 会把这类容器级异常统一转发到 `server.error.path`（默认 `/error`）的控制器处理，数据来自 `ErrorAttributes`：

```java
@Controller
public class CustomErrorController implements ErrorController {

    @RequestMapping("/error")
    public ResponseEntity<Map<String, Object>> handle(HttpServletRequest request) {
        // 自行组织响应，或实现自定义 ErrorAttributes
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(Map.of("path", request.getRequestURI()));
    }
}
```

> [!NOTE]
> 早期的 `AbstractErrorController` 已废弃，现行为 `ErrorController` 接口 + `BasicErrorController` 默认实现。

异常处理的完整体系（`@ExceptionHandler`、`ProblemDetail` / RFC 9457、校验异常、错误响应国际化）见 [统一异常处理与 Problem Details](/docs/CS/Framework/Spring/Exception.md)。


## Chain
 

HandlerInterceptors are part of the Spring MVC framework and sit between the DispatcherServlet and our Controllers.

HandlerInterceptor is basically similar to a Servlet Filter,
but in contrast to the latter it just allows custom pre-processing with the option of prohibiting the execution of the handler itself, and custom post-processing. 

Filters are more powerful, for example they allow for exchanging the request and response objects that are handed down the chain.
Note that a filter gets configured in web. xml, a HandlerInterceptor in the application context.

As a basic guideline, fine-grained handler-related preprocessing tasks are candidates for HandlerInterceptor implementations,
especially factored-out common handler code and authorization checks.
On the other hand, a Filter is well-suited for request content and view content handling, like multipart forms and GZIP compression. 
This typically shows when one needs to map the filter to certain content types (e. g. images), or to all requests.

[Spring Security](/docs/CS/Framework/Spring/Security.md) is a great example of using filters for authentication and authorization.
To configure Spring Security, we simply need to add a single filter, the DelegatingFilterProxy.
Spring Security can then intercept all incoming and outgoing traffic.
This is why Spring Security can be used outside of Spring MVC.

![Filter 链与 HandlerInterceptor 链](img/mvc-filter-chain.svg)



### HandlerInterceptor



- HandlerInterceptor/AsyncHandlerInterceptor

- ResponseBodyAdvice

> [Spring Interceptor vs AOP](https://coderanch.com/t/636483/frameworks/Spring-Interceptor-AOP)
> 
> MVC Interceptor is a MVC only concept. They can intercept requests to the controller only. 
> [AOP](/docs/CS/Framework/Spring/AOP.md) can be used to intercept calls to any public method in any Spring loaded bean.
> 
> AOP is only option to use if you are trying to weave code into your service layer.
> A Controller method can be intercepted by either an Aspect or a HandlerInterceptor. 
> The difference is that the AOP advice only has access to the controller being called, and the parameters being passed to the method. 
> A HandlerInterceptor always has access to the complete HttpRequest, HttpResponse and the object being called. 
> So, if your interceptor is doing something that requires it to always have access to the Request and response, you should use HandlerInterceptor. 
> If you want to do something with the parameters to the controller method, you should write an Aspect

```java
public interface HandlerInterceptor {
	default boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
			throws Exception {
		return true;
	}
	default void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler,
			@Nullable ModelAndView modelAndView) throws Exception {
	}
	default void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler,
			@Nullable Exception ex) throws Exception {
	}
}
```

### Filter

1. @WebFilter @ServletComponentScan FilterRegistration
2. @Component + implements Filter

ServletComponentRegisteringPostProcessor

actual FilterRegistrationBean

Filter will be create when web server start

see [FilterChain.doFilter() in Tomcat](/docs/CS/Framework/Tomcat/Connector.md?id=dofilter)

Spring MVC provides fine-grained support for CORS configuration through annotations on controllers.
However, when used with [Spring Security](/docs/CS/Framework/Spring/Security.md), we advise relying on the built-in CorsFilter that must be ordered ahead of Spring Security’s chain of filters.

## Asynchronous Requests

Spring MVC has an extensive integration with Servlet 3.0 asynchronous request processing:

- DeferredResult and Callable return values in controller methods provide basic support for a single asynchronous return value.
- Controllers can stream multiple values, including SSE and raw data.
- Controllers can use reactive clients and return reactive types for response handling.

The Servlet API was originally built for making a single pass through the Filter-Servlet chain.
Asynchronous request processing, added in Servlet 3.0, lets applications exit the Filter-Servlet chain but leave the response open for further processing.
The Spring MVC asynchronous support is built around that mechanism. When a controller returns a DeferredResult, the Filter-Servlet chain is exited, and the Servlet container thread is released.
Later, when the DeferredResult is set, an ASYNC dispatch (to the same URL) is made, during which the controller is mapped again but, rather than invoking it, the DeferredResult value is used (as if the controller returned it) to resume processing.

From a programming model perspective, both Spring MVC and Spring WebFlux support asynchronous and Reactive Types as return values in controller methods.
Spring MVC even supports streaming, including reactive back pressure.
However, **individual writes to the response remain blocking (and are performed on a separate thread)**, unlike WebFlux, which relies on non-blocking I/O and does not need an extra thread for each write.

Another fundamental difference is that **Spring MVC does not support asynchronous or reactive types in controller method arguments (for example, @RequestBody, @RequestPart, and others)**,
nor does it have any explicit support for asynchronous and reactive types as model attributes.
Spring WebFlux does support all that.

### Selection: DeferredResult vs Callable

| 返回值 | 线程模型 | 适用场景 |
|---|---|---|
| `Callable<V>` | Spring 把任务提交给受管的 `TaskExecutor`，在独立线程执行 | 只是想把阻塞计算从容器线程挪走 |
| `DeferredResult<V>` | 线程完全由应用自己控制（MQ 回调、另一个线程、事件）再 `setResult()` | 结果由外部异步事件产生（长轮询、服务间回调、聚合多个下游） |
| `ResponseBodyEmitter` / `SseEmitter` | 多次写出 | 流式输出 / Server-Sent Events |
| `StreamingResponseBody` | 直接写 OutputStream | 原始字节流、文件下载 |

## CORS

Spring MVC 对 CORS 提供多层支持，核心是判断请求是否带 `Origin` 头并据此决定是否回写 `Access-Control-*` 响应头：

- **方法/类级**：`@CrossOrigin(origins = "...", methods = {...})`，放在 controller 方法或类上；
- **全局配置**：实现 `WebMvcConfigurer.addCorsMappings(CorsRegistry)`，对路径模式统一配置 allowed origins、methods、credentials、maxAge；
- **过滤器级**：`CorsFilter` + `UrlBasedCorsConfigurationSource`，用于在 DispatcherServlet 之前（如与 [Spring Security](/docs/CS/Framework/Spring/Security.md) 集成时）就处理预检请求。

预检（preflight）是带 `OPTIONS` 方法和 `Access-Control-Request-Method` 头的请求，由框架根据配置直接应答，不进入控制器方法。细粒度控制还可用 `CorsConfiguration` 按请求动态决定放行策略。

## Path Matching: PathPattern and AntPathMatcher

Spring 5.3 起引入 `PathPatternParser`，Spring 6 / Boot 3 起 MVC 与 WebFlux **默认用它替代 `AntPathMatcher`** 做 URL 路径匹配；到 7.x，`AntPathMatcher` 在 HTTP 请求映射场景已**被弃用**，仅保留给非 Web 的内部用途（如资源路径匹配）。

- `PathPattern` 针对 URI 路径做了专门优化（预解析为结构化 token，约束 `**` 仅出现在末尾），性能与可读性都更好。
- `AntPathMatcher` 是通用 Ant 风格匹配器，语法更灵活（任意位置 `**`、多段通配），但每次匹配都要重新解析模式串。
- 需要切回老匹配器时，Boot 配 `spring.mvc.pathmatch.matching-strategy=ANT_PATH_MATCHER`；但响应式 WebFlux 在 7.x 已不再支持回退到 Ant，只能使用 PathPattern。
- 对 URL 路径应写 PathPattern 语法（如 `/users/{id}`、`/files/**`），不要写 Ant 专属写法（如 `**/foo/*` 出现在路径中间），否则在 7.x 下可能直接报错而非悄悄失效。

## API Versioning

Framework 7.0 给 MVC 与 WebFlux 加上了**一等公民的 API 版本化**，不必再靠手写 `/v1`、`/v2` 路径前缀来区分版本。版本直接声明在映射注解上：

```java
@RestController
public class AccountController {

    @GetMapping(url = "/accounts/{id}", version = "1.1")
    Account getAccountV1_1(@PathVariable Long id) { ... }

    @GetMapping(url = "/accounts/{id}", version = "2.0")
    Account getAccountV2(@PathVariable Long id) { ... }
}
```

- 版本解析来源可配置（请求路径、请求头、查询参数、媒体类型），由 `ApiVersionStrategy` 统一决定解析、校验与匹配规则。
- 支持把某个版本标记为**弃用**，并按 RFC 9745 输出 `Deprecation` / `Sunset` 等响应头通知客户端。
- 客户端侧 `RestClient`、`WebClient`、HTTP Interface 通过 `ApiVersionInserter` 写入版本；测试侧的 `WebTestClient` 与 `MockMvc` 也有对应支持。

## HTTP Cache

Spring MVC 支持标准的 HTTP 缓存协商，避免重复传输未变化的资源：

- **`CacheControl`**：构造 `Cache-Control` 指令（`maxAge`、`noCache`、`cachePublic` 等），配合 `ResponseEntity` 设置；
- **ETag / ShallowEtagHeaderFilter**：过滤器对响应内容计算 MD5 作为 ETag，下次请求带 `If-None-Match` 且内容未变时直接返回 304（无 body）——这是"浅 ETag"，省的是带宽而非服务器计算；
- **Last-Modified**：控制器方法注入 `WebRequest`，用 `request.checkNotModified(lastModified)` 协商，未修改返回 304 并跳过方法体执行，能真正省服务器开销。

## Extension

1. must declare @PathVariable @RequestParam or @RequestBody
2. Nested Validation need to add `@Valid` at field





Init DispatchServlet when startup

```properties
spring.mvc.servlet.load-on-startup=1
```

Other servlet

```properties
spring.webservices.servlet.load-on-startup=1
```

### Resolver

```java
public interface WebMvcConfigurer {
    default void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
    }
}
```

#### Request Header Resolver

receive all headers
```
@RequestHeader() MultiValueMap map
// Perfer below way
@RequestHeader() HttpHeaders map
```

request header in MultiValueMap are case-sensitive


### Converter

```java
public class FormattingConversionService extends GenericConversionService
		implements FormatterRegistry, EmbeddedValueResolverAware {
    @Override
    public void addFormatterForFieldAnnotation(AnnotationFormatterFactory<? extends Annotation> annotationFormatterFactory) {
        Class<? extends Annotation> annotationType = getAnnotationType(annotationFormatterFactory);
        if (this.embeddedValueResolver != null &&
                annotationFormatterFactory instanceof EmbeddedValueResolverAware embeddedValueResolverAware) {
            embeddedValueResolverAware.setEmbeddedValueResolver(this.embeddedValueResolver);
        }
        Set<Class<?>> fieldTypes = annotationFormatterFactory.getFieldTypes();
        for (Class<?> fieldType : fieldTypes) {
            addConverter(new AnnotationPrinterConverter(annotationType, annotationFormatterFactory, fieldType));
            addConverter(new AnnotationParserConverter(annotationType, annotationFormatterFactory, fieldType));
        }
    }
}
```

```
@DateTimeFormat(pattern="yyyy-MM-dd HH:mm:ss") Date date
```


Avoid response can not cast to String Exception when we transform response String to Object

```java
@EnableWebMvc
@Configuration
public class WebConfiguration implements WebMvcConfigurer {

    @Override
    public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
        // 7.0 起 Jackson 3 的 JSON 转换器（旧名 MappingJackson2HttpMessageConverter）
        converters.add(0, new JacksonJsonHttpMessageConverter());
    }
}
```

GsonMessageConverter

> [!TIP]
> 
> `@JsonIgnore` not work when not using Jackson.

#### MessageConverter

Create the method argument value of the expected parameter type by reading from the given HttpInputMessage.

```java
public class RequestResponseBodyMethodProcessor extends AbstractMessageConverterMethodProcessor {
  
    @Override
    public boolean supportsParameter(MethodParameter parameter) {
        return parameter.hasParameterAnnotation(RequestBody.class);
    }
  
    @Override
    public boolean supportsReturnType(MethodParameter returnType) {
        return (AnnotatedElementUtils.hasAnnotation(returnType.getContainingClass(), ResponseBody.class) ||
                returnType.hasMethodAnnotation(ResponseBody.class));
    }

    @Override
    public Object resolveArgument(MethodParameter parameter, @Nullable ModelAndViewContainer mavContainer,
                                  NativeWebRequest webRequest, @Nullable WebDataBinderFactory binderFactory) throws Exception {

        parameter = parameter.nestedIfOptional();
        Object arg = readWithMessageConverters(webRequest, parameter, parameter.getNestedGenericParameterType());
        String name = Conventions.getVariableNameForParameter(parameter);

        if (binderFactory != null) {
            WebDataBinder binder = binderFactory.createBinder(webRequest, arg, name);
            if (arg != null) {
                validateIfApplicable(binder, parameter);
                if (binder.getBindingResult().hasErrors() && isBindExceptionRequired(binder, parameter)) {
                    throw new MethodArgumentNotValidException(parameter, binder.getBindingResult());
                }
            }
            if (mavContainer != null) {
                mavContainer.addAttribute(BindingResult.MODEL_KEY_PREFIX + name, binder.getBindingResult());
            }
        }

        return adaptArgumentIfNecessary(arg, parameter);
    }
}
```



### Static Resources

By default Spring boot serves static content from one of the following locations in the classpath: 

1. /static
2. /public
3. /resources
4. /META-INF/resources

We can customize the static resource locations using `spring.resources.static-locations` property. 

We can specify additional static locations by overriding the `addResourceHandlers` method of `WebMvcConfigurer`.



### Request

log http request

```yaml
logging:
  level:
    org.apache.coyote.http11.Http11InputBuffer: debug
```

test

```yaml
logging:
  level:
    org.springframework.web.servlet.mvc.method.annotation.RequestResponseBodyMethodProcessor: debug
```

validate requestBody

```java
// HandlerMethodArgumentResolverComposite
@Nullable
public Object resolveArgument(MethodParameter parameter, @Nullable ModelAndViewContainer mavContainer,
    NativeWebRequest webRequest, @Nullable WebDataBinderFactory binderFactory) throws Exception {

    HandlerMethodArgumentResolver resolver = getArgumentResolver(parameter);
    if (resolver == null) {
    throw new IllegalArgumentException("Unsupported parameter type [" +
    parameter.getParameterType().getName() + "]. supportsParameter should be called first.");
    }
    return resolver.resolveArgument(parameter, mavContainer, webRequest, binderFactory);
}
        
// RequestResponseBodyMethodProcessor
@Override
public boolean supportsParameter(MethodParameter parameter) {
    return parameter.hasParameterAnnotation(RequestBody.class);
}

@Nullable
public Object resolveArgument(MethodParameter parameter, @Nullable ModelAndViewContainer mavContainer,
NativeWebRequest webRequest, @Nullable WebDataBinderFactory binderFactory) throws Exception {
    parameter = parameter.nestedIfOptional();
    Object arg = readWithMessageConverters(webRequest, parameter, parameter.getNestedGenericParameterType());

    if (binderFactory != null) {
        String name = Conventions.getVariableNameForParameter(parameter);
        ResolvableType type = ResolvableType.forMethodParameter(parameter);
        WebDataBinder binder = binderFactory.createBinder(webRequest, arg, name, type);
        if (arg != null) {
            // Validate the binding target if applicable.
            // The default implementation checks for @jakarta.validation.Valid, Spring's org.springframework.validation.annotation.Validated, 
            // and custom annotations whose name starts with "Valid".
            validateIfApplicable(binder, parameter);
            if (binder.getBindingResult().hasErrors() && isBindExceptionRequired(binder, parameter)) {
                throw new MethodArgumentNotValidException(parameter, binder.getBindingResult());
            }
        }
        if (mavContainer != null) {
            mavContainer.addAttribute(BindingResult.MODEL_KEY_PREFIX + name, binder.getBindingResult());
        }
    }

    return adaptArgumentIfNecessary(arg, parameter);
}
```
nested filed validation must annotate with ` @jakarta.validation.Valid`


### Http2

```properties
server.http2.enabled=true
server.port = 8443
server.ssl.key-store=classpath:my_keystore.jks
server.ssl.key-store-password=secretpassword
```

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)

## References

1. [Spring Web MVC](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html#mvc)
2. [Spring MVC 实现原理与源码解析系统 —— 精品合集](https://www.iocoder.cn/Spring-MVC/good-collection/?title)
3. [阿里云 SCA 学习站 - Web MVC](https://sca.aliyun.com/learn/spring/web-servlet/mvc/)
4. [阿里云 SCA 学习站 - Web Clients](https://sca.aliyun.com/learn/spring/web-servlet/rest-clients/)
