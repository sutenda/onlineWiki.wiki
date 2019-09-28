园区相关接口
===========================
# 前缀域名 `http://edua.lexiaoda.com/index.php/`
## `获取分类配置`
#### 请求链接：`api/config/getContentTypeConfig`
#### 请求方法：`get`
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
#### 请求方法：`get`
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
#### 请求方法：`get`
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