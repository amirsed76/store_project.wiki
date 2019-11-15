**Request Url :**    
{username}/purchased-list/
***
**Request Method** :     
GET
***
**Example :**   
testuser/purchase-list/  
***
**Request Response :**   
the Response is a Json Format Data like this :   
[    
{"purchase_id":purchase_id1,"purchase_status":status1,"product_id":poduct_id1,"product_title":title1,"mail_tracking_code":mail_tracking_code1},    
{"purchase_id":purchase_id2,"purchase_status":status2,"product_id":poduct_id2,"product_title":title2,"mail_tracking_code":mail_tracking_code2},    
{"purchase_id":purchase_id3,"purchase_status":status3,"product_id":poduct_id3,"product_title":title3,"mail_tracking_code":mail_tracking_code3},    
]    
> Note that each purchase status can be : "A"  or "B" or "C"    

***  
**Request Response Example :**   
the Response is :    
[    
{"purchase_id":123,"purchase_status":"A","product_id":65456,"product_title":"salt","mail_tracking_code":null},    
{"purchase_id":456,"purchase_status":"B","product_id":65151,"product_title":"cigarette","mail_tracking_code":null},     
{"purchase_id":1344 , "purchase_status":"C","product_id":654161,"product_title":"paper","mail_tracking_code":65456},       
{"purchase_id":789,"purchase_status":"A","product_id":515154,"product_title":"book",,"mail_tracking_code":null},    
...   ,    
{"purchase_id":1384 , "purchase_status":"C","product_id":655161,"product_title":"soap","mail_tracking_code":6651}
]    




