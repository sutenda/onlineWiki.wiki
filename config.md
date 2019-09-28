相关接口
===========================
# 前缀域名 `http://edua.lexiaoda.com/index.php/`
## `获取分类配置`
#### 请求链接：`api/config/getContentTypeConfig`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :--------: |:-------:| :-----:| :-----:|

### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :-------- |:-------:| :-----:| :-----:|
| course_type_id      | int | 课程一级类型id | true |
| course_type_name   | string | 课程一级类型名称 | true |
| status      | string | 状态 （0:禁用 1:正常）| true |
| sort | string | 排序 | true |

### 返回参数
#### 返回格式: `json`
#### class_type_configs参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :-------- |:-------:| :-----:| :-----:|
| class_type_id | string | 课程二级级类型id | true |
| class_type_name | string | 课程二级类型名称 | true |
| status      | string | 状态 （0:禁用 1:正常）| true |
| sort | string | 排序 | true |

```
javascript
{
   {
    "data": [
        {
            "course_type_id": "2",
            "course_type_name": "英语",
            "status": "1",
            "sort": "2",
            "class_type_configs": [
                {
                    "class_type_id": "4",
                    "course_type_id": "2",
                    "class_type_name": "英语提升",
                    "status": "1",
                    "sort": "2"
                },
                {
                    "class_type_id": "3",
                    "course_type_id": "2",
                    "class_type_name": "英语基础",
                    "status": "1",
                    "sort": "1"
                }
            ]
        },
        {
            "course_type_id": "1",
            "course_type_name": "日语",
            "status": "1",
            "sort": "1",
            "class_type_configs": [
                {
                    "class_type_id": "2",
                    "course_type_id": "1",
                    "class_type_name": "日语提升",
                    "status": "1",
                    "sort": "2"
                },
                {
                    "class_type_id": "1",
                    "course_type_id": "1",
                    "class_type_name": "日语基础",
                    "status": "1",
                    "sort": "1"
                }
            ]
        },
        {
            "course_type_id": "3",
            "course_type_name": "dd",
            "status": "1",
            "sort": "1",
            "class_type_configs": []
        }
    ],
    "code": "1",
    "msg": "成功",
    "extend": ""
}
}
```

## `获取轮播图配置`
#### 请求链接：`api/config/getBannerList`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :--------: |:-------:| :-----:| :-----:|
| type      | int | 1:顶部轮播图 2:简介轮播图 | true |

### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :-------- |:-------:| :-----:| :-----:|
| banner_id      | int | 轮播图id | true |
| type   | string |  1:顶部轮播图 2:简介轮播图 | true |
| path      | string | 路径 | true |
| imgFullPath | string | 图片全路径 | true |
| name | array | 轮播图名称| true |
| sort | string | 排序 | true |
| status | string | 状态 0:禁用 1：正常 | true |


```
javascript
{
   {
    "data": {
        "list": [
            {
                "banner_id": "3",
                "type": "2",
                "path": "/tmp/2019-09-22/1569159870.png",
                "name": "发发发",
                "create_time": "2019-09-22 21:44:35",
                "sort": "1",
                "status": "1",
                "imgFullPath": "http://eduImage.lexiaoda.com//tmp/2019-09-22/1569159870.png"
            }
        ],
        "total": 1
    },
    "code": "1",
    "msg": "成功",
    "extend": ""
}
}
```


## `获取公司简介配置`
#### 请求链接：`api/config/getCompanyDetailInfo`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :--------: |:-------:| :-----:| :-----:|

### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :-------- |:-------:| :-----:| :-----:|
| content      | int | 简介| true |


```
javascript
{
   {
    "data": {
        "id": "1",
        "content": "&nbsp; &nbsp; &nbsp; 深圳市彩妈妈儿童教育有限公司成立于<span>2011</span>年，注册地为广东省深圳市，公司成立以来本着以人为本，造福桑梓的经营理念，创办以“无科技、自然教育”为办学理念的儿童教育机构、托管机构及幼儿园”主要服务于<span>0—12</span>岁儿童及所属家庭，同时为教育企业提供教师岗位培训、力资源服务等，以满足教育企业对人才的需求 。我们秉承着认真、负责、担当、坚持的做事态度尽其所能的打造出好的更好服务，帮助到更多有需要的孩童、家庭及企业"
    },
    "code": "1",
    "msg": "成功",
    "extend": ""
}
}
```


## `获取课程详细`
#### 请求链接：`api/content/getContentInfo`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :--------: |:-------:| :-----:| :-----:|
| course_id      | int | 课程id | true |

### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :-------- |:-------:| :-----:| :-----:|
| course_type_name      | int | 课程一级类型名称 | true |
| class_type_name   | string |  课程二级类型名称 | true |
| create_time      | string | 创建时间 | true |
| imgFullPath | string | 图片全路径 | true |
| content | string | 课程内容 | true |
| desc | string | 课程简介 | true |
| sort | string | 排序 | true |
| status | string | 状态 0:禁用 1：正常 | true |
| title | string | 课程标题 | true |

```
javascript
{
  {
    "data": {
        "course_type_name": "日语",
        "class_type_name": "日语基础",
        "course_id": "3",
        "course_code": "54437c132b308300365a8ee06dcbd29b",
        "create_time": "2019-09-26 17:23:45",
        "modify_time": "2019-09-26 17:35:23",
        "content": "aaa",
        "status": "1",
        "sort": "1",
        "title": "ddd",
        "course_type_id": "1",
        "class_type_id": "1",
        "desc": "ddd",
        "imgPath": "/tmp/2019-09-26/1569490400.png",
        "imgFullPath": "http://eduImage.lexiaoda.com//tmp/2019-09-26/1569490400.png"
    },
    "code": "1",
    "msg": "成功",
    "extend": ""
}
}
```


## `获取课程列表`
#### 请求链接：`api/content/getContentList`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :--------: |:-------:| :-----:| :-----:|
| pageIndex      | int | 页码 | true |
| pageSize      | int | 页数 | true |
| search      | int | 搜索内容 | false |
| course_type_id      | int | 课程一级类型 | false |
| class_type_id      | int | 课程二级类型 | false |

### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :-------- |:-------:| :-----:| :-----:|
| course_type_name      | int | 课程一级类型名称 | true |
| class_type_name   | string |  课程二级类型名称 | true |
| create_time      | string | 创建时间 | true |
| imgFullPath | string | 图片全路径 | true |
| content | string | 课程内容 | true |
| desc | string | 课程简介 | true |
| sort | string | 排序 | true |
| status | string | 状态 0:禁用 1：正常 | true |
| title | string | 课程标题 | true |

```
javascript
{
  {
    "data": {
        "list": [
            {
                "course_type_name": "日语",
                "class_type_name": "日语基础",
                "course_id": "3",
                "course_code": "54437c132b308300365a8ee06dcbd29b",
                "create_time": "2019-09-26 17:23:45",
                "modify_time": "2019-09-26 17:35:23",
                "content": "aaa",
                "status": "1",
                "sort": "1",
                "title": "ddd",
                "course_type_id": "1",
                "class_type_id": "1",
                "desc": "ddd",
                "imgPath": "/tmp/2019-09-26/1569490400.png",
                "imgFullPath": "http://eduImage.lexiaoda.com//tmp/2019-09-26/1569490400.png"
            },
            {
                "course_type_name": "日语",
                "class_type_name": "日语提升",
                "course_id": "2",
                "course_code": "8a1f5af542209178ddbe0bba4c905c09",
                "create_time": "2019-09-23 16:16:46",
                "modify_time": "2019-09-23 16:16:46",
                "content": "aaaa",
                "status": "1",
                "sort": "-3",
                "title": "fada",
                "course_type_id": "1",
                "class_type_id": "2",
                "desc": "ddd",
                "imgPath": null,
                "imgFullPath": "http://eduImage.lexiaoda.com/"
            }
        ],
        "total": 2
    },
    "code": "1",
    "msg": "成功",
    "extend": ""
}
}
```


## `课程预约`
#### 请求链接：`api/reserve/addReserve`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :--------: |:-------:| :-----:| :-----:|
| reserve_name      | int | 页码 | true |
| reserve_phone      | int | 页数 | true |
| course_type_id      | int | 课程一级类型 | false |

### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :-------- |:-------:| :-----:| :-----:|


```
javascript
{
 {
    "data": true,
    "code": "1",
    "msg": "成功",
    "extend": ""
}
}
```

## `课程预约人数`
#### 请求链接：`api/reserve/getReserveCount `
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :--------: |:-------:| :-----:| :-----:|

### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| :-------- |:-------:| :-----:| :-----:|


```
javascript
{
{
    "data": {
        "count": 3
    },
    "code": "1",
    "msg": "成功",
    "extend": ""
}
}
```