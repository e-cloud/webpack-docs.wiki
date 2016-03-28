## Usage with Visual Studio
## 在Visual Studio上使用

**For users of Visual Studio 2015, there's an extension available for Task Runner Explorer** [here](https://visualstudiogallery.msdn.microsoft.com/5497fd10-b1ba-474c-8991-1438ae47012a). For older versions of Visual Studio, it is a simple task to integrate Visual Studio with Webpack. All you need to do is use the external tool feature. After following the instructions below, you'll see a new command button on the ribbon within the IDE. Clicking the button will toggle Webpack's watch mode on and off. When turned on, a change to any bundle dependencies will trigger the Webpack build process. The output will appear within Visual Studio's Output window.

**对于Visual Studio 2015的用户， 有个任务执行的扩展 [here](https://visualstudiogallery.msdn.microsoft.com/5497fd10-b1ba-474c-8991-1438ae47012a)**.
对于旧版的 Visual Studio，集成 Visual Studio 和 webpack 很简单。你需要做的就是使用_外部工具_特性。遵循下面的指导，你会在IDE的功能区（ribbon）看到一个新的命令按钮。点击按钮会切换webpack的监视模式。监视模式开启时，对打包的依赖的任何修改都会触发webpack的编译流程。输出信息会出现在Visual Studio的输出窗口。


## You can add an external tool to the Tools menu.
## 你可以在工具菜单添加一个外部工具

1. Open the External Tools dialog box and click Add.
1. Title: webpack
1. Command: The path to the `webpack.cmd` file. Assuming Webpack was installed globally with npm, the path is:
   `C:\Users\{{username}}\AppData\Roaming\npm\webpack.cmd`
1. Arguments: `-w` (can also specify other [CLI options](http://webpack.github.io/docs/cli.html), such as `--display-modules`)
1. Check `Use Output window`

1. 打开外部工具对话框，点击添加
2. 标题：webpack
3. 命令：`webpack.cmd`文件的路径。默认 webpack 通过 npm 全局安装，则路径是`C:\Users\{{username}}\AppData\Roaming\npm\webpack.cmd`
4. 参数：`-w`（也可以指定其他参数 [[CLI]]，例如`--display-modules`）

![Visual Studio External Tool](http://d3m4lzjblc2qwl.cloudfront.net/webpack-tool.png)

## Now add to your toolbar
## 现在添加到工具栏

1. On the menu bar, right click and select `Customize...`.
1. Click on the `Commands` tab and click on `ToolBar` radio button to select the newly created external tool.
![Visual Studio customize toolbar](http://d3m4lzjblc2qwl.cloudfront.net/customize-toolbar.png)
1. Select Standard and click on `Add Command ...` button.
1. On the left lit item, select `Tools` and than select the `External Command X` item where X is the index of your tool that appears in the `Tools` menu (starting index => 1). In my example `External Command 6`.
![Visual Studio customize toolbar](http://d3m4lzjblc2qwl.cloudfront.net/add-command.png)
1. Click `Ok` and then `Close`.

1. 在菜单栏，右击并选择`自定义...`
2. 点击`命令`标签，然后点击`工具栏`单选按钮，选择新添加的工具
3. 选择`标准`并点击`添加命令...`按钮
4. 在左边发光的区域，选择`工具`然后选择`外部工具 X`（X指代你的工具在`工具`菜单的索引位置，以1开始）。以我自己为例`External Command 6`
5. 点击`确认`，然后`关闭`
