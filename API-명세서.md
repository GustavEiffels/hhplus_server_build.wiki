# 1. 유저 대기열 토큰 발급 API
사용자가 대기열  토큰 발급을 요청 합니다.
<br>

### POST
```method
 /queuetoken/{userId}
```
<br>

### HEADERS
| Name          | Value               |
|---------------|---------------------|
| Content-Type  | application/json    |

<br>

### PathVariable
| Field          | Type               |Description|
|---------------|---------------------|------------------------------|
| userId  | Integer    | 사용자 Id |

<br>


### RESPONSE

**STATUS : 200**
```json
{
  "message":"Create QueueToken Success",
  "tokenId": 12,
}
```
---
**STATUS : 400 : NOT FOUND USER**
```json
{
  "message":"This User isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 500 : SERVER ERROR**
```json
{
  "message":"Server Error",
  "dateTime":"2025-01-31:12:00:00"
}
```


---
---
# 2. 예약 가능 날짜 조회 API
콘서트 아이디를 활용하여 예약 가능한 콘서트 스케줄을 조회 합니다.
<br>

### POST
```method
 /concerts/schedules
```
<br>

### HEADERS
| Name          | Value               |
|---------------|---------------------|
| Content-Type  | application/json    |

<br>

### BODY
| Field          | Type               |Description|
|---------------|---------------------|------------------------------|
| userId  | Integer    | 사용자 Id |
| tokenId  | Integer    | 대기열 토큰 Id |
| concertId  | Integer    | 콘서트 Id |

<br>

### REQUEST
```json
{
    "userId":1,
    "tokenId":1,
    "concertId":1
}
```


### RESPONSE

**STATUS : 200**
```json
{
  "message":"Load All Schedule",
  "cnt":2,
  "concert_info":{
    "name":"서커스!",
    "performer":"김광대"
  },
  "schedule_list":[
    { 
      "schedule_id":1, 
      "date":"2025-03-01T18:00:00",
      "reservation_start":"2025-02-01T12:00:00",
      "reservation_end":"2025-02-02T12:00:00",
      "left_ticket":10
    },
    {  
      "schedule_id":2,        
      "date":"2025-03-10T18:00:00",
      "reservation_start":"2025-02-10T12:00:00",
      "reservation_end":"2025-02-12T12:00:00",
      "left_ticket":30
    }    
  ]
}
```
---
**STATUS : 400 : NOT FOUND USER**
```json
{
  "message":"This User isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 400 : NOT FOUND CONCERT**
```json
{
  "message":"This Concert isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 500 : SERVER ERROR**
```json
{
  "message":"Server Error",
  "dateTime":"2025-01-31:12:00:00"
}
```
---
---
# 3. 예약 가능 좌석 조회 API
콘서트 스케줄 아이디를 사용하여, 예약 가능한 좌석 정보를 조회 합니다.
<br>

### POST
```method
 /concerts/schedules/available-seats
```
<br>

### HEADERS
| Name          | Value               |
|---------------|---------------------|
| Content-Type  | application/json    |

<br>

### BODY
| Field          | Type               |Description|
|---------------|---------------------|------------------------------|
| userId  | Integer    | 사용자 Id |
| tokenId  | Integer    | 대기열 토큰 Id |
| scheduleId  | Integer    | 콘서트 스케줄 Id |

<br>

### REQUEST
```json
{
    "userId":1,
    "tokenId":1,
    "scheduleId":1
}
```


### RESPONSE

**STATUS : 200**
```json
{
  "message":"Load All Avaialble Seats",
  "cnt":1,
  "schedule_info":{
      "date":"2025-03-01T18:00:00",
      "reservation_start":"2025-02-01T12:00:00",
      "reservation_end":"2025-02-02T12:00:00",
  },
  "seat_list":[
    {  
      "seat_num":"10",
      "seat_id":1
    }
  ]
}
```
---
**STATUS : 400 : NOT FOUND USER**
```json
{
  "message":"This User isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 400 : NOT FOUND SCHEDULE**
```json
{
  "message":"This Concert Schedule isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 500 : SERVER ERROR**
```json
{
  "message":"Server Error",
  "dateTime":"2025-01-31:12:00:00"
}
```
---
---
# 4. 잔액 조회 API
사용자의 Id 를 사용하여 사용가능한 포인트를 반환 합니다.
<br>

### GET
```method
 /users/{userId}/point
```
<br>

### HEADERS
| Name          | Value               |
|---------------|---------------------|
| Content-Type  | application/json    |

<br>



### PathVariable
| Field          | Type               |Description|
|---------------|---------------------|------------------------------|
| userId  | Integer    | 사용자 Id |

<br>


### RESPONSE

**STATUS : 200**
```json
{
  "point":12000
}
```
---
**STATUS : 400 : NOT FOUND USER**
```json
{
  "message":"This User isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 500 : SERVER ERROR**
```json
{
  "message":"Server Error",
  "dateTime":"2025-01-31:12:00:00"
}
```
---
---
# 5. 잔액 충전 API
사용자의 Id 를 사용하여 잔액을 충전 합니다.
<br>

### POST
```method
 /users/{userId}/charge
```
<br>

### HEADERS
| Name          | Value               |
|---------------|---------------------|
| Content-Type  | application/json    |

<br>



### PathVariable
| Field          | Type               |Description|
|---------------|---------------------|------------------------------|
| userId  | Integer    | 사용자 Id |

### BODY
| Field          | Type               |Description|
|---------------|---------------------|------------------------------|
| point  | Integer    | 충전 할 포인트 |

<br>

### REQUEST
```json
{
    "point":1300
}
```


### RESPONSE

**STATUS : 200**
```json
{
  "message":"충전이 완료 되었습니다.",
  "point":14000
}
```
---
**STATUS : 400 : NOT FOUND USER**
```json
{
  "message":"This User isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 500 : SERVER ERROR**
```json
{
  "message":"Server Error",
  "dateTime":"2025-01-31:12:00:00"
}
```
---
---
# 6. 좌석 예약 API
좌석 아이디를 사용하여 해당 좌석을 예약 합니다
<br>

### POST
```method
 /reservation
```
<br>

### HEADERS
| Name          | Value               |
|---------------|---------------------|
| Content-Type  | application/json    |

<br>




### BODY
| Field          | Type               |Description|
|---------------|---------------------|------------------------------|
| userId  | Integer    | 사용자 Id |
| tokenId  | Integer    | 대기열 토큰 Id |
| seatId  | Integer    | 좌석 Id |

<br>

### REQUEST
```json
{
    "userId":1,
    "tokenId":1,
    "seatId":1
}
```

### RESPONSE

**STATUS : 200**
```json
{
  "message":"The Seat is occupied.",
  "reserved_info":{
    "reservation_id":1,
    "seat_number":14,
    "status":"occupied",
    "price":14000,
    "concert_name":"서커스!",
    "cocnert_performer":"김광대",    
    "expiredAt":"2025-01-03T10:00:00"
  }
}
```
---
**STATUS : 400 : NOT FOUND USER**
```json
{
  "message":"This User isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 400 : NOT FOUND SEAT**
```json
{
  "message":"This Seat isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 404 : NOT VALID TOKEN**
```json
{
  "message":"This Token isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 500 : SERVER ERROR**
```json
{
  "message":"Server Error",
  "dateTime":"2025-01-31:12:00:00"
}
```
---
---
# 7. 결제 API
예약 Id 리스트를 사용하여, 결제를 진행합니다.

<br>

### POST
```method
 /reservations/purchase
```
<br>

### HEADERS
| Name          | Value               |
|---------------|---------------------|
| Content-Type  | application/json    |

<br>




### BODY
| Field             | Type          | Description                  |
|--------------------|---------------|------------------------------|
| userId            | Integer       | 사용자 ID                     |
| tokenId           | Integer       | 대기열 토큰 ID                 |
| reservation_list  | Array<Integer>| 예약 ID 리스트                 |


<br>

### REQUEST
```json
{
    "userId":1,
    "tokenId":1,
    "reservation_list":[2,3,4,5]
}
```

### RESPONSE

**STATUS : 200**
```json
{
  "message":"Purchase Sucess!",
  "quantity":2,
  "reservation_list":[
    {
      "reservation_id":2,
      "seat_num":14,
      "concert_name":"서커스!",
      "concert_performer":"황광대",
      "concert_time":"2025-03-01T18:00:00",
      "price":12000
    },
    {
      "reservation_id":3,
      "seat_num":18,
      "concert_name":"서커스!",
      "concert_performer":"황광대",
      "concert_time":"2025-03-01T18:00:00",
      "price":12000
    }    
  ]
}
```
---
**STATUS : 404 : NOT FOUND USER**
```json
{
  "message":"This User isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 404 : NOT FOUND RESERVATION**
```json
{
  "message":"This Reservation isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 404 : NOT VALID TOKEN**
```json
{
  "message":"This Token isn't valid",
  "dateTime":"2025-01-31:12:00:00"
}
```
**STATUS : 500 : SERVER ERROR**
```json
{
  "message":"Server Error",
  "dateTime":"2025-01-31:12:00:00"
}
```
---
---