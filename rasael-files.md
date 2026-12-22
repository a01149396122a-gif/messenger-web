# رسايل — الملفات اللي المهندس طلبها

## تصحيح مهم قبل أي حاجة

التحليل بيفترض وجود عمودين `delivered_at` و `read_at` في جدول `messages`.
**العمودين دول مش موجودين في قاعدة البيانات عندنا.** النظام مبني على `seq`
(رقم تسلسلي لكل محادثة بيتحسب على السيرفر) + دالة `mark_read(p_chat, p_seq)`
اللي بتخزّن آخر seq اتقرأ لكل عضو. يعني:

- ✓ واحدة = الرسالة اتكتبت في `messages` (الـoutbox خلص).
- ✓✓ = كل الأعضاء التانيين `read_seq >= seq` بتاع الرسالة.
- مفيش حالة «اتسلّمت» منفصلة عن «اتقرأت» في التصميم الحالي.

يعني لو المطلوب ✓✓ رمادي (delivered) قبل الأزرق (read)، ده تغيير في التصميم
مش تصليح باج. القرار ده محتاج يتاخد قبل ما نعدّل السكيمة.

---

## ١) AndroidManifest.xml كامل

**`android/app/src/main/AndroidManifest.xml`**

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <!-- الكاميرا: تصوير صورة أو فيديو من جوه المحادثة، وصورة البروفايل.
         معلنة هنا صراحة مش بالاعتماد على بلجن المكالمات: قبل كده كانت
         بتيجي مدموجة من flutter_callkit_incoming، ولو البلجن اتشال أو
         اتغيّر الكاميرا كانت هتبوظ في صمت (الطلب بيرجع مرفوض من غير حوار). -->
    <uses-permission android:name="android.permission.CAMERA" />
    <!-- بلجن flutter_contacts مبيكتبش الإذن في المانيفست بتاعه،
         فلازم نكتبه هنا وإلا الطلب بيرجع مرفوض على الجهاز -->
    <uses-permission android:name="android.permission.READ_CONTACTS" />
    <!-- أندرويد 12 وتحت بس: اختيار صورة من المعرض. أندرويد 13+ بيستخدم
         منتقي صور النظام اللي مش محتاج إذن، فالإذن ده بيتقفل هناك. -->
    <uses-permission
        android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />
    <!-- حفظ صورة/فيديو من التطبيق في معرض الجهاز. أندرويد 10+ بيكتب في
         المعرض عن طريق MediaStore من غير أي إذن، فالإذن هنا لحد 9 بس. -->
    <uses-permission
        android:name="android.permission.WRITE_EXTERNAL_STORAGE"
        android:maxSdkVersion="28" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <!-- خدمة الخلفية اللي بتخلي التطبيق عايش عشان الرسايل توصل -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <!-- أندرويد 14+ بيرفض تشغيل خدمة أمامية من غير نوع مصرّح به ومطابق
         للإذن. dataSync كانت بتشتغل لحد 14، وأندرويد 15 حطّ عليها سقف
         6 ساعات في اليوم، فالنوع الصح لتطبيق مراسلة هو remoteMessaging. -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_REMOTE_MESSAGING" />
    <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />
    <!-- الخدمة الأمامية وقت المكالمة الصوتية -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />
    <!-- شاشة كاملة لإشعار المكالمة الواردة (أندرويد ١٤+) -->
    <uses-permission android:name="android.permission.USE_FULL_SCREEN_INTENT" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <!-- قفل التطبيق: بصمة الإصبع -->
    <uses-permission android:name="android.permission.USE_BIOMETRIC" />
    <uses-permission android:name="android.permission.USE_FINGERPRINT" />
    <!-- تحديث التطبيق من جوه نفسه: التطبيق مش على متجر، فلازم إذن
         التثبيت من بره المتجر عشان يقدر يسلّم الـAPK للمثبّت. -->
    <uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
    <!-- مكالمات صوتية: تحويل الصوت بين السماعة والأذن، ومعرفة حالة الشبكة
         عشان WebRTC يختار المسار الصح. -->
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <application
        android:label="رسايل"
        android:name="${applicationName}"
        android:allowBackup="false"
        android:fullBackupContent="false"
        android:icon="@mipmap/ic_launcher"
        android:roundIcon="@mipmap/ic_launcher_round">
        <meta-data
            android:name="com.google.firebase.messaging.default_notification_channel_id"
            android:value="messages_channel_v2" />
        <!-- إشعارات FCM اللي بتوصل والتطبيق مقفول بتترسم بأيقونة التطبيق
             الملونة، وأندرويد بيرسمها مربع أبيض/رمادي في شريط الحالة.
             السطرين دول بيخلّوها الطيارة البيضا (ic_stat_notify) مع لون
             الياقوت، نفس اللي بيبعته flutter_local_notifications. -->
        <meta-data
            android:name="com.google.firebase.messaging.default_notification_icon"
            android:resource="@drawable/ic_stat_notify" />
        <meta-data
            android:name="com.google.firebase.messaging.default_notification_color"
            android:resource="@color/rasayel_notif_accent" />
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:taskAffinity=""
            android:theme="@style/LaunchTheme"
            android:configChanges="orientation|keyboardHidden|keyboard|screenSize|smallestScreenSize|locale|layoutDirection|fontScale|screenLayout|density|uiMode"
            android:hardwareAccelerated="true"
            android:windowSoftInputMode="adjustResize">
            <!-- Specifies an Android theme to apply to this Activity as soon as
                 the Android process has started. This theme is visible to the user
                 while the Flutter UI initializes. After that, this theme continues
                 to determine the Window background behind the Flutter UI. -->
            <meta-data
              android:name="io.flutter.embedding.android.NormalTheme"
              android:resource="@style/NormalTheme"
              />
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
            <!-- «شارك مع رسايل» من أي تطبيق تاني: نص/لينك، صورة، أو ملف. -->
            <intent-filter>
                <action android:name="android.intent.action.SEND"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <data android:mimeType="text/plain"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.SEND"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <data android:mimeType="image/*"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.SEND"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <data android:mimeType="*/*"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.SEND_MULTIPLE"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <data android:mimeType="image/*"/>
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.SEND_MULTIPLE"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <data android:mimeType="*/*"/>
            </intent-filter>
            <!-- لينك محادثة: messenger://chat/<id> -->
            <intent-filter>
                <action android:name="android.intent.action.VIEW"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <category android:name="android.intent.category.BROWSABLE"/>
                <data android:scheme="messenger"/>
            </intent-filter>
            <!-- App Link: رابط الويب https://a01149396122a-gif.github.io/messenger-web/#/chat/<id>
                 بيفتح التطبيق لو متثبّت. التحقق محتاج assetlinks.json على أصل
                 الدومين: https://a01149396122a-gif.github.io/.well-known/assetlinks.json -->
            <intent-filter android:autoVerify="true">
                <action android:name="android.intent.action.VIEW"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <category android:name="android.intent.category.BROWSABLE"/>
                <data
                    android:scheme="https"
                    android:host="a01149396122a-gif.github.io"
                    android:pathPrefix="/messenger-web" />
            </intent-filter>
        </activity>
        <!-- خدمة الخلفية: اسم الكلاس ثابت في الإضافة، مينفعش يتغير -->
        <service
            android:name="com.pravera.flutter_foreground_task.service.ForegroundService"
            android:foregroundServiceType="remoteMessaging"
            android:exported="false"
            android:stopWithTask="true" />
        <!-- خدمة المكالمة: بتشتغل طول المكالمة بس، من غير أي موافقة -->
        <service
            android:name=".CallForegroundService"
            android:foregroundServiceType="microphone"
            android:exported="false"
            android:stopWithTask="true" />
        <!-- تسليم ملف التحديث للمثبّت: النظام مش بيقرا file:// من مساحة
             التطبيق، فلازم content:// من الـFileProvider. -->
        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>
        <!-- Don't delete the meta-data below.
             This is used by the Flutter tool to generate GeneratedPluginRegistrant.java -->
        <meta-data
            android:name="flutterEmbedding"
            android:value="2" />
    </application>
    <!-- Required to query activities that can process text, see:
         https://developer.android.com/training/package-visibility and
         https://developer.android.com/reference/android/content/Intent#ACTION_PROCESS_TEXT.

         In particular, this is used by the Flutter engine in io.flutter.plugin.text.ProcessTextPlugin. -->
    <queries>
        <intent>
            <action android:name="android.intent.action.PROCESS_TEXT"/>
            <data android:mimeType="text/plain"/>
        </intent>
    </queries>
</manifest>

```

## ٢) كل استخدامات التسجيل والصوت والمكالمات والأذونات والكاميرا

### `AudioRecorder|flutter_sound|audio_session|just_audio|audioplayers`
```
lib/data/voice_service.dart:6:import 'package:just_audio/just_audio.dart';
lib/data/voice_service.dart:63:  final AudioRecorder _recorder = AudioRecorder();
lib/features/calls/call_ringer.dart:5:import 'package:just_audio/just_audio.dart';
```

### `getUserMedia|RTCPeerConnection|MediaStream|localStream`
```
lib/data/voice_recorder_web.dart:40:  web.MediaStream? _stream;
lib/data/voice_recorder_web.dart:78:    web.MediaStream stream;
lib/data/voice_recorder_web.dart:81:          .getUserMedia(web.MediaStreamConstraints(audio: true.toJS))
lib/data/voice_recorder_web.dart:155:  void _stopTracks(web.MediaStream? stream) {
lib/data/voice_service.dart:163:  /// على الويب `getUserMedia` بيرمي `NotFoundError` لما الجهاز مالوش ميك،
lib/features/calls/call_service.dart:274:  RTCPeerConnection? _pc;
lib/features/calls/call_service.dart:275:  MediaStream? _localStream;
lib/features/calls/call_service.dart:276:  MediaStream? _remoteStream;
lib/features/calls/call_service.dart:556:      // قبل كده كان getUserMedia جوه _preparePeer بعد الصف: الطرف التاني
lib/features/calls/call_service.dart:563:        for (final track in mic?.getTracks() ?? const <MediaStreamTrack>[]) {
lib/features/calls/call_service.dart:573:      _localStream = mic;
lib/features/calls/call_service.dart:598:      // الميديا: بنستخدم الستريم اللي خدناه فوق، من غير getUserMedia تاني،
lib/features/calls/call_service.dart:601:        stream: _localStream,
lib/features/calls/call_service.dart:602:        allowNoMic: _localStream == null,
lib/features/calls/call_service.dart:1137:    final stream = _localStream;
lib/features/calls/call_service.dart:1324:  /// لـRTCPeerConnection. بترجّع صيغة واحدة يستخدمها المحرك.
lib/features/calls/call_service.dart:1361:  /// إعدادات RTCPeerConnection من مكان واحد.
lib/features/calls/call_service.dart:1390:  /// جوه نافذة الرنين: قبل كده كان getUserMedia بيتنفذ بعد الصف، فالطرف
lib/features/calls/call_service.dart:1392:  Future<MediaStream?> _acquireMic() async {
lib/features/calls/call_service.dart:1395:          .getUserMedia(<String, dynamic>{
lib/features/calls/call_service.dart:1419:    MediaStream? stream,
lib/features/calls/call_service.dart:1435:            .getUserMedia(<String, dynamic>{
lib/features/calls/call_service.dart:1470:          in micStream?.getTracks() ?? const <MediaStreamTrack>[]) {
lib/features/calls/call_service.dart:1480:    _localStream = micStream;
lib/features/calls/call_service.dart:1503:    final local = _localStream;
lib/features/calls/call_service.dart:1546:      if (state == RTCPeerConnectionState.RTCPeerConnectionStateConnected) {
lib/features/calls/call_service.dart:1551:          RTCPeerConnectionState.RTCPeerConnectionStateFailed) {
lib/features/calls/call_service.dart:1556:          RTCPeerConnectionState.RTCPeerConnectionStateDisconnected) {
lib/features/calls/call_service.dart:2305:    final local = _localStream;
lib/features/calls/call_service.dart:2306:    _localStream = null;
lib/features/calls/call_screen.dart:61:  /// `getUserMedia` كان بيفشل، والمستخدم يشوف «الميكروفون مش شغال» وزرار
lib/features/calls/call_screen.dart:99:          // وقت getUserMedia، فبنكمل.
lib/features/chat/camera_capture_web.dart:15:/// كاميرا الويب: `getUserMedia` + معاينة live + التقاط صورة، أو تسجيل فيديو.
lib/features/chat/camera_capture_web.dart:21:/// و`getUserMedia` هو نفس اللي بيستخدمه المتصفح تحت أي حال.
lib/features/chat/camera_capture_web.dart:52:  web.MediaStream? _stream;
lib/features/chat/camera_capture_web.dart:100:  /// الحالة prompt بنطلب الإذن (getUserMedia هي اللي بتفتح السؤال)، ولو
lib/features/chat/camera_capture_web.dart:127:    // أو granted أو مش معروفة) معناها إن getUserMedia لازم تتندى.
lib/features/chat/camera_capture_web.dart:137:          .getUserMedia(
lib/features/chat/camera_capture_web.dart:138:            web.MediaStreamConstraints(
lib/features/chat/camera_capture_web.dart:172:      debugPrint('camera getUserMedia failed: $name — $text');
lib/features/chat/chat_screen.dart:3998:  /// التقاط صورة من الكاميرا: على الويب معاينة حية بـgetUserMedia، وعلى
lib/features/chat/chat_screen.dart:4038:      // على الويب التصوير بقى getUserMedia (معاينة حية + تسجيل)، وعلى
lib/features/chat/chat_screen.dart:5586:      // أي ضغطة لازم يكون ليها رد فعل: قبل كده فشل getUserMedia (مفيش
lib/features/chat/camera_capture_stub.dart:7:/// الموبايل مش محتاج `getUserMedia`: كاميرا النظام بتفتح من `image_picker`
lib/features/chat/camera_capture.dart:1:/// كاميرا الجهاز: على الموبايل منتقي النظام، وعلى الويب `getUserMedia`.
```

### `permission_handler|Permission\.`
```
lib/data/permission_service.dart:76:      case AppPermission.notifications:
lib/data/permission_service.dart:78:      case AppPermission.microphone:
lib/data/permission_service.dart:80:      case AppPermission.photos:
lib/data/permission_service.dart:82:      case AppPermission.camera:
lib/data/permission_service.dart:192:      await status(AppPermission.notifications) != null;
lib/data/permission_service.dart:279:    final current = await status(AppPermission.camera);
lib/data/permission_service.dart:282:    final outcome = await ensure(AppPermission.camera);
lib/features/chats/chat_list_screen.dart:244:      if (await service.status(AppPermission.notifications) ==
lib/features/chats/chat_list_screen.dart:251:      await askForPermission(context, AppPermission.notifications);
lib/features/settings/notifications_settings_screen.dart:54:        await PermissionService.instance.status(AppPermission.notifications);
lib/features/settings/notifications_troubleshoot_screen.dart:50:        await _service.status(AppPermission.notifications);
lib/features/settings/help_screen.dart:30:    AppPermission.microphone,
lib/features/settings/help_screen.dart:31:    AppPermission.photos,
lib/features/settings/help_screen.dart:32:    AppPermission.notifications,
lib/features/settings/help_screen.dart:94:        AppPermission.microphone => 'الميكروفون',
lib/features/settings/help_screen.dart:95:        AppPermission.photos => 'الصور',
lib/features/settings/help_screen.dart:96:        AppPermission.notifications => 'الإشعارات',
lib/features/settings/help_screen.dart:97:        AppPermission.camera => 'الكاميرا',
lib/features/settings/help_screen.dart:148:                          AppPermission.microphone => Icons.mic_none,
lib/features/settings/help_screen.dart:149:                          AppPermission.photos => Icons.photo_outlined,
lib/features/settings/help_screen.dart:150:                          AppPermission.notifications =>
lib/features/settings/help_screen.dart:152:                          AppPermission.camera => Icons.photo_camera_outlined,
lib/features/profile/profile_screen.dart:199:      await askForPermission(context, AppPermission.photos);
lib/features/profile/profile_screen.dart:209:            await PermissionService.instance.status(AppPermission.camera) ==
lib/features/permissions/permissions_screen.dart:35:    AppPermission.notifications,
lib/features/permissions/permissions_screen.dart:36:    AppPermission.microphone,
lib/features/permissions/permissions_screen.dart:37:    AppPermission.photos,
lib/features/permissions/permissions_screen.dart:38:    AppPermission.camera,
lib/features/permissions/permissions_screen.dart:120:      case AppPermission.notifications:
lib/features/permissions/permissions_screen.dart:122:      case AppPermission.microphone:
lib/features/permissions/permissions_screen.dart:124:      case AppPermission.photos:
lib/features/permissions/permissions_screen.dart:126:      case AppPermission.camera:
lib/features/permissions/permission_prompt.dart:24:  AppPermission.notifications: PermissionCopy(
lib/features/permissions/permission_prompt.dart:31:  AppPermission.microphone: PermissionCopy(
lib/features/permissions/permission_prompt.dart:38:  AppPermission.photos: PermissionCopy(
lib/features/permissions/permission_prompt.dart:44:  AppPermission.camera: PermissionCopy(
lib/features/permissions/permission_prompt.dart:167:    case AppPermission.notifications:
lib/features/permissions/permission_prompt.dart:169:    case AppPermission.microphone:
lib/features/permissions/permission_prompt.dart:171:    case AppPermission.photos:
lib/features/permissions/permission_prompt.dart:173:    case AppPermission.camera:
lib/features/permissions/permission_prompt.dart:256:      case AppPermission.notifications:
lib/features/permissions/permission_prompt.dart:259:      case AppPermission.microphone:
lib/features/permissions/permission_prompt.dart:262:      case AppPermission.photos:
lib/features/permissions/permission_prompt.dart:265:      case AppPermission.camera:
lib/features/permissions/permission_prompt.dart:295:      notifications: permission == AppPermission.notifications,
lib/features/permissions/permission_prompt.dart:319:      notifications: permission == AppPermission.notifications,
lib/features/calls/call_screen.dart:93:      final outcome = await askForPermission(context, AppPermission.microphone);
lib/features/chat/chat_screen.dart:1610:    await askForPermission(context, AppPermission.photos);
lib/features/chat/chat_screen.dart:3936:      await askForPermission(context, AppPermission.photos);
lib/features/chat/chat_screen.dart:4032:      await askForPermission(context, AppPermission.photos);
lib/features/chat/chat_screen.dart:4046:          await PermissionService.instance.status(AppPermission.camera) ==
lib/features/chat/chat_screen.dart:5568:      AppPermission.microphone,
```

### `CameraController|ImagePicker`
```
lib/data/avatar_service.dart:219:  final ImagePicker _picker = ImagePicker();
lib/data/media_service.dart:224:  final ImagePicker _picker = ImagePicker();
lib/features/status/status_composer_screen.dart:133:    final picker = ImagePicker();
lib/features/chat/chat_wallpaper_sheet.dart:46:      final picked = await ImagePicker().pickImage(
```

## ٣) كود التسجيل والتشغيل والرفع

**`lib/data/voice_service.dart`**

```dart
import 'dart:async';
import 'dart:io';
import 'dart:typed_data';

import 'package:flutter/foundation.dart' show kIsWeb;
import 'package:just_audio/just_audio.dart';
import 'package:path_provider/path_provider.dart';
import 'package:record/record.dart';
import 'package:shared_preferences/shared_preferences.dart';

import 'voice_recorder_web_stub.dart'
    if (dart.library.html) 'voice_recorder_web.dart';

/// رسالة صوتية جاهزة للإرسال.
///
/// على الموبايل بتبقى ملف ([file])، وعلى الويب بتبقى بايتس ([bytes]):
/// المتصفح بيسجل في الذاكرة ومفيش ملف على القرص أصلًا.
class RecordedVoice {
  RecordedVoice({
    required File file,
    required this.duration,
    required this.size,
    this.mime = 'audio/mp4',
  })  : file = file,
        bytes = null,
        name = file.uri.pathSegments.last;

  RecordedVoice.bytes({
    required Uint8List this.bytes,
    required this.name,
    required this.duration,
    required this.size,
    required this.mime,
  }) : file = null;

  final File? file;
  final Uint8List? bytes;

  /// اسم الملف اللي بيتحفظ بيه في الباكيت.
  final String name;

  final Duration duration;
  final int size;

  /// نوع الملف اللي الإنكودر طلعه فعلًا — بيتبعت للباكت زي ما هو.
  /// (Opus بيطلع audio/ogg، وAAC بيطلع audio/mp4، والويب بيطلع mp4/ogg.)
  final String mime;
}

/// تسجيل الصوت وتشغيله.
///
/// التسجيل بيتحفظ في مجلد الكاش المؤقت (مش في ذاكرة التطبيق الدائمة)،
/// وبيترفع على نفس الباكت ونفس المسار اللي الصور بترفع عليه.
/// نتيجة محاولة بدء التسجيل. سبب الفشل مهم: «مفيش ميك» و«الإذن مرفوض»
/// و«الميك مشغول» بيعالجوا بطرق مختلفة، والمستخدم لازم يعرف أي واحد.
enum VoiceStartResult { ok, denied, noDevice, busy, unsupported, failed }

class VoiceService {
  VoiceService._();

  static final VoiceService instance = VoiceService._();

  final AudioRecorder _recorder = AudioRecorder();
  final AudioPlayer _player = AudioPlayer();

  /// مسجّل الويب (MediaRecorder) — شغال بس على المتصفح.
  final VoiceRecorderWeb _web = VoiceRecorderWeb();

  DateTime? _startedAt;
  String? _currentPath;
  String _currentMime = 'audio/mp4';

  /// الرابط الشغال دلوقتي — بنحتفظ بيه بنفسنا لأن AudioPlayer ملهاش
  /// getter بيرجّع الـ url اللي اتحمّل.
  String? _playingUrl;
  bool _recording = false;

  bool get isRecording => _recording;

  /// المسار اللي بنسجل فيه دلوقتي (لو بيسجل).
  String? get currentPath => _currentPath;

  Stream<PlayerState> get playerState => _player.playerStateStream;

  /// موضع التشغيل الحالي — لشريط التقدم على الفقاعة.
  Stream<Duration> get positionStream => _player.positionStream;

  Duration get position => _player.position;
  Duration? get duration => _player.duration;

  /// أقصى مدة تسجيل واحدة. 32kbps (Opus) × 10 دقايق ≈ 2.4 ميجا، وAAC
  /// 64kbps × 10 دقايق ≈ 4.8 ميجا — الاتنين تحت حد الرفع (150 ميجا) بمساحة
  /// كبيرة، والتسجيل بيتوقف لوحده عند السقف.
  static const Duration maxRecording = Duration(minutes: 10); // design-lint: ok (مؤقت أو مهلة، مش حركة)

  /// سرعات التشغيل المتاحة. الترتيب مقصود: كل دوسة تزود، وبعد 2x ترجع 1x.
  static const List<double> speeds = <double>[1.0, 1.5, 2.0];

  double get speed => _player.speed;

  /// مفتاح السرعة المحفوظة لكل مستخدم على الجهاز.
  ///
  /// السرعة تفضيل شخصي: حساب تاني على نفس الجهاز لازم يبدأ من 1x،
  /// والمستخدم لازم يلاقي اختياره زي ما هو بعد قفل التطبيق.
  static const String _speedPrefsPrefix = 'voice_speed_v1_';

  String _speedScope = 'anon';
  bool _speedLoaded = false;

  /// بتربط السرعة بالمستخدم الحالي وتحمّل آخر اختيار ليه.
  Future<void> bindUser(String uid) async {
    final scope = uid.isEmpty ? 'anon' : uid;
    if (_speedLoaded && _speedScope == scope) return;
    _speedScope = scope;
    _speedLoaded = true;
    try {
      final prefs = await SharedPreferences.getInstance();
      final stored = prefs.getDouble('$_speedPrefsPrefix$scope');
      if (stored != null && speeds.contains(stored)) {
        await setSpeed(stored, persist: false);
      }
    } catch (_) {
      // مفيش تفضيل محفوظ — 1x
    }
  }

  Future<void> setSpeed(double value, {bool persist = true}) async {
    try {
      await _player.setSpeed(value);
    } catch (_) {
      // مش حرج
    }
    if (!persist) return;
    try {
      final prefs = await SharedPreferences.getInstance();
      await prefs.setDouble('$_speedPrefsPrefix$_speedScope', value);
    } catch (_) {
      // السرعة شغالة في الجلسة دي بس
    }
  }

  Future<void> seekTo(Duration position) async {
    try {
      await _player.seek(position);
    } catch (_) {
      // مش حرج
    }
  }

  /// بيسأل على إذن الميكروفون ولو اتوافق عليه بيبدأ التسجيل.
  /// بيرجع false لو المستخدم رفض أو التسجيل مش متاح.
  ///
  /// الإنكودر: Opus 32 kbps أحادي على أندرويد، وAAC-LC 64 kbps على أي
  /// منصة تانية. السبب إن Opus بيدي نفس وضوح الكلام تقريبًا بثلث الحجم
  /// (فويس 12 ثانية: 145 ك.ب → 49 ك.ب، أي توفير ~66% في الرفع والتنزيل)،
  /// لكن مش كل المشغلات بتشغله بره أندرويد، فمش بنخاطر بمنصة تانية.
  /// ولو إنكودر Opus مش متاح على الجهاز (أندرويد قديم) بنرجع لـAAC في نفس
  /// الضغطة — التسجيل ما بيفشلش أبدًا.
  Future<bool> start() async => await startDetailed() == VoiceStartResult.ok;

  /// زي [start] بس بترجّع سبب الفشل بدل true/false.
  ///
  /// على الويب `getUserMedia` بيرمي `NotFoundError` لما الجهاز مالوش ميك،
  /// و`NotAllowedError` لما الإذن مرفوض، و`NotReadableError` لما الميك
  /// مشغول. قبل كده كلهم كانوا بيرجعوا false ورسالة واحدة («محتاج إذن
  /// الميكروفون») — أو ولا حاجة خالص.
  Future<VoiceStartResult> startDetailed() async {
    if (_recording) return VoiceStartResult.ok;
    if (kIsWeb) return _startWeb();
    try {
      if (!await _recorder.hasPermission()) return VoiceStartResult.denied;
      final dir = await getTemporaryDirectory();
      final stamp = DateTime.now().millisecondsSinceEpoch;

      // سابقًا كنا بنسجل Opus 32k على أندرويد لتوفير الحجم، وطلع إن
      // مش كل الأجهزة بتشغّله عند التشغيل (الملف بيتسجل ويتشاف في
      // السيرفر، وبعدين الزرار بيدوس ومفيش صوت). الرسالة اللي مش
      // بتتسمع أغلى بكتير من ٢٠ كيلوبايت زيادة، فبنستخدم AAC-LC دايمًا:
      // مدعوم في كل نسخ أندرويد ومن غير أي مشغل إضافي.
      // AAC احتياطي: مونو ٤٨ ك.ب/ث. الاستيريو ٦٤ كان بيضاعف الحجم مقابل
      // فرق مش مسموع في فويس واحد.
      final path = '${dir.path}/voice_$stamp.m4a';
      await _recorder.start(
        const RecordConfig(
          encoder: AudioEncoder.aacLc,
          bitRate: 48000,
          numChannels: 1,
          sampleRate: 44100,
        ),
        path: path,
      );
      _currentPath = path;
      _currentMime = 'audio/mp4';
      _startedAt = DateTime.now();
      _recording = true;
      return VoiceStartResult.ok;
    } catch (e) {
      _recording = false;
      _currentPath = null;
      return _classify(e);
    }
  }

  /// للاختبارات: نفس التصنيف المستخدم في [startDetailed].
  static VoiceStartResult classifyForTest(Object error) => _classify(error);

  /// التسجيل على الويب: مفيش ملف ومفيش مجلد مؤقت — `MediaRecorder` بيرجّع
  /// بايتس في الذاكرة، والصيغة بتتختار من اللي المتصفح بيدعمه والمسموح
  /// في الباكيت (mp4 أو ogg).
  Future<VoiceStartResult> _startWeb() async {
    try {
      if (!VoiceRecorderWeb.supported) return VoiceStartResult.unsupported;
      await _web.start();
      _currentPath = null;
      _currentMime = _web.mime;
      _startedAt = DateTime.now();
      _recording = true;
      return VoiceStartResult.ok;
    } catch (e) {
      _recording = false;
      _currentPath = null;
      return _classify(e);
    }
  }

  /// تصنيف خطأ المنصة إلى سبب يفهمه المستخدم.
  static VoiceStartResult _classify(Object error) {
    final text = error.toString().toLowerCase();
    bool has(List<String> keys) => keys.any(text.contains);
    if (has(<String>[
      'notfounderror',
      'device not found',
      'no audio input',
      'requested device not found'
    ])) {
      return VoiceStartResult.noDevice;
    }
    if (has(<String>[
      'notallowederror',
      'permission denied',
      'permission_denied',
      'not allowed'
    ])) {
      return VoiceStartResult.denied;
    }
    if (has(
        <String>['notreadableerror', 'trackstart', 'device in use', 'busy'])) {
      return VoiceStartResult.busy;
    }
    if (has(<String>[
      'unsupported',
      'not supported',
      'notsupported',
      'not implemented'
    ])) {
      return VoiceStartResult.unsupported;
    }
    return VoiceStartResult.failed;
  }

  /// بيوقف التسجيل ويرجع الملف. بيرجع null لو مفيش تسجيل أو حصل خطأ.
  Future<RecordedVoice?> stop() async {
    if (!_recording) return null;
    if (kIsWeb) return _stopWeb();
    final started = _startedAt;
    _recording = false;
    _startedAt = null;
    try {
      final path = await _recorder.stop();
      final target = path ?? _currentPath;
      _currentPath = null;
      if (target == null) return null;
      final file = File(target);
      if (!await file.exists()) return null;
      final size = await file.length();
      final duration =
          started == null ? Duration.zero : DateTime.now().difference(started);
      // أقل من ثانية = ضغطة بالغلط، مش رسالة
      if (size < 1024 || duration.inMilliseconds < 700) {
        try {
          await file.delete();
        } catch (_) {}
        return null;
      }
      return RecordedVoice(
        file: file,
        duration: duration,
        size: size,
        mime: _currentMime,
      );
    } catch (_) {
      _currentPath = null;
      return null;
    }
  }

  /// وقف تسجيل الويب: البايتس بترجع من المتصفح مباشرة.
  Future<RecordedVoice?> _stopWeb() async {
    final started = _startedAt;
    final mime = _currentMime;
    _recording = false;
    _startedAt = null;
    _currentPath = null;
    Uint8List? bytes;
    try {
      bytes = await _web.stop();
    } catch (_) {
      bytes = null;
    }
    if (bytes == null || bytes.lengthInBytes < 1024) return null;
    final duration =
        started == null ? Duration.zero : DateTime.now().difference(started);
    // أقل من ثانية = ضغطة بالغلط، مش رسالة.
    if (duration.inMilliseconds < 700) return null;
    final stamp = DateTime.now().millisecondsSinceEpoch;
    return RecordedVoice.bytes(
      bytes: bytes,
      name: 'صوت_$stamp.${mime.startsWith('audio/ogg') ? 'ogg' : 'm4a'}',
      duration: duration,
      size: bytes.lengthInBytes,
      mime: mime,
    );
  }

  /// بيلغي التسجيل ويمسح الملف.
  Future<void> cancel() async {
    final path = _currentPath;
    _recording = false;
    _startedAt = null;
    _currentPath = null;
    if (kIsWeb) {
      try {
        await _web.cancel();
      } catch (_) {}
      return;
    }
    try {
      await _recorder.stop();
    } catch (_) {}
    if (path != null) {
      try {
        final f = File(path);
        if (await f.exists()) await f.delete();
      } catch (_) {}
    }
  }

  /// بيشغّل رابط صوت. لو نفس الرابط شغال دلوقتي بيوقف.
  /// تشغيل ملف من الكاش المحلي (مفيش نت ولا لينك موقّع).
  Future<bool> playFile(String path) async {
    try {
      if (_player.playing && _playingUrl == path) {
        await _player.pause();
        return true;
      }
      if (_playingUrl != path) {
        await _player.setFilePath(path);
      }
      _playingUrl = path;
      unawaited(_player.play());
      return true;
    } catch (e) {
      // قبل كده كان الخطأ بيتاكل هنا: الزرار بيتدوس ومفيش صوت ومفيش
      // رسالة، فالمستخدم مش عارف إذا الملف تالف ولا التطبيق بايظ.
      _lastPlaybackError = e.toString();
      _playingUrl = null;
      return false;
    }
  }

  /// آخر سبب فشل لتشغيل صوت — الشاشة بتعرضه للمستخدم.
  String? _lastPlaybackError;
  String? get lastPlaybackError => _lastPlaybackError;

  Future<bool> play(String url) async {
    try {
      if (_player.playing && _playingUrl == url) {
        await _player.pause();
        return true;
      }
      if (_playingUrl != url) {
        await _player.setUrl(url);
        _playingUrl = url;
      }
      unawaited(_player.play());
      return true;
    } catch (e) {
      _lastPlaybackError = e.toString();
      _playingUrl = null;
      return false;
    }
  }

  Future<void> stopPlayback() async {
    try {
      await _player.stop();
    } catch (_) {}
    _playingUrl = null;
  }

  /// الرابط الشغال دلوقتي (لعرض زر الإيقاف على الرسالة الصح).
  String? get playingUrl => _playingUrl;

  bool get isPlaying => _player.playing;

  Future<void> dispose() async {
    try {
      await _recorder.dispose();
    } catch (_) {}
    try {
      await _player.dispose();
    } catch (_) {}
  }
}

```

## ٤) مقتطفات من كود المكالمات (تحرير المايك والتِراك)

```dart
lib/widgets/design/pulse_dot.dart:44:  void dispose() {
lib/widgets/design/pulse_dot.dart:45:    _controller.dispose();
lib/widgets/design/pulse_dot.dart:46:    super.dispose();
lib/widgets/design/swipe_to_reply.dart:55:  void dispose() {
lib/widgets/design/swipe_to_reply.dart:56:    _return.dispose();
lib/widgets/design/swipe_to_reply.dart:57:    super.dispose();
lib/widgets/design/collapsible_bar.dart:53:  void dispose() {
lib/widgets/design/collapsible_bar.dart:54:    _controller.dispose();
lib/widgets/design/collapsible_bar.dart:55:    super.dispose();
lib/widgets/design/app_field.dart:74:  void dispose() {
lib/widgets/design/app_field.dart:76:    if (_ownsNode) _node.dispose();
lib/widgets/design/app_field.dart:77:    super.dispose();
lib/widgets/design/collapse_away.dart:30:  void dispose() {
lib/widgets/design/collapse_away.dart:31:    _controller.dispose();
lib/widgets/design/collapse_away.dart:32:    super.dispose();
lib/widgets/design/bubble_enter.dart:56:  void dispose() {
lib/widgets/design/bubble_enter.dart:57:    _controller.dispose();
lib/widgets/design/bubble_enter.dart:58:    super.dispose();
lib/data/image_compressor.dart:303:      descriptor?.dispose();
lib/data/image_compressor.dart:304:      buffer?.dispose();
lib/data/voice_recorder_web.dart:160:        track.stop();
lib/data/typing_service.dart:41:    unawaited(dispose());
lib/data/typing_service.dart:93:  Future<void> dispose() async {
lib/data/voice_service.dart:406:  Future<void> dispose() async {
lib/data/voice_service.dart:408:      await _recorder.dispose();
lib/data/voice_service.dart:411:      await _player.dispose();
lib/dev/media_bench.dart:57:    image.dispose();
lib/dev/media_bench.dart:62:    codec?.dispose();
lib/features/chats/chat_list_screen.dart:258:  void dispose() {
lib/features/chats/chat_list_screen.dart:271:    super.dispose();
lib/features/chats/chat_list_screen.dart:2498:  void dispose() {
lib/features/chats/chat_list_screen.dart:2499:    _controller.dispose();
lib/features/chats/chat_list_screen.dart:2500:    super.dispose();
lib/features/chats/chat_list_screen.dart:2553:  void dispose() {
lib/features/chats/chat_list_screen.dart:2554:    _title.dispose();
lib/features/chats/chat_list_screen.dart:2555:    _names.dispose();
lib/features/chats/chat_list_screen.dart:2556:    super.dispose();
lib/features/lock/lock_screen.dart:48:  void dispose() {
lib/features/lock/lock_screen.dart:50:    _pin.dispose();
lib/features/lock/lock_screen.dart:51:    super.dispose();
lib/features/lock/lock_screen.dart:453:  void dispose() {
lib/features/lock/lock_screen.dart:454:    _password.dispose();
lib/features/lock/lock_screen.dart:455:    super.dispose();
lib/features/lock/app_lock_gate.dart:32:  void dispose() {
lib/features/lock/app_lock_gate.dart:34:    super.dispose();
lib/features/settings/app_lock_settings_screen.dart:227:  void dispose() {
lib/features/settings/app_lock_settings_screen.dart:228:    _controller.dispose();
lib/features/settings/app_lock_settings_screen.dart:229:    super.dispose();
lib/features/settings/app_lock_settings_screen.dart:287:  void dispose() {
lib/features/settings/app_lock_settings_screen.dart:288:    _first.dispose();
lib/features/settings/app_lock_settings_screen.dart:289:    _second.dispose();
lib/features/settings/app_lock_settings_screen.dart:290:    super.dispose();
lib/features/settings/settings_widgets.dart:260:  void dispose() {
lib/features/settings/settings_widgets.dart:262:    if (widget.controller == null) _controller.dispose();
lib/features/settings/settings_widgets.dart:263:    super.dispose();
lib/features/settings/settings_screen.dart:68:  void dispose() {
lib/features/settings/settings_screen.dart:69:    _scroll.dispose();
lib/features/settings/settings_screen.dart:70:    super.dispose();
lib/features/settings/account_settings_screen.dart:127:    controller.dispose();
lib/features/settings/account_settings_screen.dart:205:    controller.dispose();
lib/features/profile/change_username_dialog.dart:71:  void dispose() {
lib/features/profile/change_username_dialog.dart:72:    _controller.dispose();
lib/features/profile/change_username_dialog.dart:73:    super.dispose();
lib/features/profile/avatar_crop_screen.dart:63:  picture.dispose();
lib/features/profile/avatar_crop_screen.dart:64:  cropped.dispose();
lib/features/profile/avatar_crop_screen.dart:96:  void dispose() {
lib/features/profile/avatar_crop_screen.dart:97:    _controller.dispose();
lib/features/profile/avatar_crop_screen.dart:98:    _image?.dispose();
lib/features/profile/avatar_crop_screen.dart:99:    super.dispose();
lib/features/profile/profile_screen.dart:335:    // الحوار بيملك الـcontroller بتاعه وبيعمله dispose في dispose() —
lib/features/profile/profile_screen.dart:1038:  void dispose() {
lib/features/profile/profile_screen.dart:1039:    _controller.dispose();
lib/features/profile/profile_screen.dart:1040:    super.dispose();
lib/features/profile/profile_screen.dart:1083:  void dispose() {
lib/features/profile/profile_screen.dart:1084:    _controller.dispose();
lib/features/profile/profile_screen.dart:1085:    super.dispose();
lib/features/profile/delete_account_screen.dart:34:  void dispose() {
lib/features/profile/delete_account_screen.dart:35:    _confirm.dispose();
lib/features/profile/delete_account_screen.dart:36:    super.dispose();
lib/features/permissions/permissions_screen.dart:59:  void dispose() {
lib/features/permissions/permissions_screen.dart:61:    super.dispose();
lib/features/status/status_composer_screen.dart:85:  void dispose() {
lib/features/status/status_composer_screen.dart:96:    _text.dispose();
lib/features/status/status_composer_screen.dart:97:    _caption.dispose();
lib/features/status/status_composer_screen.dart:98:    _textFocus.dispose();
lib/features/status/status_composer_screen.dart:99:    _captionFocus.dispose();
lib/features/status/status_composer_screen.dart:100:    super.dispose();
lib/features/status/status_composer_screen.dart:1071:  void dispose() 
```

## ٥) كود التحديث

**`lib/features/update/update_banner.dart`**

```dart
import 'package:flutter/material.dart';

import '../../data/app_update.dart';
import '../../data/update_notice.dart';
import '../../theme/app_theme.dart';
import '../../theme/design_tokens.dart';

/// شريط هادي أعلى قايمة المحادثات: «نسخة جديدة جاهزة».
///
/// مش نافذة ومش إزعاج: سطر واحد، زرار تحديث، وزرار «بعدين» بيخفيه.
///
/// الشكل من جدول ٨: شريط بخلفية accentGoldSubtle، شريط جانبي ٣px ذهبي، حد
/// سفلي رفيع ذهبي، نص `meta`، وهدف لمس كامل للزرارين.
class UpdateBanner extends StatelessWidget {
  const UpdateBanner({
    super.key,
    required this.onOpen,
    required this.onDismiss,
  });

  final void Function(AppUpdate update) onOpen;
  final void Function(AppUpdate update) onDismiss;

  @override
  Widget build(BuildContext context) {
    return ValueListenableBuilder<AppUpdate?>(
      valueListenable: UpdateNotice.available,
      builder: (context, update, _) {
        if (update == null) return const SizedBox.shrink();
        final colors = context.colors;
        return Container(
          constraints: const BoxConstraints(minHeight: Sizes.pinnedBarMinHeight),
          decoration: BoxDecoration(
            color: colors.accentGoldSubtle,
            border: BorderDirectional(
              start: BorderSide(color: colors.accentGold, width: Space.u3),
              bottom: BorderSide(
                color: colors.accentGoldBorder,
                width: Sizes.dividerThickness,
              ),
            ),
          ),
          padding: const EdgeInsetsDirectional.only(
            start: Space.u12,
            end: Space.u8,
            top: Space.u8,
            bottom: Space.u8,
          ),
          child: Row(
            children: <Widget>[
              Icon(
                Icons.system_update_alt,
                size: Sizes.iconMd,
                color: colors.accentGold,
              ),
              const SizedBox(width: Space.u8),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  mainAxisSize: MainAxisSize.min,
                  children: <Widget>[
                    Text(
                      'فيه نسخة أحدث',
                      maxLines: 1,
                      overflow: TextOverflow.ellipsis,
                      style: context.typography.meta.copyWith(
                        color: colors.textPrimary,
                        fontWeight: FontWeight.w600,
                      ),
                    ),
                    Text(
                      update.version.isEmpty
                          ? 'اضغط للتحديث'
                          : 'نسخة ${update.version} جاهزة',
                      maxLines: 1,
                      overflow: TextOverflow.ellipsis,
                      style: context.typography.meta
                          .copyWith(color: colors.textSecondary),
                    ),
                  ],
                ),
              ),
              // مرن: على شاشة ١٦٦px الأيقونة + الزرار + علامة الإغلاق
              // كانوا بيفيضوا ٤٠px.
              Flexible(
                child: TextButton(
                  onPressed: () => onOpen(update),
                  style: TextButton.styleFrom(
                    // جوه Row: العرض اللانهائي بيكسر التخطيط.
                    minimumSize: const Size(
                      Sizes.touchTargetMin,
                      Sizes.touchTargetMin,
                    ),
                    padding: const EdgeInsets.symmetric(horizontal: Space.u8),
                    foregroundColor: colors.primary,
                  ),
                  child: const Text(
                    'تحديث',
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                  ),
                ),
              ),
              IconButton(
                tooltip: 'بعدين',
                onPressed: () => onDismiss(update),
                icon: Icon(
                  Icons.close,
                  size: Sizes.iconSm,
                  color: colors.textSecondary,
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}

```

**`lib/features/update/update_gate.dart`**

```dart
import 'dart:async';

import 'package:flutter/material.dart';

import '../../data/app_config_service.dart';
import '../../data/app_update.dart';
import '../../data/update_downloader.dart';
import '../../data/update_installer.dart';
import '../../data/update_notice.dart';
import '../../data/update_prefs.dart';
import '../../data/update_service.dart';
import '../../theme/app_theme.dart';
import 'update_sheet.dart';

/// بوابة التحديث.
///
/// التطبيق مش على متجر، فمفيش تحديث تلقائي. من غير الحتة دي، أي تغيير
/// في الداتابيز بيسيب اللي عنده نسخة قديمة عالق من غير ما يعرف.
///
/// القاعدة:
///   - النسخة اللي السيرفر شايفها غير مسموحة: نافذة إجبارية من غير «بعدين».
///   - غير كده: شريط هادي في قايمة المحادثات، مرة واحدة لكل نسخة، ومش
///     بيفتح نفسه كل مرة التطبيق يفتح.
///   - التنزيل بيبدأ بس لما المستخدم يدوس، وبيكمّل لو النت قطع.
class UpdateGate extends StatefulWidget {
  const UpdateGate({
    super.key,
    required this.child,
    this.configLoader,
    this.buildLoader,
    this.checkLoader,
    this.prefs,
    this.downloader,
    this.installer,
  });

  final Widget child;

  /// للتجربة: بنحقن قارئ الإعدادات ورقم النسخة بدل ما نروح للسيرفر.
  final Future<AppConfig?> Function()? configLoader;
  final Future<int> Function()? buildLoader;

  /// للتجربة: نتيجة الفحص كاملة.
  final Future<UpdateCheck> Function()? checkLoader;

  final UpdatePrefs? prefs;
  final UpdateDownloader? downloader;
  final UpdateInstaller? installer;

  @override
  State<UpdateGate> createState() => UpdateGateState();
}

class UpdateGateState extends State<UpdateGate> {
  bool _checked = false;

  /// النسخة اللي السيرفر شايفها غير مسموحة. بتتعرض كشاشة فوق التطبيق، مش
  /// نافذة: البوابة قاعد فوق الـNavigator، فمفيش showAppDialog تشتغل من هنا.
  AppUpdate? _blocking;

  late final UpdatePrefs _prefs = widget.prefs ?? UpdatePrefs();

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addPostFrameCallback((_) => check());
  }

  Future<UpdateCheck?> _load() async {
    if (widget.checkLoader != null) return widget.checkLoader!();
    if (widget.configLoader != null || widget.buildLoader != null) {
      final config =
          widget.configLoader != null ? await widget.configLoader!() : null;
      final installed =
          widget.buildLoader != null ? await widget.buildLoader!() : 0;
      if (config == null) return UpdateCheck(installedBuild: installed);
      final uri = Uri.tryParse(config.downloadUrl);
      if (!config.outdated(installed) || uri == null) {
        return UpdateCheck(installedBuild: installed, config: config);
      }
      return UpdateCheck(
        installedBuild: installed,
        config: config,
        update: AppUpdate(
          build: config.latestBuild,
          version: config.version,
          downloadUrl: uri,
          notes: config.releaseNotes,
          minSupportedBuild: config.minSupportedBuild,
          verification: UpdateVerification(
            source: UpdateVerificationSource.config,
            sizeBytes: config.sizeBytes,
            sha256: config.sha256,
          ),
        ),
      );
    }
    return UpdateService().check();
  }

  /// بيفحص ويحدّث الشريط. بترجّع نتيجة الفحص عشان الإعدادات تعرضها.
  Future<UpdateCheck?> check({bool force = false}) async {
    if (_checked && !force) return null;
    _checked = true;
    try {
      if (!force && widget.checkLoader == null && !await _prefs.shouldCheck()) {
        // لسه فحصنا قريب — مش بنسأل السيرفر كل مرة التطبيق يفتح.
        return null;
      }
      final result = await _load();
      if (result == null) return null;
      await _prefs.markChecked();
      if (!mounted) return result;

      final update = result.update;
      if (update == null) {
        UpdateNotice.clear();
        return result;
      }

      if (result.blocking) {
        UpdateNotice.set(update);
        if (mounted) setState(() => _blocking = update);
        return result;
      }

      final show = await _prefs.shouldShow(update.build);
      UpdateNotice.set(show ? update : null);
      return result;
    } catch (_) {
      // مفيش معلومات النسخة (بلجن مش متاح أو نت واقف) — منمنعش التطبيق
      return null;
    }
  }

  /// بتفتح شاشة التحديث لنسخة متاحة (من الشريط أو من الإعدادات).
  Future<void> openSheet(AppUpdate update, {bool blocking = false}) async {
    await UpdateSheet.show(
      context,
      update: update,
      blocking: blocking,
      downloader: widget.downloader,
      installer: widget.installer,
      prefs: _prefs,
    );
  }

  @override
  Widget build(BuildContext context) {
    final blocking = _blocking;
    return UpdateGateScope(
      state: this,
      child: Stack(
        children: <Widget>[
          widget.child,
          if (blocking != null)
            Positioned.fill(
              // ReplaceAll: الشاشة الجديدة بتحل محل كل حاجة بـfade 200ms.
              child: TweenAnimationBuilder<double>(
                key: const ValueKey<String>('update-gate-block'),
                tween: Tween<double>(begin: 0, end: 1),
                duration: context.motion.normal,
                curve: context.motion.emphasizedCurve,
                builder: (context, t, child) => Opacity(opacity: t, child: child),
                child: Material(
                color: context.colors.surface,
                child: SafeArea(
                  child: UpdateSheet(
                    update: blocking,
                    blocking: true,
                    embedded: true,
                    downloader: widget.downloader,
                    installer: widget.installer,
                    prefs: _prefs,
                  ),
                ),
              ),
              ),
            ),
        ],
      ),
    );
  }
}

/// الوصول لبوابة التحديث من أي مكان (شاشة الإعدادات مثلًا).
class UpdateGateScope extends InheritedWidget {
  const UpdateGateScope({
    super.key,
    required this.state,
    required super.child,
  });

  final UpdateGateState state;

  static UpdateGateState? maybeOf(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<UpdateGateScope>()?.state;

  @override
  bool updateShouldNotify(UpdateGateScope oldWidget) => false;
}


```

**`lib/data/app_update.dart`**

```dart
/// نسخة جديدة متاحة على السيرفر.
///
/// التطبيق مش على متجر، فالتحديث بيتم جوه التطبيق: بننزّل نفس ملف الـAPK
/// اللي على صفحة الإصدارات، ونتأكد من حجمه وبصمته قبل ما نسلّمه لمثبّت
/// أندرويد. الموديل ده هو اللي بيتنقل بين خدمة القراءة والواجهة.
library;

/// منين عرفنا الحجم والبصمة اللي المفروض تكون في الملف.
enum UpdateVerificationSource {
  /// أعمدة في `app_config` (`download_sha256` / `download_size`).
  config,

  /// بيانات الأصل نفسه من GitHub (digest/size) — متاحة من غير أي تعديل
  /// على قاعدة البيانات.
  github,

  /// ملف `manifest.json` جنب الـAPK في نفس الإصدار.
  manifest,

  /// مفيش مصدر: التطبيق مش هيعرض تنزيل من غير ما يقدر يتحقق.
  none,
}

/// بيانات التحقق المتوقعة للملف.
class UpdateVerification {
  const UpdateVerification({
    required this.source,
    this.sizeBytes,
    this.sha256,
  });

  const UpdateVerification.none()
      : source = UpdateVerificationSource.none,
        sizeBytes = null,
        sha256 = null;

  final UpdateVerificationSource source;
  final int? sizeBytes;

  /// بصمة SHA-256 بحروف صغيرة، أو `null` لو مش منشورة.
  final String? sha256;

  bool get hasSize => sizeBytes != null && sizeBytes! > 0;
  bool get hasHash => sha256 != null && sha256!.length == 64;

  /// نقدر نعرض تنزيل بس لو عندنا على الأقل بصمة أو حجم منشور.
  bool get usable => hasHash || hasSize;
}

/// نسخة متاحة للتنزيل.
class AppUpdate {
  const AppUpdate({
    required this.build,
    required this.version,
    required this.downloadUrl,
    required this.notes,
    required this.minSupportedBuild,
    required this.verification,
  });

  /// رقم البناء المنشور (نفس `latest_build`).
  final int build;

  /// رقم النسخة المعروض، زي `0.3.130` — ممكن يكون فاضي.
  final String version;

  final Uri downloadUrl;
  final String notes;
  final int minSupportedBuild;
  final UpdateVerification verification;

  /// النسخة المثبتة دي مش مسموحة خلاص ومحتاجة تحديث قبل ما تكمل.
  bool blocksInstalled(int installedBuild) =>
      installedBuild < minSupportedBuild && downloadUrl.toString().isNotEmpty;

  /// الملف جاهز للتحقق الكامل (بصمة منشورة).
  bool get verifiable => verification.hasHash;
}

```

**`lib/data/app_config_service.dart`**

```dart
import 'dart:convert';

import 'package:http/http.dart' as http;

import 'package:package_info_plus/package_info_plus.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

/// إعدادات النسخة: بنقراها من السيرفر عشان نقدر نجبر التطبيق القديم يتحدّث.
///
/// التطبيق مش بيتوزّع على متجر، فمفيش تحديث تلقائي. من غير الحتة دي، أي
/// تغيير في قاعدة البيانات بعد ما أصحابك يثبتوا يخليهم عالقين على نسخة قديمة.
class AppConfig {
  const AppConfig({
    required this.minSupportedBuild,
    required this.latestBuild,
    required this.downloadUrl,
    required this.releaseNotes,
    this.version = '',
    this.sizeBytes,
    this.sha256,
  });

  final int minSupportedBuild;
  final int latestBuild;
  final String downloadUrl;
  final String releaseNotes;

  /// رقم النسخة المعروض (`0.3.130`) لو السيرفر بيبعته.
  final String version;

  /// حجم الـAPK المنشور بالبايت، لو العمود موجود.
  final int? sizeBytes;

  /// بصمة SHA-256 للملف المنشور، لو العمود موجود.
  final String? sha256;

  /// النسخة القديمة لازم تتحدّث قبل ما تكمل.
  bool blocks(int build) => build < minSupportedBuild && downloadUrl.isNotEmpty;

  /// فيه نسخة أحدث بس مش إجباري.
  bool outdated(int build) => build < latestBuild;

  /// نفس الصف لكن من غير الحقول اللي مش منشورة.
  AppConfig copyWith({int? sizeBytes, String? sha256, String? version}) =>
      AppConfig(
        minSupportedBuild: minSupportedBuild,
        latestBuild: latestBuild,
        downloadUrl: downloadUrl,
        releaseNotes: releaseNotes,
        version: version ?? this.version,
        sizeBytes: sizeBytes ?? this.sizeBytes,
        sha256: sha256 ?? this.sha256,
      );

  static AppConfig? fromJson(Map<String, dynamic> json) {
    final latest = (json['latest_build'] as num?)?.toInt();
    if (latest == null) return null;
    final hash = (json['download_sha256'] ?? json['sha256']) as String?;
    final size = (json['download_size'] ?? json['size']) as num?;
    return AppConfig(
      minSupportedBuild: (json['min_supported_build'] as num?)?.toInt() ?? 1,
      latestBuild: latest,
      downloadUrl: (json['download_url'] as String?) ?? '',
      releaseNotes: (json['release_notes'] as String?) ?? '',
      version: (json['latest_version'] as String?) ?? '',
      sizeBytes: size?.toInt(),
      sha256: hash == null || hash.isEmpty ? null : hash.toLowerCase(),
    );
  }

  /// نسخة الـfeed اللي بتتقرا في الاختبارات/المحاكي بدل السيرفر.
  ///
  /// فاضية في النسخة اللي بتوصل للمستخدم: القيمة الافتراضية دي بتتبني وقت
  /// الترجمة، فمفيش حاجة تقدر تغيّرها من بره.
  static const String feedOverride = String.fromEnvironment('UPDATE_FEED_URL');

  /// خلاصة آخر نسخة كملف ثابت على الموقع.
  ///
  /// الصف في الداتابيز كان لازم حد يعدّله يدوي مع كل نسخة، ونسي مرة فبقيت
  /// الناس على نسخة قديمة من غير ما تعرف. الملف ده بيتكتب مع النشر نفسه،
  /// فمفيش خطوة يدوية تفوت.
  static const String releaseFeedUrl =
      'https://a01149396122a-gif.github.io/messenger-web/update.json';

  static Map<String, dynamic>? decodeFeed(String body) {
    try {
      final decoded = jsonDecode(body);
      if (decoded is Map<String, dynamic>) return decoded;
      if (decoded is Map) return decoded.cast<String, dynamic>();
    } catch (_) {
      // جسم مش JSON — بنعتبره فشل قراءة مش كارثة.
    }
    return null;
  }
}

class AppConfigService {
  AppConfigService({
    SupabaseClient? client,
    http.Client? httpClient,
    Future<String> Function()? feedLoader,
  })  : _client = client,
        _http = httpClient ?? http.Client(),
        _feedLoader = feedLoader;

  final SupabaseClient? _client;
  final http.Client _http;
  final Future<String> Function()? _feedLoader;

  SupabaseClient get client => _client ?? Supabase.instance.client;

  /// رقم نسخة التطبيق المثبتة حاليًا.
  Future<int> installedBuild() async {
    final info = await PackageInfo.fromPlatform();
    return int.tryParse(info.buildNumber) ?? 0;
  }

  Future<AppConfig?> load() async {
    if (AppConfig.feedOverride.isNotEmpty) return _loadOverride();
    AppConfig? fromDb;
    try {
      final row =
          await client.from('app_config').select().eq('id', 1).maybeSingle();
      if (row != null) fromDb = AppConfig.fromJson(row);
    } catch (_) {
      // لو الجدول مش موجود أو النت واقف، منمنعش التطبيق من الشغل
    }
    final fromFeed = await _loadReleaseFeed();
    if (fromDb == null) return fromFeed;
    if (fromFeed == null) return fromDb;
    // الأحدث هو اللي بيحكم: الصف اليدوي ممكن يكون قديم، والملف بيتكتب
    // تلقائي مع كل نشر.
    if (fromFeed.latestBuild > fromDb.latestBuild) {
      return fromFeed.copyWith(
        sizeBytes: fromDb.sizeBytes,
        sha256: fromDb.sha256,
      );
    }
    return fromDb;
  }

  /// ملف آخر نسخة على الموقع — بيفشل بهدوء لو النت واقف أو الملف مش موجود.
  Future<AppConfig?> _loadReleaseFeed() async {
    try {
      final body = await _fetchText(Uri.parse(AppConfig.releaseFeedUrl));
      if (body.isEmpty) return null;
      final json = AppConfig.decodeFeed(body);
      if (json == null) return null;
      final config = AppConfig.fromJson(json);
      if (config == null || config.downloadUrl.isEmpty) return null;
      return config;
    } catch (_) {
      return null;
    }
  }

  Future<AppConfig?> _loadOverride() async {
    try {
      final body = _feedLoader != null
          ? await _feedLoader()
          : await _fetchText(Uri.parse(AppConfig.feedOverride));
      if (body.isEmpty) return null;
      final json = AppConfig.decodeFeed(body);
      return json == null ? null : AppConfig.fromJson(json);
    } catch (_) {
      return null;
    }
  }

  Future<String> _fetchText(Uri uri) async {
    final response = await _http.get(uri, headers: const <String, String>{
      'Accept': 'application/json',
    });
    if (response.statusCode != 200) return '';
    return response.body;
  }
}

```

**`lib/data/update_notice.dart`**

```dart
import 'package:flutter/foundation.dart';

import 'app_update.dart';

/// مكان مشترك بين بوابة التحديث وشاشة المحادثات.
///
/// البوابة بتحط النسخة المتاحة هنا، وقايمة المحادثات بتعرض شريط هادي لو
/// فيه حاجة. الإشعار مش نافذة بتقفل التطبيق: بيتقفل من نفسه ومنرجعش
/// نعرضه لنفس النسخة غير بعد ٣ أيام (لو المستخدم أجّل).
class UpdateNotice {
  UpdateNotice._();

  static final ValueNotifier<AppUpdate?> available =
      ValueNotifier<AppUpdate?>(null);

  static void set(AppUpdate? update) => available.value = update;

  static void clear() => available.value = null;
}

```

## ٦) قاعدة البيانات: الرسائل + القراءة

**`supabase/000a_schema.sql`**

```sql
create table if not exists public.messages (
  id         uuid primary key default gen_random_uuid(),
  chat_id    uuid not null references public.chats (id) on delete cascade,
  sender_id  uuid not null references auth.users (id),
  seq        bigint not null,
  content    text not null,
  type       text not null default 'text' check (type in ('text', 'image', 'system')),
  created_at timestamptz not null default now(),
  edited_at  timestamptz,
  deleted_at timestamptz,                       -- حذف ناعم: مفيش DELETE حقيقي
  constraint messages_content_len check (char_length(content) between 1 and 4000),
  constraint messages_chat_seq_unique unique (chat_id, seq)
);

-- توكنات الإشعارات (FCM) لكل جهاز
create table if not exists public.device_tokens (
  user_id    uuid not null references auth.users (id) on delete cascade,
  token      text not null,
  platform   text not null default 'android',
  updated_at timestamptz not null default now(),
  primary key (user_id, token)
);

-- جدول النشاط: بيتكتب فيه صف كل كام ساعة عشان المشروع المجاني ما يتوقفش
```

**`supabase/patch_062_read_receipts.sql`**

```sql
-- Server-side receipts: private unread progress is independent of shared receipts.
-- Confirm exact live view definition and access rules in staging before applying.
begin;

create table if not exists private.settings_read_progress (
  chat_id uuid not null,
  user_id uuid not null,
  seq bigint not null check (seq >= 0),
  primary key(chat_id, user_id),
  foreign key(chat_id, user_id) references public.chat_members(chat_id, user_id) on delete cascade
);
alter table private.settings_read_progress enable row level security;
revoke all on private.settings_read_progress from public, anon, authenticated;

create or replace function private.settings_receipts_on(p_owner uuid)
returns boolean language sql stable security definer set search_path = '' as $$
  select coalesce((select read_receipts from public.privacy_settings where user_id = p_owner), false);
$$;
revoke all on function private.settings_receipts_on(uuid) from public, anon, authenticated;

create or replace function public.mark_read(p_chat uuid, p_seq bigint)
returns bigint language plpgsql security definer set search_path = '' as $$
declare
  viewer uuid := (select auth.uid());
  capped bigint;
  prior bigint;
  shared bigint;
  enabled boolean;
begin
  if viewer is null then raise exception 'not signed in'; end if;
  if not public.is_allowed(viewer) then raise exception 'invite_required'; end if;
  select c.seq, m.last_read_seq into capped, shared
    from public.chats c join public.chat_members m on m.chat_id = c.id
   where c.id = p_chat and m.user_id = viewer for update of m;
  if not found then raise exception 'not a member'; end if;
  -- Serializes writes with privacy toggles so a committed off setting wins.
  select s.read_receipts into enabled from public.privacy_settings s
    where s.user_id = viewer for share;
  select r.seq into prior from private.settings_read_progress r where r.chat_id = p_chat and r.user_id = viewer;
  prior := greatest(coalesce(prior,0), coalesce(shared,0));
  capped := least(capped, greatest(coalesce(p_seq,0),0));
  if capped <= prior then return prior; end if;
  insert into private.settings_read_progress(chat_id,user_id,seq) values (p_chat,viewer,capped)
    on conflict (chat_id,user_id) do update set seq = excluded.seq;
  if enabled is true then
    update public.chat_members set last_read_seq = capped where chat_id = p_chat and user_id = viewer;
  end if;
  return capped;
end;
$$;
revoke all on function public.mark_read(uuid,bigint) from public, anon, authenticated;
grant execute on function public.mark_read(uuid,bigint) to authenticated;

-- Preserve safe column grants and revoke raw reads of the shared counter.
do $$
declare cols text;
begin
  select string_agg(quote_ident(attname), ', ' order by attnum) into cols
    from pg_catalog.pg_attribute
   where attrelid = 'public.chat_members'::regclass and attnum > 0 and not attisdropped
     and attname <> 'last_read_seq'
     and has_column_privilege('authenticated', 'public.chat_members', attname, 'select');
  revoke select on public.chat_members from public, anon, authenticated;
  revoke select(last_read_seq), update(last_read_seq) on public.chat_members from public, anon, authenticated;
  if cols is not null then execute 'grant select (' || cols || ') on public.chat_members to authenticated'; end if;
  if has_column_privilege('authenticated', 'public.chat_members', 'last_read_seq', 'select')
    or has_column_privilege('authenticated', 'public.chat_members', 'last_read_seq', 'update') then
    raise exception 'Unexpected inherited receipt privileges: reconcile before deployment';
  end if;
end $$;
```
