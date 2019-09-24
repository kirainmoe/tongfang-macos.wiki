# 这个页面解决什么问题？

在 macOS 下屏蔽 PM981 硬盘，防止因 PM981 硬盘的存在，引起系统死机等。

# 注意事项

- 屏蔽 PM981 并不是长久之计，仅适用于迫不得已、不得不保留该硬盘的时候。
- 并不能保证在屏蔽 PM981 硬盘后，就一定不会出现死机等问题。
- 当然，要屏蔽 PM981 硬盘，你需要用另一块兼容 macOS 的 SATA/NVMe 硬盘或机械硬盘来安装系统。

# 操作

1. **拔除 PM981**，在另一块硬盘上安装好 macOS 系统并确保**能正常进入桌面、不死机**。

2. 下载本仓库下提供的 [SSDT-DNVME.aml](https://github.com/kirainmoe/hasee-tongfang-macos/raw/master/Addons/SSDT-DNVME.aml)，将其放到 `Clover` 配置文件目录的 `ACPI/patched` 下（在该目录下你会看到其它以 `SSDT-` 开头的文件）。

3. 修改 Clover 配置，在 `ACPI => SortedOrder (或译为“分类排序”）` 中添加 `SSDT-DNVME.aml`，如下图所示：

![image.png](https://i.loli.net/2019/09/24/3OV8FXmZQ9poa7d.png)

你也可以直接使用文本编辑器修改 `config.plist` 添加该 SSDT：

![image.png](https://i.loli.net/2019/09/24/mVUHjnrl678a9Fw.png)

4. 关机后将 PM981 插到正确被屏蔽的盘位上。如以 KP7GZ、CT7GK 的模具为例，以电池所在位置为下方作参照，KP7GZ 被屏蔽的盘位是偏上的 M.2 位置，CT7GK 被屏蔽的盘位是偏下的 M.2 位置，将 PM981 插到相应的位置，引导 macOS 看看 PM981 是否被正确屏蔽、引导 Windows 看硬盘是否正常。

5. 如果没有被正确屏蔽，则将 PM981 换到另一个盘位上测试。