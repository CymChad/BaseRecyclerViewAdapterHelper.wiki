
# Show
![load_more](https://cloud.githubusercontent.com/assets/7698209/21666257/84c50ae2-d32b-11e6-8a7f-59b7e00e78e6.gif)

# Getting started
**note: when loading the first page data must use ` setNewData `, otherwise will not invoke ` onLoadMoreRequested ` **
```java
// To slide to the last item callback onLoadMoreRequested method.
mQuickAdapter.setOnLoadMoreListener(RequestLoadMoreListener);
```

``` java
mQuickAdapter.setOnLoadMoreListener(new BaseQuickAdapter.RequestLoadMoreListener() {
            @Override public void onLoadMoreRequested() {
                mRecyclerView.postDelayed(new Runnable() {
                    @Override
                    public void run() {
                        if (mCurrentCounter >= TOTAL_COUNTER) {
                            //Data are all loaded.
                            mQuickAdapter.loadMoreEnd();
                        } else {
                            if (isErr) {
                                //Successfully get more data
                                mQuickAdapter.addData(DataServer.getSampleData(PAGE_SIZE));
                                mCurrentCounter = mQuickAdapter.getData().size();
                                mQuickAdapter.loadMoreComplete();
                            } else {
                                //Get more data failed
                                isErr = true;
                                Toast.makeText(PullToRefreshUseActivity.this, R.string.network_err, Toast.LENGTH_LONG).show();
                                mQuickAdapter.loadMoreFail();

                            }
                        }
                    }

                }, delayMillis);
            }
        });
```
**Note: data is added in the `onLoadMoreRequested` to `mRecyclerView.post` the `Runnable`, can appear otherwise: always call this method while RecyclerView is computing a layout or scrolling.**

After loading is completed
```java
mQuickAdapter.loadMoreComplete();
```
Load failed
```java
mQuickAdapter.loadMoreFail();
```
No more data
```java 
mQuickAdapter.loadMoreEnd();
```
open or close the load to add more functionality
```java
setEnableLoadMore(boolean);
```
Pre loading
```java
// when the list slide to the bottom of the first Item N (the default is 1), the automatic callback onLoadMoreRequested method.
setAutoLoadMoreSize (int);
```
##Set custom load more

``` java
mQuickAdapter.setLoadMoreView(new CustomLoadMoreView());
```
```java
public final class CustomLoadMoreView extends LoadMoreView {

    @Override public int getLayoutId() {
        return R.layout.view_load_more;
    }

    /**
     * If you return to true, the data will be loaded more after all the data is loaded.
     * If you return to false, the data will be displayed after all the getLoadEndViewId () layout
     */
    @Override public boolean isLoadEndGone() {
        return true;
    }

    @Override protected int getLoadingViewId() {
        return R.id.load_more_loading_view;
    }

    @Override protected int getLoadFailViewId() {
        return R.id.load_more_load_fail_view;
    }

    /**
     * IsLoadEndGone () for true, you can return 0
     * IsLoadEndGone () for false, can not return 0
     */
    @Override protected int getLoadEndViewId() {
        return 0;
    }
}
```
```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="@dimen/dp_40">

    <LinearLayout
        android:id="@+id/load_more_loading_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:gravity="center"
        android:orientation="horizontal">

        <ProgressBar
            android:id="@+id/loading_progress"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            style="?android:attr/progressBarStyleSmall"
            android:layout_marginRight="@dimen/dp_4"
            android:indeterminateDrawable="@drawable/sample_footer_loading_progress"/>

        <TextView
            android:id="@+id/loading_text"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginLeft="@dimen/dp_4"
            android:text="@string/loading"
            android:textColor="#0dddb8"
            android:textSize="@dimen/sp_14"/>
    </LinearLayout>

    <FrameLayout
        android:id="@+id/load_more_load_fail_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:visibility="gone">


        <TextView
            android:id="@+id/tv_prompt"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:textColor="#0dddb8"
            android:text="@string/load_failed"/>

    </FrameLayout>

</FrameLayout>
```
 >[**Welcome**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper) |  [**New issue**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/issues)


