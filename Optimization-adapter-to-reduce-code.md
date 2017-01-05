
### Item View
![Item View](https://cloud.githubusercontent.com/assets/7698209/21666256/84c3e0ae-d32b-11e6-820d-26e41464f473.png)
## Getting started
```java
public class QuickAdapter extends BaseQuickAdapter<Status, BaseViewHolder> {
    public QuickAdapter() {
        super(R.layout.tweet, DataServer.getSampleData());
    }

    @Override
    protected void convert(BaseViewHolder viewHolder, Status item) {
        viewHolder.setText(R.id.tweetName, item.getUserName())
                .setText(R.id.tweetText, item.getText())
                .setText(R.id.tweetDate, item.getCreatedAt())
                .setVisible(R.id.tweetRT, item.isRetweet())
                .linkify(R.id.tweetText);
                 Glide.with(mContext).load(item.getUserAvatar()).crossFade().into((ImageView) viewHolder.getView(R.id.iv));
    }
}
```
## Steps for usage

 1. extend BaseQucikAdapter

```
public class YourAdapter extends BaseQuickAdapter<T, BaseViewHolder> {
    public YourAdapter(int layoutResId, List data) {
        super(layoutResId, data);
    }

    

    @Override
    protected void convert(BaseViewHolder helper, T item) {
       
    }
}
```
  2. override *convert*

```java
 	@Override
    protected void convert(BaseViewHolder helper, HomeItem item) {
        helper.setText(R.id.info_text, item.getTitle());
        CardView cardView = helper.getView(R.id.card_view);
        cardView.setCardBackgroundColor(Color.parseColor(item.getColorStr()));
    }
```
  3. how to get postion
```
int position=viewhodler.getLayoutPosition();
```
 >[**Welcome**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper) |  [**New issue**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/issues)