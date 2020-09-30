#### 所属模块:  core 模块
####  简单配置: 不对 remember-me 进行任何配置, 会使用默认值.
####  详细配置: `demo 模块 -> `[basic-detail-example](https://github.com/ZeroOrInfinity/UMS/tree/master/demo/basic-detail-example/src/main/resources/application.yml)
```yaml
security:
  client:
    # 设置记住我功能的缓存时长，默认 14 天. If a duration suffix is not specified, seconds will be used.
    # 记住我功能默认通过 org.springframework.security.web.authentication.rememberme.JdbcTokenRepositoryImpl 存入数据库中
    # 实现 BasedRememberMeTokenRepositoryFactory 可以自定义缓存方式
    remember-me:
      remember-me-timeout: P14D
      remember-me-cookie-name: rememberMe
      remember-me-parameter: rememberMe
      # 当为 true 时 rememberMe 只能用于 https, 默认为 false
      use-secure-cookie: false
```