[English](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/HomePage) | [中文](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/%E9%A6%96%E9%A1%B5)


![Paste_Image.png](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/blob/develop/demo_res/logo.jpg)  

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
eg: VERSION_CODE =v1.9.8

```groovy
dependencies {
        compile 'com.github.CymChad:BaseRecyclerViewAdapterHelper: v1.9.8'
}

```

replace **VERSION_CODE** with real version name such as v1.9.8 released in [Here](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/releases) 
> notice: **Both have to write**, or else can not be loaded successfully.

# What can it do ?

 - [Optimization adapter to reduce code](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Optimization-adapter-to-reduce-code)
 
         compare with original adapter ,we reduce 70% of the code 。
  
 - [Add item click and item chlid click](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Add-OnItemClickLister)
 
    - OnItemClickListener 
    - OnItemChildClickListener
    - OnItemLongClickListener
    - OnItemChildLongClickListener 

 - [Use it add adaptar animation](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Add-adaptar-animation)
 
         Line of code to easily to switch 5 kind of default animation 
       
 - [Use it add header and footer](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Add-footview-and-headview)

         Easy to add headView and footView like ListView
       
 - [Use it load more](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Pull-up-to-loadMore)
  
        Pull up to  load more and you can default different layout ,exception tips 
 - [Add Group](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Add-group)
 
         Simple to add custom group view and child view
 		
 - [Use it custom item view type](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Use-it-custom-item-view-type)
 
         Support the different custom type of View
 - [Use it setEmptyView](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Use-it-setEmptyView)

          Support to setEmptyView  Easier tha ListView
 - [Use it drag and swipe item](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Use-it-drag-and-swipe-item)

          Simple to open dray and swipe
 - [Expandable Item](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki/Expandable-Item)

          More powerful than ExpandableListView,Support level
 
 >[**Welcome**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper) |  [**New issue**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/issues)