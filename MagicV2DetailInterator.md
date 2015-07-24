# Behaviour

This class is the link between your model (where datas are stored) and the Magic component (where datas are displayed). It's used to retrieve datas required to display the table header view. 


# Implementation

**1) [Required] implement `sendRequest` methods** to request datas (from an API, plist, ...).
* Call `didReceiveError` if an error occures while requesting datas.
* Call `didReceiveResult` when you finished to request datas.

**2) [Optional] implement `loadLocalResults` methods** to retrieve datas (coredata for example).
* Call `didReceiveError` if an error occures while requesting datas.
* Call `didReceiveResult` when you finished to request datas.