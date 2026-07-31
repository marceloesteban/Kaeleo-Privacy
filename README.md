# Kaeleo Privacy Policy

Effective date: 31 July 2026
Contact: marceloluengoquinones@gmail.com

This policy is intended to be the public policy linked from Kaeleo and App Store
Connect. The binary and App Store privacy questionnaire must match it.

## What Kaeleo stores on your devices

Projects, tasks, notes, reminders, recordings, transcripts, attachments, AirPods
posture-calibration vectors, and 3D scan data are stored locally so Kaeleo can
provide its core features. The saved posture calibration contains only normalized
gravity vectors from AirPods motion sensors; it contains no TrueDepth, facial, or
depth information. When iCloud sync is available, Kaeleo syncs the user’s
workspace records and attachments through the user’s private CloudKit container;
this includes the latitude/longitude and place label the user chooses for an
arrival/departure reminder. The captured 3D mesh remains in the app’s local scan
storage and, when iCloud sync is enabled, its model attachment and scan metadata
sync with the workspace. Profile name, role, and preferences use Apple’s private
iCloud key-value store. Location is used only for user-created arrival/departure
reminders and is never tracked continuously in the background. Apple Health data
is accessed only for Focus Wellness and remains in HealthKit and transient
in-memory processing. Kaeleo does not store HealthKit samples or
HealthKit-derived personal health data in app-managed iCloud.

## Permissions and device data

Kaeleo requests protected access only when a related feature is started. The
camera is used for text/document scanning, note photos and videos, LiDAR room or
object capture on supported hardware, and the optional on-device TrueDepth
posture-alignment view. The microphone and speech recognition are used for note
recordings, dictation, and Luna Live Voice. Motion and AirPods route data support
the optional posture cue. Location is used for a reminder’s user-selected
arrival/departure region, not continuous tracking. Files and Photos are selected
through Apple’s system pickers. You can decline any permission and continue to
use the unrelated local features.

HealthKit, AirPods motion, location used for reminders, LiDAR meshes, and
TrueDepth alignment are never sent to Kaeleo’s Cloud AI service. Reminder
coordinates and user-captured 3D scan model data may sync through the user’s
private CloudKit workspace when iCloud sync is enabled. TrueDepth alignment
remains local to the device or Apple’s protected system service.

## TrueDepth and face data

Kaeleo uses Apple’s ARKit `ARFaceTrackingConfiguration` only during the optional
guided posture setup at **Settings → Focus → Apple Health · Focus Wellness → Set
Up Posture** on compatible TrueDepth devices. The feature provides a live camera
guide and checks that the user is approximately upright while Kaeleo captures a
separate posture baseline from AirPods motion sensors. It is not used for facial
authentication or identification. If TrueDepth is unavailable or camera access
is declined, posture setup continues with AirPods motion and the on-screen guide.

While the setup is active, ARKit processes the live front-camera and depth input
on the device. Kaeleo uses only:

- whether ARKit is currently tracking a face;
- the face anchor transform needed to estimate vertical head pitch; and
- a temporary aligned/not-aligned value used by the guided setup.

Kaeleo does not save, copy, or export camera images, video, raw camera frames,
depth maps, face meshes, facial geometry, blend shapes, facial expressions, face
embeddings, biometric templates, or identity profiles. Kaeleo does not perform
face recognition, compare faces, infer identity, or use this information for
advertising, analytics, tracking, marketing, profiling, or model training.

TrueDepth and face-alignment information exists only transiently in memory during
the active setup. When setup finishes, is cancelled, or is left, Kaeleo pauses
the AR session and clears its derived alignment state. No TrueDepth or face data
is written to local storage, UserDefaults, the Keychain, a database, iCloud,
CloudKit, or Kaeleo’s servers. Because Kaeleo creates no persistent face-data
record, there is no retained face data to delete. A user can prevent future
processing by declining or revoking Camera access in system Settings.

No TrueDepth, face, depth, or derived alignment information is disclosed or
shared with third parties. It is not sent to Kaeleo’s backend, Cloudflare,
OpenAI, analytics providers, advertisers, or any other service. Apple’s ARKit
framework performs the live processing locally under Apple’s platform privacy
and permission controls. Kaeleo has no planned use of this information beyond
the optional on-device posture-alignment purpose described above.

## Optional Cloud AI

Kaeleo does not send content to its Cloud AI service unless you explicitly allow
the specific feature immediately before its first transfer. The three separate
permissions are:

- Luna text and files: prompts, selected workspace context, conversation context,
  and selected attachments.
- Luna Live Voice: microphone audio, speech transcripts, and selected Luna
  context while a Live session is active.
- Meeting analysis: a selected recording transcript, note/project context, and
  selected document attachments.

Kaeleo's authenticated Cloudflare service forwards permitted requests to OpenAI
to produce the requested result. OpenAI API data is not used to train models by
default. OpenAI abuse-monitoring records may be retained for up to 30 days.
Background meeting responses use OpenAI's background processing and may be
retained under OpenAI's API retention policy; Kaeleo's authenticated poll token
expires after about nine minutes and Kaeleo does not retain the meeting
transcript in its own database.
Luna web-search queries are sent only to service the selected request with
OpenAI's no-storage request setting; Kaeleo does not keep a search-history
database or use searches for advertising or profiling.

Kaeleo does not send Apple Health data, facial/depth geometry, continuous
location, or private 3D scan meshes to Cloud AI. Kaeleo does not use this data
for advertising, tracking, marketing, or profiling.

## Security and identifiers

Short-lived Cloud AI session credentials and App Attest identifiers are stored
in the device Keychain. App Attest helps the service verify the installation; it
is not an advertising identifier. Requests use HTTPS/WSS. Kaeleo does not use
the App Tracking Transparency framework because it does not track users.

## Your choices

You can decline or revoke each Cloud AI permission at **Settings → Privacy
Choices**. Revocation stops future transfers. It cannot erase provider security
logs that were already created. For privacy questions, deletion requests, or
support, contact marceloluengoquinones@gmail.com.

You can delete projects, notes, reminders, recordings, attachments, and scans
from Kaeleo. Deleted workspace items move to **Recently Deleted** for the
retention period shown in the app and are then purged; you can also request
assistance with deletion by contacting the address above. Deleting the app
removes its local data, while private iCloud copies are managed through the
user's Apple account and iCloud controls. Provider security records created
while servicing an approved Cloud AI request follow the provider retention rules
described above and cannot be erased by Kaeleo.

## Third-party services

Apple provides iCloud/CloudKit, HealthKit, MusicKit, and system permission
services under Apple's terms and privacy controls. Cloudflare and OpenAI process
only the feature data you authorize and apply their own security, retention, and
privacy terms to the service data they handle. Review [Cloudflare's Privacy
Policy](https://www.cloudflare.com/policies/privacy/) and [OpenAI's API data
controls](https://developers.openai.com/api/docs/guides/your-data) for the
provider rules that apply alongside this policy. Provider abuse-monitoring and
background-response retention is described above; Kaeleo cannot revoke or erase
provider security logs that were already created.
