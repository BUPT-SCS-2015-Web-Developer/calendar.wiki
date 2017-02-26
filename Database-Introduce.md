#calendar库介绍

##matters表

```
ID        int        具体活动编号(主键)
datetime  datetime   具体活动时间
name      varchar    具体活动名称*
type      enum('blue', 'orange', 'red', 'green')  活动类型
detail    mediumtext 活动详细介绍
images    varchar    海报存储地址
locate    varchar    活动举办地点
SID       int        该具体活动属于的系列ID（如果为0说明是单独活动，不和任何系列活动相关联）
QRcode    varchar    二维码存储地址

```

```
备注 
路演类----------------蓝色 
宣讲会，讲座类--------橙色
比赛类----------------红色
其他------------------绿色
```

##notice表

```
NID      int     通知编号(主键)
ID       int     所属活动ID（如果为0说明是系统通知系列活动，比如跨月大型活动等，不和任何具体活动相关联）
Ndetail  varchar 通知内容
```

##organizers表

```
ID      int        具体活动ID
Oname    varchar   组织名称
Otype    enum('main', 'assist') 组织在本活动中主办(main)还是协办(assist)
```

##series表

```
SID      int     系列活动ID(主键)
Sname    varchar 系列活动名称
```

##subscribe表

```
pkey      int         用于主键的自增列
userID    varchar     用户ID(可能是易班的ID?)
ID        int         关注的活动ID
```

