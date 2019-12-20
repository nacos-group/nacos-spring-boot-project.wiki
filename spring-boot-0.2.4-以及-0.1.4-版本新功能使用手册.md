# Config 模块

1. 支持配置data-ids的设置方式

```properties
nacos.config.data-ids=people,test
nacos.config.group=DEVELOP
nacos.config.type=properties
nacos.config.auto-refresh=true
nacos.config.max-retry=10
nacos.config.config-retry-time=2333
nacos.config.config-long-poll-timeout=46000
nacos.config.enable-remote-sync-config=true
```

# Naming 模块

1. 支持应用关闭时自动注销服务

[NacosDiscoveryAutoDeregister](https://github.com/nacos-group/nacos-spring-boot-project/blob/master/nacos-discovery-spring-boot-autoconfigure/src/main/java/com/alibaba/boot/nacos/discovery/autoconfigure/NacosDiscoveryAutoDeregister.java)