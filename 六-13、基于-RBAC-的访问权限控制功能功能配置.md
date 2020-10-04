#### 所属模块:  core 模块
- 访问权限控制功能: 基于 RBAC 的访问权限控制, 增加了更加细粒度的权限控制, 支持 restfulApi; 如: 对菜单与按钮的权限控制: 具体可参考 `demo 模块 -> `[permission-example](https://github.com/ZeroOrInfinity/UMS/tree/master/demo/permission-example/src/main/resources/application.yml)
- 使用方法(Usage): 
  - 默认实现了 `hasPermission(..)` 表达式, 实现 `AbstractUriAuthorizeService` 即生效,
      1. 默认启用 `httpSecurity.authorizeRequests().anyRequest().access("hasPermission(request, authentication)");` 方式. 
      2. 如果开启注解方式( `@UriAuthorize 或 @EnableGlobalMethodSecurity(prePostEnabled = true)` ): 则通过注解 `@PerAuthority
      ("hasPermission('/users/**', '/users/**:list')")` 方式生效.
#### 详细配置: `demo 模块 -> `[permission-example](https://github.com/ZeroOrInfinity/UMS/tree/master/demo/permission-example/src/main/resources/application.yml)
##### UriAuthorizeServiceImpl.java
```java
package demo.permission.service.impl;

import demo.service.SysRoleService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import top.dcenter.ums.security.core.api.permission.service.AbstractUriAuthorizeService;
import top.dcenter.ums.security.core.permission.dto.UriResourcesDTO;

import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.Map;
import java.util.Optional;

/**
 * request 的 uri 访问权限控制服务.<br>
 * 注意点: <br>
 * 修改与添加权限后更新一下角色的权限:<br>
 * <pre>
 *     // 修改或添加权限一定要更新 updateRolesAuthorities 缓存, 有两种方式：一种发布事件，另一种是直接调用服务；推荐用发布事件(异步执行)。
 *     // 1. 推荐用发布事件(异步执行)
 *     applicationContext.publishEvent(new UpdateRolesAuthoritiesEvent(true));
 *     // 2. 直接调用服务
 *     abstractUriAuthorizeService.updateRolesAuthorities();
 * </pre>
 * @author zyw
 * @version V1.0  Created by 2020/9/8 21:54
 */
@Service
@Slf4j
public class UriAuthorizeServiceImpl extends AbstractUriAuthorizeService {

    @SuppressWarnings("SpringJavaAutowiredFieldsWarningInspection")
    @Autowired
    private SysRoleService sysRoleService;

    /**
     * 获取角色的 uri 的权限 map.<br>
     *     返回值为: Map(role, Map(uri, UriResourcesDTO))
     * @return Map(String, Map(String, String)) 的 key 为必须包含"ROLE_"前缀的角色名称(如: ROLE_ADMIN), value 为 UriResourcesDTO map
     * (key 为 uri, 此 uri 可以为 antPath 通配符路径,如 /user/**; value 为 UriResourcesDTO).
     */
    @Override
    public Optional<Map<String, Map<String, UriResourcesDTO>>> getRolesAuthorities() {

        // 从数据源获取 RolesAuthorities
        Map<String, Map<String, UriResourcesDTO>> rolesAuthorities = sysRoleService.getRolesAuthorities();

        return Optional.of(rolesAuthorities);
    }

    /**
     * @param status   返回状态 
     * @param response response
     */
    @Override
    public void handlerError(int status, HttpServletResponse response) {
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");
        response.setStatus(status);
        try (PrintWriter writer = response.getWriter())
        {
            writer.write("{\"msg\":\"demo: 您没有访问权限或未登录\"}");
            writer.flush();
        }
        catch (IOException e)
        {
            log.error(e.getMessage(), e);
        }
    }

}
```
##### PermissionController.java
```java
package demo.permission.controller;

import demo.permission.service.UriPermissionService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.lang.NonNull;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import top.dcenter.ums.security.core.api.service.UmsUserDetailsService;
import top.dcenter.ums.security.core.enums.ErrorCodeEnum;
import top.dcenter.ums.security.core.permission.annotation.UriAuthorize;
import top.dcenter.ums.security.core.permission.config.EnableUriAuthorize;
import top.dcenter.ums.security.core.permission.config.UriAuthorizeInterceptorAutoConfiguration;
import top.dcenter.ums.security.core.permission.enums.PermissionSuffixType;
import top.dcenter.ums.security.core.vo.ResponseResult;

/**
 * 权限测试控制器: <br>
 *
 * &#64;PreAuthorize 注解需要 @EnableGlobalMethodSecurity(prePostEnabled = true) 支持,
 * 在 @EnableUriAuthorize 中 {@link UriAuthorizeInterceptorAutoConfiguration}已配置, 不需要再次配置. <br>
 * &#64;UriAuthorize 注解需要 @EnableUriAuthorize 支持.<br>
 *
 * 注意: <br>
 *     <pre>
 *         &#64;PreAuthorize("hasPermission('/users', '/users:list')")
 *         // equivalent to
 *         &#64;UriAuthorize("/users:list")
 *     </pre>
 *     也就是说: 直接使用
 *     <pre>
 *         &#64;EnableGlobalMethodSecurity(prePostEnabled = true)
 *     </pre>
 *     即可.
 *     2. 修改与添加权限后一定要更新一下角色的权限:
 *     <pre>
 *         // 修改或添加权限一定要更新 updateRolesAuthorities 缓存, 有两种方式：一种发布事件，另一种是直接调用服务；推荐用发布事件(异步执行)。
 *         // 1. 推荐用发布事件(异步执行)
 *         applicationContext.publishEvent(new UpdateRolesAuthoritiesEvent(true));
 *         // 2. 直接调用服务
 *         abstractUriAuthorizeService.updateRolesAuthorities();
 *     </pre>
 * @author zyw
 * @version V1.0  Created by 2020/9/9 22:49
 */
@SuppressWarnings({"SpringJavaAutowiredFieldsWarningInspection"})
@RestController
@Slf4j
@EnableUriAuthorize
public class PermissionController {

    @Autowired
    private UriPermissionService uriPermissionService;
    @Autowired
    private UmsUserDetailsService userDetailsService;


    /**
     * 用户注册, 默认添加角色(admin,ROLE_USER), 权限放行,不需要登录, 默认密码: admin
     * @param mobile    mobile
     * @return  ResponseResult
     */
    @GetMapping("/addUser/{mobile}")
    public ResponseResult addUser(@PathVariable String mobile) {
        try {
            UserDetails userDetails = userDetailsService.registerUser(mobile);

            // 测试用例, 会返回密码, 生产上禁用
            return ResponseResult.success(null, userDetails);
        }
        catch (Exception e) {
            String msg = String.format("用户注册-失败: 手机号：%s, 注册失败: %s", mobile, e.getMessage());
            log.error(msg, e);
            return ResponseResult.fail(ErrorCodeEnum.USER_REGISTER_FAILURE, mobile);
        }
    }

    /**
     * 添加 role 的 uri 的权限, role 不存在自动创建, resources 不存在自动创建
     * @param role          role
     * @param uri           uri
     * @param restfulMethod request method
     * @return  ResponseResult
     */
    @GetMapping("/addPermissionData/{role}")
    public ResponseResult addPermissionData(@PathVariable String role, @NonNull String uri, @NonNull String restfulMethod) {
        PermissionSuffixType permissionType = PermissionSuffixType.getPermissionType(restfulMethod);
        if (permissionType == null)
        {
            return ResponseResult.fail(ErrorCodeEnum.PARAMETER_ERROR, restfulMethod);
        }
        boolean result = uriPermissionService.addUriPermission(role, uri, permissionType);
        if (!result)
        {
            return ResponseResult.fail(ErrorCodeEnum.ADD_PERMISSION_FAILURE);
        }

        return ResponseResult.success();
    }

    /**
     * 删除 role 的 uri 的权限, role 不存在自动创建, resources 不存在自动创建.<br>
     * @param role          role
     * @param uri           uri
     * @param restfulMethod request method
     * @return  ResponseResult
     */
    @GetMapping("/delPermissionData/{role}")
    public ResponseResult delPermissionData(@PathVariable String role, @NonNull String uri,
                                          @NonNull String restfulMethod) {
        PermissionSuffixType permissionType = PermissionSuffixType.getPermissionType(restfulMethod);
        if (permissionType == null)
        {
            return ResponseResult.fail(ErrorCodeEnum.PARAMETER_ERROR, restfulMethod);
        }
        boolean result = uriPermissionService.delUriPermission(role, uri, permissionType);
        if (!result)
        {
            return ResponseResult.fail(ErrorCodeEnum.DEL_PERMISSION_FAILURE);
        }

        return ResponseResult.success();
    }

    /**
     * 测试有 /test/permission:add 权限, 放行. <br>
     */
    @UriAuthorize("/test/permission/**:add")
    @GetMapping("/test/permission/{id}")
    public String testPermission(@PathVariable("id") String id) {
        return "test permission: " + id;
    }


    /**
     * 测试不匹配 /test/deny:add 权限, 禁止访问. <br>
     * <pre>
     *      // 取消 @EnableUriAuthorize, 设置ClientProperties.accessExp = "hasPermission(request, authentication)"
     *      // 等效于下面代码
     *      String accessExp = "hasPermission(request, authentication)";
     *      httpSecurity.authorizeRequests().anyRequest().access(accessExp);
     *      // 直接放行, 因为 ROLE_USER 添加了 uri="/test/deny/**" 的 "/test/deny/**:list" 权限
     * </pre>
     */
    @UriAuthorize("/test/deny/**:add")
    @GetMapping("/test/deny/{id}")
    public String testDeny(@PathVariable("id") String id) {
        return "test deny: " + id;
    }

    /**
     * 此 uri 已经设置 PERMIT_ALL, 不用登录验证.<br>
     * <pre>
     *      // 取消 @EnableUriAuthorize, ClientProperties.accessExp = "hasPermission(request, authentication)"
     *      String accessExp = "hasPermission(request, authentication)";
     *      httpSecurity.authorizeRequests().anyRequest().access(accessExp);
     *      // 直接放行 因为设置了 PERMIT_ALL,
     * </pre>
     *
     * 没有注解 @UriAuthorize 直接放行. <br>
     * 没有注解 @PreAuthorize("hasPermission('/test/pass/**', '/test/pass/**:list')") 直接访问. <br>
     * 有注解时, 禁止访问:<br>
     *     <pre>
     *         &#64;PreAuthorize("hasPermission('/test/pass/**', '/test/pass/**:list')")
     *         // equivalent to
     *         &#64;UriAuthorize("/test/pass/**:list")
     *     </pre>
     */
    @PreAuthorize("hasPermission('/test/pass/**', '/test/pass/**:list')")
    @GetMapping("/test/pass/{id}")
    public String testPass(@PathVariable("id") String id) {
        return "test pass: " + id;
    }

    /**
     * 用户的 AuthorityList("admin, ROLE_USER"),
     * 有注解 @PreAuthorize("HAS_ROLE('admin')") 没有 admin role, 禁止访问. <br>
     */
    @PreAuthorize("hasRole('admin')")
    @GetMapping("/test/role/admin/{id}")
    public String testRoleAdmin(@PathVariable("id") String id) {
        return "test role admin: " + id;
    }

    /**
     * 用户的 AuthorityList("admin, ROLE_USER"),
     * 有注解 @PreAuthorize("HAS_ROLE('USER')"), 有 USER role, 直接放行. <br>
     */
    @PreAuthorize("hasRole('USER')")
    @GetMapping("/test/role/user/{id}")
    public String testRoleUser(@PathVariable("id") String id) {
        return "test role user: " + id;
    }

    /**
     * 用户的 AuthorityList("admin, ROLE_USER"),
     * 有注解 @PreAuthorize("HAS_AUTHORITY('admin')"), 有 admin authority, 直接放行. <br>
     */
    @PreAuthorize("hasAuthority('admin')")
    @GetMapping("/test/auth/admin/{id}")
    public String testRoleAuthAdmin(@PathVariable("id") String id) {
        return "test role admin: " + id;
    }

}
```

##### application.yml
```yaml
# 此配置其实与权限设置无关. 只是 permission-example 示例用到了 jpa, 在这里配置了一下 
server:
  port: 9090

spring:
  profiles:
    active: dev
  # mysql
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://127.0.0.1:3306/ums?useSSL=false&useUnicode=true&characterEncoding=UTF-8&zeroDateTimeBehavior=convertToNull&serverTimezone=Asia/Shanghai
    username: root
    password: 123456
  # thymeleaf
  thymeleaf:
    encoding: utf-8
    prefix: classpath:/templates/
    suffix: .htm
    servlet:
      content-type: text/html;charset=UTF-8
  # jackson
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: GMT+8

  # session 简单配置
  session:
    # session 存储模式设置, 要导入相应的 spring-session 类的依赖, 默认为 none, 分布式服务应用把 session 放入 redis 等中间件
    store-type: none
    # session 过期时间
    timeout: PT1000s

  # 权限功能: jpa 配置
  jpa:
    generate-ddl: false
    show-sql: false



ums:
  client:
     # 设置登录后返回格式(REDIRECT 与 JSON): 默认 JSON
    login-process-type: redirect
    # 登录页(必须自己实现)
    login-page: /login
    # 登录失败页(必须自己实现)
    failure-url: /login
    # 登录成功页(必须自己实现)
    success-url: /
    # 设置登出 url, 默认为 /logout
    logout-url: /logout
    # 设置登出后跳转的 url(必须自己实现), 默认为 /login
    logout-success-url: /login
    # 不需要认证的静态资源 urls, 例如: /resources/**, /static/**
    ignoring-urls:
      - /static/**
    # 不需要认证的 uri(可以带 HttpMethod 后缀; 用:隔开), 例如: /user/** 或 /user/**:post, 默认为 空 Set.
    permit-urls:
      - /test/pass/**:GET
      - /addUser/**:GET

    # =============== login routing 功能: 解决跳转登录成功后不能跳转原始请求的问题 ===============

    # 是否开启根据不同的uri跳转到相对应的登录页, 默认为: false, 当为 true 时还需要配置 loginUnAuthenticationRoutingUrl 和 authRedirectSuffixCondition
    open-authentication-redirect: true
    # 当请求需要身份认证时，默认跳转的url 会根据 authJumpSuffixCondition 条件判断的认证处理类型的 url，默认实现 /authentication/require,
    # 当 openAuthenticationRedirect = true 时生效. 
    login-un-authentication-routing-url: /authentication/require
    # 设置 uri 相对应的跳转登录页, 例如：key=/**: value=/login.html, 用等号隔开key与value, 如: /**=/login.html, 默认为空.
    # 当 openAuthenticationRedirect = true 时生效.
    # 支持通配符, 匹配规则： /user/aa/bb/cc.html 匹配 pattern：/us?r/**/*.html, /user/**, /user/*/bb/c?.html, /user/**/*.*.
    # 规则具体看 AntPathMatcher.match(pattern, path)
    auth-redirect-suffix-condition:
      - '/hello=/login2'
      - '/user/**=/login'
      - '/order/**=/login'
      - '/file/**=/login'
      - '/social/**=/signIn.html'

---
 spring:
  profiles: dev
  mvc:
    throw-exception-if-no-handler-found: true
  # 权限功能: jpa 配置
  jpa:
     generate-ddl: true
    show-sql: true
    database: mysql


debug: true

server:
   servlet:
     context-path: /demo
```