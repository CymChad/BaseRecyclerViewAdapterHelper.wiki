# Show
![section_headers](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/blob/master/demo_res/section_headers.gif)

# Getting started

 1. Entity must inherit ***SectionEntity***




``` java
public class MySection extends SectionEntity<Video> {
    private boolean isMore;
    public MySection(boolean isHeader, String header) {
        super(isHeader, header);
    }

    public MySection(Video t) {
        super(t);
    }
}
```


2. adapter construct requires two different layout id, first is the item layout, the second is the head ,the item data loading on ***convert***, the head data will be load ***convertHead*** method


``` java
public class SectionAdapter extends BaseSectionQuickAdapter<MySection, BaseViewHolder> {
     public SectionAdapter(int layoutResId, int sectionHeadResId, List data) {
        super(layoutResId, sectionHeadResId, data);
    }
    @Override
    protected void convert(BaseViewHolder helper, MySection item) {
        helper.setImageUrl(R.id.iv, (String) item.t);
    }
    @Override
    protected void convertHead(BaseViewHolder helper,final MySection item) {
        helper.setText(R.id.header, item.header);

        helper.setOnClickListener(R.id.more, new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Toast.makeText(context,item.header+"more..",Toast.LENGTH_LONG).show();
            }
        });
    }

```

 >[**Welcome**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper) |  [**New issue**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/issues)





