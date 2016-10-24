#Getting started

```java
// Override createBaseViewHolder methods
protected K createBaseViewHolder(View view) {
    return (K) new BaseViewHolder(view);
}
```