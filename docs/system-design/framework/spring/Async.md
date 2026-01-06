---
title: Async 註解原理分析
category: 框架
tag:
  - Spring
---

`@Async` 註解由 Spring 框架提供，被該註解標註的類或方法會在 **異步線程** 中執行。這意味着當方法被調用時，調用者將不會等待該方法執行完成，而是可以繼續執行後續的代碼。

`@Async` 註解的使用非常簡單，需要兩個步驟：

1. 在啓動類上添加註解 `@EnableAsync` ，開啓異步任務。
2. 在需要異步執行的方法或類上添加註解 `@Async` 。

```java
@SpringBootApplication
// 開啓異步任務
@EnableAsync
public class YourApplication {

    public static void main(String[] args) {
        SpringApplication.run(YourApplication.class, args);
    }
}

// 異步服務類
@Service
public class MyService {

    // 推薦使用自定義線程池，這裏只是演示基本用法
    @Async
    public CompletableFuture<String> doSomethingAsync() {

        // 這裏會有一些業務耗時操作
        // ...
        // 使用 CompletableFuture 可以更方便地處理異步任務的結果，避免阻塞主線程
        return CompletableFuture.completedFuture("Async Task Completed");
    }

}
```

接下來，我們一起來看看 `@Async` 的底層原理。

## @Async 原理分析

`@Async` 可以異步執行任務，本質上是使用 **動態代理** 來實現的。通過 Spring 中的後置處理器 `BeanPostProcessor` 爲使用 `@Async` 註解的類創建動態代理，之後 `@Async` 註解方法的調用會被動態代理攔截，在攔截器中將方法的執行封裝爲異步任務提交給線程池處理。

接下來，我們來詳細分析一下。

### 開啓異步

使用 `@Async` 之前，需要在啓動類上添加 `@EnableAsync` 來開啓異步，`@EnableAsync` 註解如下：

```JAVA
// 省略其他註解 ...
@Import(AsyncConfigurationSelector.class)
public @interface EnableAsync { /* ... */ }
```

在 `@EnableAsync` 註解上通過 `@Import` 註解引入了 `AsyncConfigurationSelector` ，因此 Spring 會去加載通過 `@Import` 註解引入的類。

`AsyncConfigurationSelector` 類實現了 `ImportSelector` 接口，因此在該類中會重寫 `selectImports()` 方法來自定義加載 Bean 的邏輯，如下：

```JAVA
public class AsyncConfigurationSelector extends AdviceModeImportSelector<EnableAsync> {
	@Override
	@Nullable
	public String[] selectImports(AdviceMode adviceMode) {
		switch (adviceMode) {
   // 基於 JDK 代理織入的通知
			case PROXY:
				return new String[] {ProxyAsyncConfiguration.class.getName()};
   // 基於 AspectJ 織入的通知
			case ASPECTJ:
				return new String[] {ASYNC_EXECUTION_ASPECT_CONFIGURATION_CLASS_NAME};
			default:
				return null;
		}
	}
}
```

在 `selectImports()` 方法中，會根據通知的不同類型來選擇加載不同的類，其中 `adviceMode` 默認值爲 `PROXY` 。

這裏以基於 JDK 代理的通知爲例，此時會加載 `ProxyAsyncConfiguration` 類，如下：

```JAVA
@Configuration
@Role(BeanDefinition.ROLE_INFRASTRUCTURE)
public class ProxyAsyncConfiguration extends AbstractAsyncConfiguration {
	@Bean(name = TaskManagementConfigUtils.ASYNC_ANNOTATION_PROCESSOR_BEAN_NAME)
	@Role(BeanDefinition.ROLE_INFRASTRUCTURE)
	public AsyncAnnotationBeanPostProcessor asyncAdvisor() {
		 // ...
  // 加載後置處理器
		AsyncAnnotationBeanPostProcessor bpp = new AsyncAnnotationBeanPostProcessor();

  // ...
		return bpp;
	}
}
```

### 後置處理器

在 `ProxyAsyncConfiguration` 類中，會通過 `@Bean` 註解加載一個後置處理器 `AsyncAnnotationBeanPostProcessor` ，這個後置處理器是使 `@Async` 註解起作用的關鍵。

如果某一個類或者方法上使用了 `@Async` 註解，`AsyncAnnotationBeanPostProcessor` 處理器就會爲該類創建一個動態代理。

該類的方法在執行時，會被代理對象的攔截器所攔截，其中被 `@Async` 註解標記的方法會異步執行。

`AsyncAnnotationBeanPostProcessor` 代碼如下：

```JAVA
public class AsyncAnnotationBeanPostProcessor extends AbstractBeanFactoryAwareAdvisingPostProcessor {
	@Override
	public void setBeanFactory(BeanFactory beanFactory) {
		super.setBeanFactory(beanFactory);
  // 創建 AsyncAnnotationAdvisor，它是一個 Advisor
  // 用於攔截帶有 @Async 註解的方法並將這些方法異步執行。
		AsyncAnnotationAdvisor advisor = new AsyncAnnotationAdvisor(this.executor, this.exceptionHandler);
  // 如果設置了自定義的 asyncAnnotationType，則將其設置到 advisor 中。
  // asyncAnnotationType 用於指定自定義的異步註解，例如 @MyAsync。
		if (this.asyncAnnotationType != null) {
			advisor.setAsyncAnnotationType(this.asyncAnnotationType);
		}
		advisor.setBeanFactory(beanFactory);
		this.advisor = advisor;
	}
}
```

`AsyncAnnotationBeanPostProcessor` 的父類實現了 `BeanFactoryAware` 接口，因此在該類中重寫了 `setBeanFactory()` 方法作爲擴展點，來加載 `AsyncAnnotationAdvisor` 。

#### 創建 Advisor

`Advisor` 是 `Spring AOP` 對 `Advice` 和 `Pointcut` 的抽象。`Advice` 爲執行的通知邏輯，`Pointcut` 爲通知執行的切入點。

在後置處理器 `AsyncAnnotationBeanPostProcessor` 中會去創建 `AsyncAnnotationAdvisor` ， 在它的構造方法中，會構建對應的 `Advice` 和 `Pointcut` ，如下：

```JAVA
public class AsyncAnnotationAdvisor extends AbstractPointcutAdvisor implements BeanFactoryAware {

    private Advice advice; // 異步執行的 Advice
    private Pointcut pointcut; // 匹配 @Async 註解方法的切點

    // 構造函數
    public AsyncAnnotationAdvisor(/* 參數省略 */) {
        // 1. 創建 Advice，負責異步執行邏輯
        this.advice = buildAdvice(executor, exceptionHandler);
        // 2. 創建 Pointcut，選擇要被增強的目標方法
        this.pointcut = buildPointcut(asyncAnnotationTypes);
    }

    // 創建 Advice
    protected Advice buildAdvice(/* 參數省略 */) {
        // 創建處理異步執行的攔截器
        AnnotationAsyncExecutionInterceptor interceptor = new AnnotationAsyncExecutionInterceptor(null);
        // 使用執行器和異常處理器配置攔截器
        interceptor.configure(executor, exceptionHandler);
        return interceptor;
    }

    // 創建 Pointcut
    protected Pointcut buildPointcut(Set<Class<? extends Annotation>> asyncAnnotationTypes) {
        ComposablePointcut result = null;
        for (Class<? extends Annotation> asyncAnnotationType : asyncAnnotationTypes) {
            // 1. 類級別切點：如果類上有註解則匹配
            Pointcut cpc = new AnnotationMatchingPointcut(asyncAnnotationType, true);
            // 2. 方法級別切點：如果方法上有註解則匹配
            Pointcut mpc = new AnnotationMatchingPointcut(null, asyncAnnotationType, true);

            if (result == null) {
                result = new ComposablePointcut(cpc);
            } else {
                // 使用 union 合併之前的切點
                result.union(cpc);
            }
            // 將方法級別切點添加到組合切點
            result = result.union(mpc);
        }
        // 返回組合切點，如果沒有提供註解類型則返回 Pointcut.TRUE
        return (result != null ? result : Pointcut.TRUE);
    }
}
```

`AsyncAnnotationAdvisor` 的核心在於構建 `Advice` 和 `Pointcut` ：

- 構建 `Advice` ：會創建 `AnnotationAsyncExecutionInterceptor` 攔截器，在攔截器的 `invoke()` 方法中會執行通知的邏輯。
- 構建 `Pointcut` ：由 `ClassFilter` 和 `MethodMatcher` 組成，用於匹配哪些方法需要執行通知（ `Advice` ）的邏輯。

#### 後置處理邏輯

`AsyncAnnotationBeanPostProcessor` 後置處理器中實現的 `postProcessAfterInitialization()` 方法在其父類 `AbstractAdvisingBeanPostProcessor` 中，在 `Bean` 初始化之後，會進入到 `postProcessAfterInitialization()` 方法進行後置處理。

在後置處理方法中，會判斷 `Bean` 是否符合後置處理器中 `Advisor` 通知的條件，如果符合，則創建代理對象。如下：

```JAVA
// AbstractAdvisingBeanPostProcessor
public Object postProcessAfterInitialization(Object bean, String beanName) {
	if (this.advisor == null || bean instanceof AopInfrastructureBean) {
		return bean;
	}
	if (bean instanceof Advised) {
		Advised advised = (Advised) bean;
		if (!advised.isFrozen() && isEligible(AopUtils.getTargetClass(bean))) {
			if (this.beforeExistingAdvisors) {
				advised.addAdvisor(0, this.advisor);
			}
			else {
				advised.addAdvisor(this.advisor);
			}
			return bean;
		}
	}
 // 判斷給定的 Bean 是否符合後置處理器中 Advisor 通知的條件，符合的話，就創建代理對象。
	if (isEligible(bean, beanName)) {
		ProxyFactory proxyFactory = prepareProxyFactory(bean, beanName);
		if (!proxyFactory.isProxyTargetClass()) {
			evaluateProxyInterfaces(bean.getClass(), proxyFactory);
		}
  // 添加 Advisor。
		proxyFactory.addAdvisor(this.advisor);
		customizeProxyFactory(proxyFactory);
  // 返回代理對象。
		return proxyFactory.getProxy(getProxyClassLoader());
	}
	return bean;
}
```

### @Async 註解方法的攔截

`@Async` 註解方法的執行會在 `AnnotationAsyncExecutionInterceptor` 中被攔截，在 `invoke()` 方法中執行攔截器的邏輯。此時會將 `@Async` 註解標註的方法封裝爲異步任務，交給執行器來執行。

`invoke()` 方法在 `AnnotationAsyncExecutionInterceptor` 的父類 `AsyncExecutionInterceptor` 中定義，如下：

```JAVA
public class AsyncExecutionInterceptor extends AsyncExecutionAspectSupport implements MethodInterceptor, Ordered {
	@Override
	@Nullable
	public Object invoke(final MethodInvocation invocation) throws Throwable {
		Class<?> targetClass = (invocation.getThis() != null ? AopUtils.getTargetClass(invocation.getThis()) : null);
		Method specificMethod = ClassUtils.getMostSpecificMethod(invocation.getMethod(), targetClass);
		final Method userDeclaredMethod = BridgeMethodResolver.findBridgedMethod(specificMethod);

  // 1、確定異步任務執行器
		AsyncTaskExecutor executor = determineAsyncExecutor(userDeclaredMethod);

  // 2、將要執行的方法封裝爲 Callable 異步任務
		Callable<Object> task = () -> {
			try {
    // 2.1、執行方法
				Object result = invocation.proceed();
    // 2.2、如果方法返回值是 Future 類型，阻塞等待結果
				if (result instanceof Future) {
					return ((Future<?>) result).get();
				}
			}
			catch (ExecutionException ex) {
				handleError(ex.getCause(), userDeclaredMethod, invocation.getArguments());
			}
			catch (Throwable ex) {
				handleError(ex, userDeclaredMethod, invocation.getArguments());
			}
			return null;
		};
		// 3、提交任務
		return doSubmit(task, executor, invocation.getMethod().getReturnType());
	}
}
```

在 `invoke()` 方法中，主要有 3 個步驟：

1. 確定執行異步任務的執行器。
2. 將 `@Async` 註解標註的方法封裝爲 `Callable` 異步任務。
3. 將任務提交給執行器執行。

#### 1、獲取異步任務執行器

在 `determineAsyncExecutor()` 方法中，會獲取異步任務的執行器（即執行異步任務的 **線程池** ）。代碼如下：

```JAVA
// 確定異步任務的執行器
protected AsyncTaskExecutor determineAsyncExecutor(Method method) {
 // 1、先從緩存中獲取。
	AsyncTaskExecutor executor = this.executors.get(method);
	if (executor == null) {
		Executor targetExecutor;
  // 2、獲取執行器的限定符。
		String qualifier = getExecutorQualifier(method);
		if (StringUtils.hasLength(qualifier)) {
   // 3、根據限定符獲取對應的執行器。
			targetExecutor = findQualifiedExecutor(this.beanFactory, qualifier);
		}
		else {
   // 4、如果沒有限定符，則使用默認的執行器。即 Spring 提供的默認線程池：SimpleAsyncTaskExecutor。
			targetExecutor = this.defaultExecutor.get();
		}
		if (targetExecutor == null) {
			return null;
		}
  // 5、將執行器包裝爲 TaskExecutorAdapter 適配器。
  // TaskExecutorAdapter 是 Spring 對於 JDK 線程池做的一層抽象，還是繼承自 JDK 的線程池 Executor。這裏可以不用管太多，只要知道它是線程池就可以了。
		executor = (targetExecutor instanceof AsyncListenableTaskExecutor ?
				(AsyncListenableTaskExecutor) targetExecutor : new TaskExecutorAdapter(targetExecutor));
		this.executors.put(method, executor);
	}
	return executor;
}
```

在 `determineAsyncExecutor()` 方法中確定了異步任務的執行器（線程池），主要是通過 `@Async` 註解的 `value` 值來獲取執行器的限定符，根據限定符再去 `BeanFactory` 中查找對應的執行器就可以了。

如果在 `@Async` 註解中沒有指定線程池，則會通過 `this.defaultExecutor.get()` 來獲取默認的線程池，其中 `defaultExecutor` 在下邊方法中進行賦值：

```JAVA
// AsyncExecutionInterceptor
protected Executor getDefaultExecutor(@Nullable BeanFactory beanFactory) {
 // 1、嘗試從 beanFactory 中獲取線程池。
	Executor defaultExecutor = super.getDefaultExecutor(beanFactory);
 // 2、如果 beanFactory 中沒有，則創建 SimpleAsyncTaskExecutor 線程池。
	return (defaultExecutor != null ? defaultExecutor : new SimpleAsyncTaskExecutor());
}
```

其中 `super.getDefaultExecutor()` 會在 `beanFactory` 中嘗試獲取 `Executor` 類型的線程池。代碼如下：

```JAVA
protected Executor getDefaultExecutor(@Nullable BeanFactory beanFactory) {
	if (beanFactory != null) {
		try {
   // 1、從 beanFactory 中獲取 TaskExecutor 類型的線程池。
			return beanFactory.getBean(TaskExecutor.class);
		}
		catch (NoUniqueBeanDefinitionException ex) {
			try {
				// 2、如果有多個，則嘗試從 beanFactory 中獲取執行名稱的 Executor 線程池。
				return beanFactory.getBean(DEFAULT_TASK_EXECUTOR_BEAN_NAME, Executor.class);
			}
			catch (NoSuchBeanDefinitionException ex2) {
				if (logger.isInfoEnabled()) {
					// ...
				}
			}
		}
		catch (NoSuchBeanDefinitionException ex) {
			try {
    // 3、如果沒有，則嘗試從 beanFactory 中獲取執行名稱的 Executor 線程池。
				return beanFactory.getBean(DEFAULT_TASK_EXECUTOR_BEAN_NAME, Executor.class);
			}
			catch (NoSuchBeanDefinitionException ex2) {
				// ...
			}
		}
	}
	return null;
}
```

在 `getDefaultExecutor()` 中，如果從 `beanFactory` 獲取線程池失敗的話，則會創建 `SimpleAsyncTaskExecutor` 線程池。

該線程池的在每次執行異步任務時，都會創建一個新的線程去執行任務，並不會對線程進行復用，從而導致異步任務執行的開銷很大。一旦在 `@Async` 註解標註的方法某一瞬間併發量劇增，應用就會大量創建線程，從而影響服務質量甚至出現服務不可用。

同一時刻如果向 `SimpleAsyncTaskExecutor` 線程池提交 10000 個任務，那麼該線程池就會創建 10000 個線程，其的 `execute()` 方法如下：

```JAVA
// SimpleAsyncTaskExecutor：execute() 內部會調用 doExecute()
protected void doExecute(Runnable task) {
    // 創建新線程
    Thread thread = (this.threadFactory != null ? this.threadFactory.newThread(task) : createThread(task));
    thread.start();
}
```

**建議：在使用 `@Async` 時需要自己指定線程池，避免 Spring 默認線程池帶來的風險。**

在 `@Async` 註解中的 `value` 指定了線程池的限定符，根據限定符可以獲取 **自定義的線程池** 。獲取限定符的代碼如下：

```JAVA
// AnnotationAsyncExecutionInterceptor
protected String getExecutorQualifier(Method method) {
	// 1.從方法上獲取 Async 註解。
	Async async = AnnotatedElementUtils.findMergedAnnotation(method, Async.class);
 // 2. 如果方法上沒有找到 @Async 註解，則嘗試從方法所在的類上獲取 @Async 註解。
	if (async == null) {
		async = AnnotatedElementUtils.findMergedAnnotation(method.getDeclaringClass(), Async.class);
	}
 // 3. 如果找到了 @Async 註解，則獲取註解的 value 值並返回，作爲線程池的限定符。
 //    如果 "value" 屬性值爲空字符串，則使用默認的線程池。
 //    如果沒有找到 @Async 註解，則返回 null，同樣使用默認的線程池。
	return (async != null ? async.value() : null);
}
```

#### 2、將方法封裝爲異步任務

在 `invoke()` 方法獲取執行器之後，會將方法封裝爲異步任務，代碼如下：

```JAVA
// 將要執行的方法封裝爲 Callable 異步任務
Callable<Object> task = () -> {
    try {
        // 2.1、執行被攔截的方法 (proceed() 方法是 AOP 中的核心方法，用於執行目標方法)
        Object result = invocation.proceed();

        // 2.2、如果被攔截方法的返回值是 Future 類型，則需要阻塞等待結果，
        //     並將 Future 的結果作爲異步任務的結果返回。 這是爲了處理異步方法嵌套調用的情況。
        //     例如，一個異步方法內部調用了另一個異步方法，則需要等待內部異步方法執行完成，
        //     才能返回最終的結果。
        if (result instanceof Future) {
            return ((Future<?>) result).get(); // 阻塞等待 Future 的結果
        }
    }
    catch (ExecutionException ex) {
        // 2.3、處理 ExecutionException 異常。 ExecutionException 是 Future.get() 方法拋出的異常，
        handleError(ex.getCause(), userDeclaredMethod, invocation.getArguments()); // 處理原始異常
    }
    catch (Throwable ex) {
        // 2.4、處理其他類型的異常。 將異常、被攔截的方法和方法參數作爲參數調用 handleError() 方法進行處理。
        handleError(ex, userDeclaredMethod, invocation.getArguments());
    }
    // 2.5、如果方法返回值不是 Future 類型，或者發生異常，則返回 null。
    return null;
};
```

相比於 `Runnable` ，`Callable` 可以返回結果，並且拋出異常。

將 `invocation.proceed()` 的執行（原方法的執行）封裝爲 `Callable` 異步任務。這裏僅僅當 `result` （方法返回值）類型爲 `Future` 才返回，如果是其他類型則直接返回 `null` 。

因此使用 `@Async` 註解標註的方法如果使用 `Future` 類型之外的返回值，則無法獲取方法的執行結果。

#### 3、提交異步任務

在 `AsyncExecutionInterceptor # invoke()` 中將要執行的方法封裝爲 Callable 任務之後，就會將任務交給執行器來執行。提交相關的代碼如下：

```JAVA
protected Object doSubmit(Callable<Object> task, AsyncTaskExecutor executor, Class<?> returnType) {
    // 根據方法的返回值類型，選擇不同的異步執行方式並返回結果。
    // 1. 如果方法返回值是 CompletableFuture 類型
    if (CompletableFuture.class.isAssignableFrom(returnType)) {
        // 使用 CompletableFuture.supplyAsync() 方法異步執行任務。
        return CompletableFuture.supplyAsync(() -> {
            try {
                return task.call();
            }
            catch (Throwable ex) {
                throw new CompletionException(ex); // 將異常包裝爲 CompletionException，以便在 future.get() 時拋出
            }
        }, executor);
    }
    // 2. 如果方法返回值是 ListenableFuture 類型
    else if (ListenableFuture.class.isAssignableFrom(returnType)) {
        // 將 AsyncTaskExecutor 強制轉換爲 AsyncListenableTaskExecutor，
        // 並調用 submitListenable() 方法提交任務。
        // AsyncListenableTaskExecutor 是 ListenableFuture 的專用異步執行器，
        // 它可以返回一個 ListenableFuture 對象，允許添加回調函數來監聽任務的完成。
        return ((AsyncListenableTaskExecutor) executor).submitListenable(task);
    }
    // 3. 如果方法返回值是 Future 類型
    else if (Future.class.isAssignableFrom(returnType)) {
        // 直接調用 AsyncTaskExecutor 的 submit() 方法提交任務，並返回一個 Future 對象。
        return executor.submit(task);
    }
    // 4. 如果方法返回值是 void 或其他類型
    else {
        // 直接調用 AsyncTaskExecutor 的 submit() 方法提交任務。
        // 由於方法返回值是 void，因此不需要返回任何結果，直接返回 null。
        executor.submit(task);
        return null;
    }
}
```

在 `doSubmit()` 方法中，會根據 `@Async` 註解標註方法的返回值不同，來選擇不同的任務提交方式，最後任務會由執行器（線程池）執行。

### 總結

![Async原理總結](./images/async/async.png)

理解 `@Async` 原理的核心在於理解 `@EnableAsync` 註解，該註解開啓了異步任務的功能。

主要流程如上圖，會通過後置處理器來創建代理對象，之後代理對象中 `@Async` 方法的執行會走到 `Advice` 內部的攔截器中，之後將方法封裝爲異步任務，並提交線程池進行處理。

## @Async 使用建議

### 自定義線程池

如果沒有顯式地配置線程池，在 `@Async` 底層會先在 `BeanFactory` 中嘗試獲取線程池，如果獲取不到，則會創建一個 `SimpleAsyncTaskExecutor` 實現。`SimpleAsyncTaskExecutor` 本質上不算是一個真正的線程池，因爲它對於每個請求都會啓動一個新線程而不重用現有線程，這會帶來一些潛在的問題，例如資源消耗過大。

具體線程池獲取可以參考這篇文章：[淺析 Spring 中 Async 註解底層異步線程池原理｜得物技術](https://mp.weixin.qq.com/s/FySv5L0bCdrlb5MoSfQtAA)。

一定要顯式配置一個線程池，推薦`ThreadPoolTaskExecutor`。並且，還可以根據任務的性質和需求，爲不同的異步方法指定不同的線程池。

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "executor1")
    public Executor executor1() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(3);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("AsyncExecutor1-");
        executor.initialize();
        return executor;
    }

    @Bean(name = "executor2")
    public Executor executor2() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(4);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("AsyncExecutor2-");
        executor.initialize();
        return executor;
    }
}
```

`@Async` 註解中指定線程池的 Bean 名稱：

```java
@Service
public class AsyncService {

    @Async("executor1")
    public void performTask1() {
        // 任務1的邏輯
        System.out.println("Executing Task1 with Executor1");
    }

    @Async("executor2")
    public void performTask2() {
        // 任務2的邏輯
        System.out.println("Executing Task2 with Executor2");
    }
}
```

### 避免 @Async 註解失效

`@Async` 註解會在以下幾個場景失效，需要注意：

**1、同一類中調用異步方法**

如果你在同一個類內部調用一個`@Async`註解的方法，那這個方法將不會異步執行。

```java
@Service
public class MyService {

    public void myMethod() {
        // 直接通過 this 引用調用，繞過了 Spring 的代理機制，異步執行失效
        asyncMethod();
    }

    @Async
    public void asyncMethod() {
        // 異步執行的邏輯
    }
}
```

這是因爲 Spring 的異步機制是通過 **代理** 實現的，而在同一個類內部的方法調用會繞過 Spring 的代理機制，也就是繞過了代理對象，直接通過 this 引用調用的。由於沒有經過代理，所有的代理相關的處理（即將任務提交線程池異步執行）都不會發生。

爲了避免這個問題，比較推薦的做法是將異步方法移至另一個 Spring Bean 中。

```java
@Service
public class AsyncService {
    @Async
    public void asyncMethod() {
        // 異步執行的邏輯
    }
}

@Service
public class MyService {
    @Autowired
    private AsyncService asyncService;

    public void myMethod() {
        asyncService.asyncMethod();
    }
}
```

**2、使用 static 關鍵字修飾異步方法**

如果`@Async`註解的方法被 `static` 關鍵字修飾，那這個方法將不會異步執行。

這是因爲 Spring 的異步機制是通過代理實現的，由於靜態方法不屬於實例而是屬於類且不參與繼承，Spring 的代理機制（無論是基於 JDK 還是 CGLIB）無法攔截靜態方法來提供如異步執行這樣的增強功能。

篇幅問題，這裏沒有進一步詳細介紹，不瞭解的代理機制的朋友，可以看看我寫的 [Java 代理模式詳解](https://javaguide.cn/java/basis/proxy.html)這篇文章。

如果你需要異步執行一個靜態方法的邏輯，可以考慮設計一個非靜態的包裝方法，這個包裝方法使用 `@Async` 註解，並在其內部調用靜態方法

```java
@Service
public class AsyncService {

    @Async
    public void asyncWrapper() {
        // 調用靜態方法
        SClass.staticMethod();
    }
}

public class SClass {
    public static void staticMethod() {
        // 執行一些操作
    }
}
```

**3、忘記開啓異步支持**

Spring Boot 默認情況下不啓用異步支持，確保在主配置類 `Application` 上添加`@EnableAsync`註解以啓用異步功能。

```java
@SpringBootApplication
@EnableAsync
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**4、`@Async` 註解的方法所在的類必須是 Spring Bean**

`@Async` 註解的方法必須位於 Spring 管理的 Bean 中，只有這樣，Spring 才能在創建 Bean 時應用代理，代理能夠攔截方法調用並實現異步執行的邏輯。如果該方法不在 Spring 管理的 bean 中，Spring 就無法創建必要的代理，`@Async` 註解就不會產生任何效果。

### 返回值類型

建議將 `@Async` 註解方法的返回值類型定義爲 `void` 和 `Future` 。

- 如果不需要獲取異步方法返回的結果，將返回值類型定義爲 `void` 。
- 如果需要獲取異步方法返回的結果，將返回值類型定義爲 `Future`（例如`CompletableFuture` 、 `ListenableFuture` ）。

如果將 `@Async` 註解方法的返回值定義爲其他類型（如 `Object` 、 `String` 等等），則無法獲取方法返回值。

這種設計符合異步編程的基本原則，即調用者不應立即期待一個結果，而是應該能夠在未來某個時間點獲取結果。如果返回類型是 `Future`，調用者可以使用這個返回的 `Future` 對象來查詢任務的狀態，取消任務，或者在任務完成時獲取結果。

### 處理異步方法中的異常

異步方法中拋出的異常默認不會被調用者捕獲。爲了管理這些異常，建議使用`CompletableFuture`的異常處理功能，或者配置一個全局的`AsyncUncaughtExceptionHandler`來處理沒有正確捕獲的異常。

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer{

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return new CustomAsyncExceptionHandler();
    }

}

// 自定義異常處理器
class CustomAsyncExceptionHandler implements AsyncUncaughtExceptionHandler {

    @Override
    public void handleUncaughtException(Throwable ex, Method method, Object... params) {
        // 日誌記錄或其他處理邏輯
    }
}
```

### 未考慮事務管理

`@Async`註解的方法需要事務支持時，務必在該異步方法上獨立使用。

```java
@Service
public class AsyncTransactionalService {

    @Async
    // Propagation.REQUIRES_NEW 表示 Spring 在執行異步方法時開啓一個新的、與當前事務無關的事務
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void asyncTransactionalMethod() {
        // 這裏的操作會在新的事務中執行
        // 執行一些數據庫操作
    }
}
```

### 未指定異步方法執行順序

`@Async`註解的方法執行是非阻塞的，它們可能以任意順序完成。如果需要按照特定的順序處理結果，你可以將方法的返回值設定爲 `Future` 或 `CompletableFuture` ，通過返回值對象來實現一個方法在另一個方法完成後再執行。

```java
@Async
public CompletableFuture<String> fetchDataAsync() {
    return CompletableFuture.completedFuture("Data");
}

@Async
public CompletableFuture<String> processDataAsync(String data) {
    return CompletableFuture.supplyAsync(() -> "Processed " + data);
}
```

`processDataAsync` 方法在 `fetchDataAsync`後執行：

```java
CompletableFuture<String> dataFuture = asyncService.fetchDataAsync();
dataFuture.thenCompose(data -> asyncService.processDataAsync(data))
          .thenAccept(result -> System.out.println(result));
```

##
