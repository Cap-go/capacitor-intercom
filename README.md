# @capgo/capacitor-intercom

Add Intercom chat, help center and in-app messages to your Capacitor app with the native Intercom SDKs on iOS and Android.

<a href="https://capgo.app/?ref=plugin_intercom"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-intercom" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_intercom">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_intercom) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-intercom` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-intercom to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_intercom) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_intercom)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-intercom/main/assets/github-social-preview.png" alt="@capgo/capacitor-intercom for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Setup and users**: `loadWithKeys()`, `registerIdentifiedUser()`, `registerUnidentifiedUser()`, `updateUser()` and `logout()`.
- **Messenger**: `displayMessenger()`, `displayMessageComposer()`, `hideMessenger()` and launcher visibility controls.
- **Content**: `displayHelpCenter()`, `displayArticle()` and `displayCarousel()`.
- **Events**: `logEvent()`, the `unreadCountDidChange` listener, plus `windowDidShow` and `windowDidHide` on iOS.
- **In-app messages**: `displayInAppMessages()` and `hideInAppMessages()`.
- **Platforms**: iOS and Android. Uses the official Intercom SDKs. Not available on web.

## Why Capacitor Intercom?

A fully re-implemented Intercom plugin for **Capacitor 9**, built to Capgo quality standards:

- **Intercom iOS SDK 19+** - Latest Swift APIs with proper async handling
- **Intercom Android SDK 17+** - Modern Intercom client integration
- **Bug-free** - Fixed known bugs from community implementations (e.g. `hideInAppMessages` on Android)
- **Cross-platform** - Consistent API across iOS and Android
- **Full feature set** - Messenger, Help Center, Articles, Carousels, Push, Identity Verification, and more

Essential for any app integrating Intercom for customer support, onboarding, or in-app messaging.

## Documentation

The most complete doc is available here: https://capgo.app/docs/plugins/intercom/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-intercom` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-intercom@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-intercom` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-intercom
npx cap sync
```

## Configuration

Add your Intercom keys to your Capacitor config:

```json
{
  "plugins": {
    "CapgoIntercom": {
      "iosApiKey": "ios_sdk-xxx",
      "iosAppId": "yyy",
      "androidApiKey": "android_sdk-xxx",
      "androidAppId": "yyy"
    }
  }
}
```

Alternatively, you can initialize at runtime using `loadWithKeys()`.

### iOS

The Intercom iOS SDK (`~> 19.0`) is included automatically via CocoaPods or Swift Package Manager.

#### Push Notifications

1. **Disable Intercom's auto push integration**, Add this to your `Info.plist` to prevent conflicts with Capacitor's push handling:

```xml
<key>IntercomAutoIntegratePushNotifications</key>
<false/>
```

2. **Forward the device token to Capacitor**, In your `AppDelegate.swift`:

```swift
import UIKit
import Capacitor

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        return true
    }

    func application(_ application: UIApplication,
                     didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        // Forward to Capacitor, the plugin's observer picks this up
        // and sends the token to Intercom automatically
        NotificationCenter.default.post(
            name: .capacitorDidRegisterForRemoteNotifications,
            object: deviceToken
        )
    }

    func application(_ application: UIApplication,
                     didFailToRegisterForRemoteNotificationsWithError error: Error) {
        NotificationCenter.default.post(
            name: .capacitorDidFailToRegisterForRemoteNotifications,
            object: error
        )
    }
}
```

3. **Register for push and handle notification taps**, In your app's JavaScript:

```typescript
import { PushNotifications } from '@capacitor/push-notifications';
import { CapgoIntercom as Intercom } from '@capgo/capacitor-intercom';

// Request permission + register
const perm = await PushNotifications.requestPermissions();
if (perm.receive === 'granted') {
  await PushNotifications.register();
}

// Auto-forward FCM token to Intercom
PushNotifications.addListener('registration', async (token) => {
  await Intercom.sendPushTokenToIntercom({ value: token.value });
});

// When user taps a notification, tell Intercom to open the conversation
PushNotifications.addListener('pushNotificationActionPerformed', async (action) => {
  const data = action.notification?.data;
  // iOS uses 'intercom_push_type', Android uses 'receiver'
  if (data?.intercom_push_type || data?.receiver === 'intercom_sdk') {
    await Intercom.receivePush(data);
  }
});
```

> **Note:** The plugin automatically registers the APNs device token with Intercom when it detects `.capacitorDidRegisterForRemoteNotifications`. You must still upload your APNs Authentication Key (`.p8`) in the Firebase Console under **Project Settings → Cloud Messaging → APNs Authentication Key**.

### Android

The Intercom Android SDK (`17.4.2`) is included automatically via Gradle.

#### Push Notifications

Since Android only allows **one** `FirebaseMessagingService`, this plugin does **not** register its own. Instead it provides `IntercomFcmHelper`, a static helper you call from your app's service.

1. Create your own `FirebaseMessagingService` in your app (e.g. `app/src/main/java/.../MyFirebaseMessagingService.java`):

```java
package com.your.app;

import com.google.firebase.messaging.FirebaseMessagingService;
import com.google.firebase.messaging.RemoteMessage;
import app.capgo.capacitor.intercom.IntercomFcmHelper;

public class MyFirebaseMessagingService extends FirebaseMessagingService {

    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        if (IntercomFcmHelper.isIntercomPush(remoteMessage)) {
            IntercomFcmHelper.onMessageReceived(this, remoteMessage);
        } else {
            // Handle other push SDKs (e.g. @capacitor/push-notifications)
            // or your own notification logic here
        }
    }

    @Override
    public void onNewToken(String token) {
        IntercomFcmHelper.onNewToken(this, token);
        // Forward token to other SDKs if needed
    }
}
```

2. Register it in your app's `AndroidManifest.xml`:

```xml
<service
    android:name=".MyFirebaseMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

This approach is compatible with any other Firebase plugin, you control the routing.

## API

<docgen-index>

* [`loadWithKeys(...)`](#loadwithkeys)
* [`registerIdentifiedUser(...)`](#registeridentifieduser)
* [`registerUnidentifiedUser()`](#registerunidentifieduser)
* [`updateUser(...)`](#updateuser)
* [`logout()`](#logout)
* [`logEvent(...)`](#logevent)
* [`displayMessenger()`](#displaymessenger)
* [`displayMessageComposer(...)`](#displaymessagecomposer)
* [`displayHelpCenter()`](#displayhelpcenter)
* [`hideMessenger()`](#hidemessenger)
* [`displayLauncher()`](#displaylauncher)
* [`hideLauncher()`](#hidelauncher)
* [`displayInAppMessages()`](#displayinappmessages)
* [`hideInAppMessages()`](#hideinappmessages)
* [`displayCarousel(...)`](#displaycarousel)
* [`displayArticle(...)`](#displayarticle)
* [`displaySurvey(...)`](#displaysurvey)
* [`setUserHash(...)`](#setuserhash)
* [`setUserJwt(...)`](#setuserjwt)
* [`setBottomPadding(...)`](#setbottompadding)
* [`sendPushTokenToIntercom(...)`](#sendpushtokentointercom)
* [`receivePush(...)`](#receivepush)
* [`getUnreadConversationCount()`](#getunreadconversationcount)
* [`addListener('windowDidShow', ...)`](#addlistenerwindowdidshow-)
* [`addListener('windowDidHide', ...)`](#addlistenerwindowdidhide-)
* [`addListener('unreadCountDidChange', ...)`](#addlistenerunreadcountdidchange-)
* [`removeAllListeners()`](#removealllisteners)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### loadWithKeys(...)

```typescript
loadWithKeys(options: IntercomLoadOptions) => Promise<void>
```

Initialize Intercom with API keys at runtime.
Use this if you prefer not to configure keys in capacitor.config.

| Param         | Type                                                                |
| ------------- | ------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomloadoptions">IntercomLoadOptions</a></code> |

--------------------


### registerIdentifiedUser(...)

```typescript
registerIdentifiedUser(options: IntercomIdentifiedUserOptions) => Promise<void>
```

Register a known user with Intercom.
At least one of userId or email must be provided.

| Param         | Type                                                                                    |
| ------------- | --------------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomidentifieduseroptions">IntercomIdentifiedUserOptions</a></code> |

--------------------


### registerUnidentifiedUser()

```typescript
registerUnidentifiedUser() => Promise<void>
```

Register an anonymous user with Intercom.

--------------------


### updateUser(...)

```typescript
updateUser(options: IntercomUserUpdateOptions) => Promise<void>
```

Update user attributes in Intercom.

| Param         | Type                                                                            |
| ------------- | ------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomuserupdateoptions">IntercomUserUpdateOptions</a></code> |

--------------------


### logout()

```typescript
logout() => Promise<void>
```

Log the user out of Intercom.

--------------------


### logEvent(...)

```typescript
logEvent(options: IntercomLogEventOptions) => Promise<void>
```

Log a custom event in Intercom.

| Param         | Type                                                                        |
| ------------- | --------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomlogeventoptions">IntercomLogEventOptions</a></code> |

--------------------


### displayMessenger()

```typescript
displayMessenger() => Promise<void>
```

Open the Intercom messenger.

--------------------


### displayMessageComposer(...)

```typescript
displayMessageComposer(options: IntercomMessageComposerOptions) => Promise<void>
```

Open the message composer with a pre-filled message.

| Param         | Type                                                                                      |
| ------------- | ----------------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercommessagecomposeroptions">IntercomMessageComposerOptions</a></code> |

--------------------


### displayHelpCenter()

```typescript
displayHelpCenter() => Promise<void>
```

Open the Intercom help center.

--------------------


### hideMessenger()

```typescript
hideMessenger() => Promise<void>
```

Hide the Intercom messenger.

--------------------


### displayLauncher()

```typescript
displayLauncher() => Promise<void>
```

Show the Intercom launcher button.

--------------------


### hideLauncher()

```typescript
hideLauncher() => Promise<void>
```

Hide the Intercom launcher button.

--------------------


### displayInAppMessages()

```typescript
displayInAppMessages() => Promise<void>
```

Enable in-app messages from Intercom.

--------------------


### hideInAppMessages()

```typescript
hideInAppMessages() => Promise<void>
```

Disable in-app messages from Intercom.

--------------------


### displayCarousel(...)

```typescript
displayCarousel(options: IntercomCarouselOptions) => Promise<void>
```

Display a specific Intercom carousel.

| Param         | Type                                                                        |
| ------------- | --------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomcarouseloptions">IntercomCarouselOptions</a></code> |

--------------------


### displayArticle(...)

```typescript
displayArticle(options: IntercomArticleOptions) => Promise<void>
```

Display a specific Intercom article.

| Param         | Type                                                                      |
| ------------- | ------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomarticleoptions">IntercomArticleOptions</a></code> |

--------------------


### displaySurvey(...)

```typescript
displaySurvey(options: IntercomSurveyOptions) => Promise<void>
```

Display a specific Intercom survey.

| Param         | Type                                                                    |
| ------------- | ----------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomsurveyoptions">IntercomSurveyOptions</a></code> |

--------------------


### setUserHash(...)

```typescript
setUserHash(options: IntercomUserHashOptions) => Promise<void>
```

Set the HMAC for identity verification.

| Param         | Type                                                                        |
| ------------- | --------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomuserhashoptions">IntercomUserHashOptions</a></code> |

--------------------


### setUserJwt(...)

```typescript
setUserJwt(options: IntercomUserJwtOptions) => Promise<void>
```

Set JWT for secure messenger authentication.

| Param         | Type                                                                      |
| ------------- | ------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercomuserjwtoptions">IntercomUserJwtOptions</a></code> |

--------------------


### setBottomPadding(...)

```typescript
setBottomPadding(options: IntercomBottomPaddingOptions) => Promise<void>
```

Set the bottom padding for the Intercom messenger UI.

| Param         | Type                                                                                  |
| ------------- | ------------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercombottompaddingoptions">IntercomBottomPaddingOptions</a></code> |

--------------------


### sendPushTokenToIntercom(...)

```typescript
sendPushTokenToIntercom(options: IntercomPushTokenOptions) => Promise<void>
```

Send a push notification token to Intercom.

| Param         | Type                                                                          |
| ------------- | ----------------------------------------------------------------------------- |
| **`options`** | <code><a href="#intercompushtokenoptions">IntercomPushTokenOptions</a></code> |

--------------------


### receivePush(...)

```typescript
receivePush(notification: IntercomPushNotificationData) => Promise<void>
```

Handle a received Intercom push notification.

| Param              | Type                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------- |
| **`notification`** | <code><a href="#intercompushnotificationdata">IntercomPushNotificationData</a></code> |

--------------------


### getUnreadConversationCount()

```typescript
getUnreadConversationCount() => Promise<IntercomUnreadCountResult>
```

Get the number of unread conversations for the current user.

**Returns:** <code>Promise&lt;<a href="#intercomunreadcountresult">IntercomUnreadCountResult</a>&gt;</code>

--------------------


### addListener('windowDidShow', ...)

```typescript
addListener(eventName: 'windowDidShow', listenerFunc: () => void) => Promise<PluginListenerHandle>
```

Listen for when the Intercom window is shown.

| Param              | Type                         |
| ------------------ | ---------------------------- |
| **`eventName`**    | <code>'windowDidShow'</code> |
| **`listenerFunc`** | <code>() =&gt; void</code>   |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### addListener('windowDidHide', ...)

```typescript
addListener(eventName: 'windowDidHide', listenerFunc: () => void) => Promise<PluginListenerHandle>
```

Listen for when the Intercom window is hidden.

| Param              | Type                         |
| ------------------ | ---------------------------- |
| **`eventName`**    | <code>'windowDidHide'</code> |
| **`listenerFunc`** | <code>() =&gt; void</code>   |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### addListener('unreadCountDidChange', ...)

```typescript
addListener(eventName: 'unreadCountDidChange', listenerFunc: (data: IntercomUnreadCountResult) => void) => Promise<PluginListenerHandle>
```

Listen for changes in the unread conversation count.

| Param              | Type                                                                                               |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| **`eventName`**    | <code>'unreadCountDidChange'</code>                                                                |
| **`listenerFunc`** | <code>(data: <a href="#intercomunreadcountresult">IntercomUnreadCountResult</a>) =&gt; void</code> |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### removeAllListeners()

```typescript
removeAllListeners() => Promise<void>
```

Remove all event listeners.

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

On web, resolves with `{ version: 'web' }`.

On a native binary built before this method existed (9.1.0), the call rejects with
code `UNIMPLEMENTED`: treat that as a plugin version older than 9.1.0.
A binary without this plugin also rejects with `UNIMPLEMENTED`, so check
`Capacitor.isPluginAvailable('CapgoIntercom')` first: when it returns `false`, the
binary has no plugin version and every CapgoIntercom method fails.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 9.1.0

--------------------


### Interfaces


#### IntercomLoadOptions

| Prop                | Type                |
| ------------------- | ------------------- |
| **`appId`**         | <code>string</code> |
| **`apiKeyIOS`**     | <code>string</code> |
| **`apiKeyAndroid`** | <code>string</code> |


#### IntercomIdentifiedUserOptions

| Prop         | Type                |
| ------------ | ------------------- |
| **`userId`** | <code>string</code> |
| **`email`**  | <code>string</code> |


#### IntercomUserUpdateOptions

| Prop                   | Type                                 |
| ---------------------- | ------------------------------------ |
| **`userId`**           | <code>string</code>                  |
| **`email`**            | <code>string</code>                  |
| **`name`**             | <code>string</code>                  |
| **`phone`**            | <code>string</code>                  |
| **`languageOverride`** | <code>string</code>                  |
| **`customAttributes`** | <code>{ [key: string]: any; }</code> |
| **`companies`**        | <code>IntercomCompany[]</code>       |


#### IntercomCompany

| Prop                   | Type                                 |
| ---------------------- | ------------------------------------ |
| **`companyId`**        | <code>string</code>                  |
| **`name`**             | <code>string</code>                  |
| **`plan`**             | <code>string</code>                  |
| **`monthlySpend`**     | <code>number</code>                  |
| **`createdAt`**        | <code>number</code>                  |
| **`customAttributes`** | <code>{ [key: string]: any; }</code> |


#### IntercomLogEventOptions

| Prop       | Type                                 |
| ---------- | ------------------------------------ |
| **`name`** | <code>string</code>                  |
| **`data`** | <code>{ [key: string]: any; }</code> |


#### IntercomMessageComposerOptions

| Prop          | Type                |
| ------------- | ------------------- |
| **`message`** | <code>string</code> |


#### IntercomCarouselOptions

| Prop             | Type                |
| ---------------- | ------------------- |
| **`carouselId`** | <code>string</code> |


#### IntercomArticleOptions

| Prop            | Type                |
| --------------- | ------------------- |
| **`articleId`** | <code>string</code> |


#### IntercomSurveyOptions

| Prop           | Type                |
| -------------- | ------------------- |
| **`surveyId`** | <code>string</code> |


#### IntercomUserHashOptions

| Prop       | Type                |
| ---------- | ------------------- |
| **`hmac`** | <code>string</code> |


#### IntercomUserJwtOptions

| Prop      | Type                |
| --------- | ------------------- |
| **`jwt`** | <code>string</code> |


#### IntercomBottomPaddingOptions

| Prop        | Type                |
| ----------- | ------------------- |
| **`value`** | <code>number</code> |


#### IntercomPushTokenOptions

| Prop        | Type                |
| ----------- | ------------------- |
| **`value`** | <code>string</code> |


#### IntercomPushNotificationData


#### IntercomUnreadCountResult

| Prop        | Type                |
| ----------- | ------------------- |
| **`count`** | <code>number</code> |


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |

</docgen-api>
