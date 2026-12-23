# 文件解密工具 v1.9

一款通用的文件解密工具，支持拖放操作，可批量处理多种格式文件。

## 功能特性

- **拖放支持**：直接拖入文件或文件夹进行解密
- **多格式支持**：目前支持 .slx、.xlsx、.docx、.doc、.m、.sldd、.c、.h、.py、.txt 格式
- **类型筛选**：通过复选框选择要解密的文件类型
- **递归扫描**：可选是否包含子文件夹
- **批量处理**：一键解密所有符合条件的文件
- **单文件解密**：仅解密指定的单个文件
- **实时刷新**：扫描后新增文件可刷新重新统计
- **删除源文件**：解密完成后一键删除已解密的源文件（带确认对话框）
- **去除 _decode 后缀**：将 `xxx_decode.ext` 重命名为 `xxx.ext`
- **删除 _decode 文件**：直接删除当前文件夹下所有 `_decode` 文件（无需先解密）
- **删除 Decode 文件夹**：删除解密过程中产生的 `Decode/<文件名>/` 目录

## 使用方法

### 方式一：直接运行 Python 脚本

```bash
python decoder_gui.py
```

### 方式二：使用打包后的 exe 文件

运行 `build_exe.py` 打包后，在 `dist/` 目录下会生成 `文件解密工具.exe`，双击即可运行。

```bash
python build_exe.py
```

### 拖入文件

1. **拖入文件夹**：解密该文件夹下的所有支持文件
2. **拖入单个文件**：可选择解密该文件或整个文件夹

### 选择选项

- **文件类型**：勾选要解密的文件扩展名（全部、.slx、.xlsx、.docx、.doc、.m、.sldd、.c、.h、.py、.txt）
- **包含子文件夹**：勾选则递归扫描所有子目录

### 执行解密

- **解密所有文件**：解密筛选后的全部文件
- **解密单个文件**：仅解密拖入的那个文件
- **刷新**：重新扫描文件夹，更新文件列表
- **打开位置**：打开文件所在文件夹
- **删除源文件**：删除已解密文件对应的源文件（谨慎使用）
- **去除 _decode 后缀**：将解密后的 `xxx_decode.ext` 重命名为 `xxx.ext`
- **删除 _decode 文件**：直接删除当前文件夹下所有 `_decode` 文件（无需先解密）
- **删除 Decode 文件夹**：删除解密过程中产生的所有 `Decode/` 目录

## 解密原理

本工具针对不同类型的文件采用不同的解密策略：

### ZIP 格式文件（.slx、.xlsx、.docx、.sldd）

1. **读取文件**：优先使用 Python `open()` 读取，失败则调用 PowerShell `[System.IO.File]::ReadAllBytes()` 绕过加密
2. **解压内容**：使用 `zipfile` + `io.BytesIO` 在内存中解压到工作目录 `Decode/<文件名>/`
3. **重新打包**：将解压后的内容重新压缩为 `<原文件名>_decode.<扩展名>`

### 文本 / 源码 / 旧版 Word 文件（.c、.h、.py、.txt、.doc）

1. **读取字节流**：使用 PowerShell `ReadAllBytes` 读取原始字节流
2. **独立解密**：各文件独立解密，互不影响
3. **字节流复制**：直接复制字节流到 `Decode/<文件名>/` 子文件夹
4. **入口文件副本**：入口文件的解密副本会以 `xxx_decode.c/h/py/txt/doc` 命名输出到同目录

`.doc`（Word 97-2003）是 OLE2 复合文档，不是 ZIP 容器，因此不能走 `BaseDecoder` 的解压-重打包流程，而与 `.txt` 一样按纯字节流复制。

解密后同目录会保留 `xxx_decode.c/h/py/txt/doc` 入口文件，全部内容在 `Decode/<文件名>/` 子文件夹中。

### MATLAB .m 文件

1. **读取字节流**：使用 PowerShell `ReadAllBytes` 读取原始字节流
2. **字节流复制**：直接复制字节流到新文件，不做文本解码
3. **保持加密**：解密后的文件仍保持加密状态，可使用 MATLAB 或 VSCode 打开

### Simulink 数据字典（.sldd）

1. **读取文件**：使用 PowerShell `ReadAllBytes` 绕过加密读取
2. **解压内容**：使用 `zipfile` + `io.BytesIO` 在内存中解压
3. **重新打包**：重新压缩为 `<原文件名>_decode.sldd`

解密后的文件与原文件位于同一目录。

**技术亮点**：
- 通过 PowerShell 读取加密文件字节，解决 PyInstaller 打包后无法直接访问加密文件的问题
- 对 .m 文件采用纯字节流复制，避免文本编码导致的乱码问题

## 扩展新格式

要支持新的文件格式，只需：

1. 复制 `slx_decoder.py` 为 `xxx_decoder.py`
2. 修改文件中的扩展名和函数名
3. 在 `decoder_gui.py` 的 `decoder_map` 中添加映射

## 文件结构

```
YS_Decode/
├── Decode/              # 解密工作目录（运行时生成）
├── slx_decoder.py       # SLX 解密器
├── xlsx_decoder.py      # XLSX 解密器
├── docx_decoder.py      # DOCX 解密器
├── sldd_decoder.py      # SLDD 解密器（Simulink 数据字典）
├── source_decoder.py    # 源码/文本/文档（.c/.h/.py/.txt/.doc）解密器
├── m_decoder.py         # MATLAB .m 解密器
├── decoder_gui.py       # GUI 主程序
├── build_exe.py         # PyInstaller 打包脚本
├── README.md            # 本说明文件
├── CHANGELOG.md         # 版本更新日志
└── requirements.txt     # 依赖列表
```

## 系统要求

- Python 3.7+
- Windows 操作系统（依赖 tkinterdnd2）

## 依赖安装

```bash
pip install -r requirements.txt
```

## 版本信息

- **当前版本**：v1.9
- **发布日期**：2026-05-08

## 更新记录

### v1.9
- 新增"去除 _decode 后缀"按钮，解密后一键重命名
- 新增"删除 _decode 文件"功能，无需先解密即可批量删除
- 新增"删除 Decode 文件夹"功能，清理解密产物
- 修复"删除源文件"Bug：之前误删带 _decode 后缀的文件，现已修正
- 重新实现 .sldd 解密器，改用 ZIP 解压/重新打包方式
- 原理：SLDD 本质是 ZIP 格式，解压后重新打包即可解密
- 调整 UI 按钮布局为两行，避免窗口过窄时按钮被遮挡

### v1.7
- 新增 Simulink 数据字典（.sldd）格式支持
- 使用纯字节流复制方法，保持文件加密状态但可被 MATLAB 打开

### v1.6
- 修复打包后运行时报错"Unable to load tkdnd library"的问题
- 修复 .m 文件解密后乱码的问题（改为纯字节流复制）
- 更新打包脚本，添加 tkdnd 库路径

### v1.5
- 修复打包后 Excel/Word 解密失败的问题
- 使用 PowerShell `ReadAllBytes` 读取加密文件，确保 exe 版本正常工作

### v1.4
- 提供 PyInstaller 打包脚本，可生成独立 exe 文件

### v1.3
- 新增删除源文件功能（带确认对话框）

### v1.2
- 新增 MATLAB .m 脚本格式支持

### v1.1
- 新增 Word .docx 格式支持

### v1.0
- 初始版本，支持 .slx、.xlsx 格式
- 完整的 GUI 界面和拖放功能

## 许可证

MIT License
