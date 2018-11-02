### 在laravel-admin的基础上扩展了以下功能:
* 报表导出功能增强
* 多主体和多级主体支持（不同主体下的账号、角色、用户等数据隔离）
* 多级权限设置支持（分配权限的时候，支持分配父级权限）
* 自动权限校验（laravel-admin1.5也也增加了此功能，但是有所区别）
* 自动根据账号拥有的权限生成侧边栏菜单
* 日志记录支持阿里云日志（需要引入easy-tool库）
* 一些扩展组件,包括已有的一些组件的增强
* 数据导入功能

***


* [安装](https://github.com/never615/laravel-admin-enhance/wiki/%E5%AE%89%E8%A3%85)
* [权限及校验](https://github.com/never615/laravel-admin-enhance/wiki/%E6%9D%83%E9%99%90%E5%8F%8A%E6%A0%A1%E9%AA%8C)
* [多主体支持](https://github.com/never615/laravel-admin-enhance/wiki/%E5%A4%9A%E7%BA%A7%E4%B8%BB%E4%BD%93%E6%94%AF%E6%8C%81)
* [新增扩展说明](https://github.com/never615/laravel-admin-enhance/wiki/%E6%96%B0%E5%A2%9E%E6%89%A9%E5%B1%95%E8%AF%B4%E6%98%8E)
* [翻译](https://github.com/never615/laravel-admin-enhance/wiki/%E7%BF%BB%E8%AF%91)
* [报表导出](https://github.com/never615/laravel-admin-enhance/wiki/%E6%8A%A5%E8%A1%A8%E5%AF%BC%E5%87%BA)
* [数据导入](https://github.com/never615/laravel-admin-enhance/wiki/%E6%95%B0%E6%8D%AE%E5%AF%BC%E5%85%A5)
* [其他](https://github.com/never615/laravel-admin-enhance/wiki/%E5%85%B6%E4%BB%96)

### TODO
* 新增的扩展移入一个独立的库,按照laravel-admin的扩展规则编写
* 报表导出的数据服务器(或七牛等第三方存储)会保存一份,然后有个报表导出管理,可以查看下载导出记录.
* 实现https://github.com/z-song/laravel-admin/issues/2648
