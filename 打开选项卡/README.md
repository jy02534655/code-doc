<!-- toc -->
# 打开选项卡
在选项卡查看数据详情和进行新增/编辑操作是一个常见场景,
本框架做了一个全局混入的go方法
```js
// 全局混入方法
Vue.mixin({
    methods: {
        /**
         * 跳转到新页面
         *
         * @param {*} name 目标视图name
         * @param {*} params 参数
         * @param {*} [{
         *  isUp = 0, // 是否重载数据，一般用于从目标选项卡页面返回到菜单页
         *  isClearDB = false // 是否需要清空目标页面数据缓存,用于处理目标选项卡已经打开但是需要二次更新数据的情况
         * }={}]
         */
        go(name: string, params: any, { isUp = 0, isClearDB = false }: any = {}) {
            const me = this;
            if (util.linkVerify(name)) {
                // window.location.href = name;
                const token = cookies.get(setting.tokenName);
                window.open(`${name}?token=${token}`)
            } else {
                // 处理特殊逻辑
                // 假如目标页面path是MoneyBatchInfo@list，需要特殊处理
                // 这里用于支持特殊的缓存逻辑
                const list = name.split("@");
                if (list.length > 1) {
                    params.id = list[1];
                    name = list[0]
                }
                // 记录当前页面路由名称，用于返回
                params.baseUrl = me.$route.name;
                // 默认标识当前不需要重载数据
                params.isUp = isUp;
                if (isClearDB) {
                    // 标识当前是否需要清空目标页面数据缓存
                    const id = params.id || '';
                    store.dispatch('db/set', { path: `$page.${name}${id}`, value: null })
                }
                me.$router.push({
                    name,
                    params
                });
            }
        }
    }
})
```
## 普通跳转
```js
const me = this as any;
// SystemPersonAdd目标页面
me.go('SystemPersonAdd', {
    // 选项卡标题
    title: '新增用户'
    // 其他参数
})
```
## 新增跳转
当前视图页面需引入 mixinTabView
```js
const me = this as any;
const params= {
    // id用于缓存页面标识
    id:'add', 
    // 选项卡标题
    title: '新增用户',
    // 需要传递的数据
    data:{}
}
// SystemPersonAdd目标页面
me.go('SystemPersonAdd', params)
```
目标选项卡页面需要引入 mixinTabForm
``` js
// 里面写新增逻辑
// data params.data
addInit(data){}
```
## 编辑跳转
当前视图页面需引入 mixinTabView
```js
const me = this as any;
// SystemPersonEdit目标页面
const data = {
    name:'张三',
    id:1
}; 
const params= {
   // id用于缓存页面标识
    id:data.id, 
    // 标识为编辑状态
    isEdit:true,
    // 选项卡标题
    title: '编辑用户'+data.name,
    // 需要传递的数据
    data:{}
}
me.go('SystemPersonEdit', params)
```
目标选项卡页面需要引入 mixinTabForm
``` js
// 里面写编辑逻辑
// id params.id
// data params.data
// 数据做了缓存处理，页面刷新也会触发
editInit({ id, data }){}
```

关闭选项卡
具体方法查看[mixinTabPage](../mixin/tab/Page/README.md)