### How to create application password ?

1. Endpoint
**https://app.ykasandbox.com/wp-admin/admin-ajax.php?action=auth_with_flutter&ukey=your_base64encoded_username&pkey=your_base64encoded_password**
2. Response will contain a key called _**new_password**_ . Save its value
3. Now, in order to make any http requests use **_your_username_** and _**new_password**_ for **authorization**