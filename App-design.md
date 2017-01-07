# API 種類
### add
word<br>
meaning<br>
#### 返す値
{err: 0-1}

### sign in
user_id<br>
password<br>
#### 返す値
{err: 0-1}

### sign up
user_id<br>
password<br>
#### 返す値
{err: 0-1}

### delete
word<br>
#### 返す値
{err: 0-1}

### edit
word<br>
meaning<br>
#### 返す値
{err: 0-1}

### search
word<br>
meaning<br>
offset<br>
limit<br>
#### 返す値
{err: 0-1,response:[id,word,meaning,[id,word,meaning]]}

### userSlang
offset<br>
limit<br>
username<br>