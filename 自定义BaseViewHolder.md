#使用代码
之前的写法
```java
public class QuickAdapter extends BaseQuickAdapter<Status> 
```
现在的写法
```java
public class QuickAdapter extends BaseQuickAdapter<Status, BaseViewHolder> 
```
-----
```java
// 当使用自定义的BaseViewHolder时，需要重写此函数以创建ViewHolder
protected K createBaseViewHolder(View view) {
    return (K) new BaseViewHolder(view);
}
```