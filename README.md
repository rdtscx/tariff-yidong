# 移动 · 分省抓取加速仓库

对应主仓库 [rdtscx/tariff](https://github.com/rdtscx/tariff) 的 mobile 站点。本仓库按实测平均耗时降序、各自定时启动分省抓取工作流，只上传产物 artifact；主仓库汇聚器统一消费并映射回主站四站点。

启动顺序规则：耗时越长的管线越先启动。
