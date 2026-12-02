# Week1 实验报告

## 1. 实验任务
1. 安装 Windows + Ubuntu 双系统。
2. VSCode 的安装与 C++ 环境配置。
3. 编写 Markdown 实验报告。

## 2. 实现过程（含主要步骤与截图）
### 2.1 双系统安装
*   **过程**：通过 Rufus 制作 Ubuntu 启动盘，在 Windows 磁盘管理中压缩出 50GB 未分配空间。进入 BIOS 设置 U 盘启动，安装时选择“其他选项”手动分区（EFI 512MB, swap 8GB, 根目录剩余空间）。
*   **截图**：
        ![双系统菜单](./images/grub_menu.jpeg)
    ![Ubuntu桌面](./images/ubuntu_desktop.png)


### 2.2 VSCode C++ 环境配置
*   **过程**：在 Ubuntu 终端安装编译器（`sudo apt install build-essential gdb`），安装 VSCode 及 C/C++ 插件。
*   **截图**：
    ![C++ 环境配置与运行成功](./images/cpp_install_success.png)
    ![C++ Hello World运行结果](./images/cpp_hello_world.png)

## 3. 遇到的问题与解决方法VVV

*   **问题 1：VSCode 提示找不到 C++ 编译器**
    *   **原因**：VSCode 只是编辑器，系统未安装编译器或 VSCode 未识别。
    *   **解决**：通过终端安装 `build-essential`，并在 VSCode 设置中将 `C_Cpp.default.compilerPath` 手动指定为 `/usr/bin/g++`。
*   **问题 2：编译报错 `expected ';' before 'token`**
    *   **原因**：编写代码时输入法未切换，使用了中文全角双引号 `“”`。
    *   **解决**：将代码修改为英文半角双引号 `""`。
*   **问题 3：编译报错 `undefined reference to 'std::cout'`**
    *   **原因**：VSCode 默认调用了 `gcc` 编译器，而 `gcc` 不会自动链接 C++ 标准库。
    *   **解决**：修改 `tasks.json` 文件，将 `command` 字段的值从 `/usr/bin/gcc` 修改为 `/usr/bin/g++`。
*   **问题 4：程序运行后未看到输出结果**
    *   **原因**：不小心点到了代码行号左侧产生了断点，且看错了面板（看成了 Debug Console）。
    *   **解决**：取消断点，切换到 Terminal（终端）面板查看输出。

## 4. 总结与心得
通过本次实训，我成功搭建了 Linux 开发环境。在配置 VSCode 的过程中，我深刻理解了编辑器与编译器的区别，熟悉了 `gcc` 与 `g++` 在链接标准库时的差异。同时，掌握了通过 `tasks.json` 自定义编译任务的技能。在排错过程中，我学会了阅读终端报错信息（如路径错误、语法错误），提高了独立解决环境配置问题的能力。