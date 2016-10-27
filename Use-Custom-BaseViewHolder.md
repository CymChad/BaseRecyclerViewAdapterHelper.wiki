#Getting started
Before the code
```java
public class QuickAdapter extends BaseQuickAdapter<Status> 
```
Now the code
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
