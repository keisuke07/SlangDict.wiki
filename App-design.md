# API 種類
### add<br>

{word:<br>
 meaning:}<br>
#### 返す値<br>
{err: 0-1}

### sign in<br>
{user_id:<br>
 password:}<br>
#### 返す値<br>
{err: 0-1}

### sign up<br>
{user_id:<br>
 password:}<br>
#### 返す値<br>
{err: 0-1}

### delete<br>
{word:}<br>
#### 返す値<br>
{err: 0-1}

### edit<br>
{word:<br>
 meaning:}<br>
#### 返す値<br>
{err: 0-1}

### search<br>
{word:<br>
 meaning}<br>
#### 返す値<br>
{err: 0-1,response:[id,word,meaning,[id,word,meaning]]}