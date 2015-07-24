**MagicV2ViewController** is a subclass of **UITableViewController**. It's the main class.


# Into your subclass of **MagicV2ViewController**

* override the `initDetailModel` methods and set the detailModel :

```objective-c
- (void)initDetailModel
{
    MyDetailInteractor* lModel = [[MyDetailInteractor alloc] init];
    self.detailModel = lModel;
}
```
Setting the `detailModel` will make the MagicV2 to first ask the `detailModel` to retrieve his data. When it's done, the `listModel` will be asked to retrieve datas too.
Implement the **MagicV2DetailInteractorDelegate** method `magicDetailInteractorDidReceivedResults:
forLoadingType:` to get informed when the retrieve ended.


* override the `initListModel` methods and init and set the Magic Model :

```objective-c
- (void)initDetailModel
{
    MyDetailInteractor* lModel = [[MyDetailInteractor alloc] init];
    self.detailModel = lModel;
}
```
Setting the `detailModel` will make the MagicV2 to first ask the `detailModel` to retrieve his data. When it's done, the `listModel` will be asked to retrieve datas too.
Implement the **MagicV2DetailInteractorDelegate** method `magicDetailInteractorDidReceivedResults:
forLoadingType:` to get informed when the retrieve ended.











* override the `tableView:cellForRowAtIndexPath:` methods to create your own cell.


* override the `tableView:heightForRowAtIndexPath:` 
methods to set your cells height.

* in your view controller .xib, add a **UITableView**, override its class to **MagicTableView**. Link the reference outlet to your view controller `mTableView` variable. Link your view controller as the **UITableViewDelegate** and the **UITableViewDataSource**.

# Customization


* override the `initMagicPullToRefreshView` methods to set your own pull to refresh view or change the default `MagicPullToRefreshView` frame.

* override the `initDefaultPagingTableFooterView` methods to set your own paging table footer view.

* override the `initDefaultLoadingView` methods to set your own loading view displayed when no data are available.

* override the `MagicTableViewEmptyStateView:` methods and return your custom empty view. Called when a the model finish loading with no results received.


# Behaviour


* When the ```viewWillAppear:``` method is called, it init the **MagicModel** and the **MagicPullToRefreshView**.


* By default the **MagicViewController** handle the `tableView:numberOfRowsInSection:` method by returning the number of objects contained into the **MagicModel** results.

* If you override the `scrollViewDidScroll:` or the `scrollViewDidEndDragging:`, don't forget to call the **MagicViewController** methods. 