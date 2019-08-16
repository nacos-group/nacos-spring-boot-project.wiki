# Nacos Config Spring Boot

#### 支持阿里云`ramRoleName`参数

```properties
nacos.config.ram-role-name=
nacos.config.ext-config[0].ram-role-name=
```

#### 支持日志级别的加载时机

```properties
nacos.config.bootstrap.log.enable=true
```

#### 支持`spring`的各种配置信息中读取`nacos`配置

源码

[AttributeExtractTask.java](https://github.com/nacos-group/nacos-spring-boot-project/blob/master/nacos-config-spring-boot-autoconfigure/src/main/java/com/alibaba/boot/nacos/config/util/AttributeExtractTask.java)

# Nacos Discovery Spring Boot

#### 支持服务自动注册

```properties
# 是否允许服务自动注册
nacos.discovery.auto-register=true
# 服务对外暴露 ip
nacos.discovery.register.ip=1.1.1.1
# 服务对外暴露 port
nacos.discovery.register.port=1
# 服务权重
nacos.discovery.register.weight=0.6D
# 服务健康信息
nacos.discovery.register.healthy=false
# 服务是否可用
nacos.discovery.register.enabled=true
# 是否为临时实例
nacos.discovery.register.ephemeral=true
# 服务集群名称1
nacos.discovery.register.clusterName=SPRINGBOOT
# 服务所属分组
nacos.discovery.register.groupName=BOOT
# 服务名称
nacos.discovery.register.serviceName=SPRING_BOOT_SERVICE
```