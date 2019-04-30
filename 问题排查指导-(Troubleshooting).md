当发现应用配置文件后 macOS 未能如预期工作的时候，你不得不承认的是，大多数情况下**是你自己操作不当导致的问题**。你应该做的事情是利用已有的资源、信息以及搜索引擎自己尝试解决问题，看看你的问题是否写在了注意事项和 FAQ 中，或者已经有人提出、以及是否正确地替换了 EFI 文件；而不是立刻伸手、反馈作者“你的 EFI 有问题 blabla“……

因此，如果你遇到问题，请按照下面的步骤排查问题原因。如果执行了以下步骤之后仍然无法解决，再反馈作者：

# Step 1. 重启电脑

重启能解决 95% 的问题。很多问题的解决方法很简单，就是重启。别问是什么原理，问就是多喝热水。

# Step 2. 仔细阅读 README

在过去的两个月中，我回答的约 80% 的问题是无意义的，诸如“独显怎么驱动呀” “外接显示器怎么没显示啊” “先装系统还是先换 EFI 啊” “开了 HiDPI 怎么唤醒只有四分之一个屏幕显示啊” “这个配置文件能给 KP7xx 用吗”……等等。不要觉得我说这件事情显得我很没耐心，因为这些东西我全都已经**清清楚楚写在了 README 里**，我不认为大家花一分钟看完 README 会比打字问我然后等我回复更麻烦。如果你觉得字太多不想全看，至少下面这些内容是你必须要了解的：

- [替换教程和替换前的注意事项](https://github.com/kirainmoe/hasee-z7-kp7gz-macos#tutorial)
- [兼容的机型](https://github.com/kirainmoe/hasee-z7-kp7gz-macos#compatibility)
- [工作不完美和无法使用的设备](https://github.com/kirainmoe/hasee-z7-kp7gz-macos#whats-partial-working)
- [常见不正常现象解答](https://github.com/kirainmoe/hasee-z7-kp7gz-macos#faq)
- [提问须知](https://github.com/kirainmoe/hasee-z7-kp7gz-macos#question)

# Step 3. 看看别人提的问题中有没有你的问题

传送门：https://github.com/kirainmoe/hasee-z7-kp7gz-macos/issues?q=is%3Aissue+is%3Aclosed

# Step 4. 使用自助排查程序排查问题

从 20190430 build.1556636386 及以后的版本开始，随配置文件将附带一个简单的自助问题排查程序，如果你阅读 README 后觉得自己的操作没有问题，那么可以运行排查程序试试。

首先挂载 ESP 分区，挂载教程请参考 [KP7GZ 系列机型 EFI 替换教程](https://note.youdao.com/ynoteshare1/index.html?id=0ebe9470eeaee01e137b9504ceca78db&type=note) 这篇文章中在 macOS 操作下的第二部分。

然后进入你的 ESP 分区，找到 EFI/CLOVER/Addons 文件夹，在这个文件夹中有一个名为 `troubleshooting`（或 `troubleshooting.command`）的脚本，双击运行它，如图所示：

![emmm](https://i.loli.net/2019/04/30/5cc868b56e495.png)

该程序会自动帮你检查配置文件的错误、以及你当前是否正在使用正确的 EFI 配置文件引导系统，效果如图：

![troubleshooting tools](https://i.loli.net/2019/04/29/5cc6f9c23d9a6.png)

如果程序报错，请按照程序的提示排查错误原因。

# Step 5. 提问或反馈

走到这一步，如果你的问题还没有解决，那么这时候你就可以提问或者反馈问题了。当然，在这一步之前，请先想好如何用清晰简练的语言描述自己的问题。必要时附上自己的 -v 引导图和 ioreg 导出文件。具体操作方法请见 README 的[提问须知](https://github.com/kirainmoe/hasee-z7-kp7gz-macos#question)。