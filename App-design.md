# API 種類
## add
word<br>
meaning<br>
#### 返す値
err: 0-1<br>
status:200(データなし),204(成功),404(失敗)

## sign in
user_id<br>
password<br>
#### 返す値
err: 0-1<br>
status:200(データなし),204(成功),404(失敗)

## sign up
user_id<br>
password<br>
#### 返す値
err: 0-1<br>
status:200(データなし),204(成功),404(失敗)

### delete
word<br>
#### 返す値
err: 0-1<br>
status:200(データなし),204(成功),404(失敗)

## edit
word<br>
meaning<br>
#### 返す値
err: 0-1<br>
status:200(データなし),204(成功),404(失敗)

## search
word<br>
meaning<br>
offset<br>
limit<br>
#### 返す値
{err: 0-1,status:200(データなし),204(成功),404(失敗),response:[{id,word,meaning},{id,word,meaning}]}

## userSlang
offset<br>
limit<br>
userid<br>
#### 返す値
err: 0-1<br>
status:200(データなし),204(成功),404(失敗)

## addfavorite
author<br>
word<br>
meaning<br>
#### 返す値
err: 0-1<br>
status:200(データなし),204(成功),404(失敗)

## favoritelist
useid<br>
#### 返す値
err: 0-1<br>
status:200(データなし),204(成功),404(失敗)