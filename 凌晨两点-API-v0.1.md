仿照[这篇文档](https://github.com/argolab/jsbbs/wiki/jsbbs-api-v0.1)，尝试设计一套能用的 RESTful API.

<font size=7>**目录**</font>

[TOC]

# 基本规范说明
- 浏览器或其他 agent 通过 GET/POST/PUT/DELETE 方法访问对应的 URL 获取/修改数据。
- 后台返回 JSON 格式的数据，编码为 UTF-8。
- 如果操作成功，后台将返回`{success: "1", data: <some object>}` 格式的数据， `data` 根据不同的接口有不同的对象。
- 如果操作失败，返回 `{success: "0", msg: "description for the error"}`.
- 接口说明中的 `"..."` 表示任意的内容（内容与特定的接口相关）。
- 接口分为以下几个部分：
	- User: 涉及用户的相关操作。如登录，登出等。
	- Courses: 涉及课程的相关操作。如添加课程，删除课程等。
	- Classes: 涉及教学班的相关操作。如添加教学班，为教学班添加学生、指定TA等。
	- Homework: 涉及作业的相关操作。如发布作业、提交作业

GET/POST/PUT/DELETE 四个方法对应 CRUD 操作。举例：
- `GET /ajax/courses` - 获取课程列表
- `GET /ajax/courses/<课程号>` - 获取某一课程的详细信息，`<课程号>` 为表示该课程的整数。
- `POST /ajax/courses` - 新增课程。
- `PUT /ajax/courses/<课程号>` - 更新某一课程。
- `DELETE /ajax/courses/<课程号>` - 删除某一课程。

当然，这些操作必须在用户登录后，且登录的用户具备相应权限方可成功实施。