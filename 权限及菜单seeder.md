项目有很多的模块,每个模块又对应自己的权限配置和菜单配置.

而一个项目可能有很多个环境,每个环境有自己独立的数据库.所以传统做法是每新建一个模块需要每个环境都配置一遍权限和菜单,这很麻烦.

为了解决这个问题,模块的权限及菜单的编写模块的同时同步编写对应的权限和菜单的seeder.

### 权限的seeder
生成权限的seeder需要引入`\Mallto\Admin\Seede\SeederMaker`,如:
```

class AdminUserGroupPermissionSeeder extends Seeder
{

    use SeederMaker;

    /**
     * Run the database seeds.
     *
     * @return void
     * @throws \Exception
     */
    public function run()
    {
        $parentId=0;
        $parentPermisson=Permission::where("slug","")->first();
        if($parentPermisson){
            $parentId=$parentPermisson->id;
        }
        $this->createPermissions("管理账户分组", "admin_user_groups",true,$parentId);
    }
}
```
权限根据唯一的标识slug来创建和更新.


### 菜单的seeder
菜单的seeder需要引入`\Mallto\Admin\Seeder\MenuSeederMaker`,使用示例:
```
class SystemManagerMenuSeeder extends Seeder
{
    use MenuSeederMaker;

    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {

        $order = 3;

        $systemManagerMenu = $this->updateOrCreate(
            "system_manager", 0, $order++, "系统管理", "fa-windows");

        $order = $systemManagerMenu->order;

        $this->updateOrCreate(
            "permissions.index", $systemManagerMenu->id,
            $order++, "权限", "fa-user");

        $this->updateOrCreate(
            "menus.index", $systemManagerMenu->id,
            $order++, "菜单", "fa-bars");


//        $this->updateOrCreate(
//            "logs.index", $systemManagerMenu->id,
//            $order++, "操作日志", "fa-history");

        $this->updateOrCreate(
            "import_settings.index", $systemManagerMenu->id,
            $order++, "导入配置", "fa-connectdevelop");


        $this->updateOrCreate(
            "subject_configs.index", $systemManagerMenu->id,
            $order++, "主体配置", "fa-assistive-listening");



    }

}
```


### seeder运行命令
编写好每个模块的权限和菜单的seeder之后,需要一个统一的命令来调用他们:
每个库会有一个`PermissionTablesSeeder`和`MenuTablesSeeder`,作为权限和菜单的统一调用入口,如:
```
namespace Mallto\Admin\Seeder;


use Illuminate\Database\Seeder;
use Mallto\Admin\Seeder\Menu\AdminManagerMenuSeeder;
use Mallto\Admin\Seeder\Menu\AdminUserGroupMenuSeeder;
use Mallto\Admin\Seeder\Menu\DashboardMenuSeeder;
use Mallto\Admin\Seeder\Menu\ImportMenusSeeder;
use Mallto\Admin\Seeder\Menu\SystemManagerMenuSeeder;

class MenuTablesSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        $this->call(AdminManagerMenuSeeder::class);
        $this->call(DashboardMenuSeeder::class);
        $this->call(SystemManagerMenuSeeder::class);


    }
}
```

```
class PermissionTablesSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        $this->call(ImportPermissionsSeeder::class);
        $this->call(AdminmanagerSeeder::class);
        $this->call(AdminUserGroupPermissionSeeder::class);

    }
}

```

权限和菜单的seeder又会被统一调用:
```
namespace Mallto\Admin\Seeder;

use Illuminate\Database\Seeder;
use Mallto\Admin\Seeder\Menu\AdminManagerMenuSeeder;
use Mallto\Admin\Seeder\Menu\DashboardMenuSeeder;
use Mallto\Admin\Seeder\Permission\AdminmanagerSeeder;
use Mallto\Admin\Seeder\Permission\ImportPermissionsSeeder;

class TablesSeeder extends Seeder
{
    /**
     * Run the database  seeds.
     *
     * @return void
     */
    public function run(MenuTablesSeeder $menuTablesSeeder,PermissionTablesSeeder $permissionTablesSeeder)
    {
        $menuTablesSeeder->run();
        $permissionTablesSeeder->run();
    }
}
```

最终`UpdateCommand`会调用`TablesSeeder`来执行他们的生成:`        $this->call('db:seed', ['--class' => TablesSeeder::class, '--force' => true]);
`

每个环境的构建发布脚本会执行这些`UpdateCommand`


