### Hybrid Server数据库设计

- APP表 `app`

|  字段  |  类型  | 默认值 |  含义  |  其他  |
|-------|-------|-------|-------|--------|
|  id   |  int  |  无  | 主键  | 自增 |
|  appId   |  varchar(32)  |  无  | APP ID,自增Id与密钥的md5  | 唯一 |
|  appKey  |  varchar(64)  |  无  | APP Key  | 无 |
|  active  |  tinyint(1)  |  1  | 是否可用(0/1)  | 无 |
|  insertTime   |  int  |  无  | 插入时间  | 无 |
|  modifyTime   |  int  |  无  | 更新时间  | 无 |


- 发布表 `release`

|  字段  |  类型  | 默认值 |  含义  |  其他  |
|-------|-------|-------|-------|--------|
|  id   |  int  |  无  | 主键  | 自增 |
|  appId   |  int |  无  | APP Id  | 关联app |
|  versionId  |  int  |  无  | 版本Id  | 关联version |
|  remark  |  varchar(1024)  |  无  | 备注  | 无 |
|  insertTime   |  int  |  无  | 插入时间  | 无 |
|  modifyTime   |  int  |  无  | 更新时间  | 无 |

- 版本表 `version`

|  字段  |  类型  | 默认值 |  含义  |  其他  |
|-------|-------|-------|-------|--------|
|  id   |  int  |  无  | 主键  | 自增 |
|  appId   |  int |  无  | APP Id  | 关联app |
|  path  |  varchar(1024)  |  无  | 资源路径  | 无 |
|  version  |  varchar(32)  |  无  | 版本号  | 无 |
|  globalVerionId  |  int  |  无  | APP全局版本Id  | 关联version |
|  type  |  tinyint(1)  |  1  | 版本类型(1:普通版本(当前资源),2:全局版本(所有资源)) | 无 |
|  insertTime   |  int  |  无  | 插入时间  | 无 |
|  modifyTime   |  int  |  无  | 更新时间  | 无 |

