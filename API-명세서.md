|Page|URL|
|:--:|:--:|
|메인 페이지|`/api/` GET|
|랭킹 페이지|`/api/ranking/{user_id}` GET|
|결과 페이지 공유|`/api/result` GET|
|테스트 유저정보 입력 페이지|`/api/test/userinfo` POST|
|테스트 문제 요청|`/api/test/test` GET|
|테스트 결과 분석|`/api/analysis` POST|


<br>

**GET, /api/test/test**

`Response Data Format`
```js
[
    {
        "question":"다음 중 재활용 가능한 것은?",
        "answers":[
            "깨진 유리",
            "일반 유리 (답)",
            "아이스 팩",
            "라면스프 봉지"
        ],
        "ratio": 96.8 // 정답률
    },
    ...
]
```


**POST, /api/analysis**

`Request Data Format`
```js
{ user_name: String, // 유저 이름
  answers: ArrayList, // 유저가 찍은 정답
  start_time: Integer, // 퀴즈 풀이 시작 시각
  end_time: Integer, // 퀴즈 풀이 종료 시각
  delivery_count: Integer // 일주일 배달 주문 횟수
}
```

`Response Data Format`
```js
{ user_id: Integer }
```


**GET, /api/result/{user_id}**

`Response Data Format`
```js
{ user_name: String, // 유저 이름
  score: Integer, // 퀴즈 점수
  tier_value: Integer, // 쓰레기 등급
  tier: String, // 쓰레기 등급(1~5) 이미지 URL
  content_text: String, // 환경 오염에 대한 간단한 문구
  content_image: String, // 환경 오염 이미지 URL
  content_url: String, // 환경 오염 기사 URL
  recycle_tip: String, // 분리수거 방법 이미지 URL
  ranking: Integer, // 유저 랭킹
  participants: Integer, // 참여 유저 수
  ox_list: ArrayList, // 정오표
  all_content: ArrayList, // 전체 경각심 컨텐츠
  all_recycle_tip: ArrayList // 전체 분리수거 방법 이미지 URL
}

// ox_list
[ "O", "X" ,"O", "O", ... ]

// all_content
[ {content_text: String, content_image: String, content_url: String}, {content_text: String, content_image: String, content_url: String}, ... ]


// all_recycle_tip
[ String, String, String, ... ] // 분리수거 방법 이미지 URL 배열
```

**GET, /api/ranking/{user_id}**

`Response Data Format`
```js
{
  'user':
    {'name' : String,
     'tier' : Integer,
     'quiz_score' : Integer,
     'delivery_count' : Integer,
     'total_score' : Integer,
     'final_score' : Integer // 랭킹산출을 위해 정렬 용도로 사용되는 점수 (유저한테 안보여지는 점수)
    }, 
 'ranks': 
   [
     {'name' : String,
      'tier' : Integer,
      'quiz_score' : Integer,
      'delivery_count' : Integer,
      'total_score' : Integer,
      'final_score' : Integer // 랭킹산출을 위해 정렬 용도로 사용되는 점수 (유저한테 안보여지는 점수)
     },
      ...
   ]
}
```

**GET, /api/ranking**

`Response Data Format`
```js
{
'ranks': 
   [
     {'name' : String,
      'tier' : Integer,
      'quiz_score' : Integer,
      'delivery_count' : Integer,
      'total_score' : Integer,
      'final_score' : Integer // 랭킹산출을 위해 정렬 용도로 사용되는 점수 (유저한테 안보여지는 점수)
     },
      ...
   ]
}
```