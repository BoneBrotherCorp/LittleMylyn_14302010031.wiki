#The plan for this lab

1、运行插件的时候，获得task结构（树）；关闭插件的时候，将当前的结构存入txt中

2、工具栏上的一个图标：点击可以出现视图【需要实现workbenchWindowActionDelegate接口来扩展actionSets接口，修改XML】，或者设置默认显示task列表视图

3、视图（<i>这里需要进行扩展 how?</i>）：
  * 新建按钮：中间出现一个窗口，设置名字【检查是否有重名】、类型、状态【检查是否多个activated状态】
  * 激活按钮：只能有一个激活状态的task，如果碰到存在其他激活状态的task给出提醒，同时可以选择放弃激活当前指定的task或者选择将已激活的task finished。
  * finish按钮：设置状态为finished
  * 多级菜单：与数据库通过json通信，并根据json构建树结构。
  * 修改菜单【新建task，改变状态，改变关联类】时，修改本地的树结构，不与数据库交互。
  * <i>确定关联类：在新建的时候指定关联类，之后只能编辑关联类  OR  将发生编辑的class文件自动添加到activated的task中</i>

4、关闭插件时存入数据库： 数据库存储结构如下
      { [task-name] , [task-state] , {class1, class2, …} }   分隔符为逗号

Ps: 插件配置部分-配置菜单栏和视图的扩展点（xml）
