园区相关接口
===========================
# 前缀域名 `http://edua.lexiaoda.com/index.php/`
## 一.`获取分类配置`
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
| class_type_configs | array | 二级类型数组 | true |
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