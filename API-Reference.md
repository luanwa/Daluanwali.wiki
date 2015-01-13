# API Reference

**General Form of API:**
**http://luanwa.sagnitude.com/?action={0}&para1={1}&para2={2}**

## 1. Login&Logout

### 1.1 Login

action=login&username=emanon&password=123

{"success":true,"message":"登录成功"}

{"success":false,"message":"用户名不存在"}

{"success":false,"message":"密码不正确"}



### 1.2 Logout

action=logout

{"success":true,"message":"登出成功"}



### 1.3 GetUserInfo

action=getuser

{"success":true,"message":
{"id":"11","username":"emanon","password":"40bd001563085fc35165329ea1ff5c5ecbdbbeef","truename":"","image":"","description":""}}

{"success":false,"message":"未登录"}


## 2. Registration


### 2.1 Register

action=register&username=emanon&password=123&invite=123

{"success":true,"message":"注册成功"}

{"success":false,"message":"用户名不能为空"}

{"success":false,"message":"密码不能为空"}

{"success":false,"message":"邀请码不能为空"}

{"success":false,"message":"用户名已存在"}

{"success":false,"message":"邀请码不正确"}

{"success":false,"message":"未知错误"}


### 2.2 Complete Profile

action=updateuser&nickname=emanon&gender=male&introduce=hippo&password=123

{"success":true,"message":"资料更新成功"}

{"success":false,"message":"未登录"}

{"success":false,"message":"已经填写过资料了"}

{"success":false,"message":"未知错误"}


## 3. Articles&Magazines


### 3.1 GetArticle

action=getarticle&id=1

{"success":true,"message":{"id":"1","uid":"1","mid":"1","title":"\u6253\u5728\u524d\u9762\u7684\u4e71\u54c7\u91cc","author":"\u674e\u4e9a\u96ef","time":"2014-12-28 19:37:24","content":"hello","likecount":"1","sort":"0","user":{"nickname":"emanon","image":"","introduce":"hippo1","ismale":"1"},"articles":[{"title":"\u6253\u5728\u524d\u9762\u7684\u4e71\u54c7\u91cc","author":"\u674e\u4e9a\u96ef"},{"title":"","author":"\u4f55\u68a6\u5f6c"},{"title":"","author":"\u738b\u96e8\u4e2d"}]}}

{"success":true,"message":null}

### 3.2 GetMagazines

action=getmagazinesets

{"success":true,"message":[{"id":"1","uid":"1","title":"\u6253\u4e71\u54c7\u91cc","image":"\/img\/1.jpg","description":"\u4e00\u672c\u5c0f\u8303\u56f4\u5185\u90e8\u601d\u60f3\u60c5\u611f\u4ea4\u6d41\u7684\u520a\u7269","magazineid":"1","articleid":"1"}]}

{"success":true,"message":null}


### 3.3 GetMagaList

action=getmagazines&id=1

{"success":true,"message":[{"id":"1","msid":"1","index":"\u5341\u4e09","image":"\/img\/1.jpg","title":"\u6253\u4e71\u54c7\u91cc13","time":"2014-12-28 18:08:55","articleid":"1"}]}

## 4. Comments&Likes

### 4.1 GetComments

action=getcomments&id=1

{"success":true,"message":[{"id":"1","uid":"1","aid":"1","cid":null,"content":"test","time":"2014-12-31 16:25:06","user":{"nickname":"emanon","image":"","introduce":"hippo1","ismale":"1"}}]}

{"success":true,"message":null}

### 4.2 AddComments

action=addcomment&id=1&content=test&reply=1

{"success":true,"message":"评论成功"}

{"success":false,"message":"未登录"}

{"success":false,"message":"未知错误"}


### 4.3 Likes

action=like&id=1

{"success":true,"message":"操作成功"}

{"success":false,"message":"未登录"}

{"success":false,"message":"已经喜欢过了"}

{"success":false,"message":"未知错误"}


## 5. Retrieve Others' Actions

### 5.1 Get User's Articles

action=getarticles&id=1

{"success":true,"message":[{"title":"\u6253\u5728\u524d\u9762\u7684\u4e71\u54c7\u91cc","time":"2014-12-28 19:37:24","mid":"1"},{"title":"","time":"2014-12-28 20:20:52","mid":"1"},{"title":"","time":"2014-12-28 20:24:51","mid":"1"}]}

{"success":true,"message":null}


### 5.2 Get User's Likes

action=getlike&id=1

{"success":true,"message":[{"aid":"1","time":"2015-01-03 13:19:50"}]}