**Request Url :**    
search/
***
**Request Method** :     
POST
***
**Request.POST :**    
{"searched":<user_input>}
***
**Example :**   
{"searched":"ba"}    
***
**Request Response :**   
if any of product titles doesn't contain Value of "searched" Key in the Request.POST , the Response is [] (an empty list)
else the Response is a Json Format Data like this :   
[
{"product_id":poduct_id1,"title":title1},
{"product_id":poduct_id2,"title":title2},
{"product_id":poduct_id3,"title":title3},
]    
> Note that in this case at most 10 items will be ruturned in list as JSON Response
***  
**Request Response Example :**
if Request.POST is {"searched":"ba"} and in database we have these products that contain "ba" in their titles :     
"bag" , "ball" , "basket"    
the Response is :    
[    
{"product_id":123,"title":"ball"},    
{"product_id":456,"title":"basket"},    
{"product_id":789,"title":"bag"}    
]



