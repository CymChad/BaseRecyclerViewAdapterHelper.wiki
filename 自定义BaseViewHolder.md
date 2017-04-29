#使用代码
之前的写法
```java
public class QuickAdapter extends BaseQuickAdapter<Status> 
```
现在的写法
```java
public class QuickAdapter extends BaseQuickAdapter<Status, BaseViewHolder> 
```
**注意：需要单独建一个外部类继承BaseViewHolder，否则部分机型会出现ClassCastException**