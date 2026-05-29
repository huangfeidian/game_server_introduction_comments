# 深入理解游戏服务端：从网络通信到无缝迁移

全书网页见于 https://spiritsaway.info

[封面](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%B0%81%E9%9D%A2.pdf)
## 引言

[前言](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%BC%95%E8%A8%80/%E5%89%8D%E8%A8%80.pdf)

## 服务端架构

[游戏服务端架构介绍](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E6%9C%8D%E5%8A%A1%E7%AB%AF%E6%9E%B6%E6%9E%84/%E6%B8%B8%E6%88%8F%E6%9C%8D%E5%8A%A1%E7%AB%AF%E6%9E%B6%E6%9E%84%E4%BB%8B%E7%BB%8D.pdf)

## 进程生命周期

[Mosaic Game的进程生命周期](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E8%BF%9B%E7%A8%8B%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/Mosaic%20Game%20%E7%9A%84%E8%BF%9B%E7%A8%8B%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F.pdf)

[BigWorld的进程生命周期](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E8%BF%9B%E7%A8%8B%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/BigWorld%20%E7%9A%84%E8%BF%9B%E7%A8%8B%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F.pdf)

## 玩家生命周期

[Mosaic Game的玩家流程管理](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8E%A9%E5%AE%B6%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/Mosaic%20Game%20%E7%9A%84%E7%8E%A9%E5%AE%B6%E6%B5%81%E7%A8%8B%E7%AE%A1%E7%90%86.pdf)

[BigWorld的玩家流程管理](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8E%A9%E5%AE%B6%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/BigWorld%20%E7%9A%84%E7%8E%A9%E5%AE%B6%E6%B5%81%E7%A8%8B%E7%AE%A1%E7%90%86.pdf)

[Unreal Engine的玩家流程管理](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8E%A9%E5%AE%B6%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/Unreal%20Engine%20%E7%9A%84%E7%8E%A9%E5%AE%B6%E6%B5%81%E7%A8%8B%E7%AE%A1%E7%90%86.pdf)

## 场景生命周期

[Mosaic Game的场景管理](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%9C%BA%E6%99%AF%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/Mosaic%20Game%20%E7%9A%84%E5%9C%BA%E6%99%AF%E7%AE%A1%E7%90%86.pdf)

[Bigworld的场景管理](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%9C%BA%E6%99%AF%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F/BigWorld%20%E7%9A%84%E5%9C%BA%E6%99%AF%E7%AE%A1%E7%90%86.pdf)

## 网络通信

[网络通信](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%BD%91%E7%BB%9C%E9%80%9A%E4%BF%A1/%E7%BD%91%E7%BB%9C%E9%80%9A%E4%BF%A1.pdf)

[Mosaic Game的网络通信设计](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%BD%91%E7%BB%9C%E9%80%9A%E4%BF%A1/Mosaic%20Game%20%E7%9A%84%E7%BD%91%E7%BB%9C%E9%80%9A%E4%BF%A1%E8%AE%BE%E8%AE%A1.pdf)

[BigWorld的网络框架](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%BD%91%E7%BB%9C%E9%80%9A%E4%BF%A1/BigWorld%20%E7%9A%84%E7%BD%91%E7%BB%9C%E6%A1%86%E6%9E%B6.pdf)

[Unreal Engine的网络通信](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%BD%91%E7%BB%9C%E9%80%9A%E4%BF%A1/Unreal%20Engine%E7%9A%84%E7%BD%91%E7%BB%9C%E9%80%9A%E4%BF%A1.pdf)

## 远程过程调用

[数据序列化与RPC](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E8%BF%9C%E7%A8%8B%E8%BF%87%E7%A8%8B%E8%B0%83%E7%94%A8/%E6%95%B0%E6%8D%AE%E5%BA%8F%E5%88%97%E5%8C%96%E4%B8%8ERPC.pdf)

[Mosaic Game的RPC实现](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E8%BF%9C%E7%A8%8B%E8%BF%87%E7%A8%8B%E8%B0%83%E7%94%A8/Mosaic%20Game%20%E7%9A%84%20RPC%20%E5%AE%9E%E7%8E%B0.pdf)

[Mosaic Game 远程消息投递](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E8%BF%9C%E7%A8%8B%E8%BF%87%E7%A8%8B%E8%B0%83%E7%94%A8/Mosaic%20Game%20%E8%BF%9C%E7%A8%8B%E6%B6%88%E6%81%AF%E6%8A%95%E9%80%92.pdf)

[BigWorld的RPC实现](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E8%BF%9C%E7%A8%8B%E8%BF%87%E7%A8%8B%E8%B0%83%E7%94%A8/BigWorld%20%E7%9A%84%20RPC%20%E5%AE%9E%E7%8E%B0.pdf)

[BigWorld的Entity通信](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E8%BF%9C%E7%A8%8B%E8%BF%87%E7%A8%8B%E8%B0%83%E7%94%A8/BigWorld%20%E7%9A%84%20Entity%20%E9%80%9A%E4%BF%A1.pdf)

[Unreal Engine的RPC实现](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E8%BF%9C%E7%A8%8B%E8%BF%87%E7%A8%8B%E8%B0%83%E7%94%A8/Unreal%20Engine%20%E7%9A%84%20RPC%E5%AE%9E%E7%8E%B0.pdf)

## Entity系统

[entity 与 component系统](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/entity%E7%B3%BB%E7%BB%9F/entity%E4%B8%8Ecomponent%E7%B3%BB%E7%BB%9F.pdf)

[UE中的Actor/Component系统](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/entity%E7%B3%BB%E7%BB%9F/UE%E4%B8%AD%E7%9A%84Actor_Component%E7%B3%BB%E7%BB%9F.pdf)

## 状态同步

[entity的运动同步](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/entity%E7%9A%84%E8%BF%90%E5%8A%A8%E5%90%8C%E6%AD%A5.pdf)

[Unreal Engine的运动同步](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/Unreal%20Engine%20%E7%9A%84%E8%BF%90%E5%8A%A8%E5%90%8C%E6%AD%A5.pdf)

[属性同步](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/%E5%B1%9E%E6%80%A7%E5%90%8C%E6%AD%A5.pdf)

[游戏中的视野对象同步](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/%E6%B8%B8%E6%88%8F%E4%B8%AD%E7%9A%84%E8%A7%86%E9%87%8E%E5%AF%B9%E8%B1%A1%E5%90%8C%E6%AD%A5.pdf)

[Mosaic Game的AOI](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/Mosaic%20Game%20%E7%9A%84AOI.pdf)

[BigWorld的属性同步](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/BigWorld%E7%9A%84%E5%B1%9E%E6%80%A7%E5%90%8C%E6%AD%A5.pdf)

[BigWorld的AOI设计](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/BigWorld%20%E7%9A%84AOI%E8%AE%BE%E8%AE%A1.pdf)

[Unreal Engine的属性同步](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/Unreal%20Engine%20%E7%9A%84%E5%B1%9E%E6%80%A7%E5%90%8C%E6%AD%A5.pdf)

[UE中的Actor同步](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/UE%E4%B8%AD%E7%9A%84Actor%E5%90%8C%E6%AD%A5.pdf)

[Unreal Engine的ReplicationGraph](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%8A%B6%E6%80%81%E5%90%8C%E6%AD%A5/Unreal%20Engine%20%E7%9A%84%20ReplicationGraph.pdf)

## 游戏逻辑组织

[逻辑驱动机制](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E6%B8%B8%E6%88%8F%E9%80%BB%E8%BE%91%E7%BB%84%E7%BB%87/%E9%80%BB%E8%BE%91%E9%A9%B1%E5%8A%A8%E6%9C%BA%E5%88%B6.pdf)

[BigWorld的逻辑驱动](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E6%B8%B8%E6%88%8F%E9%80%BB%E8%BE%91%E7%BB%84%E7%BB%87/BigWorld%20%E7%9A%84%E9%80%BB%E8%BE%91%E9%A9%B1%E5%8A%A8.pdf)

[Unreal Engine的逻辑驱动](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E6%B8%B8%E6%88%8F%E9%80%BB%E8%BE%91%E7%BB%84%E7%BB%87/Unreal%20Engine%20%E7%9A%84%E9%80%BB%E8%BE%91%E9%A9%B1%E5%8A%A8.pdf)

[Unreal Engine的Tick机制](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E6%B8%B8%E6%88%8F%E9%80%BB%E8%BE%91%E7%BB%84%E7%BB%87/Unreal%20Engine%20%E7%9A%84%20Tick%20%E6%9C%BA%E5%88%B6.pdf)

## 寻路与AI

[游戏中的寻路系统](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/%E6%B8%B8%E6%88%8F%E4%B8%AD%E7%9A%84%E5%AF%BB%E8%B7%AF%E7%B3%BB%E7%BB%9F.pdf)

[Recast Navigation 详解](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/Recast%20Navigation%20%E8%AF%A6%E8%A7%A3.pdf)

[使用NavMesh执行寻路](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/%E4%BD%BF%E7%94%A8NavMesh%E6%89%A7%E8%A1%8C%E5%AF%BB%E8%B7%AF.pdf)

[Mosaic Game中的寻路系统](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/Mosaic%20Game%20%E4%B8%AD%E7%9A%84%E5%AF%BB%E8%B7%AF%E7%B3%BB%E7%BB%9F.pdf)

[Unreal Engine的寻路系统](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/Unreal%20Engine%20%E7%9A%84%E5%AF%BB%E8%B7%AF%E7%B3%BB%E7%BB%9F.pdf)

[使用RVO执行碰撞避免](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/%E4%BD%BF%E7%94%A8RVO%E6%89%A7%E8%A1%8C%E7%A2%B0%E6%92%9E%E9%81%BF%E5%85%8D.pdf)

[Unreal Engine的RVO系统](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/Unreal%20Engine%20%E7%9A%84%20RVO%20%E7%B3%BB%E7%BB%9F.pdf)

[游戏AI与行为树](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/%E6%B8%B8%E6%88%8FAI%E4%B8%8E%E8%A1%8C%E4%B8%BA%E6%A0%91.pdf)

[Mosaic Game的行为树](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/Mosaic%20Game%20%E7%9A%84%E8%A1%8C%E4%B8%BA%E6%A0%91.pdf)

[Unreal Engine中的行为树](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%AF%BB%E8%B7%AF%E4%B8%8EAI/UnrealEngine%E4%B8%AD%E7%9A%84%E8%A1%8C%E4%B8%BA%E6%A0%91.pdf)


## 配置数据

[数据配置表](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%85%8D%E7%BD%AE%E6%95%B0%E6%8D%AE/%E6%95%B0%E6%8D%AE%E9%85%8D%E7%BD%AE%E8%A1%A8.pdf)

[Mosaic Game的数据配置](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%85%8D%E7%BD%AE%E6%95%B0%E6%8D%AE/Mosaic%20Game%20%E7%9A%84%E6%95%B0%E6%8D%AE%E9%85%8D%E7%BD%AE.pdf)

[Unreal Engine的数据表](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%85%8D%E7%BD%AE%E6%95%B0%E6%8D%AE/Unreal%20Engine%20%E7%9A%84%E6%95%B0%E6%8D%AE%E8%A1%A8.pdf)


## 通用业务逻辑

[游戏中的随机](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%80%9A%E7%94%A8%E4%B8%9A%E5%8A%A1%E9%80%BB%E8%BE%91/%E6%B8%B8%E6%88%8F%E4%B8%AD%E7%9A%84%E9%9A%8F%E6%9C%BA.pdf)

[角色属性公式计算](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%80%9A%E7%94%A8%E4%B8%9A%E5%8A%A1%E9%80%BB%E8%BE%91/%E8%A7%92%E8%89%B2%E5%B1%9E%E6%80%A7%E5%85%AC%E5%BC%8F%E8%AE%A1%E7%AE%97.pdf)

[群组与队伍](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%80%9A%E7%94%A8%E4%B8%9A%E5%8A%A1%E9%80%BB%E8%BE%91/%E7%BE%A4%E7%BB%84%E4%B8%8E%E9%98%9F%E4%BC%8D.pdf)

[聊天系统](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%80%9A%E7%94%A8%E4%B8%9A%E5%8A%A1%E9%80%BB%E8%BE%91/%E8%81%8A%E5%A4%A9%E7%B3%BB%E7%BB%9F.pdf)

[游戏中的排行榜](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%80%9A%E7%94%A8%E4%B8%9A%E5%8A%A1%E9%80%BB%E8%BE%91/%E6%B8%B8%E6%88%8F%E4%B8%AD%E7%9A%84%E6%8E%92%E8%A1%8C%E6%A6%9C.pdf)

[匹配系统](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%80%9A%E7%94%A8%E4%B8%9A%E5%8A%A1%E9%80%BB%E8%BE%91/%E5%8C%B9%E9%85%8D%E7%B3%BB%E7%BB%9F.pdf)



[MosaicGame外围系统接入](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E9%80%9A%E7%94%A8%E4%B8%9A%E5%8A%A1%E9%80%BB%E8%BE%91/MosaicGame%E5%A4%96%E5%9B%B4%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5.pdf)

## 大世界与无缝迁移

[分布式场景](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%A4%A7%E4%B8%96%E7%95%8C%E4%B8%8E%E6%97%A0%E7%BC%9D%E8%BF%81%E7%A7%BB/%E5%88%86%E5%B8%83%E5%BC%8F%E5%9C%BA%E6%99%AF.pdf)

[BigWorld的分布式场景管理](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%A4%A7%E4%B8%96%E7%95%8C%E4%B8%8E%E6%97%A0%E7%BC%9D%E8%BF%81%E7%A7%BB/BigWorld%20%E7%9A%84%E5%88%86%E5%B8%83%E5%BC%8F%E5%9C%BA%E6%99%AF%E7%AE%A1%E7%90%86.pdf)

[BigWorld的迁移](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%A4%A7%E4%B8%96%E7%95%8C%E4%B8%8E%E6%97%A0%E7%BC%9D%E8%BF%81%E7%A7%BB/BigWorld%20%E7%9A%84%E8%BF%81%E7%A7%BB.pdf)

[Mosaic Game的分布式场景](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%A4%A7%E4%B8%96%E7%95%8C%E4%B8%8E%E6%97%A0%E7%BC%9D%E8%BF%81%E7%A7%BB/Mosaic%20Game%20%E7%9A%84%E5%88%86%E5%B8%83%E5%BC%8F%E5%9C%BA%E6%99%AF.pdf)

[Mosaic Game里的RealGhost管理](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%A4%A7%E4%B8%96%E7%95%8C%E4%B8%8E%E6%97%A0%E7%BC%9D%E8%BF%81%E7%A7%BB/Mosaic%20Game%20%E9%87%8C%E7%9A%84%20RealGhost%20%E7%AE%A1%E7%90%86.pdf)

## 工具

[使用libclang实现自动代码生成](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E5%B7%A5%E5%85%B7/%E4%BD%BF%E7%94%A8libclang%E5%AE%9E%E7%8E%B0%E8%87%AA%E5%8A%A8%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90.pdf)

## 结语

[后记](https://github.com/huangfeidian/game_server_introduction_comments/blob/main/%E7%BB%93%E8%AF%AD/%E5%90%8E%E8%AE%B0.pdf)
