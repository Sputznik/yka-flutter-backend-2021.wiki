### How to create application password ?

1. Endpoint
**https://app.ykasandbox.com/wp-admin/admin-ajax.php?action=auth_with_flutter&ukey=your_base64encoded_username&pkey=your_base64encoded_password**
2. Response will contain a key called _**new_password**_ . Save its value
3. Now, in order to make any http requests use **_your_username_** and _**new_password**_ for **authorization**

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

**Reference:** https://github.com/Sputznik/auth/blob/master/lib/helpers/wp.dart