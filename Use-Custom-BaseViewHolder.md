#Getting started
old
```java
public class QuickAdapter extends BaseQuickAdapter<Status> 
```
new
```java
public class QuickAdapter extends BaseQuickAdapter<Status, BaseViewHolder> 
```
-----
```java
// Override createBaseViewHolder methods
protected K createBaseViewHolder(View view) {
    return (K) new BaseViewHolder(view);
}
```
