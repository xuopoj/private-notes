# MA Studio交付核心问题总结

## 资产和镜像管理

1. 镜像很大：仅CV相关的镜像就有～500GB  // 建议做好layer共享，减少镜像上传时间
2. 镜像资产清单没有统一维护，需要从多个输入获取（SPC2，SPC3，SPC6，且CV使用独立的word清单，不方便使用）；
3. 镜像资产不规范（后缀，命名规范，多一层压缩），镜像的文件名/registry/organization/name/tag等没有统一规范（参考下表），且没有清晰的版本标识和迭代关系；
4. 上传或使用时对镜像是否存在没有校验，无法保证是否正确完成上传，仅能在训推报错后定位；
5 上传耗时长。

参考表1: 部分镜像的镜像情况
| 文件名 | 仓库 | 组织 | 镜像名 | tag |
|--------|------|------|--------|-----|
| cv-rs-pangu-seg-infer-aarch64-d310p-general.studio.hcs.2025081401.tar.gz | registry-cbu.huawei.com | geogenius | rs-pangu-seg-infer-aarch64 | general.studio.hcs.2025081401 |
| cv-rs-pangu-seg-infer-aarch64-D310P-rs.studio.hcs.2025081401.tar.gz | registry-cbu.huawei.com | geogenius | rs-pangu-seg-infer-aarch64 | rs.studio.hcs.2025081401 |
| cv-rs-pangu-seg-train-aarch64-d910b3-general.studio.hcs.2025081401.tar.gz | registry-cbu.huawei.com | geogenius | rs-pangu-seg-train-aarch64 | general.studio.hcs.2025081401 |
| cv-rs-pangu-seg-train-aarch64-d910b3-rs.studio.hcs.2025081401.tar.gz | registry-cbu.huawei.com | geogenius | rs-pangu-seg-train-aarch64 | rs.studio.hcs.2025081401 |

参考问题单：

建议：
1. 资产和镜像统一管理，命名清晰规范
2. 使用excel组织，方便处理

## Agent对接

1. 手工对接步骤过于复杂，需要繁琐的加解密和升级步骤；
2. lakesearch对接极不合理，需要讲最终租户（A）的认证信息硬编码到承载租户服务的工作负载环境变量中：
    - 无法支持多租户的情况（和订购支持多计费云服务不匹配）；
    - 其他租户（B）会默认使用最终租户（A）的资源，没有资源隔离，有严重的安全和管理问题。
    - lakesearch是否对接成功没有任何提示和说明，定位困难（因网络原因导致对接失败后，因缓存问题最多需要1个小时才能恢复，浪费问题排查时间）
3. 基本特性能力缺失，版本配套关系不合理：
    - prompt工程仅支持盘古模型
    - 智能体能力仅支持具备思考能力的盘古模型，但是具备思考能力的盘古模型至今仍没有商用版本
    - 服务调用接口地址获取方式不合理，需要用户登录承载租户账号，去工作负载中查找并自行拼接

建议：
1. lakesearch对接参考数据工程对接mrs，通过页面能力配置，同时也能具备多租能力；
2. 理清配套关系

## 三方模型交付

1. 支持的模型和使用方式没有随版本发布的正式交付件，没有统一的交付方案；
2. 性能和效果层面模型验收标准不匹配客户的诉求（不体现任何参数，不承诺任何指标，无基线标准）。


## 边缘资源池

1. 无正式发布的软件和交付指导，仅提供临时的操作指南，无法清晰的指导交付；
2. 对安装注意事项没有清晰的说明：
    - 没安装前检查，导致固件版本不匹配的问题无法提前发现
    - 没使用注意事项，重启会导致节点失败（selinux配置问题）
    - docker目录磁盘空间占满，docker会清理镜像，但是推理下发时因为之前记录了某个镜像已经下发而不在下发，容器因镜像缺失无法启动而有没有明确的问题信息辅助定位。

