# MongoDB
## Models
```shell
collection : user
document 구조 :
{
    "_id": < ObjectId > ,
    "oAuthId: < String > ,
    "user_email": < String > ,
    "user_password": < String > ,
    "user_nickname": < String > ,
    "user_profile_img": < String > ,
    "user_badge": < String > ,
    "user_point": < Number >,
    "user_desc": < String >,
    "isAdmin": < Boolean >,
    "posts": < Array > # posts id 참조
    "comments": < Array > # post_comment id 참조
}

collection : gathering
document 구조 :
{
    "_id": < ObjectId > ,
    "gathering_id": < String >,
    "gathering_creator_nickname": < String >,
    "gathering_creator_profile_img": < String >,
    "gathering_title": < String >,
    "gathering_date": < Date >,
    "gathering_location": < String >,
    "gathering_longitude" : < String >,
    "gathering_latitude" : < String >,
    "gathering_createdAt": < Date > ,
    "gathering_updatedAt": < Date > ,
    "user_nickname": < Array >, # user_nickname 참조
    "user_profile_img": < Array >, # user_profile_img 참조
    "gathering_comment_id": < Array >, #gathering_comment_id 참조
}

collection : gathering_comment
document 구조 : 
{
    "_id": < ObjectId > ,
    "gathering_id": < String >,
    "gathering_comment_message": < String > ,
    "gathering_comment_image": < String > ,
    "gathering_comment_createdAt": < Date > ,
    "gathering_comment_updatedAt": < Date > ,
    "user_nickname": < String >, # user_nickname 참조
    "user_profile_img": < String >, # user_profile_img 참조
}

collection : post
document 구조 : 
{
    "_id": < ObjectId > ,
    "post_title": < String > ,
    "post_desc": < String > ,
    "post_image": < String >,
    "post_author": < ObjectId >, user 참조
    "post_comments": < ObjectId >, post_comment 참조
    "post_createdAt": < Date > ,
    "post_updatedAt": < Date > ,
}

collection : post_comment
document 구조 : 
{
    "_id": < ObjectId > ,
    "post_comment_author": < ObjectId > , user 참조
    "post_comment_post": < ObjectId > , post 참조
    "post_comment_createdAt": < Date > ,
    "post_comment_updatedAt": < Date > ,
}

collection : gathering_chat
document 구조 : 
{
    "_id": < ObjectId > ,
    "gathering_chat_content": < Array > ,
    "post_comment_createdAt": < Date > ,
    "post_comment_updatedAt": < Date > ,
    "user_nickname": < String >, # user_nickname 참조
    "user_profile_img": < String >, # user_profile_img 참조
}
```