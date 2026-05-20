# 芋道（yudao）项目 Code Wiki

## 一、项目概述

### 1.1 项目简介

芋道是一款以开发者为中心的中国开源快速开发平台，基于 Apache License 2.0 协议开源，个人与企业可免费使用。该项目源自 RuoYi-Vue，经过重构优化后端代码和美化前端界面，形成了当前这套完整的微服务架构体系。项目代码遵循《阿里巴巴 Java 开发手册》规范，代码注释详细，质量可靠。

### 1.2 技术选型

本项目采用业界主流的微服务技术栈构建，具体包括以下几个核心层面：

**后端技术栈**

- 基础框架：JDK 8 配合 Spring Boot 2.7.18，同时提供 JDK 17/21 与 Spring Boot 3.2 的 master-jdk17 分支
- 微服务架构：Spring Cloud Alibaba 2021.0.6.2，整合 Nacos（注册中心与配置中心）、Sentinel（服务保障）、Seata（分布式事务）
- 持久层：MyBatis Plus 3.5.16、Druid 1.2.28 连接池，支持 MySQL、Oracle、PostgreSQL、SQL Server、MariaDB、达梦 DM、TiDB 等多种数据库
- 缓存层：Redis 5.0/6.0 配合 Redisson 4.3.1 实现分布式缓存与分布式锁
- 消息队列：支持 RocketMQ、Kafka、RabbitMQ 以及 Redis 消息队列
- 安全框架：Spring Security 5.8.16 实现认证授权，支持 Token 机制和多租户 SaaS 场景
- 工作流：Flowable 6.8.1 实现业务流程管理
- 任务调度：XXL-Job 2.4.0 实现定时任务管理
- 文档生成：SpringDoc OpenAPI 1.8.0 与 Knife4j 4.5.0 生成 API 文档
- 监控追踪：Spring Boot Admin 2.7.15、SkyWalking 8.12.0 实现应用监控与链路追踪

**前端技术栈**

- 管理后台电脑端：提供 Vue3 + element-plus、Vue3 + vben（ant-design-vue）、Vue2 + element-ui 三种版本
- 管理后台移动端：采用 uni-app 方案，一份代码支持 APP、小程序、H5 多端适配

**工具库**

- 对象转换：MapStruct 1.6.3
- JSON 处理：Jackson 2.13.3
- 工具类：Hutool 5.8.44
- Excel 处理：FastExcel 1.3.0
- 代码生成：Velocity 2.4

## 二、项目架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                          前端层（UI Layer）                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────┐ │
│  │ Vue3 admin  │  │ Vue3 vben   │  │ Vue2 admin  │  │ uni-app │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────┘ │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      网关层（Gateway Layer）                       │
│                    yudao-gateway（Spring Cloud Gateway）           │
│         ┌─────────────────────────────────────────────────┐      │
│         │  路由转发 │ 权限校验 │ 限流熔断 │ 日志记录 │ 跨域处理   │      │
│         └─────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
                                │
        ┌───────────┬───────────┬───────────┬───────────┐
        ▼           ▼           ▼           ▼           ▼
┌───────────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌─────────┐
│  system-server│ │  infra-   │ │  member-  │ │   bpm-    │ │ pay-    │
│               │ │  server   │ │  server   │ │  server   │ │ server  │
└───────────────┘ └───────────┘ └───────────┘ └───────────┘ └─────────┘
        │           │           │           │           │
        ▼           ▼           ▼           ▼           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    框架层（Framework Layer）                       │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ yudao-spring-boot-starter-*: Web │ Security │ MyBatis │     ││
│  │ Redis │ Job │ MQ │ Monitor │ Protection │ Tenant │ Excel │  ││
│  └─────────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ yudao-common：通用工具类 │ 异常处理 │ 分页封装 │ 数据传输对象  ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                       基础设施层（Infrastructure）                  │
│      ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│      │  Nacos   │  │ Sentinel │  │ XXL-Job │  │ Seata    │     │
│      │ 注册配置中心│  │ 限流熔断  │  │ 定时任务  │  │ 分布式事务│     │
│      └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
│      ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│      │  MySQL   │  │  Redis   │  │ Kafka/RMQ│  │ SkyWalking│    │
│      │ 数据库存储 │  │ 缓存服务  │  │ 消息队列  │  │ 链路追踪  │     │
│      └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 模块依赖关系

项目采用 Maven 多模块组织，模块间的依赖关系如下所示：

```
yudao（根项目）
├── yudao-dependencies（依赖版本管理 BOM）
├── yudao-gateway（API 网关）
├── yudao-framework（框架层）
│   ├── yudao-common（通用组件）
│   ├── yudao-spring-boot-starter-env（环境配置）
│   ├── yudao-spring-boot-starter-web（Web 相关）
│   ├── yudao-spring-boot-starter-security（安全认证）
│   ├── yudao-spring-boot-starter-mybatis（持久层）
│   ├── yudao-spring-boot-starter-redis（缓存）
│   ├── yudao-spring-boot-starter-websocket（WebSocket）
│   ├── yudao-spring-boot-starter-job（定时任务）
│   ├── yudao-spring-boot-starter-mq（消息队列）
│   ├── yudao-spring-boot-starter-monitor（监控）
│   ├── yudao-spring-boot-starter-protection（服务保障）
│   ├── yudao-spring-boot-starter-rpc（远程调用）
│   ├── yudao-spring-boot-starter-excel（Excel 处理）
│   ├── yudao-spring-boot-starter-test（单元测试）
│   ├── yudao-spring-boot-starter-biz-tenant（多租户）
│   ├── yudao-spring-boot-starter-biz-data-permission（数据权限）
│   └── yudao-spring-boot-starter-biz-ip（IP 解析）
└── yudao-server（主服务入口，整合所有业务模块）
    ├── yudao-module-system（系统功能模块）
    │   ├── yudao-module-system-api
    │   └── yudao-module-system-server
    ├── yudao-module-infra（基础设施模块）
    │   ├── yudao-module-infra-api
    │   └── yudao-module-infra-server
    ├── yudao-module-member（会员中心模块）
    ├── yudao-module-bpm（工作流模块）
    ├── yudao-module-pay（支付模块）
    ├── yudao-module-mall（商城模块）
    ├── yudao-module-erp（ERP 模块）
    ├── yudao-module-crm（CRM 模块）
    ├── yudao-module-mes（MES 模块）
    ├── yudao-module-wms（WMS 模块）
    ├── yudao-module-ai（AI 大模型模块）
    ├── yudao-module-iot（物联网模块）
    ├── yudao-module-mp（微信公众号模块）
    └── yudao-module-report（报表模块）
```

### 2.3 包结构规范

每个业务模块遵循统一的三层架构加 API 分离的包结构规范：

```
cn.iocoder.yudao.module.{module-name}
├── {module-name}-api（对外暴露的 API 接口）
│   └── cn.iocoder.yudao.module.{module}.api
│       ├── enums（枚举类）
│       └── {domain}（业务域，如 user、dept、dict 等）
│           ├── dto（数据传输对象）
│           └── {domain}Api.java（API 接口定义）
│
└── {module-name}-server（服务端实现）
    └── cn.iocoder.yudao.module.{module}
        ├── {module-name}ServerApplication.java（启动类）
        ├── controller（控制器层）
        │   └── admin（管理后台接口）
        │       └── {domain}（业务域目录）
        │           ├── {Domain}Controller.java
        │           └── vo（视图对象）
        │               ├── {Domain}CreateReqVO.java
        │               ├── {Domain}UpdateReqVO.java
        │               ├── {Domain}RespVO.java
        │               └── {Domain}PageReqVO.java
        │   └── app（移动端接口）
        ├── service（服务层）
        │   ├── {domain}（业务域目录）
        │   │   ├── {Domain}Service.java（服务接口）
        │   │   └── {Domain}ServiceImpl.java（服务实现）
        ├── convert（对象转换）
        │   └── {domain}/{Domain}Convert.java（MapStruct 转换器）
        ├── dal（数据访问层）
        │   ├── dataobject（数据对象实体）
        │   │   └── {Domain}DO.java
        │   └── mysql（MyBatis Mapper）
        │       └── {Domain}Mapper.java
        └── framework（框架配置）
            ├── security（安全配置）
            ├── rpc（RPC 配置）
            └── {feature}（特性配置）
```

## 三、核心模块详解

### 3.1 yudao-gateway（网关模块）

网关模块基于 Spring Cloud Gateway 实现，负责统一入口的所有网关相关功能。

**主要功能职责**

网关作为系统的统一入口，承担路由转发、权限校验、限流熔断、日志记录和跨域处理等核心职责。所有前端请求首先经过网关进行预处理，再分发到后端各个业务服务。

**核心类说明**

| 类名 | 包路径 | 功能说明 |
|------|--------|----------|
| GatewayServerApplication | cn.iocoder.yudao.gateway | 网关服务启动类，负责初始化 Spring Cloud Gateway |
| TokenAuthenticationFilter | cn.iocoder.yudao.gateway.filter.security | Token 认证过滤器，验证请求头中的认证令牌有效性 |
| CorsFilter | cn.iocoder.yudao.gateway.filter.cors | 跨域请求过滤器，处理前端跨域访问 |
| AccessLogFilter | cn.iocoder.yudao.gateway.filter.logging | 访问日志过滤器，记录每个请求的访问信息 |
| GrayReactiveLoadBalancerClientFilter | cn.iocoder.yudao.gateway.filter.grey | 灰度发布负载均衡过滤器，支持金丝雀发布 |
| GrayLoadBalancer | cn.iocoder.yudao.gateway.filter.grey | 灰度负载均衡器实现类 |
| GlobalExceptionHandler | cn.iocoder.yudao.gateway.handler | 网关全局异常处理器 |
| SecurityFrameworkUtils | cn.iocoder.yudao.gateway.util | 安全框架工具类，提供获取当前登录用户的辅助方法 |
| WebFrameworkUtils | cn.iocoder.yudao.gateway.util | Web 框架工具类，提供请求上下文相关的辅助方法 |

**路由配置**

网关配置了到各个业务服务的路由规则，采用 grayLb（灰度负载均衡）进行路由分发。路由配置示例如下：

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: system-admin-api
          uri: grayLb://system-server
          predicates:
            - Path=/admin-api/system/**
```

### 3.2 yudao-module-system（系统功能模块）

系统模块是整个平台最核心的通用业务模块，提供了用户管理、权限管理、部门管理、角色管理、字典管理、租户管理等企业级应用必备的基础功能。

**主要功能职责**

该模块封装了系统运行所需的基础业务功能，包括用户认证授权、组织架构管理、权限控制、数据字典、系统通知、短信邮件服务、社交登录等。这些功能作为通用能力，被其他业务模块依赖和使用。

**子模块划分**

| 子模块 | 功能说明 |
|--------|----------|
| 用户管理 | 系统操作用户配置、用户状态监控、在线用户管理 |
| 部门管理 | 组织机构树形配置，支持数据权限控制 |
| 岗位管理 | 用户所属职务配置 |
| 角色管理 | 角色菜单权限分配、数据范围权限划分 |
| 菜单管理 | 系统菜单、操作权限、按钮权限标识配置 |
| 租户管理 | SaaS 多租户功能，支持租户套餐配置 |
| 字典管理 | 固定数据的维护，支持标签分组 |
| 短信管理 | 短信渠道、模板、日志，对接阿里云腾讯云 |
| 邮件管理 | 邮箱账号、模板、发送日志 |
| 站内信 | 系统消息通知，支持模板配置 |
| 操作日志 | 操作行为记录，集成 Swagger 生成内容 |
| 登录日志 | 登录记录与异常监控 |
| 敏感词 | 敏感词配置与标签分组 |
| OAuth2 | 支持多种 OAuth2 授权方式的 SSO 单点登录 |
| 社交登录 | 微信、企业微信、钉钉等第三方登录 |

**核心类说明**

| 类名 | 包路径 | 功能说明 |
|------|--------|----------|
| SystemServerApplication | cn.iocoder.yudao.module.system | 系统模块启动类 |
| AuthController | cn.iocoder.yudao.module.system.controller.admin.auth | 认证控制器，处理登录、退出、Token 刷新 |
| UserController | cn.iocoder.yudao.module.system.controller.admin.user | 用户控制器，用户 CRUD 与状态管理 |
| DeptController | cn.iocoder.yudao.module.system.controller.admin.dept | 部门控制器，组织架构管理 |
| RoleController | cn.iocoder.yudao.module.system.controller.admin.permission | 角色控制器，角色权限分配 |
| MenuController | cn.iocoder.yudao.module.system.controller.admin.permission | 菜单控制器，菜单权限配置 |
| TenantController | cn.iocoder.yudao.module.system.controller.admin.tenant | 租户控制器，多租户管理 |
| AdminUserDO | cn.iocoder.yudao.module.system.dal.dataobject.user | 管理员用户数据对象 |
| MenuDO | cn.iocoder.yudao.module.system.dal.dataobject.permission | 菜单权限数据对象 |
| DeptDO | cn.iocoder.yudao.module.system.dal.dataobject.dept | 部门数据对象 |
| TenantDO | cn.iocoder.yudao.module.system.dal.dataobject.tenant | 租户数据对象 |

### 3.3 yudao-module-infra（基础设施模块）

基础设施模块提供系统运维管理和研发工具两大类功能，是提升研发效率和质量的关键模块。

**主要功能职责**

该模块包含两大部分功能：第一部分是基础设施的运维管理，如定时任务管理、服务器信息监控、文件服务等；第二部分是研发工具，如代码生成器、系统接口文档、数据库文档、表单构建器、配置管理等。

**子模块功能**

| 功能 | 功能说明 |
|------|----------|
| 代码生成 | 前后端代码一键生成（Java、Vue、SQL、接口文档），支持单表、树表、主子表 |
| 系统接口 | 基于 Swagger 自动生成 RESTful API 文档 |
| 数据库文档 | 基于 Screw 生成数据库文档，支持 Word、HTML、MD 格式 |
| 表单构建 | 拖拽表单元素生成 HTML 代码，支持导出 JSON、Vue 文件 |
| 配置管理 | 动态配置系统参数，支持 Spring Boot 配置热加载 |
| 定时任务 | 在线任务调度，包含执行结果日志 |
| 文件服务 | 支持 S3（MinIO、阿里云、腾讯云、七牛云）、本地、FTP、数据库存储 |
| WebSocket | 一对一、一对多消息推送 |
| API 日志 | RESTful API 访问日志、异常日志 |
| 消息队列 | 基于 Redis Stream 和 Pub/Sub 实现集群消费与广播消费 |

### 3.4 yudao-module-bpm（工作流模块）

工作流模块基于 Flowable 6.8.1 构建，提供完整的业务流程管理能力。

**主要功能职责**

模块实现了仿钉钉/飞书的 SIMPLE 设计器和标准 BPMN 设计器双模式，支持会签、或签、依次审批、抄送、驳回、转办、委派、加签、减签、撤销、终止等丰富的流程操作。同时支持表单权限配置、超时审批、自动提醒、父子流程、条件分支、并行分支、触发节点、延迟节点等高级特性。

**核心类说明**

| 类名 | 功能说明 |
|------|----------|
| FlowableController | 流程模型管理控制器 |
| ProcessController | 流程定义管理 |
| TaskController | 任务处理控制器 |
| ModelFormController | 表单设计器数据管理 |

### 3.5 yudao-module-mall（商城模块）

商城模块提供了完整的电子商务功能，包括商品管理、营销活动、交易订单、会员中心等。

**子模块结构**

| 子模块 | 功能说明 |
|--------|----------|
| yudao-module-product | 商品管理，包括商品分类、属性、SKU、库存 |
| yudao-module-promotion | 营销活动，包括优惠券、满减、秒杀、团购 |
| yudao-module-trade | 交易流程，包括购物车、订单、支付、退款 |
| yudao-module-statistics | 运营统计，包括销售报表、流量分析 |

### 3.6 其他业务模块

| 模块名称 | 功能说明 |
|----------|----------|
| yudao-module-member | 会员中心，提供会员管理、标签、等级、分组、积分签到 |
| yudao-module-pay | 支付系统，支持支付宝、微信等多渠道支付 |
| yudao-module-erp | ERP 系统，企业资源计划管理 |
| yudao-module-crm | CRM 系统，客户关系管理 |
| yudao-module-mes | MES 系统，制造执行系统 |
| yudao-module-wms | WMS 系统，仓库管理系统 |
| yudao-module-ai | AI 大模型平台，集成多种 LLM 服务 |
| yudao-module-iot | IoT 物联网平台，设备连接与管理 |
| yudao-module-mp | 微信公众号管理 |
| yudao-module-report | 数据报表，支持报表设计器和大屏设计器 |

## 四、框架层组件

### 4.1 yudao-common（通用组件）

通用组件提供了整个项目的基础工具类和基础对象定义，是所有模块的基础依赖。

**核心类说明**

| 类名 | 包路径 | 功能说明 |
|------|--------|----------|
| CommonResult | cn.iocoder.yudao.framework.common.pojo | 统一响应结果封装类，包含 code、msg、data 三个标准字段 |
| PageResult | cn.iocoder.yudao.framework.common.pojo | 分页结果封装类 |
| PageParam | cn.iocoder.yudao.framework.common.pojo | 分页请求参数基类 |
| ServiceException | cn.iocoder.yudao.framework.common.exception | 业务逻辑异常类 |
| ErrorCode | cn.iocoder.yudao.framework.common.exception | 错误码接口定义 |
| GlobalErrorCodeConstants | cn.iocoder.yudao.framework.common.exception.enums | 全局错误码常量定义 |
| BeanUtils | cn.iocoder.yudao.framework.common.util.object | Bean 对象转换工具 |
| JsonUtils | cn.iocoder.yudao.framework.common.util.json | JSON 序列化反序列化工具 |
| CollectionUtils | cn.iocoder.yudao.framework.common.util.collection | 集合操作工具类 |
| StrUtils | cn.iocoder.yudao.framework.common.util.string | 字符串操作工具类 |
| CacheUtils | cn.iocoder.yudao.framework.common.util.cache | 缓存操作工具类 |
| SpringUtils | cn.iocoder.yudao.framework.common.util.spring | Spring 容器操作工具 |
| ValidationUtils | cn.iocoder.yudao.framework.common.util.validation | 参数校验工具类 |
| HttpUtils | cn.iocoder.yudao.framework.common.util.http | HTTP 请求工具类 |
| UserTypeEnum | cn.iocoder.yudao.framework.common.enums | 用户类型枚举（管理后台、移动端） |
| TerminalEnum | cn.iocoder.yudao.framework.common.enums | 终端类型枚举（Web、iOS、Android） |
| CommonStatusEnum | cn.iocoder.yudao.framework.common.enums | 通用状态枚举（启用、禁用） |

**CommonResult 使用示例**

```java
@RestController
@RequestMapping("/example")
public class ExampleController {

    @GetMapping("/get")
    public CommonResult<UserRespVO> getUser(@RequestParam("id") Long id) {
        UserDO user = userService.getUser(id);
        return CommonResult.success(BeanUtils.toBean(user, UserRespVO.class));
    }

    @PostMapping("/create")
    public CommonResult<Long> createUser(@RequestBody @Valid UserCreateReqVO reqVO) {
        Long userId = userService.createUser(reqVO);
        return CommonResult.success(userId);
    }
}
```

### 4.2 yudao-spring-boot-starter-security（安全认证）

安全认证组件封装了 Spring Security 的认证授权逻辑，提供 Token 机制和多终端用户的支持。

**核心功能**

| 功能 | 说明 |
|------|------|
| 登录认证 | 支持账号密码、短信验证码、社交登录等多种认证方式 |
| Token 管理 | 基于 Redis 的 Token 存储与校验，支持主动失效 |
| 权限校验 | 基于 Spring Security 的 URL 权限和方法级权限控制 |
| 数据权限 | 行级数据权限控制，支持按部门、数据范围授权 |
| 租户隔离 | 多租户场景下的权限隔离 |
| 接口安全 | API 加密、防重放攻击、敏感操作二次验证 |

**核心类说明**

| 类名 | 功能说明 |
|------|----------|
| SecurityConfiguration | Spring Security 配置类 |
| TokenAuthenticationFilter | Token 认证过滤器 |
| AuthenticationContext | 当前登录认证上下文 |
| PermissionService | 权限校验服务 |
| DataPermissionService | 数据权限校验服务 |

### 4.3 yudao-spring-boot-starter-mybatis（持久层）

持久层组件封装了 MyBatis Plus 的配置和通用功能。

**核心功能**

| 功能 | 说明 |
|------|------|
| 自动配置 | Spring Boot 自动配置 MyBatis Plus |
| 逻辑删除 | 全局逻辑删除字段配置 |
| 字段填充 | 创建时间、更新时间、创建人、更新人自动填充 |
| 数据翻译 | 基于 Easy-Trans 的字典翻译和关联数据翻译 |
| 分页插件 | 基于 MyBatis Plus 的分页插件配置 |
| 租户支持 | 多租户场景下的数据隔离 |

### 4.4 yudao-spring-boot-starter-redis（缓存组件）

缓存组件封装了 Redis 和 Redisson 的配置和常用操作。

**核心功能**

| 功能 | 说明 |
|------|------|
| Redis 连接池 | 基于 Redisson 的连接池配置 |
| 分布式锁 | 基于 Redisson 的可重入锁、公平锁、读写锁 |
| 缓存注解 | @Cacheable、@CacheEvict、@CachePut 注解支持 |
| 消息队列 | 基于 Redis Stream 的集群消费、Pub/Sub 广播消费 |
| 分布式 ID | 基于 Redis 的雪花算法 ID 生成器 |

### 4.5 yudao-spring-boot-starter-biz-tenant（多租户）

多租户组件提供了 SaaS 场景下的多租户能力。

**核心功能**

| 功能 | 说明 |
|------|------|
| 租户隔离 | 基于数据字段的租户数据隔离 |
| 租户识别 | 基于请求头自动识别当前租户 |
| 租户套餐 | 支持租户功能套餐配置 |
| 租户缓存 | 租户配置的缓存管理 |

### 4.6 yudao-spring-boot-starter-biz-data-permission（数据权限）

数据权限组件提供了行级数据权限控制能力。

**核心功能**

| 功能 | 说明 |
|------|------|
| 数据范围配置 | 支持全部数据、本部门及以下、本部门、自定义数据范围 |
| SQL 拦截 | MyBatis Plus 插件拦截，自动追加数据权限条件 |
| 权限校验 | API 级数据权限校验 |

## 五、数据模型

### 5.1 数据对象规范

项目中的数据对象（DO）遵循统一的命名和注解规范：

```java
@Data
@EqualsAndHashCode(callSuper = true)
@TableName("system_user")
public class AdminUserDO extends BaseDO {

    @TableId
    private Long id;

    @TableField("username")
    private String username;

    @TableField("password")
    private String password;

    @TableField("status")
    private Integer status;

    @TableField("tenant_id")
    private Long tenantId;
}
```

### 5.2 视图对象规范

视图对象分为创建请求、更新请求、响应、查询请求四种类型：

```java
// 创建请求 VO
@Data
@EqualsAndHashCode(callSuper = true)
@VueElement
public class UserCreateReqVO {

    @NotBlank(message = "用户名不能为空")
    @Size(min = 2, max = 30, message = "用户名长度为 2-30 位")
    private String username;

    @NotBlank(message = "密码不能为空")
    @Size(min = 4, max = 20, message = "密码长度为 4-20 位")
    private String password;
}

// 更新请求 VO
@Data
@EqualsAndHashCode(callSuper = true)
public class UserUpdateReqVO extends UserCreateReqVO {

    @NotNull(message = "用户编号不能为空")
    private Long id;
}

// 响应 VO
@Data
public class UserRespVO {

    private Long id;
    private String username;
    private Integer status;
    private String createTime;
}

// 分页查询请求 VO
@Data
public class UserPageReqVO extends PageParam {

    @ApiModelProperty(value = "用户名", example = "芋道")
    private String username;

    @ApiModelProperty(value = "手机号码", example = "13800000000")
    private String mobile;
}
```

### 5.3 核心数据库表

| 表名 | 说明 |
|------|------|
| system_user | 用户表 |
| system_dept | 部门表 |
| system_post | 岗位表 |
| system_menu | 菜单权限表 |
| system_role | 角色表 |
| system_user_role | 用户角色关联表 |
| system_role_menu | 角色菜单关联表 |
| system_dict_type | 字典类型表 |
| system_dict_data | 字典数据表 |
| system_tenant | 租户表 |
| system_tenant_package | 租户套餐表 |
| system_oauth2_token | OAuth2 Token 表 |
| system_oauth2_client | OAuth2 客户端表 |
| infra_file | 文件存储表 |
| infra_config | 系统配置表 |
| infra_job | 定时任务表 |
| infra_job_log | 定时任务日志表 |

## 六、依赖关系

### 6.1 核心依赖版本

| 依赖 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 2.7.18 | 基础框架 |
| Spring Cloud | 2021.0.9 | 微服务框架 |
| Spring Cloud Alibaba | 2021.0.6.2 | 阿里云扩展 |
| Spring Framework | 5.3.39 | 核心框架 |
| Spring Security | 5.8.16 | 安全框架 |
| MyBatis Plus | 3.5.16 | ORM 框架 |
| Druid | 1.2.28 | 连接池 |
| Redisson | 4.3.1 | Redis 客户端 |
| Flowable | 6.8.1 | 工作流引擎 |
| XXL-Job | 2.4.0 | 任务调度 |
| RocketMQ | 2.3.5 | 消息队列 |
| Sentinel | 1.8.6 | 服务保障 |
| SkyWalking | 8.12.0 | 链路追踪 |
| Spring Boot Admin | 2.7.15 | 监控平台 |
| Lombok | 1.18.46 | 工具库 |
| MapStruct | 1.6.3 | 对象转换 |
| Hutool | 5.8.44 | 工具类库 |
| FastExcel | 1.3.0 | Excel 处理 |

### 6.2 外部服务依赖

| 服务 | 说明 | 必需性 |
|------|------|--------|
| Nacos | 注册中心与配置中心 | 必需 |
| MySQL | 主数据库 | 必需 |
| Redis | 缓存与消息队列 | 必需 |
| XXL-Job Admin | 任务调度管理台 | 可选 |
| Sentinel Dashboard | 限流熔断管理 | 可选 |
| SkyWalking OAP | 链路追踪服务 | 可选 |
| Spring Boot Admin Server | 监控服务 | 可选 |
| Seata Server | 分布式事务 | 可选 |
| Kafka/RocketMQ/RabbitMQ | 消息队列 | 可选 |

## 七、项目运行

### 7.1 环境要求

运行本项目需要准备以下环境：

| 组件 | 版本要求 | 说明 |
|------|----------|------|
| JDK | 1.8 或 17/21 | 推荐使用 JDK 8 或 JDK 17 |
| Maven | 3.6+ | 构建工具 |
| MySQL | 5.7+ 或 8.0+ | 主数据库 |
| Redis | 5.0+ | 缓存服务 |
| Nacos | 2.3.2 | 注册与配置中心（微服务部署需要） |

### 7.2 数据库初始化

项目提供了多数据库支持的 SQL 脚本，位于 sql 目录下：

```
sql/
├── mysql/          # MySQL 数据库脚本
├── oracle/         # Oracle 数据库脚本
├── postgresql/    # PostgreSQL 数据库脚本
├── sqlserver/      # SQL Server 数据库脚本
├── dm/             # 达梦数据库脚本
├── kingbase/       # 人大金仓数据库脚本
└── opengauss/      # openGauss 数据库脚本
```

初始化步骤：首先创建数据库，然后执行 sql/quartz.sql（定时任务表），最后执行 sql/ruoyi-vue-pro.sql（主业务表）。

### 7.3 单体模式启动

单体模式是最简单的启动方式，适合开发调试阶段。

**配置修改**

修改 yudao-server 的配置文件：

```yaml
# application-local.yaml
spring:
  datasource:
    dynamic:
      primary: master
      datasource:
        master:
          url: jdbc:mysql://localhost:3306/yudao_cloud?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai
          username: root
          password: password

  data:
    redis:
      host: localhost
      port: 6379
      password:
```

**启动服务**

```bash
# 进入项目根目录
cd /workspace

# 编译项目
mvn clean install -DskipTests

# 启动单体服务
cd yudao-server
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

服务启动后，访问 http://localhost:48080 即可进入管理后台。

### 7.4 微服务模式启动

微服务模式需要启动 Nacos 注册中心，然后依次启动网关和各个业务服务。

**启动 Nacos**

```bash
# 下载 Nacos 2.3.2
# 解压后启动
./startup.sh -m standalone
```

**启动顺序**

微服务模式启动顺序如下：首先启动 yudao-gateway 网关服务，然后启动 yudao-module-system-server 系统服务，最后启动其他业务服务。每个服务的启动方式与单体模式类似。

### 7.5 常用 Maven 命令

```bash
# 编译整个项目
mvn clean install -DskipTests

# 编译指定模块
mvn clean install -pl yudao-server -am -DskipTests

# 运行单元测试
mvn test

# 打包（跳过测试）
mvn clean package -DskipTests

# 查看依赖树
mvn dependency:tree -pl yudao-module-system/yudao-module-system-server
```

### 7.6 前端项目启动

前端项目独立于后端运行，位于 yudao-ui 目录下：

| 目录 | 说明 | 技术栈 |
|------|------|--------|
| yudao-ui-admin-vue3 | Vue3 管理后台 | Vue3 + Element Plus |
| yudao-ui-admin-vben | Vue3 vben 管理后台 | Vue3 + Ant Design Vue |
| yudao-ui-admin-vue2 | Vue2 管理后台 | Vue2 + Element UI |
| yudao-ui-admin-uniapp | 移动端管理后台 | uni-app |
| yudao-ui-mall-uniapp | 商城小程序 | uni-app |

**启动示例（Vue3 管理后台）**

```bash
cd yudao-ui/yudao-ui-admin-vue3

# 安装依赖
npm install

# 开发模式启动
npm run dev

# 生产环境打包
npm run build:prod
```

### 7.7 常用配置说明

**接口文档配置**

项目集成了 Knife4j 接口文档，访问地址为 http://localhost:48080/doc.html（网关层聚合）或各服务的 /doc.html。

**管理后台地址**

| 版本 | 访问地址 |
|------|----------|
| Vue3 + Element Plus | http://localhost:80（需配置 nginx 代理到后端 48080） |
| Vue3 + vben | http://localhost:18080 |
| Vue2 + Element UI | http://localhost:18088 |

**默认账号密码**

| 角色 | 账号 | 密码 |
|------|------|------|
| 超级管理员 | admin | admin123 |
| 普通管理员 | test | admin123 |

## 八、代码规范

### 8.1 命名规范

**包名命名**

- 全部使用小写字母
- 按模块和层级组织，例如 cn.iocoder.yudao.module.system.controller.admin.user

**类名命名**

| 类型 | 后缀 | 示例 |
|------|------|------|
| 数据对象 | DO | AdminUserDO |
| 数据传输对象 | DTO | UserCreateDTO |
| 视图对象请求 | CreateReqVO | UserCreateReqVO |
| 视图对象响应 | RespVO | UserRespVO |
| 分页请求 | PageReqVO | UserPageReqVO |
| 服务接口 | Service | UserService |
| 服务实现 | ServiceImpl | UserServiceImpl |
| 控制器 | Controller | UserController |
| 转换器 | Convert | UserConvert |
| 枚举类 | Enum | UserStatusEnum |

**方法命名**

| 操作 | 前缀 | 示例 |
|------|------|------|
| 查询单个 | get | getUser、getUserById |
| 查询列表 | list | listUsers、listUsersByDeptId |
| 分页查询 | page | pageUsers |
| 新增 | create | createUser |
| 修改 | update | updateUser |
| 删除 | delete | deleteUser |
| 导出 | export | exportUsers |
| 导入 | import | importUsers |

### 8.2 分层职责

**Controller 层职责**

- 接收 HTTP 请求参数
- 参数校验（使用 @Valid 注解）
- 调用 Service 层业务方法
- 封装返回结果为 CommonResult
- 不包含业务逻辑

**Service 层职责**

- 封装业务逻辑
- 事务管理（@Transactional）
- 调用 Mapper/DAO 层数据访问
- 不处理 HTTP 请求响应

**Mapper/DAL 层职责**

- 数据库 CRUD 操作
- 基于 MyBatis Plus 实现
- 不包含业务逻辑

### 8.3 异常处理规范

项目使用统一的异常处理机制，异常分类如下：

| 异常类型 | 使用场景 | 处理方式 |
|----------|----------|----------|
| ServiceException | 业务逻辑异常 | 业务模块定义错误码，抛出 ServiceException |
| ParameterException | 参数校验异常 | 控制器层 @Valid 校验失败自动抛出 |
| BizException | 业务边界异常 | 特定业务场景使用 |
| ServerException | 系统级异常 | 仅框架层使用 |

**错误码规范**

每个模块定义自己的错误码常量，格式为 {模块英文名}_{错误码}，例如：

```java
public enum ErrorCodeConstants {
    USER_NOT_EXISTS(10020001, "用户不存在"),
    USER_PASSWORD_FAILED(10020002, "密码校验失败"),
    USER_DISABLED(10020003, "用户已禁用"),
    // ...
}
```

## 九、扩展指南

### 9.1 新增业务模块

新增一个业务模块的步骤如下：

1. **创建模块目录结构**

```
yudao-module-{name}/
├── pom.xml
├── yudao-module-{name}-api/
│   ├── pom.xml
│   └── src/main/java/cn/iocoder/yudao/module/{name}/api
└── yudao-module-{name}-server/
    ├── pom.xml
    ├── Dockerfile
    └── src/
        ├── main/
        │   ├── java/cn/iocoder/yudao/module/{name}
        │   └── resources/
        │       ├── application.yaml
        │       └── logback-spring.xml
        └── test/
```

2. **配置 pom.xml 依赖**

在模块的 pom.xml 中添加必要依赖，包括 yudao-common、yudao-spring-boot-starter-mybatis、yudao-spring-boot-starter-security 等。

3. **创建数据对象和 Mapper**

按照项目规范创建 DO 实体类和 Mapper 接口。

4. **实现 Service 层**

定义 Service 接口并实现业务逻辑。

5. **实现 Controller 层**

定义 Controller 并配置路由。

6. **配置网关路由**

在 yudao-gateway 的 application.yaml 中添加路由配置。

### 9.2 新增代码生成模板

项目支持自定义代码生成模板，模板文件位于 yudao-module-infra 的 resources/codegen 目录下。可以参考 existing 目录下的模板实现进行扩展。

### 9.3 集成新的大模型

AI 模块支持集成多种大模型，新增大模型的步骤：

1. 在 yudao-module-ai-server 中添加对应的 API 配置
2. 实现 ModelApi 接口
3. 在配置文件中添加模型密钥配置
4. 编写对应的 Chat 模型实现类

## 十、常见问题

### 10.1 启动报错排查

**Nacos 连接失败**

检查 Nacos 服务是否启动，确认 application.yaml 中的 nacos 配置地址和端口是否正确。

**数据库连接失败**

确认 MySQL 服务正常运行，检查 datasource 配置的 url、username、password 是否正确。

**Redis 连接失败**

确认 Redis 服务正常运行，检查 spring.data.redis 配置是否正确。

### 10.2 性能优化建议

**数据库优化**

- 合理使用索引，避免全表扫描
- 使用逻辑删除减少物理删除操作
- 合理配置分页大小，避免大 offset 查询

**缓存优化**

- 热数据使用 Redis 缓存
- 合理设置缓存过期时间
- 使用缓存注解减少重复查询

**JVM 调优**

- 根据服务器内存调整堆大小
- 合理配置垃圾回收器
- 启用 G1 垃圾回收器处理大内存场景

### 10.3 部署注意事项

**生产环境必做**

- 配置 HTTPS 证书
- 启用接口加密
- 配置限流熔断规则
- 开启操作日志记录
- 配置数据备份策略

**容器化部署**

项目提供了 Dockerfile 支持 Docker 部署，可以基于 docker-compose 进行编排部署。

## 十一、参考资料

| 资源 | 地址 |
|------|------|
| 官方文档 | https://doc.iocoder.cn/ |
| 视频教程 | https://cloud.iocoder.cn/video/ |
| 快速入门 | https://cloud.iocoder.cn/quick-start/ |
| 社区论坛 | https://t.zsxq.com/ |
| 代码生成教程 | https://cloud.iocoder.cn/codegen/ |
| 工作流教程 | https://doc.iocoder.cn/bpm/ |

---

*本文档由代码分析工具自动生成，最后更新于 2026 年 5 月。*
