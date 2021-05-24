## How to create application password ?

1. Endpoint
**https://app.ykasandbox.com/wp-admin/admin-ajax.php?action=auth_with_flutter&ukey=your_base64encoded_username&pkey=your_base64encoded_password**
2. Response will contain a key called _**new_password**_ . Save its value
3. Now, in order to make any http requests use **_your_username_** and _**new_password**_ **`( generated using the application password )`** for **authorization**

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
> **Now simply POST THE REQUEST**

***

## How to add tags to a conversation ?
1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/topics**
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. name: _**TAG_NAME**_
> **Now simply POST THE REQUEST**

#### Once the tag has been added use its _`ID`_ from the response and update a particular conversation with:

> **Headers**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded

> **Body Parameters**

**For adding a single tag**

1. topics: _**tag_id**_ 

**For adding multiple tags**

1. topics: _**tag_id_1**_, _**tag_id_2**_, .... 

**Endpoint for updating a conversation https://app.ykasandbox.com/wp-json/wp/v2/conversation/your_conversation_id**

***

## How to add attachment to a conversation ?
1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/media/**
### For image [.jpeg file]
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_
2. Content-Disposition: attachment; filename="filename.jpeg"
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the conversation**_
> **Now simply POST THE REQUEST**

***

### For audio [.mp3 file]
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Disposition: attachment; filename="filename.mp3"
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the conversation**_
> **Now simply POST THE REQUEST**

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
> **Now simply POST THE REQUEST**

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
> **Now simply POST THE REQUEST**

***

### For audio [.mp3 file]
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Disposition: attachment; filename="filename.mp3"
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the comment**_
> **Now simply POST THE REQUEST**

 **Endpoint to fetch comments attached to a conversation https://app.ykasandbox.com/wp-json/wp/v2/yka-comment/?parent=conversation_id**