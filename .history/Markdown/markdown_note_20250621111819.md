---
title: "markdown笔记(个人向)"
author： "Zewie"
date: "2025-06-20"

---

# markdown学习笔记（个人向）{ignore}
---
[TOC]

---

## 1. 推荐插件
1. **markdown**：  
    - 安装支持markdown的插件；
3. **markdown-preview-github-styles**：
   - 可以将VS Code上默认的`markdown`预览样式修改成`github`上常用的形式，很大程度上提高文件的可读性；  
4. **vscode-wordcount-cjk**：  
    - 用于统计markdown文档的字数；  
5. **markdown-preview-enhanced**：  
    - 最常用的markdown插件，内置了非常多的其他插件；  
    - 支持功能众多：  
        1. 外部文件导入；  
        2. 支持html，pdf，word等格式文档导出；  
        3. 可以使用html语言和自定义css；  
        4. 可以快速拷贝上传图片；  
        5. 可以使用Mermaid，PlantUML，gnuplet等外部图像工具；  
6. **markdownlint**:  
    - 对编写markdown文档进行格式检查，并给出相应的提示；
    - 对于养成严格的编写习惯有帮助；  
7. **markdown-index**：  
    - 等同于 `markdown add index` 命令，给段落标题批量添加编号;  
8. **auto close tag**:  
    - 编写html时自动填充关闭标签，对于在markdown中调用其他html标签或者设置字段的自定义格式有帮助；  
9. **markdown-all-in-one**:  
    - 上述`markdown-preview-enhanced`的下位替代，提供了很多的功能：  
        1. 列表的自动化处理；  
        2. 提供数学公式的支持；  
        3. 提供键盘快捷键的支持；   
10. **Pangu-Markdown**：  
    - 自动为 Markdown 文件的中英文之间添加空格，中英文符号转换等；  
11. **markdown emoji**：  
    - 快速插入markdown表情；  

## 2. 基本语法
> 事实上，markdown是一种被包装的html文件，在markdown中可以直接使用html编写你需要的内容，也可以使用markdown语法编写对应的组件简化操作，如：`<p>标题</p> = # 标题`； 

### 2.1 预设定
- 在markdown中，我们可以使用
  ```markdown
  ---
    xxx
  ---
  ```
  的格式来设置一篇markdown文章的各项属性，它一般写在文章的最开头位置；
- 可以在`--- ---`之间设置的文章属性有：  
    1. `title`：文章的标题;
    2. `author`：文章的作者;
    3. `date`： 文章的创建时间;
    4. 

### 2.2 标题
- 对照html的`<h>内容</h>`标签，markdown的标题格式为：`# 内容`；  
- `#`号后面可以跟0-5个`#`号，表示标题的等级：  
    ```markdown
    # 一级标题
    ## 二级标题
    ### 三级标题
    #### 四级标题
    ##### 五级标题
    ###### 六级标题
    ```
    展示效果是：
    # 一级标题
    ## 二级标题
    ### 三级标题
    #### 四级标题
    ##### 五级标题
    ###### 六级标题

- 与html一致，你可以对每个标题设置特定的`id`和`class`，格式为：  
    ```markdown
    ## 测试标题{#title1 .class1} <!-- 设置id为title1，class1为标签样式 -->
    ```  

- 在标题中也可以使用强调、高亮、删除线等文字标记方法：  
    ```markdown
    ##### *测试斜体*
    ##### **测试粗体**
    ##### ~~测试删除线~~
    ##### `测试代码`
    ##### <u>测试下划线</u>
    ##### ==测试高亮==
    ```
    效果为：
 
    ##### *测试斜体*
    ##### **测试粗体**
    ##### ~~测试删除线~~
    ##### `测试代码`
    ##### <u>测试下划线</u>
    ##### ==测试高亮==

### 2.3 目录
- 在Markdown Preview Enhanced中创建目录有两种方式：  
    1. 采用列表的形式，每个目录项的格式是`[目录项名称](#目录项名称)`，例如：  
        ```markdown
        - [1. 章节1](#章节1)
            - [1.1. 子章节1](#子章节1)
        ``` 
        效果是：  
        - [1. 章节1](#章节1)
            - [1.1. 子章节1](#子章节1)  
    2. 直接使用`Markdown Preview Enhanced `支持的`[TOC]`，将其填在想要创建目录的位置即可。例如：  
        ```markdown
        [TOC]
        ### 1. 章节1
        #### 1.1 子章节1.1
        ```
        效果是：  
        ![1750409717260](image/markdown_note/1750409717260.png)  
        > 值得注意的是：[TOC]是自动识别同一层级的所有标题并统计的，如果想要某个标题不被[TOC]统计，则可以在标题后添加`{ignore=true}`，便可在预览和pdf界面的目录中忽略它；

### 2.4 文字标记
