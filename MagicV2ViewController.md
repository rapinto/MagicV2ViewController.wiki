**MagicV2ViewController** is a subclass of **UITableViewController**. It's the main class.


#  Into your subclass of **MagicV2ViewController**

## * override the `initDetailModel` methods and set the detailModel :

```objective-c
- (void)initDetailModel
{
    self.detailModel = [[MyDetailInteractor alloc] init];
}
```
Setting the `detailModel` will make the MagicV2 to first ask the `detailModel` to retrieve his data. When it's done, the `listModel` will be asked to retrieve datas too.
Implement the **MagicV2DetailInteractorDelegate** method `magicDetailInteractorDidReceivedResults:
forLoadingType:` to get informed when the retrieve ended.



## * override the `initListModel` methods and set the listModel :

```objective-c
- (void)initListModel
{
    self.listModel = [[DealV3ListInteractor alloc] initWithDealId:_dealId];
}

```
Setting the `listModel` is mandatory. It will be used to poppulate the **UItableView**. The `listModel` handle paginating.  
Implement the **MagicV2ListInteractorDelegate** method `magicListInteractorDidReceivedResults:
forLoadingType:` to get informed when the retrieve ended.



## * override the `magicTableHeaderView` methods and return the **UITableView** `tableHeaderView` :

```objective-c
- (UIView<MagicV2TableHeaderViewDelegate>*)magicTableHeaderView
{
    return mYHeaderView;
}

```

This view will be added to the `tableHeaderView`. It will receive a callback `updateMagicHeaderViewForMagicController:` when the `detailModel` finish retrieving datas.




## * override the `tableViewCellForTableView:forIndexPath:` methods and return cells according to the `listModel.results` objects :

```objective-c
- (UITableViewCell*)tableViewCellForTableView:(UITableView*)tableView forIndexPath:(NSIndexPath*)indexPath
{
    if ([self.listModel.results count] > indexPath.row)
    {
        id lObject = [self.listModel.results objectAtIndex:indexPath.row];
        
        if ([lObject isKindOfClass:[MyObject class]])
        {
            return [TableViewCellGenerator tableViewCellForTableView:tableView object:MyObject];
        }
    }
    
    UITableViewCell* lCell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:@"bugCell"];
    lCell.textLabel.text = @"test cell";
    return lCell;
}

```


## * override the `tableViewCellHeightForTableView:forIndexPath:` methods and return cells height according to the `listModel.results` objects :

```objective-c
- (UITableViewCell*)tableViewCellHeightForTableView:(UITableView*)tableView forIndexPath:(NSIndexPath*)indexPath
{
   if ([self.listModel.results count] > indexPath.row)
    {
        id lObject = [self.listModel.results objectAtIndex:indexPath.row];
        
        if ([lObject isKindOfClass:[MyObject class]])
        {          
            return kMyObjectCellHeight;
        }
    }
    return 0.0f;
}

```



## * implement the `magicListInteractorDidReceivedResults:forLoadingType:` methods to update your view when the list data retrieving finish :

```objective-c
- (void)magicListInteractorDidReceivedResults:(MagicV2ListInteractor*)listInteractor forLoadingType:(MagicV2TableViewLoadingType)loadingType
{
    [self.tableView reloadData];
    
    [self.refreshControl endRefreshing];
}

```

/!\ Don't forget to hide the `UIRefreshControl`.





# Customization


* override the `initMagicPullToRefreshView` methods to set your own pull to refresh view or change the default `MagicPullToRefreshView` frame.

* override the `initDefaultPagingTableFooterView` methods to set your own paging table footer view.

* override the `initDefaultLoadingView` methods to set your own loading view displayed when no data are available.

* override the `MagicTableViewEmptyStateView:` methods and return your custom empty view. Called when a the model finish loading with no results received.


# Behaviour


* When the ```viewWillAppear:``` method is called, it init the **MagicModel** and the **MagicPullToRefreshView**.


* By default the **MagicViewController** handle the `tableView:numberOfRowsInSection:` method by returning the number of objects contained into the **MagicModel** results.

* If you override the `scrollViewDidScroll:` or the `scrollViewDidEndDragging:`, don't forget to call the **MagicViewController** methods. 