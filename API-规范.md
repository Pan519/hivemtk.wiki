# API 规范

## 路径
- `/api/{domain}/{resource}`：用户端
- `/api/manage/{resource}`：管理端

## 响应格式
```json
{"code": 0, "data": {...}, "message": "ok"}   // 成功
{"code": 400, "message": "参数错误"}           // 失败
{"code": 0, "data": {"list":[], "total":N}}   // 列表
```

## 错误码
0=成功 400=参数 401=认证 403=权限 404=不存在 409=冲突 500=服务端

## 验收
每次修改运行 `scripts/api_verify_full.py`，验证入参/返回/预期/DB 四要素。
