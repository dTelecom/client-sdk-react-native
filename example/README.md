# dTelecom Rooms

Join a dTelecom Meet meeting or Live broadcast from one React Native app. The app uses the same invite and admission endpoint as the browser. Cloud credentials stay on the backend.

## Run

Use Node 22.13 or newer within Node 22, React Native 0.86, Xcode with CocoaPods for iOS, or Android Studio with SDK Platforms 34 and 36, Build Tools 35.0.0 and 36.0.0, NDK 27.1.12297006, CMake 3.22.1 and a compatible JDK for Android.

Run `npm ci` from this directory to install the example and its pinned SDK dependencies.

The committed manifest and lockfile use a published SDK and its matching room client. To test a local SDK build, run the following from the example directory after building and packing the SDK in the repository root.

```sh
client=$(node -p "require('../package.json').peerDependencies['@dtelecom/livekit-client']")
npm install --no-save ../dtelecom-react-native-*.tgz "@dtelecom/livekit-client@$client"
```

Keep only the candidate tarball in the repository root for this command. Run `npm ci` to restore the published pair. Update both example pins and regenerate the lockfile together after publication.

For iOS, use Ruby 3.3 or newer with Bundler. From the example directory, run `bundle install` and then `(cd ios && bundle exec pod install)` to use the locked CocoaPods toolchain. The Podfile includes the LiveKit source for the pinned WebRTC framework. Start Metro with `npm start`, then use `npm run ios` or `npm run android` in another terminal. Run `npm test` to check the invite and chat contracts.

### Install on your own phone

For an iPhone, open `ios/DtelecomRooms.xcworkspace` in Xcode, select the **DtelecomRooms** target, and choose your own team under **Signing & Capabilities**. Xcode appends the selected team ID to `com.example.dtelecomrooms` for development signing. Select your phone as the destination and run the app. You can set your own bundle identifier when adapting the example.

The Android example installs as `com.example.dtelecomrooms`. Enable USB debugging on your phone, authorize the development machine, and run the Android example. Set your own `applicationId` in `android/app/build.gradle` when distributing your own app.

## Join from a browser invite

1. Create a room in [Meet](https://dtelecom-meet.vercel.app/) or start a stream in [Live](https://dtelecom-live.vercel.app/).
2. Tap **Scan QR** in the mobile app and point the camera at the invite QR code, or paste the `/prejoin?room=…` invite. Scanning fills the invite field. Choose a name distinct from the browser participant and tap **Join room**. You can paste an invite if camera access is unavailable.
3. In Meet, use **Start mic** and **Start camera** to publish. Browser camera and shared-screen tracks appear in the app. In Live, an ordinary invite opens in viewer mode with playback and chat. A signed host invite enables broadcasting. Remote audio and video play on join. Your microphone and camera start when you choose to publish.
4. Send a message to the room. The sender and browser Chat panel use the same data channel. Leave and rejoin using the original invite.

Configure other deployments by adding their exact origins and product to `issuers` in [src/invite.ts](src/invite.ts). Use HTTPS for deployed backends. An explicitly configured loopback origin also works for local development on iOS Simulator or Android Emulator. Android uses `10.0.2.2` to reach the host. A signed host fragment belongs to its issuing deployment and should be shared only with the intended host.

The SDK uses optional fallback URLs returned by the issuer and works with issuers that return one node. Camera capture pauses when the app goes into the background and resumes on return if it was active. This example demonstrates foreground room joining and uses an audio-route picker for in-call routing.

Native projects derive from [the React Native 0.86 community template](https://www.npmjs.com/package/@react-native-community/template/v/0.86.0). Its license is included in [TEMPLATE-LICENSE](TEMPLATE-LICENSE).

## Test encrypted media between two phones

Open the same Meet invite on both phones and use a different participant name on each. Enable **End-to-end encrypted media**, enter the same test key string locally, then join and turn on the mic or camera. A different key prevents the other participant from decoding the encrypted media. The key applies to audio and video. The normal Meet and Live flows start with encryption disabled. The app keeps the key out of the invite URL, QR code and token request.

To try a group meeting, join a third device with the same invite and key while another participant is publishing. For a livestream, have the host open the host invite and publish in Rooms. Each viewer opens the viewer invite and enters the same key before joining. A browser client can participate when it also enables media E2EE and uses that key. The hosted Meet and Live web pages currently omit this setting.
