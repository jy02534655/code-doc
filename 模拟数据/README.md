<!-- toc -->
# 模拟数据
在某些情况下，后端无法及时提供接口，我们可以使用模拟数据来开发，专注于页面与交互逻辑处理。这样不会对整体进度造成太大的影响。
如果后端有提供api或者数据库设计文档，我们可以以此为准来返回模拟数据，如果后端没有提供，我们可以根据交互原型自行确定字段名称，等后端输出文档后再进行调整。
## 权限数据
本框架页面权限可以精确到按钮/操作级别，在后端未能及时提供接口的情况下，我们可以自行模拟数据，等后端提供接口后再改为请求接口就可以无缝衔接了。
假如我们有后台管理模块需要开发，下面有系统管理与日志管理两大模块，每个模块有若干小模块，且需要控制按钮/操作权限。
``` js
import {
    ajax, getJson
} from '@/utils/data/request'
// 获取用户导航栏
export function getSiderBar(userId: any) {
    // 真实接口
    // return ajax(`base-data/sysUser/findMenusByUser`, { userId })
    // 因缓存问题，修改菜单后需退出登录重新登录
    return getJson([
        // 注意id不能重复
        // 第一级目录，因为没有上级目录所以parentid为0,type为1
        { "id": 1, name: '后台管理', url: '', type: 1, parentid: 0 },

        // 第二级目录，它的上级目录是后台管理，所以parentid为1,type为1
        { "id": 11, name: '系统管理', url: '', type: 1, parentid: 1 },

        // 第三级子菜单，它的上级目录是系统管理，所以parentid为11
        // 视图名称为SystemReviewGrid 所以url为SystemReviewGrid,type为2
        { "id": 111, name: '排查审核配置', url: 'SystemReviewGrid', type: 2, parentid: 11 },
        // 排查审核配置菜单的 按钮/操作 权限，所以parentid为111
        // 权限名称为query 所以url为query,type为3
        { "id": 1111, name: '查询', url: 'query', type: 3, parentid: 111 },

        // 类同排查审核配置
        // 注意 按钮/操作 权限必须配置完整，避免后期遗忘
        // 当资源管理模块完善时，开发前也请务必设置好对应权限
        { "id": 112, name: '人影单位管理', url: 'SystemReviewGrid', type: 2, parentid: 11 },
        // 类同排查审核配置-查询权限
        { "id": 1121, name: '查询', url: 'query', type: 3, parentid: 112 },
        // 新增权限
        { "id": 1122, name: '新增', url: 'add', type: 3, parentid: 112 },
        // 编辑权限
        { "id": 1123, name: '编辑', url: 'edit', type: 3, parentid: 112 },
        // 删除权限
        { "id": 1124, name: '删除', url: 'del', type: 3, parentid: 112 },



        // 类同系统管理
        { "id": 12, name: '日志管理', url: '', type: 1, parentid: 1 },
        // 类同排查审核配置
        { "id": 121, name: '登录日志', url: 'LogLoginGrid', type: 1, parentid: 12 },
        // 类同排查审核配置-查询权限
        { "id": 1211, name: '查询', url: 'query', type: 3, parentid: 121 }])
}
```
## 列表数据
列表模拟数据较为简单
``` js
import {
    ajaxBack, getJson
} from '@/utils/data/request'

export function list(params: any) {
    // 真实接口
    // return ajaxBack({
    //     url: `base-data/sysLoginLog/selectPage`,
    //     method: "post",
    //     data: params
    // })
    // 模拟数据
    return getJson([
        { "id": 1, "username": "admin管理员", "logintime": "2019-12-11 21:37:28", "loginip": "11.1.1.206", "useragent": "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/73.0.3683.86 Safari/537.36" },
        { "id": 2, "username": "admin管理员", "logintime": "2019-12-11 21:37:49", "loginip": "11.1.1.8", "useragent": "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.97 Safari/537.36" },
        { "id": 3, "username": "admin管理员", "logintime": "2019-12-11 21:38:04", "loginip": "11.1.1.206", "useragent": "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/73.0.3683.86 Safari/537.36" }])
}
```
## 一般数据
``` js
import {
    ajax, getJson
} from '@/utils/data/request'

export function info(params: any) {
    // 真实接口
    // return ajax(`base-data/sysLoginLog/selectPage/info`,params)
    // 模拟数据
    return getJson({ "id": 1, "username": "admin管理员", "logintime": "2019-12-11 21:37:28", "loginip": "11.1.1.206", "useragent": "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/73.0.3683.86 Safari/537.36" })
}
```
## 复杂数据
有些模块交互逻辑较为复杂，这些时候需要和后端提前确定好数据格式，然后按照此数据格式去设计模拟数据，这样可以提早开发和发现问题，提高工作效率