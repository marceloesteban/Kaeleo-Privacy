# Kaeleo Privacy Policy

Updated 12 December 2026 for Kaeleo 1.9 with Kaleo Intelligence.

If your version includes Luna, see the [policy for earlier versions](https://github.com/marceloesteban/Kaeleo-Privacy/blob/e3dda558a9344dc2ccbf9d27b24be9d64cfd0e66/README.md).

For privacy questions, email [marceloluengoquinones@gmail.com](mailto:marceloluengoquinones@gmail.com).

## What Kaeleo stores on your devices

Projects, tasks, notes, reminders, recordings, transcripts, attachments, AirPods
posture-calibration vectors, and 3D scan data are stored locally so Kaeleo can
provide its core features. The saved posture calibration contains only normalised
gravity vectors from AirPods motion sensors. It contains no TrueDepth, facial, or
depth information. When iCloud sync is available, Kaeleo syncs the user’s
workspace records and attachments through the user’s private CloudKit container.
This includes the latitude/longitude and place label the user chooses for an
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
posture-alignment view. The microphone and speech recognition support note recordings, dictation and
spoken questions in Kaleo Intelligence. Motion and AirPods route data support
the optional posture cue. Location is used for a reminder’s user-selected
arrival/departure region, not continuous tracking. Files and Photos are selected
through Apple’s system pickers. You can decline any permission and continue to
use the unrelated local features.

HealthKit, AirPods motion, location used for reminders, LiDAR meshes, and
TrueDepth alignment are excluded from automatic model context. Reminder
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
on the device. Kaeleo uses three signals to guide alignment.

- whether ARKit is currently tracking a face
- the face anchor transform needed to estimate vertical head pitch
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

## Kaleo Intelligence

Typing in Search filters local records. On supported devices, Kaleo Intelligence
uses Apple Foundation Models on device for ordinary requests. For spoken
questions, dictation runs on device. You can edit a question before you send
it. On Mac, conversation history can remain on the device. If you add a web
source on Mac, Kaeleo requests the page directly from the selected site.

**Allow Private Cloud Compute** is off by default. When you enable it, complex
requests can be processed by Apple’s Private Cloud Compute. These may include
your question, part of the previous question, relevant workspace records and
text from the note, recording transcript or files you chose. Photos and
documents can contribute text extracted on device. Locked notes are excluded
from workspace retrieval. Check the text you enter or attach before sending.
Kaleo Intelligence uses Apple models. It does not send requests to OpenAI.

Apple Speech transcribes supported recordings on your device. Under Manage in Spaces, you can control suggestions from recordings, pattern detection and automatic project creation. Automatic project creation starts off.

## Maps and flights

Kaeleo uses Apple Maps for destination lookups. Tapping Search Google Flights opens Google Flights with the route and any selected dates. [Google’s privacy policy](https://policies.google.com/privacy) applies to that search. Kaeleo does not book tickets.

## Your choices

In **Settings → About → Kaleo Intelligence**, turn off **Allow Private
Cloud Compute** to keep future model requests on this device. The setting
applies separately on each device. You can still search and edit records
without using a model. For privacy questions or deletion requests, contact
marceloluengoquinones@gmail.com.

You can delete projects, notes, reminders, recordings, attachments, and scans
from Kaeleo. Deleted workspace items move to **Recently Deleted** for the
retention period shown in the app and are then purged. You can also request
assistance with deletion by contacting the address above. Deleting the app
removes its local data, while private iCloud copies are managed through the
user's Apple account and iCloud controls.

## Apple services

Apple provides iCloud, CloudKit, HealthKit, MusicKit and optional
[Private Cloud Compute](https://security.apple.com/private-cloud-compute/)
under its terms and privacy controls.
