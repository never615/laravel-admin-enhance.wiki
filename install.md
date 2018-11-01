基于laravel-admin,所以需要先看[相关文档](http://laravel-admin.org/docs/#/zh/)

引入laravel-admin库需要使用修改过的[laravel-admin](https://github.com/never615/laravel-admin),
具体修改内容参考项目下的Change.md

安装完laravel-admin后，执行下列命令来安装laravel-admin-enhance

//todo 安装库命令

运行下面的命令来发布资源：
```
php artisan vendor:publish --provider="Mallto\Admin\ServiceProvider"
```
然后执行下面命令初始化基本模块的权限和菜单:

```
php artisan admin_enhance:install
```
此命令会生成相应的数据表并填充需要的内容，覆盖`app\Admin\routes.php`文件。 

此外安装命令会追加以下内容在`app/Admin/bootstrap.php`中：

```
//表单文件上传控件:支持直传文件到七牛,目前支持单文件
\Encore\Admin\Form::extend('qiniuFile', \Mallto\Admin\Form\Field\QiniuFile::class);
//表单文件上传控件:支持直传文件到七牛,目前支持多文件
\Encore\Admin\Form::extend('qiniuMultipleFile', \Mallto\Admin\Form\Field\QiniuMultipleFile::class);
//表单按钮控件:laravel-admin的button有bug,此为修复版本
\Encore\Admin\Form::extend('buttonE', \Mallto\Admin\Form\Field\Button::class);
//表单文件上传控件:支持上传文件到七牛的私有空间
\Encore\Admin\Form::extend('filePrivate', \Mallto\Admin\Form\Field\FilePrivate::class);
//表单select控件,支持ajaxLoad,即:select联动支持分页加载
\Encore\Admin\Form::extend('selectE', \Mallto\Admin\Form\Field\Select::class);
//表单multipleSelect,支持ajaxLoad,即:select联动支持分页加载
\Encore\Admin\Form::extend('multipleSelectE', \Mallto\Admin\Form\Field\MultipleSelect::class);
//表单select控件:支持动态新增选项
\Encore\Admin\Form::extend('selectOrNew', \Mallto\Admin\Form\Field\SelectOrNew::class);
//表单富文本编辑器控件
\Encore\Admin\Form::extend('editor2', \Mallto\Admin\Form\Field\WangEditor::class);
//qrcode,生成二维码
\Encore\Admin\Form::extend('qrcode', \Mallto\Admin\Form\Field\QRcode::class);
//choice
\Encore\Admin\Form::extend('choice', \Mallto\Admin\Form\Field\Choice::class);
//embeds2,在原库空间的基础上,view页面使用了addElementClass设置了class
\Encore\Admin\Form::extend('embeds2', \Mallto\Admin\Form\Field\Embeds::class);


//表格扩展信息展示控件:支持点击按钮出现下拉展示信息表格
\Encore\Admin\Grid\Column::extend("expand", \Mallto\Admin\Grid\Displayers\ExpandRow::class);
//表格url控件:支持显示url二维码,和一键复制url
\Encore\Admin\Grid\Column::extend("urlWrapper", \Mallto\Admin\Grid\Displayers\UrlWrapper::class);
//表格数字格式化控件:支持格式化数字到指定位数
\Encore\Admin\Grid\Column::extend("numberFormat", \Mallto\Admin\Grid\Displayers\NumberFomart::class);
//表格switch控件:在laravel-admin switch的基础上,增加了对错误信息展示的处理
\Encore\Admin\Grid\Column::extend("switchE", \Mallto\Admin\Grid\Displayers\SwitchDisplay::class);
//select:在laravel-admin select,增加了对错误信息展示的处理
\Encore\Admin\Grid\Column::extend("selectE", \Mallto\Admin\Grid\Displayers\Select::class);
//表格link控件:在laravel-admin的link的基础上,支持回调方法,可以获取当前操作的数据对象
\Encore\Admin\Grid\Column::extend("linkE", \Mallto\Admin\Grid\Displayers\Link::class);


\Encore\Admin\Admin::js('/vendor/laravel-adminE/clipboard/clipboard.min.js');
\Encore\Admin\Admin::js('/vendor/laravel-adminE/common.js');
\Encore\Admin\Admin::js('/vendor/laravel-adminE/layer-v3.0.3/layer/layer.js');
\Encore\Admin\Admin::js('/vendor/laravel-adminE/notify/notify.js');
\Encore\Admin\Admin::js('/vendor/laravel-adminE/chartjs/Chart.min.js');

```

注册中间件，在`app\Http\Kernel.php`中的$middlewareGroups添加
```
        'adminE' => [
            'admin.auth',
            'admin.pjax',
            'admin.bootstrap',
            'adminE.auto_permission',
            'admin.log',
            //'adminE.log', //easy-tool库提供，可以记录日志到阿里云日志
        ],
        'adminE_base' => [
            'admin.auth',
            'admin.pjax',
            'admin.bootstrap',
            'admin.log',
            //'adminE.log', //easy-tool库提供，可以记录日志到阿里云日志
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
    //需要覆盖默认的管理端首页，打开注释，编辑对应文件 app\Http\Controllers\Admin\HomeController.php
    //$router->get('/', 'HomeController@index')->name("dashboard");

    Route::group(['middleware' => ['adminE.auto_permission']], function ($router) { 
        //需要经过权限校验的路由
    });
});
````