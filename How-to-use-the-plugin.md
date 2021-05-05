### How to create application password ?

1. Endpoint
**https://app.ykasandbox.com/wp-admin/admin-ajax.php?action=auth_with_flutter&ukey=your_base64encoded_username&pkey=your_base64encoded_password**
2. Response will contain a key called _**new_password**_ . Save its value
3. Now, in order to make any http requests use **_your_username_** and _**new_password**_ **`( generated using the application password )`** for **authorization**

***

### How to create a new conversation ?

1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/conversations/**

> **Headers required**
1. Authorization: Basic _**your_base64encoded_usernameyour_base64encoded_password**_
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title
2. content
3. status: publish[by default its draft]
> **Now simply POST THE REQUEST with all the required details**

***

### How to add attachment to a conversation ?

1. Endpoint **https://app.ykasandbox.com/wp-json/v2/media/**
> **Headers required**
1. Authorization: Basic _**your_base64encoded_usernameyour_base64encoded_password**_
## For image [.jpeg file]
1. Content-Type: image/jpeg
2. Content-Disposition: attachment; filename="filename.jpeg"
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the conversation**_
> **Now simply POST THE REQUEST**

> Once the image has been uploaded use its **id** from the response and update a **particular conversation with**  

> **Body Parameters**
1. _**featured_media: id_of_the_image**_

> **Headers required**
1. Authorization: Basic _**your_base64encoded_usernameyour_base64encoded_password**_
2. Content-Type: application/x-www-form-urlencoded

**Endpoint for updating a conversation** https://app.ykasandbox.com/wp-json/yka/v1/conversations/your_conversation_id

***

## For audio [.mp3 file]
1. Content-Type: audio/mpeg
2. Content-Disposition: attachment; filename="filename.mp3"
> **Body Parameters**
1. file: _**file_path**_
> **Now simply POST THE REQUEST**

> Once the audio has been uploaded, use its **id** from the response and **update the attachment again with**

> **Body Parameters**
1. _**post: id_of_the_conversation**_

> **Headers required**
1. Authorization: Basic _**your_base64encoded_usernameyour_base64encoded_password**_
2. Content-Type: application/x-www-form-urlencoded
 
**Endpoint for updating an attachment** https://app.ykasandbox.com/wp-json/wp/v2/media/attachment_id

**Reference:** https://github.com/Sputznik/auth/blob/master/lib/helpers/wp.dart