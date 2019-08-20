Welcome to the monitor-ss wiki!

> 第一次尝试使用 typescript 进行开发.

## 脚手架基本点：  
  tsc 生成文件  
  compilerOption 设置生成参数  
  tsc -typings.json 生成 `.d.ts`  

## 遇到了一些初见问题：

- types 不匹配
  如： node-fetch 入参的 RequestInfo 与 lib-dom 中 RequestInfo 不可 assign, 换包解决
- default export
  import * as 与 require 的一些区别

## Coding Time

