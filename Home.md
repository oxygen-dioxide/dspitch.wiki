从.ds文件中读入音高线的utau插件

## 使用方法
1. [下载DsPitch](https://github.com/oxygen-dioxide/dspitch/releases)，在OpenUtau安装目录下的Plugins文件夹中新建一个子文件夹，解压进去。
2. 打开工程文件，进入钢琴窗，点击“片段 → 传统插件（实验性）→ Load pitch from .ds file”
3. 将ds文件拖入插件窗口，回车。
4. ds文件中的音高将被写入锚点音高线。

## 注意事项
* 本插件仅在OpenUtau上测试过，尚未在utau上测试
* 必须将整个区段传入插件，不能只选择一部分音符然后运行插件。（OpenUtau默认将整个区段传入插件）
* .ds文件必须与区段开头对齐。（从OpenUtau for DiffSinger中导出的.ds可以直接读入）