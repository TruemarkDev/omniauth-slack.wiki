1. Go to slack apps page [Slack Apps](https://api.slack.com/apps)
2. On the Your Apps page, select Create New App.
   
   <img width="799" alt="image" src="https://github.com/user-attachments/assets/f480101c-cb26-46ed-9c4f-2354445fc859">
3. Select From scratch.

   <img width="797" alt="image" src="https://github.com/user-attachments/assets/a8810464-45ea-4a11-a0f0-ce5623ab66b0">
4. Enter your App Name. For this example, enter "invoice work".
5. Select the Workspace where you'll be developing your app.

   <img width="799" alt="image" src="https://github.com/user-attachments/assets/61863222-51cf-4d8d-a76a-c1ea92717e86">
6. Within OAuth & Permissions, scroll down to Redirect URLs.
7. Click Add New Redirect URL and add callback url, in our case for local development add `https://localhost:3000/users/auth/slack/callback`

   <img width="798" alt="image" src="https://github.com/user-attachments/assets/8c8cc077-8f68-44aa-80f9-9708918bd538">
8. Within OAuth & Permissions, scroll down to Scopes. There you can add appropriate user or bot scopes depending on your needs.
9. Under User Token Scopes, click Add an OAuth Scope.

   <img width="798" alt="image" src="https://github.com/user-attachments/assets/7fd8309c-cea8-42b0-b079-45c1941a3ffc">
10. To get basic information of users give identity.basic scope.

    <img width="794" alt="image" src="https://github.com/user-attachments/assets/250b606d-2bd1-4cfc-b912-e6f2c5ab9497">
11. Return to the Basic Information section of the app management page.
12. Install your app by selecting the Install to Workspace button.

    <img width="796" alt="image" src="https://github.com/user-attachments/assets/51a6297c-4f14-4035-b934-cb77fd6a7709">
13. From within the basic information, under Manage distribution click on Distribute App and click on Activate Public Distribution for sharing this app with other workspace.

    <img width="795" alt="image" src="https://github.com/user-attachments/assets/8d595f8b-9584-478c-82b8-3c71d0c565e5">

    <img width="795" alt="image" src="https://github.com/user-attachments/assets/cdf39b6b-9bfb-4153-9c4f-da1b8170b208">
14. From within the basic information, copy Client ID and Client Secrete and add it on the environment variable of your app.

    <img width="797" alt="image" src="https://github.com/user-attachments/assets/bebb5a7a-86fc-425d-93b5-f1a35328f3cd">
