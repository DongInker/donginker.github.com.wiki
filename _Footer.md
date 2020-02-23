---
[TOC]
---
## 标题
   > 一个#是一级标题，二个#是二级标题，以此类推。支持六级标题。  
   > #号后面添加空格

----
## 换行
   > 行后面多2个空格  
   > 行后面添加 \

----
## 字体样式
**粗体**  
_斜体_\
**斜体加粗**\
~~删除线~~\
++下划线++\
==背景高亮==\

----
## 分割线
三个或者三个以上的 - 或者 * 都可以。  
`***`  
`---`  

----
## 超链接
`[超链接名](超链接地址 "超链接title")`  
title可加可不加  
[简书](http://jianshu.com)  
[百度](http://baidu.com)  
`<a href="https://www.jianshu.com/u/1f5ac0cf6a8b" target="_blank">简书</a>`

---
## 注脚
使用 Markdown[^1]可以效率的书写文档, 直接转换成 HTML[^2]。\
[^1]:Markdown是一种纯文本标记语言\
[^2]:HyperText Markup Language 超文本标记语言\

----
## 代码
`代码内容`  
`print("Hello World!")`\

```
  代码...  
  代码...  
  代码...  
```

```
void main(void)
{
    while(1){
    }
}
```
---
## 流程图
简书不支持流程图  
```flow
st=>start: 开始
op=>operation: My Operation
cond=>condition: Yes or No?
e=>end
st->op->cond
cond(yes)->e
cond(no)->op
```

----
## 下拉
<details>
  <summary>这里是下拉</summary>

  > 1 这里是下拉内显示的内容  
  > 2 这里是下拉内显示的内容
记得先空一行
</details>

----
## 表格
表头|表头|表头
---|:--:|---:
内容|内容|内容
内容|内容|内容

第二行分割表头和内容。
- 有一个就行，为了对齐，多加了几个  
文字默认居左  
-两边加：表示文字居中  
-右边加：表示文字居右  
注：原生的语法两边都要用 | 包起来。此处省略  

姓名|技能|排行
|--|:--:|--:|
|刘备|哭|大哥|
|关羽|打|二哥|
|张飞|骂|三弟|

---
## 任务列表
- [ ] 任务一 未做任务 `- + 空格 + [ ]`
- [x] 任务二 已做任务 `- + 空格 + [x]`

----
## 引用
> 最外层
> > 第一层嵌套
> > > 第二层嵌套
----
## 图片
![RUNOOB 图标](http://static.runoob.com/images/runoob-logo.png)

![RUNOOB 图标](http://static.runoob.com/images/runoob-logo.png "RUNOOB")
----
