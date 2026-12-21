# مفتاح تطبيق «رسايل» — المستند المرجعي الوحيد

> **لمين المستند ده:** أي مساعد ذكاء اصطناعي (جيمناي أو غيره) هيبني أو يعدّل أو يطوّر في تطبيق «رسايل».
> اقرأه كله قبل أول سطر كود. لو حاجة في المستند اتعارضت مع اللي انت فاكره، المستند هو الصح.
> ولو حاجة مش موجودة هنا، **متبدعش**: اسأل صاحب المشروع.

---

## المحتويات

| القسم | فيه إيه |
|---|---|
| ٠) الحقائق الأساسية | الفرع، النسخة، إصدار Flutter، القاعدة الذهبية |
| ١) الخريطة | كل مجلد في `lib` ووظيفته + الملفات المهمة |
| ٢) المعمارية | الحالة، طبقة البيانات، Supabase، الريل تايم، التخزين، الإشعارات |
| ٣) `design_tokens.dart` | كل التوكنز بأسمائها وقيمها (الألوان، الخطوط، المسافات، الاستدارات، المقاسات، الظلال، الحركة) |
| ٤) إضافة شاشة | خطوات مرقّمة بالملفات اللي تتلمس |
| ٥) التشغيل والاختبار | الأوامر، اللقطات، بناء الويب والـAPK، الوركفلوات |
| ٦) قواعد إلزامية | RTL، الأرقام، 48، ممنوع مكتبة جديدة، ممنوع رقم سايب |
| ٧) أخطاء حصلت فعلًا | ١٢ غلطة بدليلها من الكوميتات، وممنوع تتكرر |
| ٨) الملفات المتجمّدة | ملكك / دمج فوقه / ممنوع + الفروع والـPRs الشغالة |
| ٩) التسليم | شكل الباتش، الرسالة، وتشيك ليست قبل «خلصت» |
| ١٠) تناقضات وأسئلة مفتوحة | ٥ حاجات لازم تتأكد منها قبل ما تلمسها |

---

## ٠) الحقائق الأساسية قبل أي حاجة

| البند | القيمة |
|---|---|
| الريبو | `a01149396122a-gif/messenger` (private) |
| الفرع الشغّال | `integration/next` |
| الكوميت اللي المستند ده متقري منه | `8c602f0a60be866fbf3743240f712146d6306a64` |
| نسخة التطبيق | `0.3.139+158` (في `pubspec.yaml`) |
| نوع المشروع | Flutter + Dart، تطبيق أندرويد/ويب، واجهة عربية RTL |
| عدد الملفات في الفرع | ١٠٦٩ ملف (منهم ٢٣٦ ملف Dart في `lib` و١٩٢ ملف تست) |
| إصدار Flutter المثبت في CI | `3.50.3` — قناة `stable` (ملف `.github/workflows/test.yml`) |
| إصدار Dart المطلوب | `>=3.4.0 <4.0.0` (من `pubspec.yaml`) |
| Java / Android SDK في CI | JDK 17 / Android SDK 37 |
| اسم الحزمة في الكود | `messenger` (يعني الاستيراد: `package:messenger/...`) |
| اسم التطبيق الظاهر للمستخدم | «رسايل» (`appBranding.appName`) |

**قاعدة ذهبية:** كل رقم أو لون أو مدة حركة أو مسافة في الواجهة **لازم** تيجي من `lib/theme/design_tokens.dart`
أو من الثيم. مفيش رقم سايب في أي شاشة. `test/design_lint_test.dart` بيفشل البوابة لو حد كتب واحد.

---

## ١) الخريطة: كل مجلد ووظيفته

### ١.١ جذر المشروع

| المجلد/الملف | وظيفته |
|---|---|
| `lib/` | كود التطبيق كله (Dart). تفاصيله تحت. |
| `test/` | كل الاختبارات (١٩٢ ملف `*_test.dart`) + اللقطات المرجعية في `test/shots/` و`test/audit/` (٢٤٨ صورة PNG). |
| `supabase/` | SQL قاعدة البيانات: `000a_schema.sql` + `patch_001` … `patch_109` + `functions/` (Deno edge functions). **الباتشات بأثر رجعي:** النص الموجود هو اللي اتشغّل فعلًا على القاعدة الحية. |
| `relay/` | ريليه الإشعارات: Node + Firebase Admin (`server.js`). الداتابيز بتناديه وهو بيبعت FCM. |
| `web/` | غلاف الويب: `index.html`، `sw.js` (service worker)، `manifest.json`. |
| `assets/` | الخطوط (`fonts/cairo`، `fonts/noto_naskh`)، الملصقات (`stickers/fluent`)، الأصوات (`sounds/`). |
| `tool/` | `deploy_web.sh` — نشر نسخة الويب على gh-pages. |
| `tools/` | سكربتات بناء/CI: `ci_config.py`، `ci_patch_android.py`، `e2e/` (سكربتات محاكي). |
| `android/` | مشروع أندرويد جاهز في الريبو (مش بيتولّد وقت البناء). |
| `.github/workflows/` | ١٢ وركفلو: `test.yml`، `build-apk.yml`، `apk-arm64.yml`، `android-release.yml`، `android-e2e.yml`، `applock-check.yml`، `applock-e2e.yml`، `backup-db.yml`، `keep-alive.yml`، `perf-android.yml`، `update-e2e.yml`، `tmp-update-goldens.yml`. |
| `DESIGN-HANDOFF.md` | دليل طبقة التصميم (نسخة إنجليزية مختصرة من قسم ٣ هنا). |
| `INTEGRATION-PLAN.md` | خطة دمج الفروع في `integration/next` وترتيبها. |
| `README.md` | دليل التشغيل والنشر (فيه تفاصيل السيرفر والنسخ الاحتياطي). |
| `SECURITY.md` / `SECURITY-PRELAUNCH.md` | ملاحظات أمنية قبل النشر. |

### ١.٢ مجلدات `lib/` بالتفصيل

| المجلد | عدد الملفات | وظيفته | أمثلة ملفات مهمة |
|---|---|---|---|
| `lib/` (الجذر) | 4 | نقطة البداية وتجميع التطبيق وإعدادات الاتصال. | `main.dart` (تهيئة Supabase/Firebase/الإعدادات ثم `runApp`)، `app.dart` (`MessengerApp` + `AuthGate`)، `supabase_config.dart` (URL + anon key)، `firebase_options.dart` |
| `lib/config/` | 2 | أعلام الميزات وإعدادات OAuth. | `features.dart`، `oauth.dart` |
| `lib/data/` | 106 | **طبقة البيانات كلها**: الشبكة، السيرفر، التخزين، الكاش، الطابور، الخدمات. الشاشات مبتلمسش Supabase مباشرة. | `chat_repository.dart` (الواجهة)، `supabase_chat_repository.dart` (التنفيذ)، `auth_service.dart`، `outbox.dart` + `outbox_flusher.dart`، `user_realtime.dart`، `media_service.dart` + `media_storage.dart`، `notification_service.dart`، `push_service.dart`، `app_settings.dart`، `ar_text.dart`، `perf_log.dart` |
| `lib/data/models/` | 9 | موديلات البيانات (كلاس واحد لكل نوع). | `message.dart`، `chat_summary.dart`، `app_user.dart`، `status.dart`، `chat_wallpaper.dart`، `privacy_settings.dart`، `profile_card.dart`، `reply_snapshot.dart`، `avatar_update.dart` |
| `lib/design/` | 4 | **طبقة التصميم العليا**: البريستات، الحركة، الأرقام، تكبير الخط. | `app_design.dart` (`AppDesign`، `appBranding`، `activeDesign`، الخلفيات)، `app_motion.dart` (`AppPageRoute`، `showAppSheet`، `showAppDialog`)، `numerals.dart` (`Ar.digits` وأخواتها)، `app_text_scale.dart` |
| `lib/theme/` | 5 | **التوكنز والثيم**: القيم البصرية نفسها. | `design_tokens.dart` (الأهم)، `app_theme.dart` (الباليتات + `ThemeData`)، `chat_colors.dart` (ألوان المحادثة)، `status_tokens.dart` (ألوان الحالات)، `arabic_material_localizations.dart` (نصوص Material بالعربي) |
| `lib/widgets/` | 6 | ودجتس مشتركة قديمة/عامة. | `app_empty_state.dart`، `chat_list_skeleton.dart`، `video_surface.dart`، `platform_view_slot*.dart` |
| `lib/widgets/design/` | 17 | **مكتبة مكوّنات التصميم**: كل شاشة بتبني عليها. | `design_library.dart` (البرميل)، `app_button.dart`، `app_card.dart`، `app_field.dart`، `app_header.dart`، `chat_row.dart`، `empty_state.dart`، `list_section.dart`، `message_bubble.dart`، `pressable.dart`، `offline_strip.dart`، `swipe_to_reply.dart`، `collapse_away.dart`، `collapsible_bar.dart`، `pulse_dot.dart`، `bubble_enter.dart`، `gallery/design_gallery_page.dart` |
| `lib/features/` | 82 | **الشاشات**، كل مجال في مجلد. | تحت بالتفصيل |
| `lib/dev/` | 1 | أدوات قياس تطويرية. | `media_bench.dart` (بيشتغل بـ`--dart-define=MEDIA_BENCH=1` بس) |

### ١.٣ مجلدات `lib/features/`

| المجلد | العدد | فيه إيه |
|---|---|---|
| `auth/` | 5 | `sign_in_screen.dart`، `profile_setup_screen.dart`، `forgot_password_sheet.dart`، `new_password_screen.dart`، `invite_code_dialog.dart` |
| `chats/` | 2 | `chat_list_screen.dart` (قائمة المحادثات، ~٢٢٨٣ سطر)، `starred_screen.dart` (المحفوظات) |
| `chat/` | 26 | `chat_screen.dart` (~٧١٥٤ سطر — أكبر ملف في المشروع)، `media_gallery_screen.dart`، `media_viewer.dart`، `media_preview_screen.dart`، `media_send_sheet.dart`، `video_bubble.dart`، `video_player_screen.dart`، `voice_waveform.dart`، `sticker_picker_sheet.dart`، `sticker_import_sheet.dart`، `search_messages_sheet.dart`، `chat_wallpaper_sheet.dart`، `chat_wallpaper_layer.dart`، `chat_doodle_painter.dart`، `group_info_screen.dart`، `forward_picker.dart`، `share_target_picker.dart`، `link_preview_card.dart`، `mention_text.dart`، `cached_media_image.dart`، `chat_photo_avatar.dart`، `chat_snack.dart`، `media_size_note.dart`، `media_io_*.dart` |
| `calls/` | 13 | `call_screen.dart`، `call_service.dart`، `call_kit_service.dart`، `call_ringer.dart`، `call_navigator.dart`، `call_foreground_guard.dart`، `call_history_screen.dart`، `call_diagnostics_screen.dart`، `call_models.dart`، `call_repository.dart`، `call_network.dart`، `call_button.dart` |
| `settings/` | 12 | `settings_screen.dart`، `settings_widgets.dart` (الهيدر والصفوف والحقول المشتركة)، `appearance_screen.dart`، `account_settings_screen.dart`، `privacy_settings_screen.dart`، `privacy_contacts_screen.dart`، `notifications_settings_screen.dart`، `chats_settings_screen.dart`، `data_storage_screen.dart`، `app_lock_settings_screen.dart`، `chat_text_scale.dart`، `help_screen.dart` |
| `status/` | 9 | `status_tray.dart`، `status_viewer_screen.dart`، `status_composer_screen.dart`، `status_ring.dart`، `status_image.dart`، `status_reaction_bar.dart`، `status_viewers_sheet.dart`، `status_delete_dialog.dart`، `status_report_sheet.dart` |
| `profile/` | 5 | `profile_screen.dart`، `avatar_crop_screen.dart`، `change_username_dialog.dart`، `blocked_users_screen.dart`، `delete_account_screen.dart` |
| `update/` | 3 | `update_gate.dart`، `update_banner.dart`، `update_sheet.dart` (بوابة التحديث) |
| `permissions/` | 3 | `permissions_screen.dart`، `permission_prompt.dart`، `battery_prompt.dart` |
| `lock/` | 2 | `app_lock_gate.dart`، `lock_screen.dart` (قفل التطبيق) |
| `common/` | 2 | `user_avatar.dart`، `highlighted_text.dart` |

### ١.٤ الملفات اللي هتفتحها أكتر من غيرها

| الملف | ليه |
|---|---|
| `lib/theme/design_tokens.dart` | كل القيم البصرية (قسم ٣). |
| `lib/widgets/design/design_library.dart` | المكوّنات الجاهزة قبل ما تكتب ودجت جديد. |
| `lib/design/app_motion.dart` | `appPageRoute` / `showAppSheet` / `showAppDialog` — التنقل والحركة. |
| `lib/design/numerals.dart` | `Ar.digits` / `Ar.clock` / `Ar.date` / `Ar.duration` — الأرقام العربية-الهندية. |
| `lib/widgets/design/app_header.dart` | `AppHeader` — الهيدر الوحيد في التطبيق. |
| `lib/features/settings/settings_widgets.dart` | `SettingsAppBar`، `SettingsTile`، `ArabicCountedField` — نمط الشاشات الإعدادية. |
| `lib/features/settings/account_settings_screen.dart` | أقرب مثال كامل لشاشة إعدادات بسيطة (~٢٨٠ سطر). |
| `lib/features/chats/chat_list_screen.dart` | مثال لشاشة كبيرة فيها بيانات وريل تايم وحالات. |
| `test/design_lint_test.dart` | القواعد اللي بتفشل البوابة. |
| `test/fake_repository.dart` | الريبو المزيف اللي أي تست جديد بيستخدمه. |
| `test/all_screens_shots_test.dart` | مكان تسجيل لقطة أي شاشة جديدة. |
---

## ٢) المعمارية: إزاي الأجزاء بتتكلم مع بعض

### ٢.١ الطبقات (من فوق لتحت)

```
الشاشة (lib/features/**)
   ↓ بتاخد ChatRepository / StatusRepository / AuthService بالكونستراكتور
طبقة البيانات (lib/data/**)
   ↓ عميل supabase_flutter (REST + Realtime) / B2 عبر HTTP / SharedPreferences
السيرفر (Supabase Postgres + RLS + RPC + Edge Functions) + Backblaze B2 + relay الإشعارات
```

**القاعدة الحاكمة:** الشاشة عمرها ما بتنادي `Supabase.instance` مباشرة. أي قراءة أو كتابة بتعدّي من
`ChatRepository`. السبب مكتوب في `lib/data/chat_repository.dart`: «الشاشات مبتعرفش Supabase خالص —
عشان تقدر تبدّل الطبقة دي لو حبيت»، وكمان الاختبارات بتمرر `FakeRepository` بدلها.

### ٢.٢ إدارة الحالة — إيه المستخدم فعلًا

**مفيش مكتبة إدارة حالة** (لا Provider ولا Riverpod ولا Bloc). اللي موجود:

| النوع | إزاي | أمثلة |
|---|---|---|
| حالة الشاشة | `StatefulWidget` + `setState` | `ChatListScreen`، `ChatScreen`، `SettingsScreen` |
| حالة عامة للقراءة | `ValueNotifier` / `ChangeNotifier` + `ValueListenableBuilder` | `AppSettings.instance`، `ThemeModeService.instance.mode`، `AppLockService.instance.locked`، `activePreset`، `activeDesign` |
| تدفقات أحداث | `Stream` / `StreamController.broadcast` | `UserRealtime.instance.messages/calls/receipts`، `NetworkStatus.instance.changes`، `StatusRepository.watchFeed()` |
| كاش محلي | كلاس Singleton بيرجع البيانات بسرعة قبل السيرفر | `LocalMessageStore` (آخر ١٠٠ رسالة)، `ChatListCache`، `ProfileCache`، `DraftStore`، `AvatarStore`، `ChatWallpaperStore` |
| طابور بدون نت | `Outbox` + `OutboxFlusher` | رسالة بتتكتب محليًا بحالة `sending` وتتفلش لما الشبكة ترجع |

`main.dart` بتحمّل الحالة العامة **قبل** أول إطار (`ThemeModeService.load()`، `AppSettings.load()`،
`AppLockService.load()`) عشان الشاشة ما تفتحش بقيمة افتراضية وتنطّ بعدين.

### ٢.٣ طبقة البيانات

- **الواجهة:** `lib/data/chat_repository.dart` — كلاس `abstract class ChatRepository` فيه ~٨٠ ميثود، مقسّمة:
  - بروفايل: `getProfile`، `findByUsername`، `isUsernameFree`، `claimUsername`، `changeUsername`، `usernameChangedAt`
  - دعوات وجهات اتصال: `redeemInvite`، `createInvite`، `matchContacts`، `setMyPhoneHash`
  - أفاتار: `publicAvatarPath`، `updateAvatarPath`، `watchAvatarUpdates`
  - محادثات: `loadChats`، `loadChat`، `createDirectChat`، `createGroupChat`، `renameChat`، `leaveChat`، `clearChat`
  - رسايل: `refreshRecent`، `sendMessage`، `deleteMessage`، `messagePreview`، `myStarredMessages`، `pinMessage`/`unpinMessage`/`pinnedMessages`
  - علامات: `markRead`، `markDelivered`، `fetchReadCeiling`، `fetchCeilings`، `markUnread`
  - إشارات: `typingSignals`، `sendTypingSignal`، `readReceiptSignals`، `deliveryReceiptSignals`، `disappearingSignals`، `watchReactionChanges`، `watchPinnedChanges`
  - خصائص محادثة: `setChatMute`، `setChatPin`، `setChatArchived`، `setChatDisappearing`، `setChatPhoto`، `loadChatFlags`
  - حظر وخصوصية: `blockUser`/`unblockUser`/`myBlockedIds`، `loadPrivacySettings`/`savePrivacySettings`، `profileCard`
  - حضور: `touchLastSeen`، `lastSeenOf`
  - ريل تايم: `isRealtimeConnected`، `ensureChatChannelSubscribed`، `isChatChannelSubscribed`
- **التنفيذ:** `lib/data/supabase_chat_repository.dart` (~٢٠٨٤ سطر) — استعلامات + `rpc(...)` + إدارة القنوات.
- **الحالات البديلة:** `StatusRepository` + `SupabaseStatusRepository` (الحالات/الستوري)، `AuthService` (دخول/خروج/استرجاع).
- **الاختبارات:** `test/fake_repository.dart` و`test/fake_status_repository.dart` — تنفيذ في الذاكرة، **بدون أي شبكة**.

### ٢.٤ السيرفر: Supabase

- **الجداول الأساسية** (من `supabase/000a_schema.sql`): `profiles`، `chats`، `chat_members`، `messages`،
  `device_tokens`، `activity_pings`، وبعدها `message_reactions` (patch_015)، `allowed_emails`/`invites` (patch_008)،
  `message_receipts`، `saved_messages`، `statuses` + `status_views` (patch_037)، `chat_wallpapers`، `private.push_config`،
  `private.phone_hashes`، `private.app_secrets`.
- **الأمان:** كل قراءة وكتابة عليها سياسة RLS، وكل السياسات بتستخدم `(select auth.uid())` (بتتقيّم مرة واحدة مش لكل صف).
  تعديل العضوية والأدوار عن طريق دوال `SECURITY DEFINER` بس. في `supabase/test_rls.sql` اختبار يدوي لـ١١ حالة صلاحيات.
- **الـ RPC** (المستخدمة فعليًا في الكلاينت، من `supabase_chat_repository.dart`):
  `create_direct_chat`, `create_group_chat`, `add_chat_member`, `remove_chat_member`, `set_member_role`, `chat_role`,
  `mark_read`, `mark_unread`, `mark_delivered`, `chat_read_ceiling`, `chat_delivery_ceiling`, `chat_presence`,
  `send_typing`, `touch_last_seen`, `my_chat_flags`, `set_chat_mute`, `set_chat_pin`, `set_chat_archived`,
  `set_chat_disappearing`, `set_chat_description`, `set_chat_wallpaper`, `clear_chat`,
  `claim_username`, `change_username`, `username_change_status`, `redeem_invite`, `create_invite`,
  `match_contacts`, `set_my_phone_hash`, `clear_my_phone_hash`, `my_phone_linked`,
  `toggle_reaction`, `star_message`, `unstar_message`, `my_starred_messages`, `my_pinned_messages`,
  `message_preview`, `search_messages`, `search_messages_in_chat`, `delete_my_messages`,
  `register_device_token`, `unregister_device_token`, `list_blocked_users`, `list_privacy_contacts`,
  `add_privacy_contact`, `readable_profile_card`.
- **الترتيب:** الجداول بتبني بالترتيب `000a` → `000b` → `patch_001` … بالترتيب الرقمي (التفاصيل في `supabase/README.md`).
  `patch_014` **إلزامي**: من غيره كل إدخال رسالة بيفشل بـ`permission denied for sequence messages_revision_seq`.
- **الباتشات بأثر رجعي:** كلها اتطبقت على القاعدة الحية قبل ما تتضاف للريبو، والنص الموجود هو اللي اتشغّل فعلًا.
  أي تغيير سكيما جديد يتكتب كملف مرقّم **قبل** ما يتشغّل، والملف يتكوميت زي ما هو.
- **`seq` مش `created_at`:** كل محادثة ليها عدّاد `seq` بيتزوّد داخل تريجر بياخد قفل على صف المحادثة (`chats.seq`)،
  فترتيب الرسايل والـpagination مش بيتلخبطوا. التطبيق **مش قادر يكتب `seq`** (صلاحية العمود مسحوبة منه).
- **`chat_list`:** view بيرجّع صف المحادثة جاهز للقائمة (آخر رسالة، عدد غير المقروء، مثبت/مكتوم/مؤرشف…).

### ٢.٥ الريل تايم

- **Broadcast مش `postgres_changes`.** تريجر على `messages` بيبعت على topic اسمه `chat:<uuid>`، والصلاحية على
  `realtime.messages` متحددة بـRLS (الأعضاء بس).
- **القناة خاصة إجباريًا:** `RealtimeChannelConfig(private: true)` — من غير الخاصية دي RLS مش بتتطبّق
  وأي حد يعرف uuid المحادثة يقدر يشترك ويسمع.
- **الـpayload إشارة بس:** `{chat_id, seq, event}` — مفيش نص ولا محتوى. الشاشة بتقرأ الصف بنفسها
  (`SELECT ... where seq = N`)، فRLS بتتحقق على كل قراءة.
- **قنوات المستخدم:** `user:<uid>` (في `lib/data/user_realtime.dart`) — أحداث `message_changed`، `call_changed`،
  `delivery_receipt`، `read_receipt`. مالك الاشتراك الوحيد؛ الإشعارات والقايمة والمكالمات بياخدوا منه.
- **قناة الحضور:** `presence:<chat>` (`lib/data/chat_presence_channel.dart`) مع بديل `last_seen`.
- **إدارة العمر:** الشاشة بتقفل قناتها لما تروح للخلفية وتفتحها لما ترجع وبتعيد جلب آخر ٣٠ رسالة مع الفتح.
  قناة المحادثة بتتقفل مع الشاشة، عشان كده علامات القراءة بتتسمع من قناة المستخدم كمان.
- **قائمة المحادثات مش مشتركة في ريل تايم:** بتتحدّث كل ٢٠ ثانية وهي مفتوحة (أرخص من ٥٠ قناة).

### ٢.٦ التخزين (الميديا)

- الميديا **مش** في Supabase Storage: الصور/الفيديو/الملفات/الصوت على **Backblaze B2**، والقراءة بلينك مؤقت (١٥ دقيقة).
- **الرفع ٣ خطوات:** `media-upload-url` (presigned) → رفع مباشر لـB2 → `media-verify` (الدالة بتتأكد من الحجم في B2
  نفسه قبل ما تسمح ببعت الرسالة). ملفات الدوال في `supabase/functions/media-upload-url|media-verify|media-read-url|media-cleanup|media-delete`.
- **الحدود:** صور لحد ١٠ ميجا (بتتضغط في التطبيق على عرض ١٠٨٠ وجودة ٦٥)، فيديو لحد ٥٠ ميجا.
- **القراءة:** B2 الأول، ولو المسار مش موجود بترجع لباكِت Supabase (عشان الميديا القديمة تفضل ظاهرة).
- **التنظيف:** `private.post_media_delete` + `cleanup_expired_statuses` + sweep ساعي لليتامى.
- الكود في الكلاينت: `lib/data/media_service.dart`، `media_storage.dart`، `media_cache.dart`، `image_compressor.dart`.

### ٢.٧ الإشعارات

```
رسالة تتخزن → تريجر pg_net → relay على سيرفرك (relay/server.js) → FCM → الموبايل
```

- **data-only:** الـpayload فيه `chat_id` و`sender_id` و`seq` بس — مفيش نص رسالة ولا عنوان على شاشة القفل.
- الريليه بيقرأ الرسالة من الداتابيز بنفسه (مش بيثق في الـpayload)، بيستثني الكاتب، **بيستثني أي حد نشط في آخر
  ٣٠ ثانية** (`profiles.last_seen_at`)، وبيسقّف ٥ إشعارات لنفس الشخص من نفس المحادثة في الدقيقة، وبيمسح التوكنات الميتة.
- **الكلاينت:** `lib/data/notification_service.dart` (قنوات محلية + فتح المحادثة من الإشعار)، `push_service.dart`
  (توكن FCM + التوجيه)، `push_payload.dart` (شكل الـpayload)، `notified_log.dart` (منع التكرار)،
  `notification_privacy.dart` (حزمة محلية في `packages/notification_privacy`).
- **الويب:** الإشعار بيطلع من `web/sw.js`، والدوس عليه بيرجع للتطبيق عبر `web_notification_open.dart`.
- البديل: `supabase/functions/push/index.ts` لو مش عايز تحط حاجة على سيرفر.

### ٢.٨ الإقلاع والسيناريوهات الحرجة

ترتيب `main.dart` (مهم لو بتضيف خدمة جديدة — حطها في مكانها الصح):

1. `PerfLog.beginBoot` + قياس أول إطار (`cold_start`)
2. `WidgetsFlutterBinding.ensureInitialized()`
3. Firebase (لو مظبوط): `initializeApp` → `onBackgroundMessage` → `CrashReporting.init()`
4. `Supabase.initialize(url, publishableKey)`
5. `NotificationService.instance.init()` + ربط `onOpenChat`
6. `listenForNotificationClicks()` (ويب)
7. edge-to-edge + أشرطة شفافة
8. `ThemeModeService.load()` → `AppSettings.load()` → `AppLockService.load()`
9. `runApp(const MessengerApp())`

`app.dart` بيلف كل الشاشات بـ: `Directionality(rtl)` → `AppTextScale` → `CallScreenHost` → `AppLockGate` → `UpdateGate`.
`AuthGate` بيقرر: تسجيل دخول / استكمال بروفايل / قائمة محادثات، ومعاه `appRouteObserver` (المحادثة بتعرف امتى هي قدام
المستخدم) و`callNavigatorKey` (شاشة المكالمة).

**بدون نت:** `NetworkStatus` (نسخة ويب/موبايل) + `Outbox` (طابور على ملف JSON على الموبايل، وSharedPreferences على الويب)
+ `offline_strip.dart` (شريط أعلى الشاشة) + `offline_error.dart` (رسائل الخطأ بالعربي).

**الأداء:** `PerfLog` (علامات `[perf]` في logcat)، و`--dart-define=PERF_TRACE=true` في وركفلو `perf-android.yml`.

**المكالمات (١:١ صوت):** `flutter_webrtc` + `flutter_callkit_incoming`، و`call_service.dart` بيدير الحالة،
و`call_foreground_guard.dart` بيشغّل خدمة أمامية طول المكالمة بس، و`supabase/functions/ice-servers` بيوزّع ICE.
---

## ٣) `design_tokens.dart` — كل التوكنز بأسمائها وقيمها

> **ده أهم جزء في المستند.** أي قيمة بصرية بتتكتب في شاشة، البوابة (`test/design_lint_test.dart`) بترفضها.
> الملفات المسموح ليها تكتب أرقام هي `lib/theme/` و`lib/design/` بس.

### ٣.١ الخطوط — `AppFonts` و`ChatHeaderMetrics`

```dart
AppFonts.family          = 'Cairo'            // خط الواجهة (مشحون في assets/fonts/cairo)
AppFonts.chatNaskh       = 'NotoNaskhArabic'  // خط شاشة المحادثة بس
AppFonts.iconFamily      = 'MaterialIcons'    // عيلة الأيقونات (للرسّامين)
AppFonts.fallback        = ['Noto Sans Arabic','Noto Naskh Arabic','Segoe UI','Arial','sans-serif']
AppFonts.withChatFont(ThemeData) // بيرجّع ثيم بخط المحادثة
```

`ChatHeaderMetrics` (مقاسات هيدر المحادثة):

| التوكن | القيمة |
|---|---|
| `barHeight` | 56 |
| `avatar` | 40 |
| `titleWeight` | `FontWeight.w600` |
| `titleSize` | 18 |
| `subtitleSize` | 13 |
| `subtitleGap` | `Space.u2` (2) |
| `actionIcon` | `Sizes.iconLg` (24) |
| `actionTapTarget` | `Sizes.touchTargetMin` (48) |
| `edgePadding` | `Space.u12` (12) |
| `avatarGap` | `Space.u12` (12) |
| `backGap` | `Space.u4` (4) |

### ٣.٢ الألوان — `AppColors` (٥٣ مفتاح لكل باليت)

أربع باليتات: `emeraldLight` / `emeraldDark` / `oceanLight` / `oceanDark` في `lib/theme/app_theme.dart`.
`activePreset` بيحدد النشطة (الافتراضي `ThemePreset.emerald`)، والوضع الافتراضي **داكن**.

| المفتاح | emerald light | emerald dark | ocean light | ocean dark |
|---|---|---|---|---|
| `surface` | `#F5F7F6` | `#0B141A` | `#F4F7FB` | `#0B1220` |
| `chatCanvas` | `#EAE6DF` | `#0D1820` | `#E6EDF5` | `#0E172A` |
| `card` | `#FFFFFF` | `#111B21` | `#FFFFFF` | `#111C30` |
| `border` | `#849089` | `#5F6B72` | `#7F8C9D` | `#5A6B80` |
| `textPrimary` | `#111B21` | `#E9EDEF` | `#0F172A` | `#EBF1F8` |
| `textSecondary` | `#37444C` | `#B1BDC5` | `#334155` | `#B3C2D6` |
| `textDisabled` | `#57636B` | `#8696A0` | `#556270` | `#8496AE` |
| `primary` | `#006B58` | `#25D3B0` | `#1D4ED8` | `#60A5FA` |
| `onPrimary` | `#FFFFFF` | `#06201B` | `#FFFFFF` | `#081B33` |
| `success` | `#166534` | `#4ADE80` | `#166534` | `#4ADE80` |
| `onSuccess` | `#FFFFFF` | `#052E16` | `#FFFFFF` | `#052E16` |
| `danger` | `#B42318` | `#F87171` | `#B42318` | `#F87171` |
| `onDanger` | `#FFFFFF` | `#2B0808` | `#FFFFFF` | `#2B0808` |
| `warning` | `#92400E` | `#FBBF24` | `#92400E` | `#FBBF24` |
| `onWarning` | `#FFFFFF` | `#291A02` | `#FFFFFF` | `#291A02` |
| `bubbleIncomingBg` | `#FFFFFF` | `#202C33` | `#FFFFFF` | `#1A2740` |
| `bubbleIncomingText` | `#111B21` | `#E9EDEF` | `#0F172A` | `#EBF1F8` |
| `bubbleIncomingMeta` | `#33424A` | `#9BAAB3` | `#334155` | `#9FB1CA` |
| `bubbleIncomingLink` | `#006B58` | `#25D3B0` | `#1D4ED8` | `#93C5FD` |
| `bubbleOutgoingBg` | `#D9FDD3` | `#005C4B` | `#DBEAFE` | `#1E3A5F` |
| `bubbleOutgoingText` | `#111B21` | `#F2FAF7` | `#0F172A` | `#F0F6FC` |
| `bubbleOutgoingMeta` | `#1F2B24` | `#CBE3DC` | `#334155` | `#BFD3EC` |
| `bubbleOutgoingLink` | `#004D40` | `#99F6E4` | `#1E40AF` | `#93C5FD` |
| `tickSent` | `#5F6F68` | `#9FD3C4` | `#334155` | `#BFD3EC` |
| `tickDelivered` | `#3C5348` | `#E6FBF3` | `#334155` | `#BFD3EC` |
| `tickRead` | `#0169A6` | `#7FD8FF` | `#1D4ED8` | `#7DD3FC` |
| `storyRingUnseen` | `#006B58` | `#25D3B0` | `#1D4ED8` | `#60A5FA` |
| `storyRingSeen` | `#6E7B82` | `#5C6C75` | `#64748B` | `#5C6F8A` |
| `storyRingCloseFriends` | `#6D28D9` | `#C4B5FD` | `#6D28D9` | `#C4B5FD` |
| `storyLiveBadge` | `#B42318` | `#F87171` | `#B42318` | `#F87171` |
| `storyLiveText` | `#FFFFFF` | `#2B0808` | `#FFFFFF` | `#2B0808` |
| `unreadBadgeBg` | `#006B58` | `#25D3B0` | `#1D4ED8` | `#60A5FA` |
| `unreadBadgeText` | `#FFFFFF` | `#06201B` | `#FFFFFF` | `#081B33` |
| `unreadBadgeMutedBg` | `#5A676F` | `#8696A0` | `#475569` | `#8496AE` |
| `unreadBadgeMutedText` | `#FFFFFF` | `#0B141A` | `#FFFFFF` | `#0B1220` |
| `skeletonBase` | `#C8D1CB` | `#26333B` | `#C3CDDA` | `#243250` |
| `skeletonHighlight` | `#E4E9E6` | `#35454F` | `#E2E9F1` | `#32425F` |
| `shadowColor` | `#0B141A` | `#000000` | `#0F172A` | `#000000` |
| `onMedia` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |
| `mediaScrim` | أسود α 0.40 | أسود α 0.55 | أسود α 0.40 | أسود α 0.55 |
| `scrim` | أسود α 0.40 | أسود α 0.55 | أسود α 0.40 | أسود α 0.55 |
| `mediaScrimSoft` | أسود α 0.20 | أسود α 0.20 | أسود α 0.20 | أسود α 0.20 |
| `mediaScrimStrong` | أسود α 0.65 | أسود α 0.70 | أسود α 0.65 | أسود α 0.70 |
| `onMediaSoft` | أبيض α 0.16 | أبيض α 0.16 | أبيض α 0.16 | أبيض α 0.16 |
| `onMediaBorder` | أبيض α 0.30 | أبيض α 0.30 | أبيض α 0.30 | أبيض α 0.30 |
| `onMediaDim` | أبيض α 0.70 | أبيض α 0.70 | أبيض α 0.70 | أبيض α 0.70 |
| `dangerOnMedia` | `#FFB3B3` | `#FFB3B3` | `#FFB3B3` | `#FFB3B3` |
| `mediaCanvas` | `#111815` | `#111815` | `#111815` | `#111815` |
| `callCanvas` | `#0B141A` | `#0B141A` | `#0B1220` | `#0B1220` |

**أربعة ألوان مش ثابتة — بتتحسب في `_withTints` من الباليت نفسها:**

| المفتاح | إزاي بيتحسب |
|---|---|
| `selectedRowBg` | `primary` بشفافية 8% (فاتح) / 14% (غامق) فوق `surface` |
| `unreadHighlightBg` | `primary` بشفافية 10% (فاتح) / 16% (غامق) فوق `surface` |
| `pressedOverlay` | `textPrimary` بشفافية 6% (فاتح) / 10% (غامق) |
| `hoverOverlay` | `textPrimary` بشفافية 4% (فاتح) / 6% (غامق) |

**قاعدة الاختبار:** كل الباليتات لازم يكون عندها نفس المفاتيح بالظبط، وكل الألوان معتمة (alpha = 1) ما عدا
الستائر (`scrim`, `mediaScrim*`, `onMedia*`). الاختبار ده في `test/theme/design_tokens_test.dart` وكمان بيتحقق
إن كل زوج نص/خلفية ≥ 4.5:1.

### ٣.٣ الخطوط والنصوص — `AppTypography` (١٥ نمط)

| النمط | fontSize | weight | height |
|---|---|---|---|
| `displayTitle` | 26 | w700 | 1.45 |
| `pageTitle` | 21 | w700 | 1.45 |
| `sectionHeader` | 15 | w700 | 1.50 |
| `chatTitle` | 17 | w600 | 1.50 |
| `body` | 15.5 | w400 | 1.70 |
| `bodyStrong` | 15.5 | w600 | 1.70 |
| `message` | 16 | w400 | 1.65 |
| `subtitle` | 14 | w400 | 1.60 |
| `meta` | 12.5 | w500 | 1.45 |
| `badge` | 11.5 | w700 | 1.30 |
| `button` | 15 | w600 | 1.40 |
| `dialogTitle` | 19 | w600 | 1.45 |
| `listTitle` | 16.5 | w500 | 1.50 |
| `caption` | 12.5 | w400 | 1.50 |
| `overline` | 10 | w600 | 1.30 |

في الشاشة: `context.texts.<MaterialName>` (TextTheme) أو `context.typography.<style>`.
النصوص اللي جوه المحادثة: `context.chatMessageText` (16) و`context.chatMetaText` (11.5) — بيمشّوا عيلة خط المحادثة.

### ٣.٤ ألوان المحادثة — `AppChatColors` (`lib/theme/chat_colors.dart`)

مشتقة من `AppColors` عن طريق `AppChatColors.from(colors, brightness:)`، وموجودة كـThemeExtension:
`chatBackground`، `incomingBubble`، `outgoingBubble`، `incomingText`، `outgoingText`، `secondaryText`،
`incomingTime`، `outgoingTime`، `statusSent`، `statusDelivered`، `statusRead`، `dateChipBg`، `dateChipText`،
`quoteInBg`، `quoteInBar`، `quoteInSender`، `quoteInBody`، `quoteOutBg`، `quoteOutBar`، `quoteOutSender`،
`quoteOutBody`، `reactionBg`، `reactionBorder`، `reactionText`، `reactionSelectedBg`، `reactionSelectedBorder`،
`reactionSelectedText`، `topBarBg`، `inputBarBg`، `barDivider`، `inputFieldBg`، `inputFieldBorder`، `inputIcon`،
`sendBtnBg`، `sendBtnIcon`، `topBarIcon`، `online`.
الوصول: `AppChatColors.of(context).<name>` (بيدوّر في الثيم الأول، ولو مش موجود بيرجع باليت emerald).

### ٣.٥ ألوان الحالات — `StatusTokens` (`lib/theme/status_tokens.dart`)

مشتقة من `AppColors` هي كمان (فبتتبع البريست). **مش** مسجّلة في `ThemeData.extensions`؛ بتتقرأ بـ`statusTokensOf(context)`.
في نفس الملف: `statusBackgroundColors` (٨ ألوان HEX لخلفيات الحالة النصية) و`statusBackgroundGradient(color)` و`statusDarkBackgrounds`.
⚠️ في قايمة تانية لخلفيات الحالة في `lib/design/app_design.dart` اسمها `appStatusBackgrounds` (٥ ألوان). قبل أي تعديل في
خلفيات الحالة اتأكد أي قايمة `status_composer_screen.dart` بتقرا فعلًا، ومتعدّلش واحدة وتنسى التانية.
### ٣.٦ المسافات — `Space`

شبكة ٢ نقطة، والقيم اللي موجودة فعلًا:

| التوكن | القيمة | | التوكن | القيمة | | التوكن | القيمة |
|---|---|---|---|---|---|---|---|
| `Space.u0` | 0 | | `Space.u12` | 12 | | `Space.u40` | 40 |
| `Space.u1` | 1 | | `Space.u13` | 13 | | `Space.u48` | 48 |
| `Space.u2` | 2 | | `Space.u14` | 14 | | `Space.u64` | 64 |
| `Space.u3` | 3 | | `Space.u16` | 16 | | `Space.u72` | 72 |
| `Space.u4` | 4 | | `Space.u18` | 18 | | `Space.u88` | 88 |
| `Space.u6` | 6 | | `Space.u20` | 20 | | `Space.u108` | 108 |
| `Space.u8` | 8 | | `Space.u22` | 22 | | `Space.u120` | 120 |
| `Space.u10` | 10 | | `Space.u24` | 24 | | `Space.u140` | 140 |
|  |  | | `Space.u28` | 28 | |  |  |
|  |  | | `Space.u32` | 32 | |  |  |

### ٣.٧ الاستدارات — `Radii`

`r1_5` = 1.5 · `r2` = 2 · `r4` = 4 · `r6` = 6 · `r8` = 8 · `r10` = 10 · `r11` = 11 · `r12` = 12 · `r13` = 13 ·
`r16` = 16 · `r18` = 18 · `r20` = 20 · `r22` = 22 · `r24` = 24 · `r28` = 28 · `r32` = 32 · `pill` = 999

للعمل الجديد استخدم `r12`/`r16`؛ الأرقام الفردية (11، 13، 1.5) موجودة بس لأنها اتعملت كده من الأول.

### ٣.٨ المقاسات — `Sizes`

| التوكن | القيمة | التوكن | القيمة |
|---|---|---|---|
| `iconXs` | 16 | `avatarSm` | 40 |
| `iconSm` | 18 | `avatarMd` | 52 |
| `iconMd` | 20 | `avatarLg` | 64 |
| `iconLg` | 24 | `listTileMinHeight` | 76 |
| `iconXl` | 28 | `unreadBadgeMin` | 22 |
| `iconXxl` | 32 | `storyRingWidth` | 2.5 |
| `tickIcon` | 16 | `storyRingGap` | 2 |
| `tickIconInline` | 11 | `dividerThickness` | 0.8 |
| `tickIconState` | 12 | `bubbleTailWidth` | 8 |
| `touchTargetMin` | **48** | `bubbleTailHeight` | 10 |
| `borderWidth` | 1 | `messageMaxWidthFraction` | 0.78 |
| `focusBorderWidth` | 2 | `ringSpread` | 2 |
| `sendButton` | 48 | `textShadowBlur` | 6 |
| `avatarChatHeader` | 36 | `textShadowOffset` | `Offset(0, 2)` |
| `callAvatarSize` | 120 | `progressBarHeight` | 3 |
| `callButtonSize` | 64 | `pinnedBarMinHeight` | 48 |
| `recordingDotSize` | 10 | `sheetHandleWidth` | 40 |
| `sheetHandleHeight` | 4 | `stickerTileMin` | 88 |
| `wallpaperPreviewHeight` | 108 | `waveformBarWidth` | 3 |
| `waveformBarGap` | 2 | `waveformMaxHeight` | 28 |
| `messageGapSameSender` | 2 | `messageGapDifferentSender` | 10 |
| `doodleCell` | 38 | `doodleAccentCell` | 19 |
| `doodleGlyphMin` | 18 | `doodleGlyphRange` | 10 |
| `doodleDotRadius` | 1.3 | `doodleAccentGlyph` | 6 |
| `doodleAlphaLight` | 0.08 | `doodleAlphaDark` | 0.04 |
| `doodleAlphaCustom` | 0.065 |  |  |

### ٣.٩ الشفافية — `Opacities`

`a04` 0.04 · `a05` 0.05 · `a06` 0.06 · `a065` 0.065 · `a08` 0.08 · `a10` 0.10 · `a12` 0.12 · `a14` 0.14 ·
`a16` 0.16 · `a25` 0.25 · `a28` 0.28 · `a35` 0.35 · `a40` 0.40 · `a45` 0.45 · `a54` 0.54 · `a55` 0.55 ·
`a60` 0.60 · `a80` 0.80

ممنوع `withOpacity(0.45)` أو `withValues(alpha: 0.45)` في شاشة — استخدم `Opacities.a45`.

### ٣.١٠ أعراض التخطيط — `Layout`

| التوكن | القيمة | الاستخدام |
|---|---|---|
| `maxWidthForm` | 460 | أقصى عرض نموذج (دخول/تسجيل) |
| `maxWidthList` | 720 | أقصى عرض عمود قايمة (إعدادات/جهات اتصال) |
| `maxWidthChat` | 860 | أقصى عرض عمود المحادثة |
| `maxWidthSheet` | 560 | أقصى عرض شيت سفلي أو حوار |
| `bubbleMaxWidthWide` | 520 | سقف عرض الفقاعة على الشاشات العريضة |
| `webBreakpointMedium` | 600 | فاصل الموبايل/تابلت |
| `webBreakpointWide` | 960 | فاصل الديسكتوب |
| `webBreakpoints` | `[600, 960]` | القايمة الكاملة |
| `swipeReplyThreshold` | 64 | حد السحب اللي بيفعّل الرد |
| `textScaleCompactThreshold` | 1.6 | فوق النسبة دي التخطيط بيتحول للمضغوط |

### ٣.١١ الظلال — `AppShadows`

`AppShadows.fromColor(shadowColor, isDark:)` بيبني أربع قوايم:

| التوكن | القيمة |
|---|---|
| `none` | `[]` |
| `card` | color = shadowColor α **0.06** (فاتح) / **0.28** (غامق) · blur 6 · offset (0,2) |
| `floating` | color = shadowColor α **0.12** (فاتح) / **0.40** (غامق) · blur 14 · offset (0,6) |
| `bubble` | color = shadowColor α **0.08** (فاتح) / **0.25** (غامق) · blur 2 · offset (0,1) |

الوصول: `context.shadows.card|floating|bubble|none`. ممنوع تكتب `BoxShadow` في شاشة.

### ٣.١٢ الحركة — `AppMotion`

`AppMotion.base`:

| التوكن | القيمة | الاستخدام |
|---|---|---|
| `fast` | 120ms | ضغطات، fade صغير |
| `normal` | 200ms | انتقال صفحات وشيتات وفقاعات |
| `slow` | 320ms | حركات أكبر، تبديل الثيم |
| `skeleton` | 1200ms | لوب الـshimmer |
| `standardCurve` | `Curves.easeInOutCubic` | الافتراضي |
| `emphasizedCurve` | `Curves.easeOutCubic` | دخول، إرسال |
| `decelerateCurve` | `Curves.fastOutSlowIn` | استقرار |
| `enterCurve` | `Curves.easeOutCubic` (افتراضي الحقل) | دخول |
| `storyText` | 5s | مدة عرض حالة نصية |
| `storyImage` | 7s | مدة عرض حالة صورة/فيديو |
| `pulse` | 900ms | نبضة خفيفة (نقطة «متصل») |
| `callPulse` | 1600ms | نبضة زر المكالمة الواردة |
| `highlightHold` | 600ms | تمييز بعد القفز لرسالة |
| `toastHold` | 2500ms | بقاء التوست |
| `staggerStep` | 20ms | الفرق بين عنصر والتالي |
| `popCurve` | `Cubic(0.34, 1.56, 0.64, 1.0)` | ظهور مفاجئ |
| `exitCurve` | `Cubic(0.4, 0, 1, 1)` | خروج |
| `pressedScale` | 0.97 | تصغير العنصر وهو مضغوط |
| `stripHold` | 2500ms | ثبات الشريط الداخلي |
| `locked` | false | مفتاح القفل |

`AppMotion.disabled`: كل المدد صفر وكل المنحنيات `Curves.linear` و`pressedScale` = 1 و`locked` = true.
`AppMotion.durations` و`.curves` بيرجّعوا كل المدد والمنحنيات للاختبار.

منحنيان عامّان بره الكلاس: `motionExitCubic` = `Cubic(0.4, 0, 1, 1)`، `motionPopCubic` = `Cubic(0.34, 1.56, 0.64, 1)`.

**قفل الحركة من مكان واحد:** `setMotionEnabled(false)` في `lib/design/app_design.dart`، أو `motionEnabled: false`
على البريست. الشاشات بتقرا `motionLocked` قبل أي لوب في الخلفية.

### ٣.١٣ الـThemeExtensions والوصول المختصر

`AppTheme.build()` بيسجّل: `AppChatColors`، `StatusTokens`، `AppColors`، `AppTypography`، `AppSpacing`،
`AppRadii`، `AppShadows`، `AppSizes`، `AppMotion`.

| الاختصار | بيرجّع |
|---|---|
| `context.colors` | `AppColors` (ولو مش مسجّل: باليت emerald حسب الوضع) |
| `context.texts` | `TextTheme` (متولّد من `AppTypography`) |
| `context.typography` | `AppTypography` |
| `context.spacing` | `AppSpacing` (`xs`=4، `sm`=8، `md`=12، `lg`=16، `xl`=24، `xxl`=32) |
| `context.radii` | `AppRadii` (`xs`=4، `sm`=8، `md`=12، `lg`=16، `xl`=20، `bubble`=18، `bubbleTail`=4، `pill`=999) |
| `context.shadows` | `AppShadows` |
| `context.sizes` | `AppSizes` |
| `context.motion` | `AppMotion` |
| `context.chatMessageText` | نمط نص الرسالة (16) بعيلة خط المحادثة |
| `context.chatMetaText` | نمط سطر الوقت (11.5) بعيلة خط المحادثة |

الاختصارات دي مكتوبة في `extension AppTokensContext on BuildContext` آخر `design_tokens.dart`، وكلها **بترجع قيم
افتراضية** لو الودجت اترسم بره الثيم (حوار مخصص أو شجرة اختبار) بدل ما تقع.

### ٣.١٤ هوية التطبيق والبريستات — `lib/design/app_design.dart`

```dart
appBranding = AppBranding(
  appName: 'رسايل',
  tagline: 'محادثة بينك وبين أصحابك',
  logoAsset: null,                 // لو موجود: 'assets/branding/logo.png'
  logoIcon: Icons.chat_bubble_rounded,
);

appImageSettings = AppImageSettings(
  messageImageWidth: 1080, compressionQuality: 65, avatarWidth: 512,
  bubbleMaxWidthFraction: 0.78, wallpaperMaxWidth: 1600, wallpaperQuality: 80,
);

appStatusBackgrounds = [0xFFFF7B7B, 0xFFFFD166, 0xFF7BD1A6, 0xFF8AB6FF, 0xFFC9A7FF];
```

| البريست | light | dark |
|---|---|---|
| `appDesigns['emerald']` (الافتراضي) | `AppTheme.emeraldLight` | `AppTheme.emeraldDark` |
| `appDesigns['ocean']` | `AppTheme.oceanLight` | `AppTheme.oceanDark` |

كل بريست = `AppDesign(id, branding, light, dark, typography, spacing, radii, shadows, sizes, motion, images, motionEnabled)`.
`activeDesign` هو `ValueNotifier<AppDesign>`، و`activeMotion` و`motionLocked` بيقروا منه.

**خلفيات المحادثة بيانات مش رسم:** `appWallpaperPresetsLight` و`appWallpaperPresetsDark` (١٠ لكل واحدة) من نوع
`ChatWallpaper` بأنواع `WallpaperKind.inherit|solid|gradient|doodle` (+ صورة محلية يختارها المستخدم).
`lib/features/chat/chat_wallpaper_layer.dart` بيرسم أي قيمة، فإضافة خلفية = سطر واحد في القايمة.

`AppLogo` ودجت بياخد `branding` وحجم (افتراضي 40) وبيرسم `logoAsset` أو `logoIcon`.
---

## ٤) إزاي تضيف شاشة جديدة — خطوات مرقّمة

### الخطوة ١: مكان الملف

`lib/features/<المجال>/<اسم>_screen.dart` — مجال موجود في `lib/features/` (settings, profile, chat, chats, status,
calls, auth, permissions, lock, update). شاشة جديدة في مجال جديد = مجلد جديد بنفس النمط.
ممنوع تحط شاشة في `lib/data/` أو `lib/widgets/`.

### الخطوة ٢: هيكل الشاشة

```dart
import 'package:flutter/material.dart';
import '../../theme/design_tokens.dart';
import '../../design/app_motion.dart';
import '../../design/numerals.dart';
import '../../widgets/design/design_library.dart';

class MyNewScreen extends StatelessWidget {
  const MyNewScreen({super.key, required this.title});
  final String title;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: context.colors.surface,
      appBar: AppHeader(
        title: title,
        onBack: () => Navigator.of(context).maybePop(),
        actions: <AppHeaderAction>[
          AppHeaderAction(
            icon: Icons.info_outline,
            tooltip: 'معلومات',
            onPressed: () {},
          ),
        ],
      ),
      body: ListView(
        padding: const EdgeInsets.symmetric(vertical: Space.u8),
        children: <Widget>[ /* ... */ ],
      ),
    );
  }
}
```

- **الهيدر:** `AppHeader` (في `lib/widgets/design/app_header.dart`) — ارتفاعه `AppHeader.height` (56)، وممكن تاخده
  كـ`PreferredSizeWidget` مباشرة. فيه: `title`, `subtitle`, `titleIcon`, `onBack`, `avatar`/`avatarWidget`/`initials`,
  `isOnline`, `onTitleTap`, `actions` (`AppHeaderAction`)، `trailingWidgets`, `leading`, `search`
  (`AppHeaderSearch`)، `scale`, `showDivider`, `animateTitle`.
  للشاشات الإعدادية: `SettingsAppBar(title)` بيلبس `AppHeader` جوه، فمفيش نسخة تانية.
- **ممنوع** تعمل `AppBar` من عندك أو تنسخ الهيدر.

### الخطوة ٣: استخدم المكوّنات الجاهزة قبل ما تكتب ودجت

من `lib/widgets/design/design_library.dart`:

| المكوّن | التوقيع المهم |
|---|---|
| `AppButton` | `label`, `onPressed`, `variant` (`filled`/`outlined`/…), `icon`, `loading`, `expanded`, `autofocus` |
| `AppCard` | `child` (كارت بحدود واستدارة من التوكنز) |
| `AppField` | حقل إدخال موحّد (محاذاة `start`، لون من الثيم) |
| `AppHeader` | الهيدر (فوق) |
| `ListSection` | `title`, `children`, `actionLabel`, `onAction`, `padding` — مجموعة بنود بفاصل رفيع |
| `EmptyState` | `icon`, `title`, `description`, `actionLabel`, `onAction`, `isError` |
| `ChatRow` | صف محادثة في القائمة |
| `MessageBubble` | فقاعة رسالة |
| `Pressable` | تغليف أي عنصر بتأثير ضغط من التوكنز |
| `OfflineStrip` | شريط «مفيش نت» |
| `SwipeToReply` | سحب للرد |
| `CollapsibleBar` / `CollapseAway` / `PulseDot` / `BubbleEnter` | عناصر متحركة جاهزة |

وفي الإعدادات (`lib/features/settings/settings_widgets.dart`): `SettingsAppBar`، `SettingsSectionLabel`،
`SettingsCard`، `SettingsTile(icon:, title:, subtitle:, value:, onTap:, showChevron:, compact:)`،
`SettingsSwitchTile`، `SettingsRadioTile<T>`، `ArabicCountedField` (حقل بعدّاد عربي)، `SettingsScrollFade`،
`DesktopSettingsBody`، `destructiveTextButton`.

### الخطوة ٤: كل قيمة من التوكنز، وكل رقم بالعربي-الهندي

```dart
// صح
padding: const EdgeInsets.all(Space.u16),
borderRadius: BorderRadius.circular(Radii.r16),
color: context.colors.primary,
style: context.texts.titleMedium,
duration: context.motion.normal,
curve: context.motion.standardCurve,
text: 'آخر ظهور ${Ar.clock(lastSeen)}',

// غلط (البوابة بتفشل)
padding: const EdgeInsets.all(16),
color: const Color(0xFF006B58),
fontSize: 14,
duration: const Duration(milliseconds: 200),
curve: Curves.easeInOut,
text: 'آخر ظهور ${lastSeen.hour}:${lastSeen.minute}',
```

`Ar` من `lib/design/numerals.dart`: `Ar.digits(String)`، `Ar.number(num)`، `Ar.clock(DateTime)` («١٠:٢٤»)،
`Ar.dayMonth(DateTime)` («٢/١»)، `Ar.date(DateTime)` («٢/١/٢٠٢٦»)، `Ar.duration(Duration)` («٠١:٠٥» أو «١:٠٢:٠٣»).

### الخطوة ٥: التنقل والشيتات والحوارات

```dart
Navigator.of(context).push(appPageRoute((_) => const MyNewScreen(title: 'جديد')));      // افتراضي 0.12
Navigator.of(context).push(appChatPageRoute((_) => ChatScreen(...)));                    // المحادثة 0.16
Navigator.of(context).push(appVerticalPageRoute((_) => StatusComposerScreen(...)));      // من تحت
Navigator.of(context).push(appScalePageRoute((_) => VideoPlayerScreen(...)));            // تكبير
Navigator.of(context).push(appFadePageRoute((_) => UpdateGate(...)));                    // fade

await showAppSheet<void>(
  context: context,
  scrollBody: true,        // لو محتوى الشيت أطول من الشاشة
  builder: (_) => const MySheet(),
);

await showAppDialog<void>(
  context: context,
  builder: (_) => AlertDialog(title: Text('متأكد؟'), actions: [...]),
);
```

- `showAppSheet` بيسقّف الارتفاع على **٩٠٪** من الشاشة وبياخد مدد/منحنيات من `context.motion`.
  `scrollBody: true` بيلف المحتوى في `SingleChildScrollView` — **استخدمه في أي شيت فيه قايمة طويلة**،
  و**متعملوش** لو جواه `ListView` بتسكرول لوحدها (تمرير جوه تمرير).
- ممنوع `showModalBottomSheet` مباشرة أو `MaterialPageRoute`.
- السحب للرجوع من الحرف الرائد شغّال جوه `AppPageRoute` نفسه.

### الخطوة ٦: سجّل الشاشة في اللقطات المرجعية

في `test/all_screens_shots_test.dart` فيه `Map<String, Widget Function()> screens` بمفاتيح زي `'s_settings'`،
وبيتولّد لكل شاشة لقطتين (`light` و`dark`). ضيف مفتاح جديد:

```dart
's_mynew': () => const MyNewScreen(title: 'جديد'),
```

ولو الشاشة فيها أنيميشن متكرر، ضيف مفتاحها في `animated` عشان اللقطة تتاخد بعد ما الحركة تستقر.
الشاشات اللي ليها ملف لقطات خاص بيها (`*_shots_test.dart`) بتتسجل في ملفها.

### الخطوة ٧: تست سلوكي

ملف جديد في `test/<اسم>_test.dart`. النمط:

```dart
testWidgets('الشاشة بتعرض الحالة الفاضية', (tester) async {
  SharedPreferences.setMockInitialValues(<String, Object>{});
  tester.view.physicalSize = const Size(412, 915);   // مقاس تليفون
  tester.view.devicePixelRatio = 1.0;
  addTearDown(tester.view.reset);

  await tester.pumpWidget(MaterialApp(
    theme: AppTheme.dark(),
    home: Directionality(
      textDirection: TextDirection.rtl,
      child: MyNewScreen(title: 'جديد'),
    ),
  ));
  await tester.pumpAndSettle();
  expect(find.text('مفيش حاجة هنا'), findsOneWidget);
});
```

- البيانات من `test/fake_repository.dart` / `test/fake_status_repository.dart` — مفيش شبكة في التستات.
- **متستخدمش `DateTime.now()` في أي fake** (كسر اللقطات، شوف قسم ٧).
- أي مؤقت (Timer/AnimationController/Stream) لازم يتقفل في `dispose` أو في `addTearDown`.

### الخطوة ٨: لو الشاشة محتاجة بيانات جديدة

1. ضيف الميثود في `lib/data/chat_repository.dart` (الواجهة).
2. نفّذها في `lib/data/supabase_chat_repository.dart` (استعلام أو `rpc`).
3. نفّذها في `test/fake_repository.dart` (عشان كل التستات تفضل شغالة).
4. لو محتاج سكيما/دالة جديدة: ملف `supabase/patch_NNN_*.sql` جديد (وقسم ٨ بيمنعك تلمس السكيما من غير تنسيق).

### الخطوة ٩: شغّل البوابات

شوف قسم ٥ — **مش تسليم** قبل ما كلها تنجح.

---

## ٥) إزاي تشغّل وتختبر

### ٥.١ الإعداد

```bash
git clone git@github.com:a01149396122a-gif/messenger.git
cd messenger
git checkout integration/next
flutter --version          # لازم 3.50.3 stable — نفس نسخة CI
flutter pub get
```

بيانات Supabase في `lib/supabase_config.dart` (URL + anon/publishable key). **عمرك ما تحط `service_role`
في التطبيق** — مكانه الوحيد أسرار السيرفر.

### ٥.٢ الأوامر اليومية

```bash
flutter analyze --no-fatal-infos --no-fatal-warnings   # لازم 0 errors
flutter test --reporter compact                        # كل التستات
flutter test test/design_lint_test.dart                # مفيش قيمة بصرية في شاشة
flutter test test/numerals_test.dart                   # أرقام عربية-هندية بس
flutter test test/no_custom_fonts_test.dart            # مفيش عيلة خط في شاشة
flutter test test/theme/                               # كل مفاتيح الباليت + التباين 4.5:1
flutter test test/touch_target_audit_test.dart         # كل هدف لمس ≥ 48×48
flutter test test/all_screens_shots_test.dart          # الشاشات لسه بتتبني وبتطابق اللقطات
```

### ٥.٣ اللقطات المرجعية (goldens)

- مكانها: `test/shots/*.png` و`test/audit/*.png` (٢٤٨ صورة).
- التوليد:

```bash
flutter test test/all_screens_shots_test.dart --update-goldens
flutter test test/settings_shots_test.dart --update-goldens
flutter test test/audit_shots_test.dart --update-goldens
```

- **قاعدة حديدية:** التوليد بنسخة Flutter مختلفة عن **3.50.3** بيطلع صور مختلفة والبوابة بتفشل على أي جهاز.
  الوركفلو `.github/workflows/tmp-update-goldens.yml` بيثبّت 3.50.3 وبيرفع اللقطات كـartifact.
- **متجدّدش لقطة قبل ما تبص على الفرق بنفسك.** أي فرق لازم يكون مقصود ومفهوم (تغيير نص، تغيير تصميم)،
  ومش فرق تخطيط أو عنصر اختفى.
- لقطات في `test/audit/` بتخص تدقيق الأزرار الميتة (`test/audit/dead_controls_walk_test.dart`).

### ٥.٤ اختبارات المتصفح

٣ ملفات معمولها `@TestOn('browser')` ومش بتشتغل على VM (exit 79) — لازم:

```bash
flutter test --platform chrome test/web_enter_test.dart
```

### ٥.٥ البناء

```bash
# APK (arm + arm64 في ملف واحد)
flutter build apk --release --target-platform android-arm,android-arm64

# ويب
flutter build web --release --base-href /messenger-web/
```

⚠️ **تناقض معروف:** `README.md` بيقول إن `--no-web-resources-cdn` إجباري، لكن `tool/deploy_web.sh`
(الأحدث، ومكتوب فيه «اتعلمناها بالطريقة الصعبة») **بيمنع** الفلاج ده: النسخة المحلية من canvaskit سابت
شاشة المحادثة سودا (الكانفس بيرسم صفر بكسل) والتحميل الأول بقى ٩٠ ثانية بدل ١٠. اتبع `deploy_web.sh`.

النشر: `tool/deploy_web.sh` بيرفض يشتغل إلا لو `HEAD` مطابق لـ`origin/main`، وبيحط رقم البناء في
`index.html` و`sw.js` لكسر الكاش، وبيطبع `sha256` للباندل.

### ٥.٦ الأداء والاختبار على جهاز

- `perf-android.yml` بيبني APK نسخة release لـx86_64 على محاكي ويقيس: إقلاع، فتح شات، إرسال، سكرول، ذاكرة.
  التطبيق بيطبع علامات `[perf]` في logcat لأن البناء بيتعمل بـ`--dart-define=PERF_TRACE=true`.
  بيتشغّل بـ`workflow_dispatch` أو push على `perf/trigger.txt`.
- `tools/e2e/*.py` سكربتات محاكي (boot_measure، call_demo، android_e2e، set_defer).
- `--dart-define=MEDIA_BENCH=1` بيشغّل `lib/dev/media_bench.dart` (قياس، مش نسخة مستخدم).

### ٥.٧ الوركفلوات اللي بتحكم

| الوركفلو | بيشتغل إمتى | بيعمل إيه |
|---|---|---|
| `test.yml` | push على `integration/next` أو PR (لو المسار `lib/**` أو `test/**` أو pubspec) | `flutter analyze` + `flutter test` على Flutter 3.50.3 |
| `build-apk.yml` | يدوي أو tag `v*` | analyze + test كبوابات (مش `|| true`) ثم APK |
| `apk-arm64.yml` / `android-release.yml` | حسب الإصدار | نسخ أندرويد |
| `perf-android.yml` | يدوي أو push على `perf/trigger.txt` | قياس أداء على محاكي |
| `tmp-update-goldens.yml` | يدوي | توليد اللقطات بـ3.50.3 ورفعها كـartifact |
| `backup-db.yml` | كل أحد ٣:١٧ ص UTC + يدوي | `pg_dump` وحفظه artifact ٩٠ يوم |
| `keep-alive.yml` | كل ٦ ساعات | نبضة نشاط للمشروع |
| `applock-check.yml` / `applock-e2e.yml` / `android-e2e.yml` / `update-e2e.yml` | حسب الحاجة | فحوص ميزات على جهاز/محاكي |
---

## ٦) قواعد إلزامية — ومعاها الاختبار اللي بيفرضها

| # | القاعدة | مين بيفرضها |
|---|---|---|
| ١ | **RTL من أول يوم.** ممنوع `left`/`right` في التخطيط: استخدم `EdgeInsetsDirectional`، `start`/`end`، `AlignmentDirectional`، `PositionedDirectional`. الشاشة بتلف في `Directionality(textDirection: TextDirection.rtl)` في `app.dart`، فمتحتاجش تلفها بنفسك. | مراجعة + لقطات + `test/header_narrow_test.dart` وأمثاله |
| ٢ | **أرقام عربية-هندية (٠١٢٣٤٥٦٧٨٩) في كل نص للمستخدم.** ممنوع `hour.toString()` أو `DateFormat` أو أي تحويل أرقام بره `lib/design/numerals.dart`. اللاتيني مسموح للتقني بس (رقم تليفون، كود تحقق، رقم إصدار، امتداد ملف، دقة فيديو) وبسطر معلَّم `// numerals-lint: ok (السبب)`. وممنوع `%` — استخدم `٪`. | `test/numerals_test.dart` |
| ٣ | **كل هدف لمس ≥ 48×48.** استخدم `Sizes.touchTargetMin`، وخلي `IconButton` على ستايل الثيم (فيه `minimumSize: 48` و`MaterialTapTargetSize.padded`). | `test/touch_target_audit_test.dart` |
| ٤ | **مفيش مكتبة جديدة.** `pubspec.yaml` مقفول. ممنوع `google_fonts` (خط Cairo مشحون في الباندل). أي حاجة جديدة تتطلب إذن صاحب المشروع. | `test/no_custom_fonts_test.dart` + مراجعة `pubspec.lock` |
| ٥ | **مفيش رقم أو لون سايب.** كل لون/خط/مدة/منحنى/مسافة/استدارة/شفافية من التوكنز. الاستثناء الوحيد: سطر معلَّم `// design-lint: ok (السبب)` والسبب مكتوب **على نفس السطر**. | `test/design_lint_test.dart` |
| ٦ | **مفيش كود ميت.** `flutter analyze` لازم 0 errors، ومفيش import أو متغير أو ودجت مش مستخدم. | `test.yml` (analyze بوابة) |
| ٧ | **مفيش عيلة خط في شاشة.** `fontFamily` ممنوع في `lib/features/**` و`lib/widgets/**`؛ `AppFonts.chatNaskh` مسموح في `lib/features/chat/` بس؛ `AppFonts.iconFamily` مسموح في أي مكان. | `test/no_custom_fonts_test.dart` |
| ٨ | **ممنوع `BackdropFilter` وممنوع `.repeat()`.** ضباب حي وأنيميشن متكرر في الخلفية مرفوضين في التطبيق كله. | `test/design_lint_test.dart` |
| ٩ | **كل باليت لازم نفس المفاتيح بالظبط**، وكل الألوان معتمة ما عدا الستائر. | `test/theme/design_tokens_test.dart` |
| ١٠ | **كل نص للمستخدم بالعربي.** نصوص Material (Back، Close، Cancel…) بتتغطى من `ArabicMaterialLocalizations`؛ لو ظهر نص إنجليزي في واجهة عربية ده عيب. | مراجعة + `test/ux_auth_terms_test.dart` |
| ١١ | **متجدّدش لقطة مرجعية قبل ما تبص على الفرق بنفسك** وتتأكد إنه نص أو تصميم مقصود، مش تخطيط اتكسر. | مراجعة بشرية + `test.yml` |
| ١٢ | **متعملش reformat لملف كامل.** أي تسليم يكون أصغر فرق ممكن (قسم ٩). | مراجعة الباتش |
| ١٣ | **RTL + النص العربي في الـSemantics:** كل أيقونة ليها `tooltip`/`semanticLabel` عربي، وممنوع الـTooltip يكرر اسم الزرار مرتين لقارئ الشاشة. | مراجعة + `test/status_semantics_test.dart` وأمثاله |
| ١٤ | **الخطوط في التستات:** لو اختبار بيرسم نص لازم الخط يكون محمّل (`test/flutter_test_config.dart` بيحمّل Cairo وNotoNaskh وMaterialIcons قبل كل تست). | `test/flutter_test_config.dart` |

---

## ٧) أخطاء حصلت فعلًا وممنوع تتكرر

كل بند هنا حصل في المشروع ده، والدليل مكتوب (رسالة كوميت أو تعليق في الكود).

### ٧.١ تغيير نص عربي كسر ٣٧ لقطة مرجعية

- **الدليل:** كوميت `لقطات: تحديث بعد توحيد النصوص العربية (37 صورة، الفرق نصي فقط)`، وقبله توحيد نصوص في ٣٣ ملف.
- **اللي حصل:** تغيير كلمات («شات» ← «محادثة»، «الباسورد» ← «كلمة السر»، «الصور والفيديوس» ← «الصور والرسايل الصوتية»)
  خلّى كل اللقطات اللي فيها النص ده تفشل، والبوابة بقت حمرا.
- **القاعدة:** أي تغيير نص = **تحديث اللقطات المتأثرة بس** بعد مراجعة الفرق بصريًا (الفرق لازم يكون نصي فقط،
  مفيش تحرك عنصر أو مقاس)، وتقرير بيه في التسليم. متغيّرش نص وتقول «التستات هتتصلح لوحدها».

### ٧.٢ `DateTime.now()` جوّه fake خلّى اللقطات مش حتمية

- **الدليل:** `directChat()` في `test/fake_repository.dart` كان بيحط `lastMessageAt: DateTime.now()`، وسطر وقت آخر
  رسالة بيترسم `HH:MM` — فكل لقطة فيها القايمة كانت بتتغيّر كل دقيقة، وإعادة التوليد مكانتش بتنفع أبدًا.
  الكوميت `تست(الحركة): بوابة اللقطات بقت حتمية — المستقر بس، والحركة بحقائق`.
- **القاعدة:** أي تاريخ/وقت في fake يكون **ثابت** (تاريخ مكتوب حرفيًا). اللقطة بتتصوّر بعد `pumpAndSettle`.

### ٧.٣ صور بتتفك بأبعادها الأصلية (٤٨ ميجا للصورة الواحدة)

- **الدليل:** كوميت `الأداء على جهاز ضعيف: فك الصور بمقاس العرض بدل الأبعاد الأصلية`، وتعديل
  `lib/features/chat/cached_media_image.dart` + `media_gallery_screen.dart` + `status_ring.dart`.
- **اللي حصل:** صورة واحدة كانت بتاخد ٤٨ ميجا على جهاز ٢ جيجا لأن الفك كان بأبعاد الصورة الأصلية × 3.
- **القاعدة:** أي `Image` لميديا بعيدة بيتفك بمقاس الخانة × كثافة الشاشة + سقف للارتفاع. ممنوع `cacheWidth`
  غايب على صورة جاية من السيرفر.

### ٧.٤ شيتات مش بتتمرر — آخر عنصر مش بيتوصل

- **الدليل:** كوميت `شيتات: ارتفاع أقصى 90% + تمرير داخلي (الخصوصية، محادثة جديدة، قائمة الرسالة)`،
  والتعليق جوه `showAppSheet`: «من غيره الشيت الطويل بيتقطع من تحت ومفيش طريقة توصل لآخر عنصر فيه».
- **القاعدة:** أي شيت محتواه ممكن يطول: `showAppSheet(scrollBody: true)` — والارتفاع مسقوف على ٩٠٪ في الدالة نفسها.
  استثناء واحد: شيت جواه `ListView` بتسكرول لوحدها (متعملش تمرير جوه تمرير).

### ٧.٥ نصوص إنجليزي جوّه واجهة عربي

- **الدليل:** تعليق `arabic_material_localizations.dart`: «كل النصوص دي كانت بتطلع إنجليزي جوه واجهة عربية: قوائم
  منبثقة، أزرار إغلاق، تلميحات الهوفر على الويب». وكوميت `نصوص الإشعارات والبلجن بالعربي (strings.xml)`.
- **القاعدة:** أي نص بييجي من Material أو من بلجن أندرويد لازم يتغطى عربي. راجع القوائم المنبثقة وتلميحات الهوفر
  وأزرار الإغلاق، مش النصوص اللي انت كاتبها بس.

### ٧.٦ نفس الرقم في مكانين بأرقام مختلفة

- **الدليل:** كوميت `المساعدة: مدة تغيير اسم المستخدم أسبوعين زي السيرفر (كانت ٣٠ يوم)`.
- **اللي حصل:** شاشة المساعدة كانت بتقول «كل ٣٠ يوم» والسيرفر بيسمح كل أسبوعين.
- **القاعدة:** أي رقم سياسة (مدة، حد، عدد) مصدره واحد: السيرفر أو ثابت واحد في الكود، والنص بيقراه منه.
  ممنوع تكتب الرقم في نص ثابت في مكانين.

### ٧.٧ مؤقتات مسيَّبة وتايمر مفتوح بعد التست

- **الدليل:** `INTEGRATION-PLAN.md`: «`audit/dead_controls_walk_test`: عيب في الأداة نفسها (بتدوس زرار المكالمة من
  غير `Supabase.initialize`، وتايمر مفتوح عند الـteardown)». وكوميت
  `الفيديو: مراقب التحميل بيبدأ من بداية التحميل مش من جوه build`.
- **القاعدة:** كل `Timer`/`AnimationController`/`StreamSubscription` بيتقفل في `dispose`. وممنوع تشغيل عمل
  (تحميل، مراقب، طلب شبكة) من جوه `build` — `build` بيتنادي كتير.

### ٧.٨ `right`/`left` بدل `start`/`end` في RTL

- **الدليل:** كوميت `fix(app_field): محاذاة النص start بدل right/left`.
- **القاعدة:** مفيش `TextAlign.right` ولا `Alignment.centerLeft` ولا `EdgeInsets.only(left:)` في كود جديد.

### ٧.٩ لقطة مرجعية لشاشة اتشالت

- **الدليل:** كوميت `test(shots): لقطة اللغة بقت على الإعدادات مش على شاشة اتشالت`.
- **القاعدة:** لما تشيل شاشة، شيل لقطتها ومدخلها في ملف اللقطات في نفس الباتش.

### ٧.١٠ البوابة كانت بتعدّي الانحدارات

- **الدليل:** تعليق في `.github/workflows/build-apk.yml`: «التحليل والاختبارات بوابات، مش زينة: `|| true` كان بيخلّي
  أي انحدار يوصل للمستخدم وإحنا فاكرين إن البناء نجح».
- **القاعدة:** ممنوع `|| true` على `analyze` أو `test`، وممنوع تخفيف تست أو حذفه عشان البوابة تعدّي.

### ٧.١١ «إصلاح» بمسح الملف وإعادة كتابته

- **الدليل:** كوميت `إرجاع ملفات باتش الإشعارات القديم لحالتها قبل التطبيق` بعد ما ملفات اتغيّرت بدل ما تتعدّل.
- **القاعدة:** عدّل الكود الموجود. متشيلش كود وتحط كود تاني مكانه. ولما تلاقي تغيير مش مفهوم، ارجع لآخر حالة
  شغالة الأول واسأل بعدين.

### ٧.١٢ خطوط مش محمّلة في التستات = لقطات بتقارن فراغ بفراغ

- **الدليل:** تعليق `flutter_test_config.dart`: «اللقطات كانت بتترسم بمربعات فاضية… يعني الـgoldens كانت بتقارن
  فراغ بفراغ وتنجح من غير ما تختبر شكل».
- **القاعدة:** أي ملف لقطات بيتأكد إن الخطوط اتحمّلت (`skip: !_fontsReady` نمط موجود)، ولو الخط مش موجود
  التست بيتخطى بدل ما ينجح كذاب.
---

## ٨) الملفات المتجمّدة — إيه اللي ملكك وإيه اللي ممنوع تلمسه

الفريق شغال على `integration/next` بالتوازي. الجدول ده مبني على `INTEGRATION-PLAN.md` (خطة الدمج وترتيبها)
وعلى فروع وPRs مفتوحة وقت كتابة المستند. لو حاجة اتغيّرت، اسأل قبل ما تفترض.

### ٨.١ ملكك — اشتغل براحتك

| المسار | ملاحظة |
|---|---|
| `lib/theme/design_tokens.dart` | التوكنز. أي توكن جديد يتضاف هنا أولًا. |
| `lib/theme/app_theme.dart` | الباليتات و`ThemeData`. |
| `lib/theme/chat_colors.dart` / `status_tokens.dart` | ألوان المحادثة والحالات. |
| `lib/design/app_design.dart` / `app_motion.dart` / `app_text_scale.dart` / `numerals.dart` | البريستات، الحركة، التنقل، الأرقام. |
| `lib/widgets/design/**` | مكتبة المكوّنات (وهي المكان الصح لأي ودجت جديد مشترك). |
| `test/theme/**` | اختبارات الباليت والتباين والتوكنز. |
| `test/design_lint_test.dart` | قواعد الـlint (لو ضفت قاعدة، ضيفها مع البصمة الصح). |
| لقطات شاشاتك في `test/shots/` | بس اللي اتغيّرت بسبب شغلك، بعد مراجعة الفرق. |
| أي ملف شاشة **جديد** تعمله في `lib/features/...` | ملف جديد باسم جديد = مفيش تعارض. |

### ٨.٢ دمج فوقه فقط — الفريق بيلمسه دلوقتي (متعملش فيه refactor)

| المسار | ليه |
|---|---|
| `lib/features/chat/chat_screen.dart` | أكبر ملف في المشروع (~٧١٥٤ سطر) وفيه فروع شغالة عليه (تعديلات مؤقتات وأداء). |
| `lib/features/chats/chat_list_screen.dart` | شغال عليه فرع الوجود/التثبيت/غير المقروء. |
| `lib/features/settings/**` | دمجات إعدادات ودخول ونصوص عربية. |
| `lib/features/chat/media_*` + `media_gallery_screen.dart` + `cached_media_image.dart` | إصلاحات ذاكرة/فك صور على جهاز ضعيف. |
| `lib/features/calls/**` | فرع `feat/calls-mobile-data` و`fix-call-offer-before-mic`. |
| `lib/features/status/**` | تعديلات حالات. |
| `lib/app.dart` / `lib/main.dart` | ترتيب التهيئة وحاضنات الشاشات. |
| `lib/data/**` | كل الشبكة والتخزين والطابور — ده مش تصميم. |
| `test/fake_repository.dart` / `test/fake_status_repository.dart` | أي تغيير فيه بيأثر على كل التستات. |

**معنى «دمج فوقه»:** لو محتاج تغيير في ملف منهم، اعمله **أصغر تعديل ممكن** (سطر أو اتنين)، من غير إعادة
تنسيق الملف، وقول في التسليم إنك لمست الملف ده وليه.

### ٨.٣ ممنوع تمامًا من غير تنسيق مع صاحب المشروع

| المسار | السبب |
|---|---|
| `pubspec.yaml` / `pubspec.lock` | مفيش مكتبة جديدة. |
| `android/` / `web/` / `assets/fonts/` | بناء وتوقيع وأصول. |
| `supabase/**` | القاعدة الحية: الباتشات بأثر رجعي ومفيش migration بتتنفّذ لوحدها. |
| `relay/**` | سيرفر الإشعارات. |
| `.github/workflows/**` | البوابات. |
| `lib/data/supabase_chat_repository.dart` | أي تعديل فيه = تغيير عقد بيانات، محتاج مراجعة. |

### ٨.٤ اللي شغال دلوقتي (لقطة وقت المستند)

**ترتيب الدمج في `INTEGRATION-PLAN.md`** (من الأول للآخر):
`design/polish` → `design/tokens-fix` → `design/chat-redesign` → `fix/notif-*` → `feat/calls-mobile-data` →
`feat/app-lock` → شاشة الاسترجاع → `security/prelaunch-audit` (آخر واحد، وبعد ما السويتش يتقفل و`patch_094` يتطبّق).

قواعد الدمج المكتوبة هناك:
- بعد كل دمج: `flutter analyze --no-fatal-infos --no-fatal-warnings` — لازم 0 errors قبل اللي بعده.
- تعارض في `design_tokens.dart`: **الاتنين بيتحفظوا** (توكنز الفرع + سطور الموشن).
- تعارض في `chat_screen.dart`: بيتقري الاتنين ويتجمعوا، مش يتختار واحد — إلا لو الحالتين نفس السلوك بالظبط.
- أي فرع بيغيّر SQL: الملف بيتحفظ كتوثيق بس، مفيش migration بتتنفّذ.
- **ممنوع حذف تست أو تخفيه عشان البوابة تعدّي.**

**PRs مفتوحة وقت المستند (٤):**
1. `fix(privacy): phone discovery — real HMAC keying + rate limits`
2. `fix(receipts): علامات زي واتساب — ✓ / ✓✓ / ✓✓ أزرق`
3. `Call: send the offer before the mic prompt, and don't cancel on back while ringing`
4. `خط النظام: إزالة الخط المخصص زي واتساب` ← **ده بيلمس الخط والطباعة**، فلو شغال على الخط راجعه الأول.

---

## ٩) إزاي تسلّم شغل

### ٩.١ شكل التسليم

**باتش واحد لكل غرض**، بصيغة `git diff` عادي يتطبّق بـ`git apply`:

```bash
git checkout integration/next
git pull
# اشتغل
git diff -U3 > my-change.patch
```

في وصف التسليم لازم يبان:
- الفرع/الكوميت اللي الباتش مبني عليه (`integration/next` @ `8c602f0`).
- قايمة الملفات اللي اتلمست، ولكل ملف سطر واحد: اتغير فيه إيه.
- البوابات اللي شغّلتها ونتايجها بالأرقام: `flutter analyze` (0 errors)، `flutter test` (مثال: `1114 passed / 0 failed`)،
  وعدد اللقطات اللي اتغيّرت.
- لو غيّرت لقطة: صورة قبل/بعد أو وصف الفرق، وتأكيد إنه نصي/تصميمي مش تخطيط.
- أي قرار ذوقي أخدته وحده، وأي حاجة مش متأكد منها.

### ٩.٢ قواعد صيغة الباتش

1. **متعملش reformat لملف كامل.** ممنوع `dart format` على ملف كامل في نفس الباتش، وممنوع ترتيب imports
   في ملف مش بتعدّله. أي سطر مش متعلق بتغييرك يفضل زي ما هو.
2. **باتش واحد = فكرة واحدة.** توكنز جديدة في باتش، شاشة بتستخدمها في باتش تاني (أو نفس الباتش لو صغيرين ومترابطين).
3. **مع كل تغيير شاشة:** اللقطة المتأثرة + التست السلوكي لو فيه سلوك جديد.
4. **مع كل توكن جديد:** سطر في `design_tokens.dart` + استخدامه (متضيفش توكن محدش بيستخدمه)، ولو التغيير
   بيأثر على تباين، شغّل `flutter test test/theme/`.
5. **ممنوع في الباتش:** ملفات مولّدة (`build/`)، `.env`، مفاتيح، صور مش لازمة، تعليقات `TODO` من غير اسم.
6. **رسالة الكوميت:** سطر واحد بيقول إيه اتغيّر وليه، بنفس أسلوب الريبو (عربي للمستخدم/السلوك،
   إنجليزي للملفات التقنية). أمثلة من الريبو:
   - `شيتات: ارتفاع أقصى 90% + تمرير داخلي (الخصوصية، محادثة جديدة، قائمة الرسالة)`
   - `الأداء على جهاز ضعيف: فك الصور بمقاس العرض بدل الأبعاد الأصلية`
   - `fix(app_field): محاذاة النص start بدل right/left`

### ٩.٣ تشيك ليست قبل ما تقول «خلصت»

- [ ] `flutter analyze --no-fatal-infos --no-fatal-warnings` = 0 errors
- [ ] `flutter test` كله أخضر (أو شرحت بالظبط أي تست فشل وليه مش من شغلك)
- [ ] `flutter test test/design_lint_test.dart` أخضر — مفيش رقم سايب
- [ ] `flutter test test/numerals_test.dart` أخضر — مفيش رقم لاتيني في نص عربي
- [ ] `flutter test test/no_custom_fonts_test.dart` أخضر
- [ ] `flutter test test/theme/` أخضر — التباين ≥ 4.5:1
- [ ] `flutter test test/touch_target_audit_test.dart` أخضر — كل هدف ≥ 48
- [ ] `flutter test test/all_screens_shots_test.dart` — بصيت على كل فرق لقطة بنفسك
- [ ] كل نص جديد عربي، وكل رقم `Ar.*`، وكل مسافة/لون/مدة من التوكنز
- [ ] مفيش كود ميت، مفيش مؤقت مفتوح، مفيش `DateTime.now()` في fake
- [ ] الباتش مفيهوش reformat لملف كامل
- [ ] التسليم فيه: الملفات، البوابات بالأرقام، فروق اللقطات، وأي قرار أخدته لوحدك

---

## ١٠) تناقضات وأسئلة مفتوحة (اقرأها قبل ما تلمس الحاجات دي)

1. **فلاج بناء الويب:** `README.md` بيقول `--no-web-resources-cdn` إجباري، و`tool/deploy_web.sh` بيمنعه
   («النسخة المحلية من canvaskit سابت شاشة المحادثة سودا»). **الأحدث والأصح هو `deploy_web.sh`.**
2. **خلفيات الحالة النصية في مكانين:** `appStatusBackgrounds` (٥ ألوان) في `lib/design/app_design.dart`
   و`statusBackgroundColors` (٨ ألوان) في `lib/theme/status_tokens.dart`. اتأكد أي واحدة الشاشة بتقرا
   (`status_composer_screen.dart`) قبل أي تعديل، ومتعدّلش واحدة وتنسى التانية.
3. **مقاسات الأيقونات:** `Sizes.iconXs…iconXxl` موجودة، لكن فيه أيقونات لسه بأرقام مباشرة في شاشات قديمة
   (مسجّلة في بصمة الـratchet في `test/design_lint_test.dart`). **ممنوع تزوّد** الأرقام دي؛ مسموح تنقّصها.
   أي ملف جديد لازم يبدأ من صفر مخالفات.
4. **مدة تغيير اسم المستخدم:** اتوحّدت على اللي السيرفر بيسمح بيه (أسبوعين) بعد ما كانت ٣٠ يوم في مكان.
   لو هتكتب النص ده في شاشة جديدة، اقرا الرقم من `usernameChangedAt`/`username_change_status` مش من نص ثابت.
5. **PR «إزالة الخط المخصص»** مفتوح. لو اتدمج، `AppFonts.family` و`AppFonts.chatNaskh` هيتغيّروا. أي شغل على الطباعة
   يتعمل بعد ما ده يتحدد.
