## 2.0.2
### Fixes and Improvements:
1. 集成 JustAuth, 支持所有 JustAuth 支持的第三方授权登录，登录后自动注册或绑定。
2. 支持定时刷新 accessToken, 支持分布式定时任务。
3. 支持第三方授权登录的用户信息表与 token 信息表的缓存功能。
4. 支持第三方绑定与解绑及查询接口(top.dcenter.ums.security.core.oauth.repository.UsersConnectionRepository).
5. 支持线程池配置
6. 添加抑制非法反射警告, 适用于jdk11, 通过属性可以开启与关闭
7. 添加 spring cache 对 @Cacheable 操作异常处理, 缓存穿透处理(TTL随机20%上下浮动), 缓存击穿处理(添加对null值的缓存, 新增与更新时更新null值)
8. 移除 fastJson, 改成 Jackson.
9. 优化返回客户端 Json 字符串时 ObjectMapper 的调用方式.
10. 修复 SpotBugs analysis 扫描出的噪点.
11. 其他优化与改进
12. java 文件添加 LICENSE 信息头.

## 1.2.0
### Fixes and Improvements:
1. 增加权限控制 hasPermission(..) 方法的表达式处理器; 默认启用 httpSecurity.authorizeRequests().anyRequest().access("hasPermission(request, authentication)");
2. 添加 ClientProperties.accessExp="hasPermission(request, authentication)" 配置, 等效于 httpSecurity.authorizeRequests().anyRequest().access("hasPermission(request, authentication)");
3. 更新 ClientProperties.permitUrls 的处理方式, 使其可以解析 uri (带 HttpMethod 后缀; 用:隔开, 例如:/user/**:POST); 兼容旧模式.
4. 删除 UriAuthorizeFilter , 删除权限的过滤器授权模式, 用 hasPermission(request, authentication) 表达式替换.
5. 更新 SecurityCoreAutoConfigurer 中 httpSecurity 的权限配置方式, 使其完全支持 restfulAPI 风格的权限验证模式.
6. 更新与权限相关的配置/注释/文档.
7. 修复滑块验证码验证失败后复用.
8. 更新成功登录跳转逻辑, session失效跳转逻辑.
9. 优化获取 redirectUrl 逻辑.
10. ResponseResult 去除有歧义的静态方法.
11. PasswordEncoder BCryptPasswordEncoder 更改为 DelegatingPasswordEncoder, 但默认加密方式还是 BCryptPasswordEncoder.
12. 重命名 AbstractUserDetailsService 为 UmsUserDetailsService,
重命名 AbstractSocialUserDetailsService 为 UmsSocialUserDetailsService,
并更改抽象类为接口.

## 1.1.5.1
### Fixes and Improvements:
1. 添加更新角色权限异步监听器.
2. 修复 permission-example SysResourcesJpaRepository.findByRoleIdAndUrl() sql语句错误; 优化事务.

## 1.1.5
### Fixes and Improvements:
1. 修复 hasRole(roleArray) 只判断 roleArray[0] 的 bug.
2. 在 HttpSecurityAware 添加 anyRequest().access(EXP) 的 EXP 类型的常量 ACCESS.

## 1.1.4
### Fixes and Improvements:
1. 修复 登录路由未开启的情况下: BaseAuthenticationSuccessHandler 不能自动注册到 IOC 的 bug.
2. 更改属性配置前缀 security -> ums.
3. 添加获取验证码 url 前缀自定义配置.

## 1.1.3-alpha
### Fixes and Improvements:
修复 ClientAuthenticationFialureHandler NPE bug
更新验证码算法， 移动 SliberCodeFactory 到 api 包
更新 README.md, 添加 Readme.osc.md, 使其在gitee时显示 Readme.osc.md 内容，在 Github 时显示 README.md 内容

## 1.1.2-alpha
### Fixes and Improvements: 
1. 修复在响应方式为 redirect 时 session 失效跳转登录后无法跳转到原始 url, 使用登录路由功能时完美解决. 
2. 修复Failurehandler NPE bug. 
3. 根据 callbackUrl/loginRoutingUrl/invalidSessionUrl/sliderCheckUrl 设置的属性动态注入到对应 @RequestMapping 注解上的 value 中.
4. 替换 commons-lang 为 commons-lang3, 更新其他依赖版本. 
5. 添加滑块验证码. 
6. demo模块添加各个功能的 example 示例. 
7. 其他代码的改进.

## 1.1.0-Beta3
### Fixes and Improvements: 
1. 设置统一回调地址时, 添加ServletContextPath. 
2. 优化 session 失效跳转逻辑. 
3. 修复第三方登录自动注册功能失效 bug, 更改注册功能属性名称. 
4. 修复 NPE bug. 
5. img 标签提交俩次的问题. 
6. 修复不能按设置是否自动加载第三方登录配置的 bug. 
7. 优化签到服务. 
8. 优化 authoritySet 转 roleSet 时的不必要的逻辑. 
9. 添加各个功能的 example demo模块. 
10. 更新 README.md."

## 1.1.0-Beta2
### Fixes and Improvements: 
1. 修复手机登录 ajax 提交, 成功登录跳转链接不带 ServletContextPath 问题.
2. 更新 spring-boot/spring-cloud/spring-security 版本.
3. 回调地址路由加解密时字符串与 byte[] 转换添加 charset.
4. 修复认证失败, 获取请求体(当为空) NPE 的 bug.
5. 修复认证成功, 返回跳转 url 不带 ServletContextPath 的 bug.
6. 修复认证失败, 返回 status 错误问题.
