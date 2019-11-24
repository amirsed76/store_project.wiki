**Request Url :**    
search-results/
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
the Response is a Json Format Data like this :   
`[    `
`{"product_id":poduct_id1,"title":title1},    `
`{"product_id":poduct_id2,"title":title2},    `
`{"product_id":poduct_id3,"title":title3},    `
`] `   
> Note that in this case exactly 25 items will be ruturned in list as JSON Response
***  
**Request Response Example :**
if Request.POST is {"searched":"ba"} :   
the Response is :    
`[    `
`{"product_id":123,"title":"ball"},    `
`{"product_id":456,"title":"basket"},     `
`{"product_id":1344 , "title":"biscuit"},       `
`{"product_id":789,"title":"bag"},    `
`...   ,    `
`{"product_id":1384 , "title":"board"}`
`] `   
> Note that this list exactly contains 25 items



