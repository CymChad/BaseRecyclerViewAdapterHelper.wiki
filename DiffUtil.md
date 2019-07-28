# DiffUtil
First extend `BaseQuickDiffCallback<T>` and implement:
```java
public class DiffDemoCallback extends BaseQuickDiffCallback<DiffUtilDemoEntity> {

    public DiffDemoCallback(@Nullable List<DiffUtilDemoEntity> newList) {
        super(newList);
    }

    /**
     * Determine if it is the same item
     *
     * @param oldItem New data
     * @param newItem old Data
     * @return
     */
    @Override
    protected boolean areItemsTheSame(DiffUtilDemoEntity oldItem, DiffUtilDemoEntity newItem) {

    }

    /**
     * When it is the same item, judge whether the content has changed.
     *
     * @param oldItem New data
     * @param newItem old Data
     * @return
     */
    @Override
    protected boolean areContentsTheSame(DiffUtilDemoEntity oldItem, DiffUtilDemoEntity newItem) {

    }

    /**
     * Optional implementation
     * Implement this method if you need to precisely modify the content of a view.
     * If this method is not implemented, or if null is returned, the entire item will be refreshed.
     *
     * @param oldItem Old data
     * @param newItem New data
     * @return Payload info. if return null, the entire item will be refreshed.
     */
    @Override
    protected Object getChangePayload(DiffUtilDemoEntity oldItem, DiffUtilDemoEntity newItem) {

    }
}
```

The `convertPayloads()` method is implemented in `BaseQuickAdapter` for view updates:
```java
    /**
     *
     * This method will only be executed when there is payload info
     *
     * @param helper   A fully initialized helper.
     * @param item     The item that needs to be displayed.
     * @param payloads payload info.
     */
    @Override
    protected void convertPayloads(BaseViewHolder helper, DiffUtilDemoEntity item, @NonNull List<Object> payloads) {
        for (Object p : payloads) {

        }
    }
```

When updating the entire data set, use the following method:
```java
DiffDemoCallback callback = new DiffDemoCallback(getNewList());
mAdapter.setNewDiffData(callback);
```

When updating a single item, use the following method:
```java
mAdapter.notifyItemChanged(0, "payload info");
```
## Async Diff & Original DiffUtil.Callback
Users can directly use `DiffUtil.Callback` to perform diff calculations themselves and set the results to the adapter.
So the adapter does not care about the diff calculation process, the user can do it synchronously or asynchronously.
Use this method:
```java
setNewDiffData(DiffUtil.DiffResult, List)
```
Example：
```java
new Thread(new Runnable() {
    @Override
    public void run() {
        final List<DiffUtilDemoEntity> newData = getNewList();
        MyDiffCallback callback = new MyDiffCallback(newData, mAdapter.getData());
        final DiffUtil.DiffResult diffResult = DiffUtil.calculateDiff(callback, false);
        runOnUiThread(new Runnable() {
            @Override
            public void run() {
                mAdapter.setNewDiffData(diffResult, newData);
            }
        });
    }
}).start();
```
>Warning: You should do multi-thread management yourself to prevent memory leaks
