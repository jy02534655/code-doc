<!-- toc -->
# 列表
以日志管理模块操作日志列表为例
## api
``` js
import {
   ajaxBack
} from '@/utils/data/request'

export function list(params: any) {
    // 因为使用了数据代理，所有列表请求必须使用ajaxBack
    return ajaxBack({
        // 接口地址
        url: `base-data/sysOperLog/selectPage`,
        // 提交模式
        method: "post",
        // 参数
        data: params
    })
}
```

## store
action.ts
``` js
import {
    list
} from '@/api/log/Operate';
export const actions = {
    // 列表
    async list(context: any, params: any) {
        return list(params);
    }
}
```
index.ts
``` js
import { Module } from 'vuex'
import { actions } from './action'

// 参考java包结构，以目录名称作为类名
export const logOperate: Module<any, any> = {
    namespaced: true,
    actions
}
export default logOperate
```
## 视图
Grid.vue
``` js
```
