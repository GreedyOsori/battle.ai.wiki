Web page & Back end 사이의 프로토콜 정의
===================================
v1.0.0  
JSON 사용  

##Web page -> Back end  
* [ Request User List ]  
`{"msg": "request_user_list"}`

* [ Request Match ]  
`{"msg": "request_match", "id1": "hyunseokoh", "id2": "seungminshin"}`

##Back end -> Web Page
* [ Response User List ]  
`{"msg": "alluser", "num": 2, "users": {"0": "junsulim", "1": "jaeeunkim"}}`

* [ Notice User Added ]  
`{"msg": "notice_user_added", "id": "eunjichung"}`

* [ Notice User Removed ]  
`{"msg": "notice_user_removed", "id": "jaeeunkim"}`

* [ Response Match ]  
`{"msg": "response_match", "error": 0, "id": "hyunseokoh", "id2": "seungminshin"}`  
`{"msg": "response_match", "error": 1}`  
error code - 0: 성공, 1: 실패


##흐름도
```
Web page                     Back end                     AI Client
   |                             |                             |
   |                             |                             |
   | ---- Request User List ---> |                             |
   | <--- Response User List --- |                             |
   |                             |                             |
   |                             |                             |
   |                             | <-------- Connect --------- |
   | <--- Notice User Added ---- |                             |
   |                             |                             |
   |                             |                             |
   |                             | <------- Disconnect ------- |
   | <-- Notice User Removed --- |                             |
   |                             |                             |
   |                             |                             |
   | ------ Request Match -----> |                             |
   |                             | --- Request Game Start ---> |
   |                             | <-- Response Game Start --- |
   | <----- Response Match ----- |                             |
   |                             |                             |
   |                             |                             |
```