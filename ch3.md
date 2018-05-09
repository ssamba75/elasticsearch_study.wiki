데이터 모델링과 분석



모델링

Flat-Structure

- 특징
  - A flat collection of independent documents.
  - ACID : only individual documents, not multiple documents.
    
- 장점
  - 빠른 색인과 검색.
  
- 단점
  - Application-side joins.
  - Denormalizing시 발생하는 duplication.
  - 공간복잡도 증가.
  - 문서내 특정 필드의 정보 변경시 다른 문서와의 consistency 관리에 드는 비용.
    - Example
          PUT /my_index/user/1 
          {
            "name":     "John Smith",
            "email":    "john@smith.com",
            "dob":      "1970/10/24"
          }
          
          PUT /my_index/blogpost/2 
          {
            "title":    "Relationships",
            "body":     "It's complicated..."
          }
          
          PUT /my_index/blogpost/2
          {
            "title":    "Relationships",
            "body":     "It's complicated...",
            "user":     {
              "id":       1,
              "name":     "John Smith" 
            }
          }



Modeling Related Entities

- Example Data
      PUT /my_index/blogpost/1
      {
        "title": "Nest eggs",
        "body":  "Making your money work...",
        "tags":  [ "cash", "shares" ],
        "comments": [ 
          {
            "name":    "John Smith",
            "comment": "Great article",
            "age":     28,
            "stars":   4,
            "date":    "2014-09-01"
          },
          {
            "name":    "Alice White",
            "comment": "More like this please",
            "age":     31,
            "stars":   5,
            "date":    "2014-10-22"
          }
        ]
      }
  
- object
      {
        "title":            [ eggs, nest ],
        "body":             [ making, money, work, your ],
        "tags":             [ cash, shares ],
        "comments.name":    [ alice, john, smith, white ],
        "comments.comment": [ article, great, like, more, please, this ],
        "comments.age":     [ 28, 31 ],
        "comments.stars":   [ 4, 5 ],
        "comments.date":    [ 2014-09-01, 2014-10-22 ]
      }
  - 특징
    - Single document.
    
  - 단점 : Inner field 간 cross match 쿼리 불가능.
    
  - 용도 : 단순 저장.
  
- nested
      { 
        "comments.name":    [ john, smith ],
        "comments.comment": [ article, great ],
        "comments.age":     [ 28 ],
        "comments.stars":   [ 4 ],
        "comments.date":    [ 2014-09-01 ]
      }
      { 
        "comments.name":    [ alice, white ],
        "comments.comment": [ like, more, please, this ],
        "comments.age":     [ 31 ],
        "comments.stars":   [ 5 ],
        "comments.date":    [ 2014-10-22 ]
      }
      { 
        "title":            [ eggs, nest ],
        "body":             [ making, money, work, your ],
        "tags":             [ cash, shares ]
      }
  - 특징
    - Root document + Nested documents.
    - Index time join.
    - 쿼리 결과 root + all nested documents를 리턴함. (이후 버젼에서는 어떻게 변했나????)
    
  - 단점
    - Re-Indexing Cost
      - single nested 변경시 root + all nested documents를 재색인.
    
  - 용도
    - 검색.
    

Modeling Tip

- join을 피해라!
- denormalizing을 적극적으로 해라.
- nested도 느리고 parent-child는 더 느리다!



Mapping 관련 설정

index.mapping.total_fields.limit

- 필드 최대 갯수.
- default : 1000

index.mapping.depth.limit

- 필드 depth.
- default : 20

index.mapping.nested_fields.limit

- 1개의 root document에 붙는 nested documents 최대 갯수.
- default : 50
