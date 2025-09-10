# **本文档仅针对 4.x 版本**

***
# 前言
4.x 完善了多项升级，遵照**Kotlin First**，彻底的重构解决了多项问题，带来了更稳定的功能：
- “向下加载更多”的代码更加简洁，解决了加载卡顿问题
- “向上加载”获得了与“向下加载更多”同样的代码等级，“向上加载”现在更加完整
- `BaseQuickAdapter`支持了`ConcatAdapter`，不会因为`ItemType`被重写而导致的错误
- 更加解耦的代码设计，通过`ConcatAdapter`来组合不同类型，例如：“加载更多”、头部、尾部
- 完整的`Differ`支持
- 规范的API命名

# Demo
[Google云盘](https://drive.google.com/file/d/1m_kcKExlK0_wDbGeT8BLGR5rhvI8Kx6o/view?usp=drive_link)

[国内云盘](https://wwxd.lanzoue.com/iX7EC1e1sqlc)

***
# 开始
*从v4开始，本库将会上传至maven中央仓库，不需要再添加三方仓库配置了。*

一句话引入本库
```
implementation("io.github.cymchad:BaseRecyclerViewAdapterHelper4:4.2.1")
```

# Adapter 类型（暂无 BaseNoteAdapter）
### 基础类型 Adapter（包含点击事件、数据操作、动画、空视图）
[BaseQuickAdapter](BaseQuickAdapter)

### 多类型布局 Adapter
[BaseMultiItemAdapter](BaseMultiItemAdapter)

### ~~Differ Adapter~~（已过期，功能已集成在最基本的类 [BaseQuickAdapter](BaseQuickAdapter) 中）
~~[BaseDifferAdapter](BaseDifferAdapter)~~

### 树形节点展开的 Adapter
[BaseNodeAdapter](BaseNodeAdapter)

### 只有单个 item 情况下的 Adapter
[BaseSingleItemAdapter](BaseSingleItemAdapter)

### 多类型 Adapter 组合（包含“加载更多”、“头部”、“尾部”）
[QuickAdapterHelper](QuickAdapterHelper)

内部通过`ConcatAdapter`组合各类型`Adapter`，其中包括实现“加载更多”功能

## 加载更多
### 加载状态的父类
LoadStateAdapter
"加载更多"、"向上加载"都继承于此

### [首部加载更多](首部加载更多（向上加载更多）)
LeadingLoadStateAdapter
可继承此类，实现自定义样式
##### 默认样式的实现
DefaultLeadingLoadStateAdapter

### [尾部加载更多](尾部加载更多（向下加载更多）)
TrailingLoadStateAdapter
可继承此类，实现自定义样式
##### 默认样式的实现
DefaultTrailingLoadStateAdapter

****
# ViewHolder 类型
### QuickViewHolder
快速使用的 ViewHolder 类

### DataBindingHolder
ViewDataBinding 的便捷类

***
# [拖拽功能](拖拽功能（DragAndSwipeDataCallback）)
