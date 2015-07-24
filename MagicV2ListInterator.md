# Implementation

**1) [Required] implement `sendRequest` methods** to request datas (from an API, plist, ...). Use the `self.page` and `self.perPage` to retrieve the needed page datas.
* Call `didReceiveError` if an error occures while requesting datas.
* Call `didReceiveResults:` with the new items to add to the list (sorted) when you finished to request datas.

**2) [Optional] implement `loadLocalResults` methods** to retrieve datas (coredata for example). Use the `self.page` and `self.perPage` to retrieve the needed page datas.
* Call `didReceiveError` if an error occures while requesting datas.
* Call `didReceiveResults:` with the new items to add to the list (sorted) when you finished to request datas.


**3) results** is the MutableArray containing sorted **NSObjects**. Those are your results.

**4) page** is the current page.

**5) perPage** is the number of results requested at one time.

**6) loadingType** is an enum indicating if the interactor current requesting status : not loading, init (first request), pull to refresh, paging. 

**7) requestCallDeltaTime** represent the duration between two calls of `sendRequest`. When you set this value you have to override the `loadLocalResults` and set a `requestKey`.

**8) requestKey** is an NSString that identify the request. It's used to store the last request call time for cached datas check. It need to be different for each page (2 differents member profile request MUST have 2 differents `requestKey` so you need to use the member id or username).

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
