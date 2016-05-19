[TOC]
## Hybrid Server API

## API约定
- 测试环境基础地址：`http://hybrid.test.pdt5.medlinker.com`
- QA环境基础地址：`http://hybrid.qa.medlinker.com`
- 生产环境基础地址：`http://hybrid.medlinker.com`
- URL中{xx}表示为xx的变量，需要根据输入参数文档动态替换
- [分页参数](http://gitlab.dev.okapp.cc/medlinker/med3-app/wikis/page3)
- 所有时间均以时间戳的形式传递
- 响应数据格式：JSON

- 响应数据结构：

    | 字段 | 描述 |
    | --- | --- |
    | errcode | 错误码 |
    | errmsg  | 状态码解释，可选 |
    | data    | 响应的数据 |

- 保留错误码

    | 错误码 | 描述 |
    | --- | --- |
    | 0 | 请求成功，无错误 |
    | 1 | 参数错误 |
    | 2 | 操作失败 |

### API列表

#### 版本控制
- 获取最新版本号
    > GET /{appId}/version

    - 输入

    | 字段 | 类型 | 描述 | 必需 |
    | --- | --- | --- | --- |
    | appId | string | APP ID | 是 |

    - 输出

    | 字段 | 类型 | 描述 |
    | --- | --- | --- |
    | version | string | 版本 |

- 获取版本明细
    > GET /{appId}/version/{version}

    - 输入

    | 字段 | 类型 | 描述 | 必需 |
    | --- | --- | --- | --- |
    | appId | string | APP ID | 是 |
    | version | string | 版本 | 是 |

    - 输出 **输出数组**

    | 字段 | 类型 | 描述 |
    | --- | --- | --- |
    | id | string | 资源Id |
    | path| string | 资源路径 |
    | version| string | 版本 |

- 获取两个版本间的差异
    > GET /{appId}/version/{version1}/compare/{version2?}

    - 输入

    | 字段 | 类型 | 描述 | 必需 |
    | --- | --- | --- | --- |
    | appId | string | APP ID | 是 |
    | version1 | string | 版本1 | 是 |
    | version2 | string | 版本2，默认是最新版 | 否 |

    - 输出 **输出数组**

    | 字段 | 类型 | 描述 |
    | --- | --- | --- |
    | added | array | version1比version2多出的资源 |
    | modified | array | version1与version2相同文件不同内容的资源，即修改的资源 |
    | deleted | array | version1比version2少的资源 |
    | x.id | string | 资源Id |
    | x.path| string | 资源路径 |
    | x.version| string | 版本 |


#### 其他

- 请求日志打点
    > GET /request-log

    - 输入

    | 字段 | 类型 | 描述 | 必需 |
    | --- | --- | --- | --- |
    | pageId | string | 页面ID，即URL | 是 |
    | method | string | 请求方式(GET(默认)，POST，PUT，DELETE) | 否 |

    - 输出

    | 字段 | 类型 | 描述 |
    | --- | --- | --- |
    | 无 | 无 | 无 |

- 事件打点 [事件列表](http://gitlab.dev.okapp.cc:81/miwenshu/med3-data/wikis/bi_log_event_list)
    > GET /event-log

    - 输入

    | 字段 | 类型 | 描述 | 必需 |
    | --- | --- | --- | --- |
    | eventId | string | 事件ID | 是 |

    - 输出

    | 字段 | 类型 | 描述 |
    | --- | --- | --- |
    | 无 | 无 | 无 |
