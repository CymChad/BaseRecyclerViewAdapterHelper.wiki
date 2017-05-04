![](https://cloud.githubusercontent.com/assets/7698209/25510674/8dae183e-2bf4-11e7-9cd5-525227bfd7d9.jpg)  

## Getting started

Add it in your root build.gradle at the end of repositories:

```groovy
allprojects {
	repositories {
		...
		maven { url "https://jitpack.io" }
	}
}
```

Add the dependency

```groovy
dependencies {
        compile 'com.github.CymChad:BaseRecyclerViewAdapterHelper:VERSION_CODE'
}

```
The version code of the latest release can be found [here](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/releases).

# Features

 - [Reducing boilerplate adapter code](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Optimization-adapter-to-reduce-code)

          BRVAH requires 70% less code than the original adapter.

 - [Item click and item chlid click listeners](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Add-OnItemClickLister)

    - OnItemClickListener
    - OnItemChildClickListener
    - OnItemLongClickListener
    - OnItemChildLongClickListener

 - [Adaptar animation](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Add-adaptar-animation)

    - Comes with five default animations.
    - Easily configuratable with a single line of code.

 - [Header and footer](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Add-footview-and-headview)

          Bring back ListView's support for HeadView and FootView.

 - [Auto load more](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Pull-up-to-loadMore)

          Supports custom layouts

 - [Item grouping](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Add-group)

          Allows items to be grouped into sections with custom header for each section.

 - [Heterogenous layouts inside recyclerView](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Use-it-custom-item-view-type)

 - [Showing a custom view when adapter is empty](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Use-it-setEmptyView)

          Set with setEmptyView()

 - [Draggable and swipeable item](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Use-it-drag-and-swipe-item)

 - [Expandable item](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Expandable-Item)

    - More powerful than ExpandableListView
    - Supports nesting

 - [Custom BaseViewHolder](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/Use-Custom-BaseViewHolder)

 >[**Welcome**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper) |  [**New issue**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/issues)


