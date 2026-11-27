# 基于SpringBoot+Vue的婚纱摄影预约平台

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向婚纱影楼新人客户与运营管理员的高定摄影预约平台，针对套餐与档期难统筹、试纱选服靠线下、摄影师与外景基地匹配分散、选片交付进度不透明、评价与公告运营割裂等问题，把摄影套餐、礼服馆、摄影师与拍摄基地、在线预约档期、选片交付、客片画廊、评价晒单以及管理端数据看板整合到同一套前后端分离工程中，形成“选套餐—约档期—拍摄—选片—交付”的服务闭环。

系统采用 SpringBoot + Vue 架构，区分客户与管理员：客户端浏览套餐礼服与团队基地、提交预约、查看选片交付与客片作品；管理端维护套餐/礼服/摄影师/场景、审核预约、上传底片精修并运营公告评价。封面与作品图本地 uploads 映射访问，看板可统计预约量、交付进度与热门套餐，适合作为毕设、课设与影楼数字化预约学习参考。

## 主要功能模块

- **统一登录与角色分流**：新人客户与管理员统一入口登录注册，JWT 鉴权；按角色进入客户大厅或管理后台
- **客户首页**：主推套餐英雄区、热门套餐卡片、最新评价与影楼公告快捷阅读
- **摄影套餐**：法式/森系/秀禾/海滨/棚拍/夜景等套餐详情报价、服务项与画廊，一键预约
- **礼服馆**：高定主纱、出门纱、秀禾、男士西装、敬酒服等分类浏览与预选礼服
- **摄影师与基地**：形象照、擅长风格与作品缩略图；花房/森林/海滨/庭院/影棚场地档案
- **预约档期**：选择套餐、摄影师、基地、礼服与拍摄日期时段，提交定金意向单
- **我的预约**：查看预约状态流转、管理员回复与订单金额明细
- **选片交付**：底片样张浏览勾选、精修成片预览与交付状态跟踪
- **客片画廊与评价**：优秀客片公开展示点赞；完成订单后晒单评价
- **管理数据看板**：预约量、待审核、交付中、热门套餐等 KPI 可视化
- **公告运营**：早鸟活动、拍摄须知、档期与备婚攻略发布置顶
- **本地文件上传映射**：套餐/礼服/场景/客片/公告图统一 uploads，对外 /api/uploads/** 访问

## 技术架构

- **后端**：Spring Boot 2.7 + MyBatis-Plus + JWT + Hutool
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E5%AE%A2%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="客户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E6%91%84%E5%BD%B1%E5%A5%97%E9%A4%90.png" alt="摄影套餐" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E9%A2%84%E7%BA%A6%E6%A1%A3%E6%9C%9F.png" alt="预约档期" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E6%88%91%E7%9A%84%E9%A2%84%E7%BA%A6.png" alt="我的预约" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E9%80%89%E7%89%87%E4%BA%A4%E4%BB%98.png" alt="选片交付" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E4%BA%A4%E4%BB%98%E7%AE%A1%E7%90%86.png" alt="交付管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E7%AE%A1%E7%90%86%E5%91%98%E6%95%B0%E6%8D%AE%E7%9C%8B%E6%9D%BF.png" alt="管理员数据看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/weddingphoto/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
