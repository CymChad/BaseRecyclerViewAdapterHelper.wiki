#Item条目视图
![demo](https://cloud.githubusercontent.com/assets/7698209/21666256/84c3e0ae-d32b-11e6-820d-26e41464f473.png)
#使用代码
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
                 Glide.with(mContext).load(item.getUserAvatar()).crossFade().into((ImageView) helper.getView(R.id.iv));
    }
}
```
#使用步骤
1. 继承`BaseQuickAdapter`基类

         泛型为List的数据类型

2. 重写`convert`方法

         通过viewHolder点出各种常用方法，如果有自定义控件或者viewHolder没有提供的方法，就可以通过getView方法来实现获取控件，然后进行的操作。
3. 如果需要获取当前position

         可以通过viewHolder.getLayoutPosition()来获取