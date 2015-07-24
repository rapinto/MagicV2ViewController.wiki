# Implementation

**1) [Required] implement `sendRequest` methods to request datas (from an API, plist, ...). Use the `self.page` and `self.perPage` to retrieve the needed page datas.
* Call `didReceiveError` if an error occures while requesting datas.
* Call `didReceiveResults:` with the new items to add to the list (sorted) when you finished to request datas.

**2) [Optional] implement `loadLocalResults` methods to retrieve datas (coredata for example). Use the `self.page` and `self.perPage` to retrieve the needed page datas.
* Call `didReceiveError` if an error occures while requesting datas.
* Call `didReceiveResults:` with the new items to add to the list (sorted) when you finished to request datas.


* Override the 
* Call `didReveicedError` if an error occures while requesting datas.

* Call `didReceiveResults:` with a sorted object list when you finished to request datas.


# Customization

* mResults is the MutableArray containing sorted **NSObjects**. These are your results.
* mPage is the current page

* mPerPage is the number of results requested at one time.

* mIsLoading is a **BOOL** indicating if the model is currently requesting

* mRequestCallDeltaTime represent the duration between two calls of `sendRequest`. When you set this value you have to override the `loadLocalResults` and manually set mResults objects :

```objective-c
- (void)loadLocalResults
{
    NSArray* lManuallyRequestedObject;
    
    self.mResults = [NSMutableArray arrayWithArray:lManuallyRequestedObject];
}
```

* If you want to reset the search from the beginning, call the `resetList` method.

# Getting Pull To Refresh and Paging events

* Override `pagingTriggered` to get notified when the paging is triggered. Don't forget to call the super.

* Override `pullToRefreshTriggered` to get notified when the pull to refresh is triggered. Don't forget to call the super.
