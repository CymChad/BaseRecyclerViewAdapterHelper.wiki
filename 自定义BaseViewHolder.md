#使用代码
之前的写法
```java
public class QuickAdapter extends BaseQuickAdapter<Status> 
```
现在的写法
```java
public class QuickAdapter extends BaseQuickAdapter<Status, BaseViewHolder> 
```