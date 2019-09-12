# Nacos Config Spring Boot

#### 支持多data-id同时配置

`data-ids`与`data-id`只能同时存在一个，先判断是否存在`data-id`，存在则优先使用`data-id`配置，自动忽略`data-ids`

```properties
nacos.config.data-ids=people,test
```

#### 支持`data-id`、`group`使用`${}`进行设置

```properties
my.data-id=test
nacos.config.data-id=${my.data-id}
```

# Nacos Discovery Spring Boot

#### 支持服务实例自动注销

[NacosDiscoveryAutoDeregister](https://github.com/nacos-group/nacos-spring-boot-project/blob/master/nacos-discovery-spring-boot-autoconfigure/src/main/java/com/alibaba/boot/nacos/discovery/autoconfigure/NacosDiscoveryAutoDeregister.java)