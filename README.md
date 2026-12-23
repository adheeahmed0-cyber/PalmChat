# PalmChat

A web messenger with photos, voice notes, voice and video calls, group chats and read ticks.

## Put it on GitHub Pages
1. Create a public repository on github.com, for example `palmchat`.
2. **Add file > Upload files**, upload `index.html` and `config.js`, then commit.
3. **Settings > Pages > Deploy from a branch > main / (root) > Save**.
4. Your address will be `https://YOUR-USERNAME.github.io/palmchat/`.

## Connect Firebase (required)
1. At console.firebase.google.com, create a project and add a **Web app**. Copy its config object.
2. **Authentication > Sign-in method**: enable **Google**.
3. **Authentication > Settings > Authorized domains**: add `YOUR-USERNAME.github.io`.
4. **Firestore Database > Create database** (production mode).
5. In **Firestore > Rules**, paste the rules below (replace everything) and publish.
6. In `config.js`, replace `null` with your config object and commit.

Each person must sign in once before you can add them.

## Ticks
One tick: sent. Two ticks: delivered. Two highlighted ticks: read (in groups, by everyone).

## Limits
- Photos are shrunk before sending; voice notes are up to 60 seconds. Both are stored in Firestore, so heavy use can exceed the free quota.
- Calls are one-to-one and ring only while the app is open. Some mobile or office networks block direct calls; fixing that needs a TURN server.
- No push notifications, and no end-to-end encryption of stored messages.

## Security rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() { return request.auth != null; }
    function onlyMine(field) {
      return request.resource.data.get(field, {})
        .diff(resource.data.get(field, {})).affectedKeys().hasOnly([request.auth.uid]);
    }

    match /directory/{email} {
      allow get: if signedIn();
      allow create, update: if signedIn()
        && request.auth.token.email_verified
        && request.auth.token.email.lower() == email
        && request.resource.data.uid == request.auth.uid;
    }

    match /chats/{chatId} {
      function member() {
        return request.auth.uid in get(/databases/$(database)/documents/chats/$(chatId)).data.members;
      }
      allow read: if signedIn() && request.auth.uid in resource.data.members;
      allow create: if signedIn()
        && request.auth.uid in request.resource.data.members
        && ((request.resource.data.group == false
              && request.resource.data.members.size() == 2
              && chatId == request.resource.data.members[0] + '_' + request.resource.data.members[1])
          || (request.resource.data.group == true
              && !chatId.matches('.*_.*')
              && request.resource.data.admin == request.auth.uid
              && request.resource.data.members.size() <= 20));
      allow update: if signedIn()
        && request.auth.uid in resource.data.members
        && request.resource.data.diff(resource.data).affectedKeys()
             .hasOnly(['last', 'at', 'read', 'delivered'])
        && onlyMine('read') && onlyMine('delivered');

      match /messages/{messageId} {
        allow read: if signedIn() && member();
        allow create: if signedIn() && member()
          && request.resource.data.from == request.auth.uid
          && request.resource.data.type in ['text', 'image', 'audio']
          && request.resource.data.text.size() <= 2000
          && request.resource.data.data.size() <= 900000
          && request.resource.data.at == request.time;
      }
    }

    match /calls/{callId} {
      function party(call) {
        return request.auth.uid == call.from || request.auth.uid == call.to;
      }
      allow read: if signedIn() && party(resource.data);
      allow create: if signedIn() && request.resource.data.from == request.auth.uid;
      allow update: if signedIn() && party(resource.data)
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['answer', 'status']);

      match /{candidates}/{candidateId} {
        allow read, create: if signedIn()
          && party(get(/databases/$(database)/documents/calls/$(callId)).data);
      }
    }
  }
}
```
