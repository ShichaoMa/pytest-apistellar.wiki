使用apistellar创建一个新项目后，使用pycharm，我们如何轻松快速的运行单元测试呢，本教程用来介绍pycharm下的apistellar项目测试构建。

### 配置pytest
配置选项
![](https://github.com/ShichaoMa/pytest-apistellar/blob/master/resources/pycharm-perferance.png)

点击pycharm最上方工具条运行倒三角右侧的下拉框，选择edit configurations，进入如下页，将working dir 配置成当前项目根目录

![](https://github.com/ShichaoMa/pytest-apistellar/blob/master/resources/pycharm%E9%85%8D%E7%BD%AE.png)

### 运行单元测试

双击选择要测试的文件夹，文件，类或方法，右键菜单，点击运行，这样，我们就可以运行单元测试了。对于单个方法，而可以直接点击左侧的倒三角来运行

![](https://github.com/ShichaoMa/pytest-apistellar/blob/master/resources/Pycharm-run-pytest.png)
### 实时查看代码覆盖率

在项目根目录运行`npm install`安装gulp

运行`npm run gulp`

现在我们可以实时查看代码覆盖率了，运行完单元测试代码覆盖率会实时刷新到页面中

![](https://github.com/ShichaoMa/pytest-apistellar/blob/master/resources/coverage.png)
