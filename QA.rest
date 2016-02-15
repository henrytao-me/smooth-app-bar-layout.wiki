### How to use another PullDownToRefresh layout?

In case you want to use another PullDownToRefresh layout, consider to use below code. Remember that AppBarLayout only supports RecyclerView and NestedScrollView. The return target view has to be either those supported views. 

```java
smoothAppBarLayout.setScrollTargetCallback(new ScrollTargetCallback() {
  @Override
  public View callback(View target) {
    if (target instanceof SwipeRefreshLayout && ((SwipeRefreshLayout) target).getChildCount() > 0) {
      return ((SwipeRefreshLayout) target).getChildAt(0);
    }
    return target;
  }
});
```
