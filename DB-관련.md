### sqlalchemy [DB관련 library] 설치 
    pip install sqlalchemy


### db 생성

main.py의 아래부분을 수행시켜서 만들어짐.
models.Base.metadata.create_all(bind=engine)

"uvicorn main:app --reload" 수행되면, dababase.py를 읽어서 만들어짐.
  main.app --> 


### sqlite3 db접속
sqlite3 todos.db

### 스크마 확인
.schema


### Data Insert
* insert into todos ( title, description, priority, complete ) values ( 'Go to the store', 'Pick up eggs', 5, False);
* insert into todos ( title, description, priority, complete ) values ( 'Cut the lawn', 'Grass is getting long', 4, False);


### 정보확인
select * from todos;

### 보기 좋은 모드에서 select 문 조회
* .mode column
* .mode markdown
* .mode box
* .mode table
