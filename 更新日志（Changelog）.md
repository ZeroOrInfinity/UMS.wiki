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
