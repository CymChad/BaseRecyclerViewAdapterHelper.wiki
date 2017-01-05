#效果
![demo](https://cloud.githubusercontent.com/assets/7698209/21666260/84ee32b4-d32b-11e6-92be-121349a7d066.gif)
#代码
实体类必须实现`MultiItemEntity`，在设置数据的时候，需要给每一个数据设置`itemType`
```java
public class MultipleItem implements MultiItemEntity {
    public static final int TEXT = 1;
    public static final int IMG = 2;
    private int itemType;

    public MultipleItem(int itemType) {
        this.itemType = itemType;
    }

    @Override
    public int getItemType() {
        return itemType;
    }
}
```
在构造里面`addItemType`绑定type和layout的关系
```java
public class MultipleItemQuickAdapter extends BaseMultiItemQuickAdapter<MultipleItem, BaseViewHolder> {

    public MultipleItemQuickAdapter(List data) {
        super(data);
        addItemType(MultipleItem.TEXT, R.layout.text_view);
        addItemType(MultipleItem.IMG, R.layout.image_view);
    }

    @Override
    protected void convert(BaseViewHolder helper, MultipleItem item) {
        switch (helper.getItemViewType()) {
            case MultipleItem.TEXT:
                helper.setImageUrl(R.id.tv, item.getContent());
                break;
            case MultipleItem.IMG:
                helper.setImageUrl(R.id.iv, item.getContent());
                break;
        }
    }

}
```
如有多布局有两行布局的item都是一样的，如图：
![](https://cloud.githubusercontent.com/assets/7698209/21666259/84dd82e8-d32b-11e6-914f-a7a5ac2ebe05.png)
通过以上图片，我们可以看到，第二行还第三行的item都是ImageView，这个时候ImageView是可以被复用的，我们可以使用`GridLayoutManager`
```java
  multipleItemAdapter.setSpanSizeLookup(new BaseQuickAdapter.SpanSizeLookup() {
            @Override
            public int getSpanSize(GridLayoutManager gridLayoutManager, int position) {
                return data.get(position).getSpanSize();
            }
        });
```
通过重写他的SapnSize来重用ImageView。
假设`GridLayoutManager`的`spanCount`是3，那么第一个、第二个、item的`spanSize`就是3，因为要占据一行（和权重差不多的意思）,然后第三个、第四个、第五个、item的`spanSize`就是1。