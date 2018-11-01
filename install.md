基于laravel-admin,所以需要先看[相关文档](http://laravel-admin.org/docs/#/zh/)

引入laravel-admin库需要使用修改过的[laravel-admin](https://github.com/never615/laravel-admin),
具体修改内容参考项目下的Change.md

安装完laravel-admin后，执行下列命令来安装laravel-admin-enhance


运行下面的命令来发布资源：
```
php artisan vendor:publish --provider="Mallto\Admin\ServiceProvider"
```
然后执行下面命令初始化基本模块的权限和菜单:

```
php artisan admin_enhance:install
```

注册中间件，在`app\Http\Kernel.php`中的$middlewareGroups添加
```
        'adminE' => [
            'admin.auth',
            'admin.pjax',
            'admin.bootstrap',
            'adminE.auto_permission',
            'admin.log',
        ],
        'adminE_base' => [
            'admin.auth',
            'admin.pjax',
            'admin.bootstrap',
            'admin.log',
        ],
```



然后在项目的`routes\web.php`添加：

````
AdminE::registerAuthRoutes();

Route::group([
    'prefix'        => config('admin.route.prefix'),
    'namespace'     => 'Admin',
    'middleware'    => ['adminE_base'],
], function (Router $router) {
    //库自带覆盖默认的管理端首页，需要覆盖的话,打开注释，编辑对应文件 app\Http\Controllers\Admin\HomeController.php
    //$router->get('/', 'HomeController@index')->name("dashboard");

    Route::group(['middleware' => ['adminE.auto_permission']], function ($router) { 
        //需要经过权限校验的路由
    });
});
````