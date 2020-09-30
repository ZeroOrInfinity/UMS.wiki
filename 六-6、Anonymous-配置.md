#### 所属模块:  core 模块
#### 简单配置: 不对 anonymous 进行任何配置, 默认开启 anonymous 功能.
#### 详细配置: `demo 模块 -> `[basic-detail-example](https://github.com/ZeroOrInfinity/UMS/tree/master/demo/basic-detail-example/src/main/resources/application.yml)
```yaml
security:
  client:
    anonymous:
      # anonymous 是否开启, 默认为 true;
      anonymous-is-open: true
      # 匿名用户名称, 默认为 anonymous
      principal: anonymous
      # 匿名用户权限 list, 默认为 ROLE_ANONYMOUS
      authorities:
        - ROLE_ANONYMOUS
        - /test/permission:add
        - /test/permission:list
        - /test/pass/:list
```