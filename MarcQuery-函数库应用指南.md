本文介绍 DigitalPlatform.MarcQuery 函数库在开发中的用法。

MarcQuery 函数库最初是数字平台为 dp2 图书馆集成系统研制的 MARC 处理函数库。由于这个函数库使用简单，功能强大，所以也被广泛使用在各种需要对 MARC 数据进行处理的应用中。

## 安装 MarcQuery 函数库

在一个 C# 的 Project 中，从 nuget.org 搜索安装 DigitalPlatform.MarcQuery 包即可。

## MarcQuery 函数库核心概念

MarcQuery 函数库有如下核心概念：

1) MARC 记录结构。用记录/字段/子字段三层结构描述。
2) 通过 XPath 搜索 MARC 记录结构元素。类似 XML DOM 结构那种概念。
3) 提供各种基于集合的操作功能。
