## User Registration 

1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/register**
> **Headers required**
1. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. username **`[must be unique]`**
2. password 
3. display_name
4. user_phone
5. user_topics: topic_1_id, topic_2_id,...
#### `NOTE:`
1. All parameters are required
2. user_topics: **(Must contain at least 3 topics. [Get all Topics](https://github.com/Sputznik/yka-flutter-backend-2021/wiki/How-to-use-the-plugin#topics-endpoint) )**
3. Response will contain a key called _**new_password**_ . Save its value.
***

## Signup Validation
1. Endpoint for `username validation` **https://app.ykasandbox.com/wp-json/yka/v1/username_validation/?username=your_username**
2. Endpoint for `user phone number validation` **https://app.ykasandbox.com/wp-json/yka/v1/userphone_validation/?user_phone=user_phone_number** `NOTE: 'exists': true means phone number is already taken`


***

## Password Reset
1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/password_reset/**
> **Headers required**
1. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. username: **your_username**
2. new_password

> **Now simply send POST REQUEST**

***

## Password Validation
1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/user_password_validation/**
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. password: **old_password**

> **Now simply send POST REQUEST**

***

## How to create application password ?

1. Endpoint
**https://app.ykasandbox.com/wp-admin/admin-ajax.php?action=auth_with_flutter&ukey=your_base64encoded_username&pkey=your_base64encoded_password**
2. Response will contain a key called _**new_password**_ . Save its value
3. Now, in order to make any http requests use **_your_username_** and _**new_password**_ **`( generated using the application password )`** for **authorization**

#### `NOTE:`
1. Use this endpoint for login only

***

## How to create a new conversation ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/conversation/**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title
2. content
3. status: publish[by default its draft]
4. tags: tag_1, tag_2 ,....
> **Now simply send POST REQUEST**

***

## How to add attachment to a conversation ?
1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/media/**
### For image
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_
2. Content-Disposition: attachment; filename="filename.jpeg" **`(Allowed Image types: .jpg, .jpeg, .png, .gif, .ico)`**
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the conversation**_
> **Now simply send POST REQUEST**

***

### For audio
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Disposition: attachment; filename="filename.mp3" **`(Allowed Audio types: .mp3, .m4a, .ogg, .wav)`**
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the conversation**_
> **Now simply send POST REQUEST**

***

## How to create a new comment ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/yka-comment/**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title
2. content
3. status: publish[by default its draft]
4. parent: _**conversation_id**_
5. quoted-comment: _**parent-comment-id**_
> **Now simply send POST REQUEST**

***

## How to add attachment to a comment ?
1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/media/**
### For image [.jpeg file]
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_
2. Content-Disposition: attachment; filename="filename.jpeg"
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the comment**_
> **Now simply send POST REQUEST**

***

### For audio [.mp3 file]
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Disposition: attachment; filename="filename.mp3"
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the comment**_
> **Now simply send POST REQUEST**

 **Endpoint to fetch comments attached to a conversation https://app.ykasandbox.com/wp-json/wp/v2/yka-comment/?parent=conversation_id**

***

## How to create a new learning-capsule ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title
2. content
3. status: publish[by default its draft]
4. tags: tag_1, tag_2 ,....
5. theme: theme_id[must be an integer]
6. featured_media: uploaded_image_id
> **Now simply send POST REQUEST**

***

## How to add attachment to a learning-capsule ?
1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/media/**
### For slides / featured_media[cover_image]
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_
2. Content-Disposition: attachment; filename="filename.jpeg" **`(Allowed Image types: .jpg, .jpeg, .png, .gif, .ico)`**
> **Body Parameters**
1. file: _**file_path**_
2. description: **slide description**[optional for cover_image]
> **Now simply send POST REQUEST**

***

### For audio
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Disposition: attachment; filename="filename.mp3" **`(Allowed Audio types: .mp3, .m4a, .ogg, .wav)`**
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the conversation**_
> **Now simply send POST REQUEST**

***


## How to edit a conversation ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/conversation/conversation_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title: new or updated title
2. content: new or updated conversation
3. status: publish[by default its draft]
4. tags: tag_1, tag_2 ,....[Updated list of tags]
> **Now simply send PUT REQUEST**

***

## How to edit a comment ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/yka-comment/comment_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. content: new or updated comment
> **Now simply send PUT REQUEST**

***

## How to edit a learning-capsule ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/capsule_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title: new or updated title
2. content: new or updated content
3. status: publish[by default its draft]
4. tags: tag_1, tag_2 ,....[Updated list of tags]
5. theme: updated_theme_id[must be an integer]
6. featured_media: uploaded_image_id
> **Now simply send PUT REQUEST**

***

## How to reorder slides attached to a learning-capsule ?

1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/reorder_slides/**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. slide_ids: slide_1_id, slide_2_id,...

#### `NOTE:`
1. Slides will be ordered based on their index in the **slide_ids parameter**
2. Call this api: 
   1. Whenever slides are **reordered / rearranged** in the client side
   2. After a slide has been **removed / deleted / detached** from the list of slides

> **Now simply send POST REQUEST**


## How to detach or delete attachments linked to a conversation / comment / capsule ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/media/attachment_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. **Detach attachment ?**
      1. post: 0
      * > **Now simply send PUT REQUEST**

2. **Delete attachment ?**
     1. force: true
     * > **Now simply send DELETE REQUEST**

***

## How to update user details ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/users/user_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. description: **User Bio** 
2. name: **User display name**
3. email
4. user_city
5. password: *new_password*
> **Now simply send PUT REQUEST**

***

## How to update user device details ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/users/user_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. user_device_details[device_id]: device-id
2. user_device_details[fcm_token]: fcm-token 
3. user_device_details[login_status]: true / false

#### `NOTE:`
 1. device_id [is required, type: String] 
 2. fcm_token [is required, type: String]
 3. login_status [is required, type: boolean]

> **Now simply send PUT REQUEST**

***

## How to upload user display picture ?

1. **Upload a new image by following the steps:**  
  * Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/media/**
  * > **Headers required**
    1. Authorization: Basic _**base64encoded(your_username:your_password)**_
    2. Content-Disposition: attachment; filename="filename.jpeg"
    > **Body Parameters**
    1. file: _**file_path**_
  * > **Now simply send POST REQUEST**
2. **Now update the user display picture by following the steps:**
  * Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/users/user_id**
  * > **Headers required**
    1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
    2. Content-Type: application/x-www-form-urlencoded
    > **Body Parameters**
    1. user_display_picture: **source_url**
    #### `NOTE:`
    1. **source_url** : After the image is uploaded check for **source_url** field in the response
    > **Now simply send PUT REQUEST**
  
***

## How to follow / unfollow topics ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/users/user_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. user_topics: topic_1_id, topic_2_id,...
> **Now simply send PUT REQUEST**


***

## How to follow / unfollow a user ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/users/user_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. follow: true / false
> **Now simply send PUT REQUEST**

***

## How to invite users ?

1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/invites/**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. invite_link
2. timestamp
   
#### `NOTE:`
 1. invite_link [is required, type: String]
 2. timestamp [is required, type: integer]

> **Now simply send POST REQUEST**

***

## How to update invites [add new user id to invites table] ?

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. new_user_id: *user-id of the newly added user*
2. timestamp
   
#### `NOTE:`
 1. new_user_id [is required, type: integer]
 2. timestamp [is required, type: integer]
> **Now simply send PUT REQUEST**

***

## How to report a post ?
1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/report**
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. post_id: _**id of the post**_
2. reason

#### `NOTE:`
 1. post_id [is required, type: integer]
 2. reason [is required, type: String]

> **Now simply send POST REQUEST**

***

## Bookmarks Endpoint

1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/users/user_id/bookmarks/?page=page_number&per_page=total_posts_per_page&type=post-type-slug**


## How to add / delete bookmark(s) ?

1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/users/user_id/bookmarks/**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. post_id [Must be an integer]

> **Now simply send POST / DELETE REQUEST**

***

## How to create or view a capsule discussion ?

1. Check if the current capsule has a conversation_id in the response.
 * If the **conversation_id** is not null fetch the conversation by going to **https://app.ykasandbox.com/wp-json/wp/v2/conversation/conversation_id**
 * If the **conversation_id** is null [create a new conversation](#how-to-create-a-new-conversation-) by adding 2 more additional body parameters
   1. capsule_id: current_capsule_id[Must be an integer]
   2. author: user_id[by default its current logged in user]

***

### Endpoint to delete a specific: 

1. Conversation **https://app.ykasandbox.com/wp-json/wp/v2/conversation/conversation_id**
2. Comment **https://app.ykasandbox.com/wp-json/wp/v2/yka-comment/comment_id**
3. Capsule **https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/capsule_id**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded

> **Now simply send DELETE REQUEST**

***

### Users Endpoint:

1. Get single user **https://app.ykasandbox.com/wp-json/wp/v2/users/user_id** (/?contex=edit)
2. Get conversations created by a specific user **https://app.ykasandbox.com/wp-json/wp/v2/conversation/?author=user_id**
3. Get draft conversations created by a specific user **https://app.ykasandbox.com/wp-json/wp/v2/conversation/?author=user_id&status=draft**
4. Get capsules created by a specific user **https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/?author=user_id**
5. Get draft capsules created by a specific user **https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/?author=user_id&status=draft**
6. Get the **`followers list`** of a user **https://app.ykasandbox.com/wp-json/wp/v2/users/?followers=user_id**
7. Get the list of people a **`user is following`** **https://app.ykasandbox.com/wp-json/wp/v2/users/?following=user_id**
8. Get single user **https://app.ykasandbox.com/wp-json/wp/v2/users/user_id/?context=edit** **`context=edit returns additional wp-user data`**

***

### Learning Capsules
1. Get all the learning capsules
**https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/?page=page_number&per_page=total_posts_per_page**
2. Get learning capsules based on topics
**https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/?page=page_number&per_page=total_posts_per_page&topics=topic_1_id,topic_2_id,...**
3. Get a single learning capsule **https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/capsule_id**
4. Get learning capsules created by a specific user **https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/?author=user_id**

***

### Topics Endpoint:

1. Get all the topics **https://app.ykasandbox.com/wp-json/wp/v2/topics/**
2. Get topics based on **`topic_name`** **https://app.ykasandbox.com/wp-json/wp/v2/topics/?search=topic_name**
3. Get topics based on **`post_count`** **https://app.ykasandbox.com/wp-json/wp/v2/topics/?order=desc&orderby=count**

***

### Invites Endpoint
1. Get all the invites **https://app.ykasandbox.com/wp-json/yka/v1/invites/?page=page_number&per_page=total_invites_per_page**
2. Get all the invites of a user **https://app.ykasandbox.com/wp-json/yka/v1/invites/?invitee_id=user_id**
3. Check if **`invite link`** has expired  **https://app.ykasandbox.com/wp-json/yka/v1/invites/?timestamp=unique_timestamp** `NOTE: If response is empty it means invite_link has expired`

***

### Settings Endpoint:

**https://app.ykasandbox.com/wp-json/yka/v1/settings**

***

### Pagination Endpoint :

#### Conversations
1. Get all conversations
**https://app.ykasandbox.com/wp-json/wp/v2/conversation/?page=page_number&per_page=total_posts_per_page**
2. Get conversations based on topics
**https://app.ykasandbox.com/wp-json/wp/v2/conversation/?page=page_number&per_page=total_posts_per_page&topics=topic_1_id,topic_2_id,...**
3. Get single conversation 
**https://app.ykasandbox.com/wp-json/wp/v2/conversation/conversation_id**
4. Get conversations based on the following list of current user 
**https://app.ykasandbox.com/wp-json/wp/v2/conversation/?following=current_user_id**

#### For Comments assigned to a single-conversation
**https://app.ykasandbox.com/wp-json/wp/v2/yka-comment/?parent=conversation_id&page=page_number&per_page=total_posts_per_page**

#### `NOTE:`
1. **page**     : Current page number
2. **per_page** : Total number of records to return in one request, specified as an integer from 1 to 100.

**Reference : https://developer.wordpress.org/rest-api/using-the-rest-api/pagination/#pagination-parameters**