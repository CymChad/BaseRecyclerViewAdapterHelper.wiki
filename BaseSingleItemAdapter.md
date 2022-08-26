# BaseSingleItemAdapter
> 继承自`BaseQuickAdapter`

只有单个 `item` 情况下的 `Adapter`。此类用作特别用途，例如：头部`HeaderAdapter`、尾部`FooterAdapter`等情况。

## 基本使用
```kotlin
class HeaderAdapter: BaseSingleItemAdapter<Any, HeaderAdapter.VH>() {

    class VH(view: View): RecyclerView.ViewHolder(view)

    override fun onCreateViewHolder(context: Context, parent: ViewGroup, viewType: Int): VH {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.head_view, parent, false)
        return VH(view)
    }

    override fun onBindViewHolder(holder: VH, item: Any?) {
        // 可以在此绑定数据
    }
}
```

## 数据操作
由于只有单`item`，所有没有`add`、`remove`等操作。
```kotlin
// 设置数据
adapter.item = data

// payload 方式刷新数据
adapter.setItem(data, payload)

```